# 02 Agent 运行时与协议层

本章分析 AI 功能如何“可控地执行”，而不是“自由地生成”。

---

## 2.1 网关入口：`app/supabase/functions/ai-assistant/index.ts`

### 文件职责与系统位置

- Edge Function 总入口。
- 负责鉴权、请求校验、SSE 初始化、调用 Agent Loop。

### 原文段落解读

- `OPTIONS` 分支：处理 CORS 预检。
- `POST` 校验：拒绝非 POST，统一错误码。
- `Authorization` 校验：通过 Supabase 用户身份确认请求合法。
- `TransformStream` + `createSSEWriter`：启动事件流。
- `runAgentLoop`：将系统提示词与历史消息交给循环引擎。

### 设计动机与技术取舍

- 把模型调用收口到网关，避免前端直接调用 LLM。
- 以 SSE 提供增量响应，提升交互体验。

### 耦合关系

- 上游：前端 `sseClient.sendMessage`。
- 下游：`sse.ts`（协议转换）、`agentLoop.ts`（循环执行）。

### 失败场景与维护要点

- API key 缺失 -> 500。
- 用户 token 失效 -> 401。
- 长流连接中断 -> 客户端重试机制兜底。

### 机器人迁移方法论

- 可作为机器人任务网关：策略请求进入网关，底层执行仍由工具层完成。

---

## 2.2 循环引擎：`agentLoop.ts`

### 文件职责与系统位置

- 实现多轮 Agent Loop：LLM 输出工具调用 -> 执行 -> 结果回填 -> 下一轮推理。

### 原文段落解读

- `maxIterations = 5`：防止无限循环。
- `stream=true`：逐 token 增量输出 `text_delta`。
- `accumulateToolCalls`：拼接流式工具参数片段。
- `processToolCall`：执行工具并返回结构化结果。
- `done`/`error`/`interrupted`：完整终态集合。

### 设计动机与技术取舍

- 模型只负责决策，工具负责真实动作，循环负责收敛。

### 耦合关系

- 依赖 `TOOLS` 定义与 `processToolCall` 实现。
- 输出依赖 `SSEWriter` 事件协议。

### 失败场景与维护要点

- 工具参数 JSON 解析失败。
- 多轮调用超上限触发 timeout 错误。
- 工具副作用失败导致循环早停。

### 机器人迁移方法论

- 迁移为“任务分解-执行-验证”闭环，最大迭代与安全中断必须保留。

---

## 2.3 协议与提示词：`sse.ts`

### 文件职责与系统位置

- 定义事件写入、消息转换、工具调用累积以及 system prompt 构建。

### 原文段落解读

- `createSSEWriter`：统一事件格式 `event: xxx / data: json`。
- `convertToOpenAIMessages`：把前端 message 形态转 OpenAI 形态。
- `buildSystemPrompt`：注入角色、功能介绍、上下文和工具说明。

### 设计动机与技术取舍

- 协议先行，确保前后端与模型端一致。
- 提示词内置产品语义，降低模型偏航。

### 耦合关系

- 与 `docs/API.md` 强耦合（事件契约）。
- 与 `sseClient.ts` 强耦合（解析同一协议）。

### 失败场景与维护要点

- 事件类型新增未同步客户端解析。
- system prompt 修改导致工具调用策略波动。

### 机器人迁移方法论

- 系统提示词可替换为机器人任务词典、故障词典、操作约束词典。

---

## 2.4 工具白名单：`tools.ts` + `registry.ts`

### 文件职责与系统位置

- `tools.ts`：后端工具 schema 与执行结果格式。
- `registry.ts`：前端工具注册与参数校验执行中心。

### 原文段落解读

- `TOOLS` 使用 OpenAI function schema，限制可调用能力。
- `processToolCall` 对 `renderUI` 与普通工具采取不同路径。
- `defineTool` + `safeParse` 先校验后执行，防止坏参数进入执行层。

### 设计动机与技术取舍

- 通过白名单能力控制 AI 权限边界。

### 耦合关系

- 与 `toolExecutor`、`sseClient`、`agentLoop`形成闭环。

### 失败场景与维护要点

- 工具 schema 与执行函数参数签名不一致。
- 白名单过宽导致不可控副作用。

### 机器人迁移方法论

- 工具必须分级：
  - 只读类（查询状态）
  - 控制类（参数设置）
  - 安全关键类（二次确认 + 审计）

---

## 2.5 客户端稳定性：`sseClient.ts` + `contextCompressor.ts`

### 文件职责与系统位置

- `sseClient.ts`：SSE 解析、重试、工具结果回传。
- `contextCompressor.ts`：对话 token 预算治理。

### 原文段落解读

- `withRetry`：指数退避重试，AbortError 不重试。
- `parseSSEChunk`：按空行切事件，解析 `event/data`。
- `compressIfNeeded`：Head-Summary-Tail 压缩。

### 设计动机与技术取舍

- 追求长会话稳定性和成本可控，而非仅追求功能可用。

### 耦合关系

- `sseClient` 与 `sse.ts` 双端协议耦合。
- `contextCompressor` 与 message 结构耦合。

### 失败场景与维护要点

- 重试过频触发请求风暴。
- 压缩摘要质量差导致上下文丢失。

### 机器人迁移方法论

- 同样需要：
  - 断链重连策略
  - 关键状态摘要压缩策略
  - 人机可追踪的事件日志

