# OPC-Starter 深度学习手册（重构版）

> 版本: 2026-04 教学重构版  
> 定位: 不是功能说明，而是“如何用约束治理 AI 代码生产”的系统教材。

## 你会学到什么

- 这个工程如何维护，不靠个人经验而靠系统机制
- AI 亲和力如何落地到协议、工具、规则和测试
- 代码腐蚀如何被发现、量化、阻断、回归
- 从 0 到 1 如何把这套方法迁移到机器人嵌入式工程

## 全局地图（先看这一张）

这个工程的核心是“五层治理闭环”：

1. `规则层`：`AGENTS.md` + `.cursor/rules/*.md` + Skill 文档
2. `执行层`：`DataService` + `Agent Loop` + `Tool Registry` + `SSE`
3. `验证层`：`architecture.test.ts` + Unit/E2E + `ai:check`
4. `运行层`：`.github/workflows/*.yml` 持续门禁
5. `评估层`：`docs/IHS.md` 量化趋势（变好/变坏/持平）

---

## 第一部分：工程治理原理（必须先理解）

### 1. 维护体系是如何设计的

这套工程维护，不是“谁懂得多谁来修”，而是“单一事实源 + 自动化门禁”：

- **规范源**：`AGENTS.md`
- **架构源**：`docs/Architecture.md`
- **约束源**：`docs/CONVENTIONS.md`、`.cursor/rules/*.md`
- **协议源**：`docs/API.md`
- **数据源**：`app/supabase/setup.sql`
- **进度源**：`docs/Epics.yaml`

关键思想：减少“信息分叉”，让 AI 和人都能对齐同一规则。

### 2. AI 亲和力是如何实现的

不是一句“支持 AI Coding”，而是具体机制：

- `上下文结构化输入`：请求包含 `messages + context + viewContext`
- `工具化执行`：LLM 通过 function tools 间接操作系统
- `协议契约化`：SSE 事件固定为 `text_delta/tool_call/a2ui/done/error`
- `参数校验`：工具参数走 `zod safeParse`
- `长会话治理`：`contextCompressor` 进行 H-S-T 压缩
- `规则按目录自动触发`：`.cursor/rules` 的 globs 机制

### 3. 代码腐蚀如何被控制

本工程的防腐蚀是“三段式”：

- **前置约束**：编码和架构规则（写在文档 + rule 文件）
- **过程拦截**：`architecture.test.ts` + lint/type/test/build
- **结果评估**：`docs/IHS.md` 量化腐化和趋势

这比“发现烂了再重构”更高级：它是持续抑制代码熵增长。

---

## 第二部分：逐文件精读手册（核心）

> 阅读方式：每个文件按“为什么存在 -> 看哪里 -> 学什么 -> 常见误解 -> 迁移到机器人”来学。

### A. `AGENTS.md`（项目总宪法）

**为什么存在**

- 定义工程边界、禁止事项、质量门禁和技术栈，不让 AI 随机发挥。

**重点看哪里**

- 核心原则（文档更新、SQL 集中、操作文档）
- 禁止事项（禁止直连、禁止绕过、禁止新文档泛滥）
- 质量门禁（`ai:check`、`test`、`coverage`）
- 规则索引（按文件类型触发不同规则）

**你应学到**

- 真正高效的 AI 协作不是“prompt 技巧”，而是“工程规则外置化”。

**常见误解**

- 误解：AGENTS 是给新人看的注释  
- 正解：它是给 AI 和人共同执行的“编译前制度”

**机器人迁移**

- 直接替换成机器人版 AGENTS（实时约束、安全约束、诊断约束）

---

### B. `.cursor/rules/*.md`（场景化硬约束）

**为什么存在**

- 让 AI 在不同目录自动加载不同约束，避免“一条规则打天下”。

**重点看哪里**

- `typescript-strict.md`：禁 `any`、unknown + 类型守卫
- `supabase-patterns.md`：DataService 统一入口
- `agent-studio.md`：工具注册、A2UI 白名单
- `testing.md`：Vitest/Cypress 与覆盖率门槛

**你应学到**

- “规则分片 + 自动触发”是大仓库协作的关键，不是锦上添花。

**机器人迁移**

- 建议做：`cpp-realtime.md`、`comm-protocol.md`、`safety-rules.md`、`diagnostics.md`

