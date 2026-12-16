# AWS 数据库高可用体系（Amazon Aurora & RDS Proxy）

> 对应文章要点：业界标杆（AWS Zero-Downtime Patching / Fast Failover / Blue-Green）、连接保持的局限（RDS Proxy Session Pinning）、冷缓存问题（CCM）、Serverless v2 联动，以及“1 主多从无独立备库”架构下的切换流量隐患。

---

## 1. 整体架构概览：共享存储 + 计算存储分离

- **存储层**：Aurora 将 Redo Log 下推至多租户分布式共享存储，数据以 6 副本跨越 3 个可用区（AZ）存储，写法定人数为 4/6（Write Quorum）、读法定人数为 3/6（Read Quorum）。
- **计算层**：**1 个 Writer（主节点） + 最多 15 个 Reader（只读副本）**，共享同一份底层存储。
- **核心优势**：故障恢复时无需重放大量 Redo Log 或拷贝数据文件，存储层持续异步物化日志页，使得实例崩溃恢复与 Failover 时间大幅缩短（通常 < 30 秒，结合 RDS Proxy 可缩至数秒）。

---

## 2. 计划内零停机方案：Zero-Downtime Patching (ZDP) 与 Blue/Green

### 2.1 Zero-Downtime Patching (ZDP)
- **适用场景**：Aurora MySQL / PostgreSQL 的小版本升级与引擎安全补丁。
- **实现原理**：在引擎热重启前寻找一个短暂的“静默点”，暂停新事务处理，**将活跃客户端连接与会话状态保存下来**，后台快速重启/替换数据库引擎进程，随后恢复流量。客户端 TCP Socket 保持不断开，业务表现为短暂的吞吐下降或数秒至数十秒的停顿，而非连接中断。
- **官方明确承认的局限（Best-Effort 机制）**：
  - 遇到**长事务、显式表锁/用户锁、活跃 DDL（如 `ALTER TABLE`）**时，无法找到安全静默点，ZDP 会自动放弃并回退到普通重启（断连）；
  - 不支持**大版本升级**或**底层 OS 内核补丁**；
  - 某些复杂的 Global Database 拓扑下不触发。
- **写作启示**：连 AWS 也将 ZDP 明确定义为 **Best-Effort（尽力而为）**，佐证了“不存在 100% 成功的无感方案，必须事前诚实沟通边界”。

### 2.2 Blue/Green Deployments（蓝绿部署）
- **适用场景**：大版本升级、Schema 变更、参数大幅调整等无法通过 ZDP 完成的计划内 Switchover。
- **实现原理**：在生产环境（Blue）旁创建一个通过存储级或逻辑复制同步的完整预备环境（Green）。切换前执行护栏检查（Guardrail checks），短暂阻塞 Blue 写入、等待复制追平，再切换 Endpoint/DNS。
- **冷缓存优势与隐患**：如果 Green 环境处于闲置状态，其 Buffer Pool 依然可能是冷的，AWS 官方建议在 Switchover 前对 Green 跑预热查询（Pre-warming）。

---

## 3. 计划外故障切换（Failover）与架构隐患

### 3.1 “1 主多从、无独立备库”的切换冲击（对应作者 Note #10）
在经典的 Aurora 1 Writer + N Reader 架构下，通常没有专门闲置的“纯冷备/纯热备”节点，而是直接从现有只读副本（Read Replica）中按优先级（Tier-0 ~ Tier-15）挑选一个提升为新 Writer：
1. **瞬间流量叠加（Traffic Spike）**：原只读副本本身就在承接读流量，升主瞬间既要接管原主节点的全部写流量，又可能仍残留部分读连接，CPU/内存/IO 瞬间暴涨；
2. **新主从关系建立前的单点承压**：如果原主节点彻底宕机，或者在其余只读节点重新与新主建立元数据/缓存失效同步链路之前，部分或全部读写流量会集中涌向新主；
3. **冷 Buffer Pool 风险**：如果被提升的只读副本此前处理的查询模式与主节点不同（例如主节点写热点表，从节点跑报表），其内存中的 Buffer Pool 对写业务而言是“冷”的，升主后大量缓存未命中导致存储读 IO 飙升，极易引发连锁超时。

