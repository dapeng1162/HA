# 开源数据库高可用生态对比（MHA / Orchestrator / MGR / Patroni / ProxySQL）

> 对应文章要点：对比开源界传统异步探测、共识驱动选主与代理路由层的演进，凸显“探测隔靴瘙痒”、“防脑裂难题”与“Proxy 职责边界”。

---

## 1. 主流开源 HA 方案全景对比

| 方案 | 适用引擎 | 核心架构 | 故障探测机制 | 防脑裂能力 | 典型 RTO |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MHA** (Master High Availability) | MySQL | 外部 Perl 管控脚本 + 异步主从 | 外部轮询心跳（`master_ip_failover`） | 较弱（强依赖 SSH 隔离 / VIP 漂移 / STONITH，网络分区易误判） | 10 ~ 30 秒 |
| **Orchestrator** | MySQL（近期扩展至 PG） | 拓扑发现与自动化故障转移服务 | 并发轮询所有节点复制拓扑（`SHOW SLAVE STATUS`）+ 自身 Raft 集群共识 | 中高（Orchestrator 自身 3 节点 Raft 防止控制面脑裂；通过钩子强制旧主 `read_only` 并通知 Proxy 摘流） | 5 ~ 15 秒 |
| **MGR** (MySQL Group Replication) | MySQL 原生插件 | 内核级多主/单主共识组（基于 Paxos 变种 XCom） | 引擎内 Group Communication System (GCS) 心跳与成员视图 | 强（少数派分区自动阻塞写或退位，内核级防脑裂） | 3 ~ 5 秒 |
| **Patroni** | PostgreSQL（事实标准） | 模板驱动 + 外部强一致 DCS（etcd / Consul / ZooKeeper） | 基于 DCS 的 **TTL 领导者租约锁（Leader Lease）** | 强（主节点续租失败则主动降级/自我隔离，防双主） | 5 ~ 10 秒 |
| **ProxySQL** | MySQL（路由代理层） | 协议感知型高性能 SQL 代理 | 被动错误追踪 + 主动健康检查（配合外部 Orchestrator 钩子） | 充当执行边界（迅速将旧主标记为 `SHUNNED` 或下线，阻断写流量） | 亚秒级（收到拓扑通知后） |

---

## 2. 关键工程演进与启示

### 2.1 从“外部探测脚本（MHA）”到“共识租约（Patroni / MGR）”
- **MHA 的局限（探测隔靴瘙痒的典型）**：控制节点在数据库外部通过定时心跳探测主库。网络闪断、控制机自身抖动、主库负载极高响应慢时，极易产生**误切换（False Positive）**；而一旦发生网络分区，若 SSH 无法连上旧主执行隔离，就会酿成灾难性的双主脑裂。
- **Patroni 的优雅**：把“谁是主”的裁决权交给强一致的外部分布式共识存储（etcd/Consul），主库必须持续续租。**如果主库自己连不上 etcd，它就会自我了断（主动降级为只读）**，从机制上收窄脑裂窗口。
- **MGR 的权衡**：将 Paxos（XCom）直接做进 MySQL 内核，省去了外部组件，但在高并发大事务、网络抖动场景下容易触发节点被踢出组（Expel）或流控限速，运维与排障复杂度较高。

### 2.2 代理层（ProxySQL / PgBouncer）的定位反思
- 开源最佳实践普遍推崇**“控制面（Orchestrator / Patroni）做决策 + 代理层（ProxySQL）做快速切流”**的职责分离；
- ProxySQL 可以实现连接池复用、读写分离、切换期间短暂缓冲查询（Query Mirroring / Buffering），但同样面临与 AWS RDS Proxy 一致的**有状态连接限制**（如临时表、会话变量、`LAST_INSERT_ID()` 等导致连接无法自由复用与无缝漂移）。
- **对应作者思辨（Note #11b）**：代理层做得越重（试图包揽所有状态保持与事务重放），其自身的代码复杂度和故障面就越大，反而容易成为整个数据库链路中新的单点不稳定因素。