---

### C. `app/src/test/architecture.test.ts`（机械化不变量）

**为什么存在**

- 把“架构意图”变成可执行测试，防止架构只停留在文档。

**重点看哪里**

- 依赖方向检查（禁止逆向导入）
- 禁止 `pages/components/hooks` 直连 Supabase
- 文件体积阈值（控制上下文膨胀）
- JSDoc 文件头检查
- Tailwind v4 合规检查

**你应学到**

- 这是抗代码腐蚀最关键的一步：把抽象原则变成自动失败条件。

**机器人迁移**

- 测试 `mission` 不得导入 `drivers`
- 测试实时路径禁 `new/malloc`
- 测试控制与安全模块改动必须伴随测试

---

### D. `app/src/services/data/DataService.ts`（统一数据入口）

**为什么存在**

- 统一处理读取、写入、离线、同步、冲突，避免各处野生数据访问。

**重点看哪里**

- 单例模式与模块组合（network/sync/conflict/offline/realtime/remote）
- 在线/离线写操作分流
- 队列回放与失败重试
- Realtime 订阅与本地缓存更新

**你应学到**

- “统一入口 + 子模块编排”比“到处直接请求数据库”更可维护。

**机器人迁移**

- 做成 `RobotDataService` 或 `RuntimeService`：统一管理传感器、总线、状态、故障队列。

---

### E. `app/supabase/functions/ai-assistant/index.ts`（AI 网关入口）

**为什么存在**

- 负责鉴权、请求校验、system prompt 注入、SSE 输出，不让前端直接打模型。

**重点看哪里**

- Authorization 校验与用户鉴权
- 请求体 `messages/context/threadId` 校验
- SSE writer 与异步处理闭环

**你应学到**

- AI 网关是“安全边界 + 协议边界”，不是简单代理。

**机器人迁移**

- 机器人中可作为“任务推理网关”，屏蔽底层执行细节和安全策略。

---

### F. `app/supabase/functions/ai-assistant/agentLoop.ts`（Agent 核心循环）

**为什么存在**

- 执行 LLM -> 工具 -> 回填 -> 再推理 的多轮循环。

**重点看哪里**

- `maxIterations=5`
- `accumulateToolCalls` 工具调用累积
- tool result 回填到 `currentMessages`
- `done/error/interrupted` 分支

**你应学到**

- 有上限、有回填、有中断的循环才是工程级 Agent，不是 demo。

**机器人迁移**

- 用于“任务分解 -> 调控制工具 -> 验证 -> 继续迭代”的自动闭环。

---

### G. `app/supabase/functions/ai-assistant/tools.ts`（工具白名单）

**为什么存在**

- 定义 AI 可调用能力边界，限制权限范围。

**重点看哪里**

- `TOOLS` 的 OpenAI function schema
- `processToolCall` 的执行与结果序列化
- `renderUI` 的特殊处理（事件回写）

**你应学到**

- AI 能力不是“模型会什么”，而是“白名单给什么”。

**机器人迁移**

- 白名单工具应是 `planPath`、`setMode`、`querySensor`、`runDiag`，而不是任意代码执行。

---

### H. `app/src/lib/agent/tools/registry.ts`（前端工具注册中心）

**为什么存在**

- 前端所有工具注册、查找、参数验证、执行统一收口。

**重点看哪里**

- `defineTool`、`getAllToolDefinitions`、`executeToolByName`
- `zodToJsonSchema` 输出 OpenAI 兼容 schema
- `validateAndExecute` 校验先于执行

**你应学到**

- 参数校验是 AI 工具链里最便宜、最有效的稳定器。

**机器人迁移**

- 同样可做“机器人工具注册中心”，并加权限级别（只读/风险/安全关键）。

---

### I. `app/src/lib/agent/sseClient.ts`（流式客户端）

**为什么存在**

- 处理流式协议、断流重试、事件分发，是体验和稳定性关键。

**重点看哪里**

- `parseSSEChunk` 事件解析
- `withRetry` 指数退避重试
- `sendMessage` 与 `sendToolResult` 双入口

**你应学到**

- 工程上的 AI 稳定性，很多是协议和重试策略决定的，不是模型决定的。

**机器人迁移**

- 这套策略可迁移到“遥操作/监控流”模块，处理不稳定链路。

