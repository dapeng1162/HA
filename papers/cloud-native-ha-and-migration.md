# 顶会论文集（一）：云原生数据库架构、复制共识与在线迁移（SIGMOD / VLDB / OSDI）

> 本文件汇总数据库与系统顶会（SIGMOD、VLDB、OSDI）中关于云原生高可用架构、共识复制优化、Serverless 弹性与数据库在线迁移/状态保持的核心论文，并标注每篇论文对《数据库需要怎样的高可用》一文的支撑点。

---

## 一、云原生存算分离与高可用架构

### 1. Amazon Aurora (SIGMOD 2017)
- **标题**：*Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases*
- **作者**：Alexandre Verbitski, Anurag Gupta, Debanjan Saha, Murali Brahmadesam, Kamal Gupta, Raman Mittal, Sailesh Krishnamurthy, Sandor Maurice, Tengiz Kharatishvili, Xiaofeng Bao (AWS)
- **会议/年份**：ACM SIGMOD 2017
- **核心贡献**：
  - 提出“The Log is the Database”理念，将 Redo 日志处理下推至多租户分布式共享存储；
  - 消除传统数据库的 Checkpoint 写放大与崩溃后漫长 Redo 重放，实现秒级崩溃恢复与快速 Failover；
  - 跨 3 AZ 的 6 副本存储（4/6 写、3/6 读法定人数），容忍单个 AZ 整体故障加额外 1 个节点故障。
- **文章引用点**：云原生数据库 HA 架构范式转移的起点，以及 1 主多从共享存储架构的由来。

### 2. Amazon Aurora: Avoiding Consensus (SIGMOD 2018)
- **标题**：*Amazon Aurora: On Avoiding Distributed Consensus for I/Os, Commits, and Membership Changes*
- **作者**：Alexandre Verbitski et al. (AWS)
- **会议/年份**：ACM SIGMOD 2018
- **核心贡献**：
  - 深度探讨为何 Aurora 在常规 I/O、提交和成员变更路径上**刻意避免使用重型分布式共识协议（如 Paxos/Raft）**；
  - 通过单调递增的 LSN 不变量、本地瞬态状态与 6 副本法定人数数学推导，消除共识通信开销与尾延迟，同时在故障恢复阶段保证强一致截断。
- **文章引用点**：探讨“复制技术选型（Paxos/Raft vs 存储 Quorum）”的绝佳对比素材，说明并非所有云数据库都要在每条 I/O 上跑 Paxos。

### 3. PolarFS (VLDB 2018)
- **标题**：*PolarFS: An Ultra-low Latency and Failure Resilient Distributed File System for Shared Storage Cloud Database*
- **作者**：Wei Cao, Zhenjun Liu, Peng Wang, Sen Chen, Caifeng Zhu, Song Zheng, Yuhui Wang, Guoqing Ma (Alibaba)
- **会议/年份**：PVLDB Vol. 11, No. 12 (VLDB 2018)
- **核心贡献**：
  - 面向阿里云 PolarDB 打造的低延迟、高可靠共享存储分布式文件系统，结合 RDMA、NVMe、SPDK 用户态协议栈；
  - 提出 **ParallelRaft** 共识协议：利用数据库自身并发控制语义，允许日志乱序提交与确认，打破传统 Raft 严格顺序提交的吞吐瓶颈。
- **文章引用点**：与 Aurora 形成对比——阿里云如何通过改造共识算法（ParallelRaft）支撑共享存储高可用底座。

### 4. Microsoft Socrates / Azure SQL Hyperscale (SIGMOD 2019)
- **标题**：*Socrates: The New SQL Server in the Cloud*
- **作者**：Panagiotis Antonopoulos, Alex Budovski, Cristian Diaconu, Alejandro Hernandez Saenz, Jack Hu, Hanuma Kodavalla, Donald Kossmann, Sandeep Lingam, Umar Farooq Minhas, Naveen Prakash, Vijendra Purohit, Hugh Qu, Chaitanya Sreenivas Ravella, Krystyna Reisteter, Sheetal Shrotri, Dixin Tang, Vikram Wakade (Microsoft)
- **会议/年份**：ACM SIGMOD 2019
- **核心贡献**：
  - 将“存算分离”进一步推进为**四层彻底解耦**：无状态计算节点、独立日志服务（XLOG）、缓存页服务（Page Servers）、廉价持久化对象存储（Azure Storage）；
  - 强调计算节点故障后可极速重连页服务恢复，缩短 RTO。
- **文章引用点**：说明云厂商都在通过“剥离状态、分层解耦”来压缩 Failover 时间，但计算层本地缓存（RBPEX/BP）的冷热问题依然存在。

### 5. Huawei Taurus (SIGMOD 2020)
- **标题**：*Taurus Database: How to be Fast, Available, and Frugal in the Cloud*
- **作者**：Alex Depoutovitch, Chong Chen, Jin Chen, Paul Larson, Shu Lin, Jack Ng, Wenlin Cui, Qiang Liu, Wei Huang, Yong Xiao, Yongjun He (Huawei)
- **会议/年份**：ACM SIGMOD 2020
- **核心贡献**：
  - 华为云 GaussDB(for MySQL) 的底层架构，将日志存储与页面存储分离，关键写入路径控制在单跳网络内，以更少副本数达成高可用与高性价比。

