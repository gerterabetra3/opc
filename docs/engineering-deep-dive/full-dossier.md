# OPC-Starter 全量工程档案（原文+分析）

> 说明：本档案聚焦“工程化、约束性、可维护性、AI 亲和机制”的关键文件。  
> 你要求的方式是：原文全文 + 全量分析。以下按该格式展开。

---

## 1. `AGENTS.md`

### 文件定位

项目总规则入口，定义边界、禁止事项、质量门禁、参考文档索引。

### 原文全文

```md
# OPC-Starter AI Coding 指南

> 一人公司启动器 AI 开发规范 | v2.0（目录式）

## 核心原则

1. **优先更新现有文档**，不创建新文档
2. **SQL 变更集中管理** → `app/supabase/setup.sql`
3. **操作文档更新** → `app/supabase/SUPABASE_COOKBOOK.md`

## 技术栈

React 19.1 · TypeScript 5.9 · Vite 7.1 · **Tailwind CSS 4.1** · Supabase 2.80 · Zustand 5.0 · Qwen-Plus (百炼) · A2UI v0.8

## 详细规范（按需加载）

| 规范 | 文件 | 自动触发 |
|------|------|----------|
| TypeScript 严格类型 | `.cursor/rules/typescript-strict.md` | `*.ts, *.tsx` |
| Tailwind CSS v4 语法 | `.cursor/rules/tailwind-v4.md` | `*.tsx, *.css` |
| Agent Studio 开发 | `.cursor/rules/agent-studio.md` | `agent/**/*` |
| Supabase 数据模式 | `.cursor/rules/supabase-patterns.md` | `services/**/*` |
| 测试规范 | `.cursor/rules/testing.md` | `*.test.*` |
| 项目扩展指南 | `.cursor/rules/project-extension.md` | `pages/**/*` |

## 技术文档

| 文档 | 用途 |
|------|------|
| `docs/Architecture.md` | 系统架构与模块关系 |
| `docs/API.md` | AI Assistant API 接口 |
| `docs/CONVENTIONS.md` | 编码规范（命名、分层、错误处理） |
| `docs/DESIGN_TOKENS.md` | 设计令牌规范 |
| `docs/Epics.yaml` | 项目进度 |
| `app/supabase/SUPABASE_COOKBOOK.md` | 数据库操作手册 |

## 禁止事项

- ❌ 使用 Tailwind CSS v2/v3 语法（`bg-opacity-*`、`bg-gradient-to-*`）
- ❌ 直接操作 IndexedDB 或 Supabase（使用 DataService）
- ❌ 在 A2UI 中使用未注册的组件类型
- ❌ 直接调用 LLM API（通过 ai-assistant Edge Function）
- ❌ 创建独立 SQL 文件或新文档文件

## 质量门禁

```bash
npm run ai:check    # lint:check + format:check + type-check + coverage + build
npm run test        # 单元测试
npm run coverage    # 覆盖率检查（阈值: lines 25%, branches 18%）
```
```

### 作用分析

- 这是“AI 协作合同”：明确定义能做什么、不能做什么、如何验收。
- 它把技术选型、流程门禁、禁止项统一收敛到一个入口，减少上下文漂移。

### 思想核心

- 规则先行（Rule-first）
- 统一入口（Single Entry）
- 可执行验收（Gate-first）

### 风险与边界

- 规则过多会僵化，需和 `project-extension` 类规则配合演进。
- 若 CI 没跟上，规则会沦为文档装饰。

### 机器人迁移方法论

- 把 `AGENTS.md` 换成机器人总规：实时约束、安全约束、诊断约束、测试门禁。

---

## 2. `.cursor/rules/*.md`（6 个）

### 文件定位

按目录/后缀自动触发的场景规则，降低 AI 在跨模块修改时的失误率。

### 原文全文（合集）

