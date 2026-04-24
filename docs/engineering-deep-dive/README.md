# OPC-Starter 工程深度档案（全量版）

> 目标：完整理解该工程的“工程化约束体系”。  
> 特点：每个关键文件均提供原文、作用分析、思想核心、风险边界、机器人迁移方法论。

## 阅读入口

### 教材章节（先看这些）

1. `01-rules-and-governance.md`
2. `02-agent-runtime-and-protocol.md`
3. `03-data-consistency-and-sync.md`
4. `04-quality-gates-and-anti-entropy.md`
5. `05-robot-migration-playbook.md`

### 原文附录（再对照精读）

1. `appendix-originals-part-1.md`（规则与文档原文）
2. `appendix-originals-part-2.md`（AI 执行链路原文）
3. `appendix-originals-part-3.md`（数据、测试、CI、评估原文）

## 学习路径（从 0 到 1）

1. 规则层：先理解边界、禁止项、分层方向、门禁命令
2. 执行层：再理解 Agent Loop、SSE 协议、工具白名单与参数校验
3. 一致性层：再理解 DataService 的离线队列、冲突解决、回放机制
4. 防腐层：最后理解架构不变量测试、CI 与 IHS 趋势评估
5. 迁移层：将方法迁移到机器人控制与通信工程

## 文件分析模板（所有章节统一）

每个文件都按以下结构分析：

1. 文件职责与系统位置
2. 原文讲解（按段落/代码块）
3. 设计动机与技术取舍
4. 与上下游模块的耦合关系
5. 失败场景与维护要点
6. 机器人迁移方法论

## 覆盖范围（重要工程化文件）

- `AGENTS.md`
- `docs/Architecture.md`
- `docs/CONVENTIONS.md`
- `docs/API.md`
- `.cursor/rules/*.md`（6 个）
- `app/supabase/functions/ai-assistant/{index,agentLoop,sse,tools}.ts`
- `app/src/lib/agent/{sseClient,contextCompressor}.ts`
- `app/src/lib/agent/tools/registry.ts`
- `app/src/services/data/DataService.ts`
- `app/src/test/architecture.test.ts`
- `scripts/quality_check.sh`
- `app/package.json`
- `.github/workflows/{ci,pr-check,cypress-e2e}.yml`
- `docs/IHS.md`

