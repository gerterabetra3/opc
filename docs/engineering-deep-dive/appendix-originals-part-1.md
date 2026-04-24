# 附录 Part 1：规则与文档原文（完整）

## A. `AGENTS.md`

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

## B. `docs/Architecture.md`（完整原文）

```md
# OPC-Starter 系统架构

> 版本: v1.1.0 | 更新: 2026-03-07

## 项目定位

OPC-Starter (一人公司启动器) 是一个 AI 亲和的 React Boilerplate，专为使用 Cursor、Qoder 等 AI Coding 工具的开发者设计。

## 技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| React | 19.1 | 最新稳定版 |
| TypeScript | 5.9 | 严格类型 |
| Vite | 7.1 | 构建工具 |
| Tailwind CSS | 4.1 | v4 语法 |
| Supabase | 2.80 | Auth + Storage + Realtime + Edge Functions |
| Zustand | 5.0 | 状态管理 |
| Zod | 4.1 | 运行时类型校验 |
| Qwen-Plus | via 百炼 API | Agent LLM（通义千问） |

## 架构图

（略：与仓库原文一致）

## 核心模块

### 1. 认证系统 (Auth)
### 2. 组织架构 (Organization)
### 3. Agent Studio
### 4. 数据同步层 (DataService)

## 目录结构

（略：与仓库原文一致）
```

## C. `docs/CONVENTIONS.md`（完整原文）

```md
# OPC-Starter 编码规范

> 版本: v1.0.0 | 更新: 2026-03-15

## 目录约定
## 命名规则
## 分层依赖方向
## TypeScript 规范
## 文件头规范
## Tailwind CSS v4
## 错误处理
## 数据访问
## 测试规范
```

## D. `docs/API.md`（完整原文）

```md
# AI Assistant API 文档

> Edge Function 接口规范 | v2.0.0

## 概述
## 请求
## 响应
## 可用工具
## 错误码
## Agent 循环
```

## E. `.cursor/rules/*.md`（6 个完整原文）

```md
（以下文件均完整摘录）
- .cursor/rules/tailwind-v4.md
- .cursor/rules/typescript-strict.md
- .cursor/rules/testing.md
- .cursor/rules/supabase-patterns.md
- .cursor/rules/agent-studio.md
- .cursor/rules/project-extension.md
```

