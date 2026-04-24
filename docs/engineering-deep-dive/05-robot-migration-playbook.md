# 05 机器人迁移落地手册

---

## 5.1 迁移原则（保留什么，替换什么）

### 保留（方法）

- 规则分层体系（总规则 + 子规则）
- 机械化不变量测试
- 统一入口服务层
- 本地+CI 双门禁
- 趋势评估（IHS 类）

### 替换（技术）

- 前端页面与 Supabase 业务可以替换
- 保留 AI 网关与工具白名单思想
- 新建机器人域模块：
  - `drivers/`
  - `hal/`
  - `middleware/`
  - `control/`
  - `safety/`
  - `mission/`
  - `tools/diag/`

---

## 5.2 机器人版规则框架

建议建立以下规则文件：

- `.cursor/rules/cpp-realtime.md`
- `.cursor/rules/comm-protocol.md`
- `.cursor/rules/safety-rules.md`
- `.cursor/rules/diagnostics.md`
- `.cursor/rules/testing-hil-sil.md`

每个规则都包含：

1. 触发路径（globs）
2. 强制约束（must）
3. 禁止事项（must-not）
4. 验收命令

---

## 5.3 强诊断闭环（建议直接落地）

### 数据采集层

- 结构化日志（控制、通信、异常）
- 通信抓包统计（丢包、CRC、延迟）
- 传感器健康指标（漂移、缺样、饱和）
- 实时调度指标（deadline miss、抖动）

### 判定层

- 先规则（阈值判定）
- 后 AI（根因解释与修复建议）

### 报告层

- 每次任务输出：
  - run_id
  - 配置摘要
  - 关键指标
  - 违规列表
  - 对比上次变化

---

## 5.4 四周落地节奏

### 第 1 周：框架

- 建规则文件
- 建目录分层
- 建质量脚本

### 第 2 周：诊断

- 建 `collect/analyze/report`
- 固定统一 JSON schema

### 第 3 周：闭环

- 接入 AI 分析总结
- 做三类典型故障场景

### 第 4 周：防复发

- 把故障变为回归测试
- 把经验回写规则

---

## 5.5 语言组合建议（机器人行业）

- C：底层驱动、硬实时
- C++：控制与系统主干
- Python：分析、标定、脚本
- Rust：高可靠中间件（渐进引入）

推荐主线：`C/C++ + Python`，再按风险点引入 Rust。

