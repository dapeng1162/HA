# 作者原始笔记与写作素材整理

> 本文档完整保留作者关于《数据库需要怎样的高可用》的最新零散思考与亲历故事（My Story），并将其与本目录收集的厂商方案（重点突出 Oracle 与新增 Azure SQL）、顶会论文建立映射，方便后续写作直接引用。

---

## 一、核心零散 Notes（最新完整记录）

1. **高可用需求高的场景**：
   - (1) 客户的容灾能力弱（如早期游戏行业外购单机代码、无重连机制，一闪断就停服）；
   - (2) 云数据库高速开发过程中的容灾（底层基础设施演进、频繁迁移/升级/变更）；
   - (3) 其他（如金融核心交易、Serverless 高频弹性场景）。
2. **客户端生态限制与 Proxy 容灾边界**：
   - 云数据库厂商一般不轻易动客户端生态（比如改客户端/驱动），因为客户端生态碎片化、风险不可控，Bugfix 和升级厂商自己控制不了；
   - 由于不能改客户端，造成很多容灾手段不能做到极致，而 **Oracle 因为掌控全栈客户端+服务端，是能做到极致的**；
   - 通常在云这侧，只能在 **Proxy 这个点往后** 的容灾能做，**Proxy 自身（以及 Client ↔ Proxy 之间）还是无法解决闪断的问题**。
3. **复制技术**：Paxos、Raft、Oracle 的 Active Data Guard 等底层复制与共识机制。
4. **状态保持的难点**：连接保持、会话状态（变量、字符集、Prepared Statement、临时表、锁、活跃事务）迁移与续传的工程复杂度。
5. **与 Serverless 的联动**：Serverless 弹性扩缩容（Scale-out / Scale-in / 升降配）对无感切换与连接保持提出了新的刚需。
6. **业界状况**：AWS Zero-Downtime Patching (ZDP) / RDS Proxy、Oracle Failover/Switchover（ADG/FSFO/FAN/AC/TAC）、Azure SQL（Gateway Proxy vs Redirect / Hyperscale）、PolarDB Failover 与无感秒切。
7. **尚不能解决的问题**：TCP Keepalive 机制的局限——节点断电或网卡硬件损坏时无法及时感知故障，而单纯依赖超时机制又极不可靠，调短容易误判、调长导致业务长时间 Hang 住。
8. **亚健康（伪命题辨析）**：核心本质是**可观测性不足**。把所有未能定位的问题统称为“亚健康”，并幻想用“一刀切”的方式（例如直接触发主备切换）解决所有问题，结果切换到新节点后因为 Buffer Pool 是空的（冷缓存），可能导致新节点继续雪崩故障，雪上加霜。现象到根因之间的逻辑链条极深，只有定位越清晰，才能做出越正确的处置。
9. **HA 的难点**：
   - 探测“隔靴瘙痒”，架构原因导致探测间隔偏长；
   - 云上软件栈极深，组织架构上硬件、网络、OS、虚拟化、存储、数据库各自有独立团队维护与各自的巡检机制，层层屏蔽下导致大量问题被隐藏，最终只能笼统地归结为“亚健康”。
10. **部署架构与代理的问题（以 Aurora 架构为例）**：1 主多从、无独立冷备（无备）的架构下，发生从升主（Replica Promotion）时，该节点既要承接原读流量又要承接写流量，瞬间流量暴升；同时在新的主从复制关系重新搭建完成前，所有流量都被迫打到主节点，进一步加剧雪崩风险。
11. **经验教训与思辨**：
    - (a) Switchover 会增加延迟，Failover 也永远无法保证 100% 成功，**应用侧的重试与重连机制依然不可或缺**；
    - (b) HA 保护机制（如过度复杂的代理保活）绝不能引入过高的架构和代码复杂度，否则本身会成为新的稳定性风险源；
    - (c) **可观测性极其重要**，唯有快速定位根因才能做出正确决策，不存在“一招鲜吃遍天”的万能切换方案。
