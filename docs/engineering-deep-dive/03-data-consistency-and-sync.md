# 03 数据一致性与同步层

---

## 3.1 统一数据入口：`DataService.ts`

### 文件职责与系统位置

`DataService` 是数据访问唯一入口，组合多个子模块：

- `networkManager`：网络在线状态
- `offlineQueueManager`：离线写队列
- `syncManager` / `syncOrchestrator`：同步状态与流程编排
- `realtimeManager`：实时订阅
- `remoteApi`：远端读写与转换
- `conflictResolver`：冲突判定与解决

### 原文逐段讲解（结构主线）

1. 文件头定义三原则：读本地、写权威、靠订阅同步。  
2. 构造函数中初始化网络监听与离线队列加载。  
3. `setupNetworkListeners` 在重连后触发队列回放。  
4. `initialSync`、`incrementalSync`、`forceFullSync` 分层同步。  
5. `add/update/deletePerson` 在在线/离线路径分流。  
6. `getSyncStats/getConflictStats` 提供可观测状态。  

### 设计动机与技术取舍

- 把一致性复杂度封装在服务层，页面只消费状态结果。
- 采用“最终一致性”而非强一致，换取离线可用与交互速度。

### 与其他模块的耦合关系

- 上游：stores/hooks/pages 通过服务层访问数据。
- 下游：Supabase、IndexedDB、Realtime。

### 失败场景与维护要点

- 队列长时间积压导致回放风暴。
- 冲突策略不稳定导致覆盖误判。
- 数据转换函数变化但缓存未清理导致陈旧数据问题。

### 机器人迁移方法论

- 对应机器人中的：
  - 状态总线缓存
  - 命令离线缓存与重放
  - 传感器快照一致性
  - 通信重连恢复策略

---

## 3.2 一致性设计关键词总结

- **单一入口**：避免旁路写入造成双写分叉  
- **可恢复**：任何失败都可重试或回放  
- **可观测**：同步状态与冲突统计必须可查询  
- **可回归**：关键同步流程要有单测与集成测试  