### 3.2 AWS 对冷缓存的补救：Cluster Cache Management (CCM)
- 在 **Aurora PostgreSQL** 中，AWS 专门推出了 **Cluster Cache Management (CCM)**：
  - 指定一个 Tier-0 只读副本作为高优故障切换目标；
  - 主节点持续将自己的 Buffer Cache 热点页信息同步给该副本，使其内存始终保持与主节点一致的“热缓存”状态；
  - 一旦发生 Failover，该副本升主后几乎没有缓存预热抖动。
- *(注：Aurora MySQL 则更多依赖 InnoDB Buffer Pool Dump/Load 或读副本自然预热。)*

---

## 4. Amazon RDS Proxy：连接保持、快速切换与 Session Pinning 陷阱

### 4.1 解决什么问题？
传统 Aurora Failover 的最大瓶颈往往不是引擎恢复，而是**客户端 DNS 缓存 TTL 过期慢**与**重连风暴**。RDS Proxy 作为数据库前端代理：
- **绕过 DNS 传播延迟**：Proxy 内部维护与底层拓扑的直连，感知切换后毫秒/秒级切流至新 Writer，将业务感知的 RTO 降低约 66%（缩至数秒）。
- **连接池多路复用（Multiplexing）**：在事务边界将成千上万的应用连接（如 AWS Lambda）复用到少量后端物理连接上，并在 Failover 期间短暂排队（Queue）请求。

### 4.2 状态保持的现实瓶颈：Session Pinning（会话钉死）
AWS 官方文档毫不讳言代理层“状态保持”的阿喀琉斯之踵——一旦客户端使用了以下有状态特性，RDS Proxy 就会触发 **Session Pinning**，被迫将前端连接与后端物理连接 1:1 绑定，**彻底丧失多路复用能力，且在切换/缩容时更易受影响**：
- **MySQL**：Prepared Statements、用户/系统会话变量（`SET time_zone` 等）、临时表（`CREATE TEMPORARY TABLE`）、显式锁（`LOCK TABLES` / `GET_LOCK`）、存储过程内的状态变更（Proxy 无法透视）；
- **PostgreSQL**：非 `SET LOCAL` 的会话级 `SET`、Advisory Locks、游标/Portal 操作。
- 实际生产中，大量 ORM（Hibernate、Prisma、Sequelize）默认开启 Prepared Statement 缓存，会导致接近 **100% 的会话被 Pinning**。

### 4.3 与 Aurora Serverless v2 的联动冲突
- Aurora Serverless v2 按 0.5 ACU 粒度秒级扩缩容，`max_connections` 随当前内存动态变化；
- 当流量下降、Serverless v2 自动缩容（Scale-in）时，`max_connections` 变小，如果此时 RDS Proxy 上存在大量被 Pinning 的连接，就会触发连接池瓶颈甚至 `Too many connections`；
- **Scale-to-Zero 冲突**：当开启自动暂停（缩容至 0 ACU）时，RDS Proxy 为保活而维持的后端空闲连接池，反而可能被数据库视为“仍有活跃连接”，阻碍数据库缩容到 0。

---

## 5. 核心参考白皮书与官方文档清单

1. **AWS Whitepaper**: *Amazon Aurora High Availability and Disaster Recovery*
2. **AWS Documentation**: *Zero-downtime patching (ZDP) for Amazon Aurora*
3. **AWS Documentation**: *Fast failover and Cluster Cache Management (CCM) for Amazon Aurora PostgreSQL*
4. **AWS Documentation**: *Managing connections with Amazon RDS Proxy (Pinning & Multiplexing)*
5. **AWS Documentation**: *Using Amazon RDS Proxy with Aurora Serverless v2*
6. **SIGMOD 2017 / 2018 论文**: 详见 [papers/cloud-native-ha-and-migration.md](../papers/cloud-native-ha-and-migration.md)