12. **现实的无奈与工程平衡**：友商在市场上已经“教育”了客户（例如游戏行业客户普遍强要求“连接保活”），一旦出问题解释成本极高。因此数据库厂商仍然需要提供这种“虽不能保证 100% 成功，但尽量做到极致”的终极兜底方案；关键在于**事前沟通必须诚实透明**，明确告知客户哪些场景下有效、哪些场景下无法兜底。

---

## 二、作者亲历故事（My Story：连接保活的三次轮回）

1. **第一阶段：诞生与刚需（约 2013 年，阿里云早期）**
   - 云计算早期，基础设施尚不完善，经常迁移实例产生闪断；大量游戏行业客户代码是买来的、基于单机服务器设计（数据库和应用部署在一起，无重连机制），迁上云数据库后一闪断就停服、必须重启应用，代理侧“连接保活”成为刚需。
2. **第二阶段：鸡肋与下线（约 2016 年）**
   - 基础设施快速完善，闪断极大减少，客户侧基本都有了重连重试机制；而“连接保活”引入的复杂度反而拖慢了切换时间，把请求 Hang 住接近 50s，应用早就超时了，权衡之下去掉了该功能。
3. **第三阶段：复活与新生（约 2018 年至今）**
   - 随着 Serverless 兴起，Scale-out 弹性扩缩容让“连接保活”再次成为刚需；叠加早期对游戏类客户的营销心智，客户依然强烈要求，因此在云原生架构下重新复活了该功能。

---

## 三、作者提供的参考资料

1. **《登顶 TPC-C｜云原生数据库 PolarDB 技术揭秘：高可用-无感切换篇》**
   - `https://openpolardb.com/blog/detail?id=32025041117443377056433956&creator=2ea60b3276e14cd6a74f0fc131632437&tabData=blog`
2. **《数据库内核月报（2022 年 7 月）：PolarDB Serverless 之路·无感秒切》**
   - `http://mysql.taobao.org/monthly/2022/07/03/`

---

## 四、论点 → 论据资料速查表

| 文章论点 | 推荐引用的厂商案例与术语 | 推荐引用的顶会论文 |
| :--- | :--- | :--- |
| 高可用诉求场景 & 不敢动客户端生态 | **Oracle 全栈闭环 (AC/TAC/FAN)** vs 云厂商 **Proxy 边界**、Azure SQL (Proxy vs Redirect + Transient Fault Handling)、AWS Advanced JDBC Wrapper 局限 | — |
| 状态保持与事务重放的天花板与边界 | **Oracle AC/TAC**（*Request Boundaries*、*Transaction Guard/LTXID*、*Mutable Values*、*Side Effects*、*Drain Timeout*）、AWS RDS Proxy (Session Pinning)、PolarProxy | Zephyr (SIGMOD '11)、Albatross (VLDB '11) |
| 无感切换与计划内升级 | **Oracle Graceful Draining**、AWS Aurora ZDP (Best-Effort) / Blue-Green、PolarDB 无感秒切 | Aurora (SIGMOD '17/'18)、Socrates (SIGMOD '19)、PolarDB Serverless (SIGMOD '21) |
| TCP Keepalive 与探测难题 | **Oracle FAN/ONS** (主动广播破局)、PolarDB Voting Disk、Patroni DCS Lease | FLP / Unreliable Failure Detectors (JACM '96)、Phi Accrual (SRDS '04) |
| “亚健康”是可观测性不足 | **Oracle Brownout** 术语、云上深软件栈与多团队边界 | Gray Failure (HotOS '17)、Panorama (OSDI '18)、Fail-Slow at Scale (FAST '18)、Perseus (FAST '23) |
| 盲目切换 + 冷 BP 引发雪崩 | AWS Aurora CCM、PolarDB 全局预热、Azure Hyperscale Page Servers | Metastable Failures (HotOS '21 / OSDI '22) |
| 共识复制 vs 共享存储 | Oracle ADG、Google Spanner、AliSQL X-Paxos、Aurora Quorum、Azure Always On AG | Spanner (OSDI '12)、Raft (ATC '14)、PolarFS ParallelRaft (VLDB '18)、Aurora (SIGMOD '18) |