---

### J. `app/src/lib/agent/contextCompressor.ts`（长对话治理）

**为什么存在**

- 限制 token 成本与上下文污染，防止长会话退化。

**重点看哪里**

- `TOKEN_THRESHOLD`
- Head-Summary-Tail 策略
- 摘要抽取（已完成、待办、错误、工具）

**你应学到**

- 上下文管理是 AI 工程必须件，不是可选优化。

**机器人迁移**

- 对长时间运行任务，保留关键诊断摘要，避免上下文爆炸。

---

### K. `scripts/quality_check.sh` + `app/package.json`（本地门禁）

**为什么存在**

- 保证每次变更都通过统一质量流程。

**重点看哪里**

- `ai:check` 命令串联
- E2E 作为增强校验
- 根目录代理脚本（跨目录一致入口）

**你应学到**

- 本地门禁与 CI 门禁要一致，减少“本地可用/线上失败”。

**机器人迁移**

- 改为 `lint -> cross-build -> unit -> sil -> hil -> diag-report`

---

### L. `.github/workflows/*.yml`（持续集成门禁）

**为什么存在**

- 用系统代替个人自觉，确保团队和 AI 一致执行质量标准。

**重点看哪里**

- `pr-check.yml`：PR 必经 checks
- `ci.yml`：持续构建和测试
- `cypress-e2e.yml`：场景回归 + 失败证据上传

**你应学到**

- 没有 CI 门禁的规则，长期一定会被突破。

**机器人迁移**

- CI 可接入仿真任务，产出诊断 artifacts（日志、轨迹、性能指标）。

---

### M. `docs/IHS.md`（仓库健康评分）

**为什么存在**

- 把“工程在变好还是变坏”从感觉变成数字。

**重点看哪里**

- 总分与三维度：腐化、测试、文档
- 趋势对比：`HEAD~1` 变好/变坏/持平
- 改进建议优先级

**你应学到**

- 工程质量必须可度量，才能持续改进。

**机器人迁移**

- 建立 Robot-IHS：代码腐蚀 + 验证信号 + 诊断完备度

---

## 第三部分：从 0 到 1 学习路径（可执行）

### 第 1 阶段（3 天）：规则与边界

- 精读 `AGENTS.md` + `.cursor/rules/*.md`
- 输出你自己的“规则对照表”：允许、禁止、门禁、例外

### 第 2 阶段（4 天）：核心执行链路

- 精读 `index.ts` + `agentLoop.ts` + `tools.ts` + `sseClient.ts`
- 画出一张时序图：用户消息 -> 工具调用 -> 结果回填 -> done

### 第 3 阶段（4 天）：统一数据与一致性

- 精读 `DataService.ts` 及其子模块
- 输出“在线/离线/冲突”三场景下的数据流图

### 第 4 阶段（3 天）：防腐蚀与长期维护

- 精读 `architecture.test.ts` + workflows + `docs/IHS.md`
- 输出“如何防止架构退化”的检查清单

### 第 5 阶段（持续）：迁移到机器人仓库

- 把每条规则翻译成机器人约束
- 从最小闭环做起：通信 + 控制 + 诊断 + 回归

---

## 第四部分：机器人版重构方案（提纲）

### 建议目录

```text
robot-ai-starter/
  AGENTS.md
  docs/
    README.md
    Architecture.md
    CONVENTIONS.md
    DIAGNOSTICS.md
  .cursor/rules/
    cpp-realtime.md
    comm-protocol.md
    safety-rules.md
    diagnostics.md
  firmware/
    drivers/
    hal/
  robot/
    middleware/
    control/
    safety/
    mission/
  tools/diag/
    collect.py
    analyze.py
    report.py
  scripts/
    quality_check.sh
```

### 最小强诊断闭环

- `collect`：采集日志、通信、传感器、控制周期
- `analyze`：规则判定（先规则，后 AI 总结）
- `report`：统一 JSON + Markdown 报告
- `gate`：诊断不通过禁止合入

---

## 结语

你现在要学的，不是“这个项目的页面怎么写”，而是它的工程治理方法：

- 规则先行
- 执行收口
- 自动验证
- 趋势评估
- 经验固化

掌握这 5 点，你可以把 AI 从“代码生成器”升级成“可治理的工程加速器”。