### 6. PolarDB Serverless (SIGMOD 2021)
- **标题**：*PolarDB Serverless: A Cloud Native Database for Disaggregated Data Centers*
- **作者**：Wei Cao, Yingqiang Zhang, Xinjun Yang, Feifei Li, Sheng Wang, Qingda Hu, Xuntao Cheng, Zongzhi Chen, Zhenjun Liu, Jing Fang, Bo Wang, Yuhui Wang, Haiqing Sun, Ze Yang, Zhushi Cheng, Sen Chen, Jian Wu, Wei Hu, Jianwei Zhao, Yusong Gao, Songlu Cai, Yunyang Zhang, Jiawang Tong (Alibaba)
- **会议/年份**：ACM SIGMOD 2021
- **核心贡献**：
  - 不仅解耦计算与存储，更将**远程共享内存池（Disaggregated Memory）**解耦出来；
  - 支持 CPU、内存、存储三维独立按需弹性伸缩，配合乐观锁与索引感知预取抵消远程内存延迟。
- **文章引用点**：支撑文章“与 Serverless 联动”一节——共享内存池的演进本质上也是为了彻底解决弹性扩缩容与切换时的**冷 Buffer Pool 问题**。

---

## 二、分布式共识与全球高可用数据库

### 7. Google Spanner (OSDI 2012 & SIGMOD 2017)
- **标题**：
  - *Spanner: Google's Globally-Distributed Database* (OSDI 2012, James C. Corbett et al.)
  - *Spanner: Becoming a SQL System* (SIGMOD 2017, David F. Bacon et al.)
- **核心贡献**：
  - 基于 Multi-Paxos 分片共识 + TrueTime（原子钟/GPS）实现全球强一致与 99.999% 可用性；
  - 故障恢复由 Paxos 组内部自动选主完成，消除传统意义上“单主+外部监控”的割裂感。
- **文章引用点**：高可用的另一极——用分布式共识消除外部探测与单点切换，但代价是写入延迟与生态侵入性。

### 8. CockroachDB (SIGMOD 2020)
- **标题**：*CockroachDB: The Resilient Geo-Distributed SQL Database*
- **作者**：Rebecca Taft, Irfan Sharif, Andrei Matei, Nathan VanBenschoten, Jordan Lewis, Tobias Grieger, Kai Niemi, Andy Woods, Anne Birzin, Raphael Poss, Paul Bardea, Amruta Ranade, Ben Darnell, Bram Gruneir, Justin Jaffray, Lucy Zhang, Peter Mattis (Cockroach Labs)
- **会议/年份**：ACM SIGMOD 2020
- **核心贡献**：
  - Shared-Nothing 架构，基于 Raft 共识与 MVCC 提供跨地域 Serializable 事务与自动容灾能力（Leaseholder 迁移与 Raft 自动选主）。

---

## 三、数据库在线迁移与状态保持（Live Migration & State Preservation）

### 9. ElasTraS (VLDB / ACM TODS)
- **标题**：*ElasTraS: An Elastic, Scalable, and Self-Managing Transactional Database for the Cloud* (Sudipto Das et al., UCSB)
- **核心贡献**：早期云数据库多租户弹性伸缩与分区动态迁移的奠基性工作，探讨了如何在弹性扩容期间维持事务一致性。

### 10. Zephyr (SIGMOD 2011)
- **标题**：*Zephyr: Live Migration in Shared Nothing Databases for Elastic Cloud Platforms*
- **作者**：Aaron J. Elmore, Sudipto Das, Divyakant Agrawal, Amr El Abbadi (UCSB)
- **会议/年份**：ACM SIGMOD 2011
- **核心贡献**：
  - 提出在 Shared-Nothing 数据库中实现低停机在线迁移的经典协议（按需拉取 On-Demand Pull + 异步推送 Asynchronous Push）；
  - 显著减少迁移期间的事务中止率与延迟尖刺。

### 11. Albatross (VLDB 2011)
- **标题**：*Albatross: Lightweight Elasticity in Shared Storage Databases for the Cloud using Live Data Migration*
- **作者**：Sudipto Das, Shoji Nishimura, Divyakant Agrawal, Amr El Abbadi
- **会议/年份**：PVLDB 2011 (VLDB 2011)
- **核心贡献**：
  - 专门针对**共享存储架构**下的数据库状态在线迁移——迭代拷贝活跃事务上下文、锁状态与 Buffer Pool 脏页，在最终极短的停顿窗口内完成连接与状态切流；
  - 堪称现代云原生数据库（PolarDB / Aurora）“热备预热 + 无感切换”的学术先驱。
- **文章引用点**：论证“状态保持（BP、锁、事务上下文、连接会话）的理论难点”，以及为何存算分离让在线迁移变得可行却依然复杂。
