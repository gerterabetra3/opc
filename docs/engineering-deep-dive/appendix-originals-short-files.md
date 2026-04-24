# 附录：短文件原文全集（完整）

## `scripts/quality_check.sh`

```bash
#!/usr/bin/env bash

set -euo pipefail

SKIP_E2E=false

for arg in "$@"; do
  case "$arg" in
    --skip-e2e)
      SKIP_E2E=true
      ;;
    *)
      echo "Unknown option: $arg" >&2
      echo "Usage: ./scripts/quality_check.sh [--skip-e2e]" >&2
      exit 1
      ;;
  esac
done

echo "==> Running core AI-friendly checks"
npm run ai:check

if [ "$SKIP_E2E" = true ]; then
  echo "==> Skipping E2E checks"
  exit 0
fi

echo "==> Running E2E headless checks"
npm run test:e2e:headless
```

## `app/supabase/functions/ai-assistant/agentLoop.ts`

```ts
/**
 * Agent Loop - LLM 调用与多轮工具循环
 *
 * 实现 Agent Loop 模式：LLM 生成 → 工具调用 → 结果回填 → 再次调用 LLM
 */

import OpenAI from 'npm:openai@4'
import type {
  ChatCompletionMessageParam,
  ChatCompletionToolMessageParam,
} from 'npm:openai@4/resources'
import type { AgentContext, SSEWriter, StreamingToolCall, ToolCallResult } from './types.ts'
import { TOOLS, processToolCall } from './tools.ts'
import { accumulateToolCalls, buildAssistantMessage } from './sse.ts'

const openai = new OpenAI({
  apiKey: Deno.env.get('ALIYUN_BAILIAN_API_KEY') || '',
  baseURL: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
})

export async function runAgentLoop(
  messages: ChatCompletionMessageParam[],
  sse: SSEWriter,
  options: { maxIterations?: number; signal?: AbortSignal; agentContext?: AgentContext } = {}
): Promise<void> {
  const { maxIterations = 5, signal, agentContext } = options
  const currentMessages = [...messages]
  let iterations = 0
  let totalPromptTokens = 0
  let totalCompletionTokens = 0

  while (iterations < maxIterations) {
    if (signal?.aborted) {
      console.log('⏸️ 任务被用户中断')
      sse.write('interrupted', { reason: 'user_abort', iterations })
      break
    }

    iterations++
    console.log(`🔄 Agent 循环 #${iterations}`)

    try {
      const stream = await openai.chat.completions.create({
        model: 'qwen-plus',
        messages: currentMessages,
        tools: TOOLS,
        stream: true,
        stream_options: { include_usage: true },
      })

      let textContent = ''
      const toolCallBuffers = new Map<number, StreamingToolCall>()

      for await (const chunk of stream) {
        if (signal?.aborted) {
          console.log('⏸️ 流式响应被中断')
          break
        }

        const choice = chunk.choices[0]
        const delta = choice?.delta

        if (delta?.content) {
          textContent += delta.content
          sse.write('text_delta', { content: delta.content })
        }

        if (delta?.tool_calls) {
          accumulateToolCalls(delta.tool_calls, toolCallBuffers)
        }

        if (chunk.usage) {
          totalPromptTokens = chunk.usage.prompt_tokens || 0
          totalCompletionTokens = chunk.usage.completion_tokens || 0
        }
      }

      if (signal?.aborted) {
        sse.write('interrupted', { reason: 'user_abort', iterations })
        break
      }

      if (toolCallBuffers.size > 0) {
        const toolCalls = Array.from(toolCallBuffers.values())
        console.log(`🔧 工具调用: ${toolCalls.length} 个`)

        currentMessages.push(buildAssistantMessage(textContent, toolCalls))

        const toolResults: ToolCallResult[] = []
        for (const tc of toolCalls) {
          console.log(`  - ${tc.name} [id=${tc.id}]`)

          let args: Record<string, unknown> = {}
          try {
            args = JSON.parse(tc.argumentsBuffer || '{}')
          } catch (parseError) {
            console.warn(`⚠️ 工具参数解析失败: ${tc.name}`, tc.argumentsBuffer, parseError)
          }

          const result = processToolCall(tc.name, tc.id, args, sse, agentContext)
          toolResults.push(result)
        }

        for (const tr of toolResults) {
          currentMessages.push({
            role: 'tool',
            tool_call_id: tr.toolCallId,
            content: tr.result,
          } as ChatCompletionToolMessageParam)
        }

        continue
      }

      console.log('✅ 对话完成')
      sse.write('done', {
        iterations,
        usage: {
          prompt_tokens: totalPromptTokens,
          completion_tokens: totalCompletionTokens,
        },
      })
      break
    } catch (error) {
      console.error('❌ LLM 调用错误:', error)
      sse.write('error', {
        message: error instanceof Error ? error.message : '未知错误',
      })
      break
    }
  }

  if (iterations >= maxIterations) {
    console.warn('⚠️ 达到最大迭代次数')
    sse.write('error', { message: '处理超时，请重试' })
  }
}
```

## `.github/workflows/ci.yml`

```yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-type-check:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: app/package-lock.json
      
      - name: Install dependencies
        working-directory: app
        run: |
          npm ci --prefer-offline --no-audit --no-fund
          npm rebuild
      
      - name: Run ESLint
        working-directory: app
        run: |
          # 验证 ESLint 是否正确安装
          ls -la node_modules/.bin/eslint
          npm run lint
      
      - name: Run TypeScript type check
        working-directory: app
        run: npm run type-check

  test:
    runs-on: ubuntu-latest
    needs: lint-and-type-check
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: app/package-lock.json
      
      - name: Install dependencies
        working-directory: app
        run: |
          npm ci --prefer-offline --no-audit --no-fund
          npm rebuild
      
      - name: Run unit tests
        working-directory: app
        run: npm test

  build:
    runs-on: ubuntu-latest
    needs: [lint-and-type-check, test]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: app/package-lock.json
      
      - name: Install dependencies
        working-directory: app
        run: |
          npm ci --prefer-offline --no-audit --no-fund
          npm rebuild
      
      - name: Build
        working-directory: app
        run: npm run build
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: app/dist
          retention-days: 7
```

