# 《数据库需要怎样的高可用》资料库与总索引

本目录用于系统收集、整理和索引撰写技术长文 **《数据库需要怎样的高可用》** 所需的全部资料，涵盖作者原始笔记、主流商业与云数据库方案（**重点权重：Oracle MAA & AC/TAC**，以及 **AWS、Azure SQL、Google Cloud、阿里云**）、开源生态、顶会学术论文（SIGMOD、VLDB、OSDI、HotOS、FAST、ATC、JACM）以及核心技术专题拆解。

---

## 目录结构导航

### 1. 作者笔记与写作主线
- [notes/author-notes.md](notes/author-notes.md) — 完整保留作者最新 12 条核心 Notes（含高可用诉求场景、客户端生态壁垒与 Proxy 边界）、个人亲历故事（My Story：连接保活的三次轮回）、两篇参考文章链接，以及 **文章论点 → 厂商案例/术语/顶会论文 映射表**。

### 2. 大厂产品与白皮书整理（`vendors/`）
- ⭐ [vendors/oracle-maa.md](vendors/oracle-maa.md) — **Oracle（核心标杆，高权重）**：MAA 全栈闭环架构、**Application Continuity (AC) 与 Transparent Application Continuity (TAC)** 深度拆解（*Request Boundaries*、*Transaction Guard / LTXID*、*Mutable Values*、*Graceful Draining / Drain Timeout*、*Recoverable vs Non-Recoverable Errors*、*Side Effects*）、**FAN/ONS 主动事件广播**、*Brownout* 灰故障应对、Active Data Guard (ADG) 与 FSFO，以及**可直接引用的 Oracle 专业术语词典**。
- [vendors/azure-sql.md](vendors/azure-sql.md) — **Microsoft Azure SQL**：General Purpose / Business Critical (Always On AG) / Hyperscale (Socrates) 三档 HA 架构、**Gateway `Proxy` vs `Redirect` 连接策略**（极具启发性的 Proxy 边界权衡）、以及微软坦诚推崇的 **Transient Fault Handling（客户端瞬态重试铁律）**。
- [vendors/aws-aurora-rds.md](vendors/aws-aurora-rds.md) — **AWS**：Aurora 共享存储与 6 副本 Quorum、Zero-Downtime Patching (ZDP 的 Best-Effort 边界)、Blue/Green 部署、1 主多从无独立备库的升主流量冲击、Cluster Cache Management (CCM)、RDS Proxy 的 **Session Pinning** 限制与 Aurora Serverless v2 缩容冲突。
- [vendors/google-cloud-db.md](vendors/google-cloud-db.md) — **Google Cloud**：三代 HA 范式演进对比——Cloud SQL（传统主备 + 区域盘）、AlloyDB（存算分离 + 热备）、Cloud Spanner（Multi-Paxos + TrueTime 消解传统主备切换）。
- [vendors/aliyun-polardb-rds.md](vendors/aliyun-polardb-rds.md) — **阿里云**：PolarDB 共享存储、**Voting Disk（1~5s 选主）**、热备 RO 全局预热、PolarProxy 连接保持/事务拆分与 Serverless 联动、AliSQL/PolarDB-X 的 X-Paxos，以及作者提供的两篇 PolarDB 参考文章精读。
- [vendors/opensource-ha.md](vendors/opensource-ha.md) — **开源生态**：MySQL MHA、Orchestrator、MySQL Group Replication (MGR)、PostgreSQL Patroni (etcd/DCS Lease)、ProxySQL 的探测机制与防脑裂全景对比。

