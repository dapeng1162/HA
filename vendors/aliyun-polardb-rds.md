# 阿里云数据库高可用体系（PolarDB / PolarProxy / AliSQL X-Paxos）

> 对应文章要点：PolarDB Failover 与无感秒切、Voting Disk 故障检测、全局预热解决冷 BP 问题、PolarProxy 连接保持与事务拆分、与 Serverless 弹性伸缩的深度联动，以及作者提供的两篇核心参考文章精读。

---

## 1. 架构基石：共享存储 + 计算层热备 + 智能代理

阿里云 PolarDB 采用“存储计算分离 + 分布式共享存储（PolarStore / PolarFS）”架构，在高可用设计上形成了极具特色的四层协同体系：
1. **底层存储层（PolarStore / PolarFS）**：多副本强一致（基于 ParallelRaft），支持原子读写语义；
2. **探测与选主层（Voting Disk）**：利用共享存储的分布式租约锁实现 1~5 秒级极速选主；
3. **计算节点层（RW + 热备 RO 全局预热）**：提前同步热点内存与元数据，消除切换后的“冷启动雪崩”；
4. **代理层（PolarProxy）**：连接保持、会话状态托管与重放、读写分离、事务拆分。

---

## 2. 核心高可用技术拆解

### 2.1 极速探测与防脑裂：Voting Disk（投票盘机制）
- **痛点**：传统基于外部管控心跳或第三方组件（ZooKeeper/etcd）的探测链路长、易受网络抖动影响产生误判或“假死”；而计算层跑完整 Paxos 协议又过重。
- **PolarDB 解法**：利用共享存储 PolarStore 提供的**原子读写语义**，在共享存储上划出 Voting Disk 区域实现分布式租约锁（Lease Lock）：
  - 主节点（RW，VD Leader）周期性向 Voting Disk 续租（Update Lease）以自证健康；
  - 热备只读节点（RO，VD Follower）周期性尝试抢锁（Trylock）；
  - 一旦主节点发生宕机、内核 Crash 或存储 IO Hang 导致租约过期，热备节点在 **1~5 秒内**通过原子 I/O 抢占锁并完成升主，天然规避了网络分区下的双主脑裂。

### 2.2 破解“冷 Buffer Pool 雪崩”：全局预热系统（Global Warm-up）
- **痛点（对应作者 Note #8）**：传统主备切换或从升主后，新主节点的 Buffer Pool 是空的，海量业务请求瞬间击穿内存直打存储，导致新主继续雪崩故障。
- **PolarDB 解法**：热备只读节点（Hot-Standby RO）在平时不仅对外分担读流量，还实时在内存中同步主节点的 **Buffer Pool 热点页、Undo、Redo、Binlog** 等核心元数据。升主瞬间内存中已有热点数据与事务上下文，大幅压低切换后的性能抖动与静默期。

### 2.3 PolarProxy：连接保持（Connection Preserving）与事务处理
- **双端解耦**：客户端与 PolarProxy 维持前端 TCP 连接，PolarProxy 与后端 DB 计算节点维持后端连接。
- **会话状态托管**：PolarProxy 在平时持续追踪并缓存客户端的会话上下文（字符集如 `SET NAMES`、SQL Mode、用户变量/系统变量、Prepared Statement 等）。
- **无感切换流程**：
  1. 触发 Switchover（升降配/小版本升级）或 Failover（故障切换）；
  2. PolarProxy 感知切换，**暂挂（Hold）前端连接与新进请求**，不向客户端抛 `Connection reset` 或 `MySQL server has gone away`；
  3. 新主节点秒级上位后，Proxy 自动在新主上重建连接并**重放（Replay）**缓存的会话状态；
  4. 恢复通道并转发暂挂请求。
- **活跃事务的边界**：对于空闲连接和普通查询，连接保持几乎可做到完全无感；对于切换瞬间正在执行的活跃写事务，PolarDB 通过内核与 Proxy 协同尝试事务上下文同步/续传，但无法保证所有复杂事务 100% 不中断，仍存在不可续传时安全报错回滚的边界。

---

## 3. 与 Serverless 的深度联动（对应作者 Note #5 & My Story 第三阶段）

在 **PolarDB Serverless** 场景下，计算节点需要按秒级响应流量波峰波谷，进行：
- **纵向弹性（Vertical Scaling）**：以 PCU 为单位在线升配/降配（配合内核 `BP Online Resize`）；
- **横向弹性（Horizontal Scaling）**：动态增减只读节点（RO）。

这种高频拓扑变动使得**连接保持 + 读写分离 + 事务拆分**成为刚需：
- **读写分离 + 动态拓扑感知**：RO 节点弹性增减时，PolarProxy 自动摘除或纳管流量；
- **事务拆分（Transaction Splitting）**：在开启全局一致性（SCC）的前提下，将事务内**首个写操作之前的纯读请求**安全分流至 RO 节点，避免长事务压垮主节点；
- **连接保持**：屏蔽频繁变配/切流引起的后端连接断连，让 Serverless 弹性对上层应用尽量透明。

---

## 4. 另一条技术路线：AliSQL / PolarDB-X 的 X-Paxos（三节点金融级容灾）

除共享存储路线的 PolarDB 外，阿里云在 RDS MySQL 金融版（三节点企业版）与分布式数据库 PolarDB-X 中采用了 **X-Paxos**（基于 Multi-Paxos 深度优化的共识协议）：
- **强一致 RPO=0**：日志写入需经过多数派节点确认，天然支持同城三机房、两地三中心容灾；
- **性能优化**：引入流水线（Pipelining）、批处理（Batching）、并行复制流等优化，降低跨机房 WAN 延迟对吞吐的影响；
- **对比共享存储**：不依赖共享存储单点，容灾半径更大（可跨城跨 Region），但计算与存储耦合在共识组内，弹性伸缩速度不如存算分离架构。

---

## 5. 作者提供的两篇核心参考文章精读摘要

### 5.1 《登顶 TPC-C｜云原生数据库 PolarDB 技术揭秘：高可用-无感切换篇》
- **来源**：OpenPolarDB 官方博客 (`https://openpolardb.com/blog/detail?id=32025041117443377056433956&creator=2ea60b3276e14cd6a74f0fc131632437&tabData=blog`)
- **核心要点**：
  - 同可用区无感秒切三大支柱：**Voting Disk（1~5s 选主） + 热备 RO 全局预热（BP/Undo/Redo/Binlog） + PolarProxy 连接保持与内核事务续传**；
  - 同城跨可用区（Multi-AZ）容灾：提供同步/异步复制、对等/非对等计算集群等多档组合，平衡成本与 RPO/RTO。

### 5.2 《PolarDB Serverless 之路·无感秒切》
- **来源**：阿里云数据库内核月报 2022 年 7 月 (`http://mysql.taobao.org/monthly/2022/07/03/`)
- **核心要点**：
  - 聚焦 Serverless 架构下频繁扩缩容、升降配及故障切换的挑战；
  - 阐述内核与代理如何协同缩短切换静默窗，使高频弹性操作对业务趋近“无感”。
