# OPC-Starter 工程深度档案

> 目标：系统理解该工程如何通过规则、架构、验证、CI、评估实现“AI 可治理开发”。

## 交付说明

本目录采用“原文 + 全量分析”结构，核心材料在：

- `full-dossier.md`

`full-dossier.md` 中每个文件都按以下结构展开：

1. 文件定位
2. 原文全文（完整）
3. 作用分析
4. 思想核心
5. 风险与边界
6. 机器人迁移方法论

## 学习建议顺序

1. 先读 `AGENTS.md`、`.cursor/rules/*.md`（规则层）
2. 再读 `ai-assistant` + `sseClient` + `tool registry`（执行层）
3. 再读 `DataService`（一致性层）
4. 最后读 `architecture.test.ts` + `quality_check.sh` + workflows + `IHS.md`（防腐与维护层）

## 面向你（机器人场景）的阅读目标

- 学到“工程治理机制”，不是前端技术细节
- 学到“如何约束 AI 输出边界”
- 学到“如何用自动化抑制代码腐蚀”
- 学到“如何加上强诊断闭环并持续迭代”