### 3. 顶会学术论文索引（`papers/`）
- [papers/cloud-native-ha-and-migration.md](papers/cloud-native-ha-and-migration.md) — **SIGMOD / VLDB / OSDI 数据库架构与在线迁移**：
  - *Amazon Aurora* (SIGMOD '17 / '18)、*PolarFS & ParallelRaft* (VLDB '18)、*Microsoft Socrates* (SIGMOD '19)、*Huawei Taurus* (SIGMOD '20)、*PolarDB Serverless* (SIGMOD '21)、*Google Spanner* (OSDI '12 / SIGMOD '17)、*CockroachDB* (SIGMOD '20)、*ElasTraS* / *Zephyr* (SIGMOD '11) / *Albatross* (VLDB '11)。
- [papers/failure-detection-and-gray-failure.md](papers/failure-detection-and-gray-failure.md) — **HotOS / OSDI / FAST / JACM / ATC 故障检测、灰故障与雪崩理论**：
  - *Gray Failure* (HotOS '17)、*Panorama* (OSDI '18)、*Fail-Slow at Scale* (FAST '18)、*Perseus* (FAST '23)、*Metastable Failures* (HotOS '21 / OSDI '22)、*Unreliable Failure Detectors* (JACM '96)、*Phi Accrual* (SRDS '04)、*Raft* (ATC '14)。

### 4. 核心技术专题拆解（`topics/`）
- [topics/client-ecosystem-and-proxy-boundary.md](topics/client-ecosystem-and-proxy-boundary.md) — **新增专题**：高可用诉求高的三大场景、为什么云厂商不敢轻易动客户端生态（对比 Oracle 全栈闭环与 AWS JDBC Wrapper 局限）、以及 Proxy 自身无法解决闪断的宿命。
- [topics/detection-and-tcp-pitfalls.md](topics/detection-and-tcp-pitfalls.md) — 故障探测理论极限、TCP Keepalive / `TCP_USER_TIMEOUT` 半开连接死穴、云上深软件栈与多团队组织孤岛。
- [topics/state-preservation-and-serverless.md](topics/state-preservation-and-serverless.md) — 连接保活与状态保持的五大技术高墙、Proxy 复杂度反噬（Hang 50s 教训）、Serverless 联动与预期管理哲学。
- [topics/gray-failure-and-observability.md](topics/gray-failure-and-observability.md) — 剖析“亚健康”为何是伪命题（Differential Observability / Brownout）、盲切冷 Buffer Pool 引发的稳态雪崩链条、端到端可观测性破局。

---

## 按文章建议大纲快速检索

| 建议章节 | 对应作者 Note | 主要参考资料 |
| :--- | :--- | :--- |
| **一、引子：高可用诉求场景与连接保活的三次轮回** | Note #1, My Story | [author-notes.md](notes/author-notes.md), [client-ecosystem-and-proxy-boundary.md](topics/client-ecosystem-and-proxy-boundary.md) |
| **二、为什么 Oracle 能做到极致，而云厂商卡在 Proxy？** | Note #2, #6 | [oracle-maa.md](vendors/oracle-maa.md), [azure-sql.md](vendors/azure-sql.md), [client-ecosystem-and-proxy-boundary.md](topics/client-ecosystem-and-proxy-boundary.md) |
| **三、高可用的底层基石：复制技术与云原生架构演进** | Note #3, #6, #10 | [aws-aurora-rds.md](vendors/aws-aurora-rds.md), [oracle-maa.md](vendors/oracle-maa.md), [azure-sql.md](vendors/azure-sql.md), [google-cloud-db.md](vendors/google-cloud-db.md), [aliyun-polardb-rds.md](vendors/aliyun-polardb-rds.md), [cloud-native-ha-and-migration.md](papers/cloud-native-ha-and-migration.md) |
| **四、探测的困境：从 TCP Keepalive 到云上盲区** | Note #7, #9 | [detection-and-tcp-pitfalls.md](topics/detection-and-tcp-pitfalls.md), [oracle-maa.md](vendors/oracle-maa.md), [opensource-ha.md](vendors/opensource-ha.md), [failure-detection-and-gray-failure.md](papers/failure-detection-and-gray-failure.md) |
| **五、状态保持、Application Continuity 与 Serverless 联动** | Note #4, #5, #6 | [oracle-maa.md](vendors/oracle-maa.md), [state-preservation-and-serverless.md](topics/state-preservation-and-serverless.md), [aws-aurora-rds.md](vendors/aws-aurora-rds.md), [aliyun-polardb-rds.md](vendors/aliyun-polardb-rds.md) |
| **六、撕开“亚健康”的伪命题：可观测性与雪崩防范** | Note #8, #9, #10 | [gray-failure-and-observability.md](topics/gray-failure-and-observability.md), [failure-detection-and-gray-failure.md](papers/failure-detection-and-gray-failure.md) |
| **七、结语：数据库究竟需要怎样的高可用** | Note #11, #12 | [author-notes.md](notes/author-notes.md), [azure-sql.md](vendors/azure-sql.md), [state-preservation-and-serverless.md](topics/state-preservation-and-serverless.md) |