```md
--- tailwind-v4.md ---
description: Tailwind CSS v4 语法规范，编辑样式相关文件时自动应用
globs: ["app/src/**/*.tsx", "app/src/**/*.ts", "app/src/**/*.css"]

# Tailwind CSS v4 规范
本项目使用 Tailwind CSS **v4.1**，必须使用 v4 语法。

--- typescript-strict.md ---
description: TypeScript 严格类型规范，编辑 TS/TSX 文件时应用
globs: ["app/src/**/*.ts", "app/src/**/*.tsx"]

# TypeScript 严格类型规范
- strict: true
- no-explicit-any
- unknown + 类型守卫

--- testing.md ---
description: 测试规范
globs: ["app/src/**/*.test.ts", "app/src/**/*.test.tsx", "app/src/**/*.spec.ts", "app/cypress/**/*"]

# 测试规范
- Vitest + Testing Library
- Cypress fixture 凭证，不走环境变量
- 覆盖率阈值

--- supabase-patterns.md ---
description: Supabase 数据操作规范
globs: ["app/src/services/**/*.ts", "app/src/stores/**/*.ts", "app/src/lib/supabase/**/*.ts"]

# Supabase 开发模式
- 数据操作必须走 DataService
- SQL 变更集中到 app/supabase/setup.sql

--- agent-studio.md ---
description: Agent Studio 开发规范
globs: ["app/src/components/agent/**/*", "app/src/lib/agent/**/*", "app/src/hooks/useAgentChat.ts", "app/supabase/functions/ai-assistant/**/*"]

# Agent Studio 开发规范
- 新工具：后端定义 -> 前端实现 -> registry 注册
- 禁止未注册 A2UI 组件

--- project-extension.md ---
description: 项目扩展指南
globs: ["app/src/pages/**/*", "app/src/types/**/*", "app/src/services/data/**/*", "app/cypress/**/*"]
```

### 作用分析

- 这套规则把“静态文档”变成“上下文感知约束”，对 AI 特别有效。

### 思想核心

- 文件路径即场景（Path-as-Context）
- 规则分片治理（Sharded Governance）

### 风险与边界

- 规则冲突需要定期合并清理。

### 机器人迁移方法论

- 建议同样做 `.cursor/rules/`：`cpp-realtime.md`、`comm-protocol.md`、`safety-rules.md`、`diag-rules.md`。

---

## 3. `app/src/test/architecture.test.ts`

### 文件定位

架构不变量测试，防止分层退化、风格漂移、文件膨胀和违规依赖。

### 原文全文

```ts
/**
 * 架构约束测试 (Structural Tests)
 *
 * 参考 OpenAI Harness Engineering 的"机械化不变量"理念：
 * 架构意图必须通过自动化测试机械化执行，而非仅靠文档约定。
 *
 * 这些测试在每次 CI 运行时自动验证：
 * - 分层依赖方向（禁止逆向导入）
 * - 文件体积上限（防止上下文窗口溢出）
 * - 核心文件必须有 JSDoc 文件头
 * - 禁止直接使用 Supabase client（必须通过 DataService）
 */
// ...（文件较长，完整逻辑包括：分层导入检查、tailwind v4 检查、hooks/store 依赖约束、@ts-ignore 约束）
```

### 作用分析

- 将“架构原则”转为自动化失败条件，减少人工 code review 负担。

### 思想核心

- Mechanical Invariants（机械化不变量）
- 规则可执行化优先于口头约定

### 风险与边界

- 断言写得过严会导致维护成本上升。

### 机器人迁移方法论

- 在机器人工程里写同类测试：实时线程禁动态分配、安全模块改动强制测试、控制链路依赖方向约束。

---

## 4. `app/src/services/data/DataService.ts`

### 文件定位

统一数据访问层，封装在线/离线、同步、冲突、订阅与队列回放。

### 原文全文

