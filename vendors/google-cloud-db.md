# Google Cloud 数据库高可用体系（Cloud SQL / AlloyDB / Cloud Spanner）

> 对应文章要点：不同架构范式下的高可用演进（传统主备 → 存算分离热备 → 分布式 Multi-Paxos 共识），对比 RPO、RTO 与“无传统切换”的终极形态。

---

## 1. 三种架构范式的横向对比

Google Cloud 数据库产品线非常清晰地展示了数据库高可用演进的**三个代际**：

| 维度 | Cloud SQL (HA 模式) | AlloyDB for PostgreSQL | Cloud Spanner |
| :--- | :--- | :--- | :--- |
| **架构范式** | 传统主备（Primary-Standby）+ 区域级同步持久化磁盘 | 存算分离 + 智能分布式存储 + 热备节点（Hot Standby） | 全球分布式 NewSQL + Multi-Paxos 共识组 + TrueTime |
| **数据复制机制** | 块存储层跨 AZ 同步复制（Regional Persistent Disk） | 计算层仅写 WAL 日志至共享分布式存储，并流式同步至热备 | 数据分片（Split），每个分片通过 Paxos 跨 AZ/跨 Region 多数派同步 |
| **RPO** | 0（区域内同步复制） | ~0 | 0（强一致共识） |
| **RTO** | 60 ~ 120 秒（依赖引擎 Crash Recovery） | < 60 秒 | 近似 0（Leader 自动重选，无传统意义上的“全局切换”） |
| **可用性 SLA** | 99.95%（Enterprise）/ 99.99%（Enterprise Plus） | 99.99% | 99.99%（单区域）/ **99.999%**（多区域） |

---

## 2. 分产品深度解析

### 2.1 Cloud SQL：传统主备与存储同步的现实瓶颈
- **原理**：在同 Region 的两个不同 Zone 部署 Primary 与 Standby，底层依赖 Google Cloud 的 Regional Persistent Disk 在块级别同步写入。
- **切换流程**：外部健康检查探测到 Primary 不可用 → 挂载共享区域盘至 Standby → 启动/完成数据库引擎的 Crash Recovery → 内部网络切换 IP 路由指向新主。
- **痛点体现**：
  - 尽管块存储层保证了 RPO=0，但计算层备库在切换瞬间需要完成引擎恢复与缓存冷启动，因此 RTO 仍处于 **1~2 分钟**量级；
  - 客户端连接全部断开，强依赖应用侧重连重试。

### 2.2 AlloyDB for PostgreSQL：对标 Aurora 的存算分离热备
- **原理**：Google 自研的 PostgreSQL 兼容云原生数据库，采用计算与存储解耦架构。与 Aurora 类似，存储层理解数据库日志（Log-Processing Storage），计算节点不再刷脏页到存储，只发送 WAL。
- **高可用机制**：
  - 主节点持续将 WAL 流式同步至跨 AZ 的 **Hot Standby**，减少切换时的恢复工作量；
  - 借助存储层并发日志应用，避免了传统单机 PG 漫长的 Crash Recovery，官方承诺 **60 秒内**完成自动 Failover，SLA 达 99.99%。
  - 同时也提供 Read Pool（只读池）横向扩展读能力，将“高可用热备”与“只读扩展”在架构上做了更清晰的职责隔离。

### 2.3 Cloud Spanner：用 Multi-Paxos 消解“传统主备切换”
- **核心哲学**：传统数据库 HA 之所以充满探测误判、脑裂、主备切换抖动，本质是因为**“单点主库 + 外部 HA 管控探测切换”**的二元割裂结构。Spanner 彻底抛弃了单主架构：
  - 表数据按主键范围切分为大量分片（Splits），每个分片由一个独立的 **Paxos 组**（通常 3 副本或 5 副本，跨可用区甚至跨地域部署）管理；
  - 写入只需在 Paxos 组内达成多数派（Quorum）确认即可提交，结合原子钟与 GPS 构建的 **TrueTime API** 实现全球外部一致性（External Consistency）。
- **故障恢复**：
  - 单节点甚至整个可用区宕机时，受影响分片的 Paxos 组会在剩余存活副本中**自动触发轻量级 Leader 重选**（秒级甚至亚秒级）；
  - 上层路由层自动将请求转发至新 Leader，业务几乎无感知，无需人工或外部监控系统介入“做决定”。
- **工程代价**：
  - 跨地域/跨 AZ 的 Paxos 多数派写入带来更高的基础写延迟（受光速与网络 RTT 限制）；
  - 需要专有客户端 SDK（Spanner Client Library）配合会话管理与自动重试，无法直接无缝兼容存量传统 MySQL/PG 生态的老旧应用（如早期无重连机制的游戏代码）。

---

## 3. 核心参考白皮书与文档清单

1. **Google Cloud Architecture Center**: *Building applications with Cloud SQL: Managing High Availability*
2. **Google Cloud Documentation**: *AlloyDB for PostgreSQL: High Availability Overview*
3. **Google Cloud Documentation**: *Failure Scenarios and Resiliency with Cloud Spanner*
4. **OSDI 2012 / SIGMOD 2017 论文**: *Spanner: Google's Globally-Distributed Database* & *Spanner: Becoming a SQL System*（详见 [papers/cloud-native-ha-and-migration.md](../papers/cloud-native-ha-and-migration.md)）
