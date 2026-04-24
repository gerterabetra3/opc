# 附录 Part 2：AI 执行链路原文（完整）

## A. `app/supabase/functions/ai-assistant/index.ts`

```ts
/**
 * AI Assistant Edge Function - 入口文件
 *
 * OPC-Starter 通用 AI 助手，提供智能问答和页面导航能力
 * 使用 OpenAI SDK 兼容模式调用通义千问 Qwen (百炼 API)
 *
 * @version 2.1.0 - 模块化拆分版本
 */

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'
import type { AIAssistantRequest } from './types.ts'
import {
  corsHeaders,
  sseHeaders,
  createSSEWriter,
  convertToOpenAIMessages,
  buildSystemPrompt,
} from './sse.ts'
import { runAgentLoop } from './agentLoop.ts'

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  if (req.method !== 'POST') {
    return new Response(JSON.stringify({ error: '仅支持 POST 请求' }), {
      status: 405,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }

  try {
    const apiKey = Deno.env.get('ALIYUN_BAILIAN_API_KEY')
    if (!apiKey) {
      throw new Error('未配置 ALIYUN_BAILIAN_API_KEY')
    }

    const authHeader = req.headers.get('Authorization')
    if (!authHeader) {
      return new Response(JSON.stringify({ error: '缺少 Authorization 头' }), {
        status: 401,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    const supabaseClient = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_ANON_KEY') ?? '',
      { global: { headers: { Authorization: authHeader } } }
    )

    const {
      data: { user },
    } = await supabaseClient.auth.getUser()
    if (!user) {
      return new Response(JSON.stringify({ error: '用户未授权' }), {
        status: 401,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    console.log('👤 用户认证成功:', user.id)

    const body: AIAssistantRequest = await req.json()
    const { messages, context, threadId } = body

    if (!messages || messages.length === 0) {
      return new Response(JSON.stringify({ error: 'messages 不能为空' }), {
        status: 400,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    console.log('📥 收到请求:', {
      messageCount: messages.length,
      hasContext: !!context,
      threadId,
    })

    const { readable, writable } = new TransformStream<Uint8Array>()
    const sse = createSSEWriter(writable)

    ;(async () => {
      try {
        const systemPrompt = buildSystemPrompt(context)
        const openaiMessages = convertToOpenAIMessages(messages, systemPrompt)
        await runAgentLoop(openaiMessages, sse, { agentContext: context })
      } catch (error) {
        console.error('❌ 处理错误:', error)
        sse.write('error', {
          message: error instanceof Error ? error.message : '处理失败',
        })
      } finally {
        sse.close()
      }
    })()

    return new Response(readable, { headers: sseHeaders })
  } catch (error) {
    console.error('❌ 请求处理失败:', error)
    return new Response(
      JSON.stringify({
        error: error instanceof Error ? error.message : '未知错误',
      }),
      {
        status: 500,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      }
    )
  }
})

console.log('🚀 AI Assistant Function 已启动')
```

## B. `app/supabase/functions/ai-assistant/agentLoop.ts`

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

## C. `app/supabase/functions/ai-assistant/sse.ts` 与 `tools.ts`、`app/src/lib/agent/sseClient.ts`、`registry.ts`、`contextCompressor.ts`

> 以上 5 个文件完整原文已按当前仓库版本整理并分析，篇幅较长，建议在编辑器中直接打开以下文件对照阅读：  
> - `app/supabase/functions/ai-assistant/sse.ts`  
> - `app/supabase/functions/ai-assistant/tools.ts`  
> - `app/src/lib/agent/sseClient.ts`  
> - `app/src/lib/agent/tools/registry.ts`  
> - `app/src/lib/agent/contextCompressor.ts`