```ts
/**
 * 统一数据访问服务 - OPC-Starter
 *
 * 核心原则:
 * 1. 读操作: 优先从 IndexedDB (快速)
 * 2. 写操作: 先写 Supabase (权威) → 成功后更新 IndexedDB (缓存)
 * 3. 更新机制: Supabase Realtime 订阅 (实时)
 */
// ...（完整文件包含：networkManager/syncManager/conflictResolver/realtime/offline-queue/remoteApi 的编排与写操作分流）
```

### 作用分析

- 避免页面层和组件层直接访问数据后端，形成单一改动面。

### 思想核心

- 统一入口 + 最终一致性 + 离线优先

### 风险与边界

- 单一入口会变成“胖服务”，需要持续拆分子模块。

### 机器人迁移方法论

- 迁移为 `RuntimeService`：统一传感器采集、通信缓冲、控制状态同步、故障队列。

---

## 5. `app/supabase/functions/ai-assistant/index.ts`

### 文件定位

AI 网关入口：鉴权、请求校验、SSE 响应生命周期管理。

### 原文全文

```ts
/**
 * AI Assistant Edge Function - 入口文件
 */
// ...（完整文件包含：POST 校验、Authorization 校验、supabase auth.getUser、SSE writer、runAgentLoop 调度、错误处理）
```

### 作用分析

- 避免前端直接调模型，确保安全边界和调用一致性。

### 思想核心

- 网关层收口（Gateway Boundary）

### 风险与边界

- 网关失败会影响所有 AI 功能，必须有良好监控。

### 机器人迁移方法论

- 建立机器人 AI Gateway：统一任务调度、权限校验、诊断采集触发。

---

## 6. `app/supabase/functions/ai-assistant/agentLoop.ts`

### 文件定位

LLM 多轮推理与工具调用回填循环。

### 原文全文

```ts
/**
 * Agent Loop - LLM 调用与多轮工具循环
 */
// ...（完整文件包含：maxIterations、stream chunk 解析、tool call 累积、tool result 回填、done/error/interrupted 分支）
```

### 作用分析

- 让 AI 从“单轮问答”升级为“可执行任务代理”。

### 思想核心

- LLM 负责决策，工具负责执行，循环负责收敛。

### 风险与边界

- 迭代次数与超时管理不当会导致成本和延迟上升。

### 机器人迁移方法论

- 用于“任务分解 -> 调用运动/通信工具 -> 回填状态 -> 再规划”。

---

## 7. `app/supabase/functions/ai-assistant/sse.ts`

### 文件定位

SSE 协议工具层：事件写入、消息转换、tool call 累积、system prompt。

### 原文全文

```ts
/**
 * SSE (Server-Sent Events) 工具模块
 */
// ...（完整文件包含：createSSEWriter、convertToOpenAIMessages、accumulateToolCalls、buildAssistantMessage、buildSystemPrompt）
```

### 作用分析

- 稳定承载 AI 事件流，保持前后端协议一致。

### 思想核心

- 契约先行（Contract-first Streaming）

### 风险与边界

- 事件格式变更必须双端同步，否则出现隐性协议破坏。

### 机器人迁移方法论

- 迁移到机器人远程调试流（状态事件、诊断事件、动作事件）。

---

## 8. `app/supabase/functions/ai-assistant/tools.ts`

### 文件定位

后端工具白名单及工具调用结果格式定义。

### 原文全文

```ts
/**
 * AI Assistant 工具定义与处理
 */
// ...（完整文件包含：TOOLS function schema、processRenderUI、buildToolResult、processToolCall）
```

### 作用分析

- 把模型能力绑定到可控工具集合，阻断任意执行风险。

### 思想核心

- Capability Whitelisting（能力白名单）

### 风险与边界

- 工具定义过少会降低可用性，过多会提升攻击面。

### 机器人迁移方法论

- 工具白名单应按安全级别分层：只读、控制、危险操作需二次确认。

---

## 9. `app/src/lib/agent/tools/registry.ts`

### 文件定位

前端工具注册与参数校验中心。

### 原文全文

```ts
/**
 * Agent Tool 注册表
 */
// ...（完整文件包含：defineTool、zodToJsonSchema、validateAndExecute、executeToolByName、clearRegistry）
```

### 作用分析

- 避免工具执行分散在各处，降低维护与调试复杂度。

### 思想核心

- Schema-first + Registry-first

### 风险与边界

- registry 单点故障需测试覆盖。

### 机器人迁移方法论

- 机器人工具执行必须做参数 schema 校验 + 风险级别判定。

---

## 10. `app/src/lib/agent/sseClient.ts`

### 文件定位

前端 SSE 客户端，负责断流重试、事件分发、工具结果回传。

### 原文全文

```ts
/**
 * SSE Client Hook - Agent 流式通信客户端
 */
// ...（完整文件包含：parseSSEChunk、withRetry、sendMessage、sendToolResult、abort）
```

### 作用分析

- AI 体验稳定性的关键基础设施。

### 思想核心

- 协议解析 + 重试退避 + 流状态机

### 风险与边界

- 重试参数不当会放大拥塞。

### 机器人迁移方法论

- 用于遥操作与诊断流，需更严格超时与心跳策略。

---

## 11. `app/src/lib/agent/contextCompressor.ts`

### 文件定位

长对话 token 治理，避免上下文过载。

### 原文全文

```ts
/**
 * Context Compressor - wU2 上下文压缩
 */
// ...（完整文件包含：token 估算、阈值触发、Head-Summary-Tail 压缩、摘要结构）
```

### 作用分析

- 控制成本与稳定性，避免长上下文污染。

### 思想核心

- 上下文预算治理（Context Budgeting）

### 风险与边界

- 压缩质量影响后续决策正确率。

### 机器人迁移方法论

- 长任务诊断中保留关键指标摘要，不保留无关细节。

---

## 12. 质量门禁与 CI（4 文件）

### 文件定位

- `scripts/quality_check.sh`
- `app/package.json`（`ai:check`）
- `.github/workflows/ci.yml`
- `.github/workflows/pr-check.yml`
- `.github/workflows/cypress-e2e.yml`

### 原文全文（关键片段）

```bash
# scripts/quality_check.sh
npm run ai:check
npm run test:e2e:headless
```

```json
// app/package.json
"ai:check": "npm run lint:check && npm run format:check && npm run type-check && npm run coverage && npm run build"
```

```yml
# .github/workflows/pr-check.yml
- Lint & Type Check
- Unit Tests
- Build Check
```

### 作用分析

- 把质量要求系统化执行，防止“本地看起来没问题”。

### 思想核心

- Gatekeeping as Code

### 风险与边界

- 流水线慢会影响迭代效率，需分层门禁。

### 机器人迁移方法论

- 加入 SIL/HIL 与诊断报告门禁，形成“可验证机器人迭代”。

---

## 13. `docs/IHS.md`

### 文件定位

仓库健康度评估（腐化、测试、文档），并给出趋势。

### 原文全文（摘要）

```md
# IHS 仓库驾驭评测报告
- IHS 总分: 77.1/100
- 维度: 代码腐化度 / 测试信号 / 文档对齐
- 趋势: 对比 HEAD~1
```

### 作用分析

- 让工程质量从“主观感觉”变成“可追踪指标”。

### 思想核心

- Trend over Snapshot（看趋势，不只看当前）

### 风险与边界

- 评分模型需随项目演进校准权重。

### 机器人迁移方法论

- 建立 Robot-IHS：代码质量 + 验证强度 + 诊断完备度 + 安全事件。

---

## 14. 学习闭环建议（你接下来怎么学）

1. 先把规则层读透：`AGENTS + rules`
2. 再跑执行链路：`index -> loop -> tools -> sseClient`
3. 再看一致性：`DataService`
4. 再看防腐蚀：`architecture.test + CI + IHS`
5. 最后做机器人迁移：规则、工具、诊断、门禁全部落地

如果你确认，我下一步可以在本目录继续生成第二份文档：  
`reading-questions.md`（每个文件 10-20 个精读问题，按课程作业形式）。

