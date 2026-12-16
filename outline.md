# 《数据库需要怎样的高可用》详细大纲

## 文章定位与写作规范
- **目标读者**：数据库内核研发、系统架构师、资深后端工程师
- **体裁与篇幅**：深度技术长文（预计 9,000 ~ 12,000 字），兼顾工程一线踩坑实录、主流商业/云数据库架构剖析、Oracle 体系术语与顶会学术理论支撑
- **叙述视角**：第一人称 **“笔者”**；开篇简述背景——自 2012 年起投身云数据库研发，先后深入参与 HA 体系、数据库内核、Proxy 代理层及管控系统的设计与落地，兼具多层级实战视角
- **脱敏约定**：个人亲历故事中涉及原东家处以 **“A3”** 代称（*注：业界公开产品对比章节中是否保留 PolarDB 公开产品名，成文前与作者最终确认*）
- **核心立意（Thesis）**：
  > 高可用不是靠某一个“黑魔法”（如连接保活或盲目主备切换）兜底一切，而是在**全栈控制边界、故障探测极限、状态保持代价与端到端可观测性**之间做出的清醒工程权衡。

---

## 逐章详细大纲

### 一、引子：从“连接保活”的三次轮回，看高可用的真实诉求（约 1,200 字）
- **1.1 笔者背景与亲历故事（My Story）**
  - 简述笔者自 2012 年进入云数据库领域，跨越 HA、内核、Proxy 与管控的工程背景。
  - **2013 年（刚需诞生）**：云的早期阶段，基础设施尚不完善，实例迁移频繁导致网络/连接闪断。当时 A3 上聚集了大量游戏行业客户，其服务端代码多为买断的传统架构（原本应用与数据库同机部署），完全没有断线重连机制——一旦闪断即停服，必须人工重启应用。Proxy 侧的“连接保活”由此成为救命刚需。
  - **2016 年（复杂度反噬与下线）**：随着云底座快速成熟，非预期闪断大幅减少，客户的容灾与重连能力也显著提升。反观“连接保活”机制本身引入的巨大复杂度，在切换时反而拖慢整体耗时，甚至导致业务请求 **Hang 住近 50 秒**，远超应用自身超时阈值。在综合权衡稳定性与收益后，A3 团队果断砍掉了该功能。
  - **2018 年至今（再次复活与架构破局）**：Serverless 架构兴起，弹性扩缩容（*Scale-out*）带来的节点动态变更让“无感迁移/连接保活”重新成为刚需；叠加多年行业营销对客户的“教育”（游戏等行业客户已将连接保活视为硬性标配），这一机制被重新复活。但这一次团队彻底吸取了前车之鉴，**解决了早期的两大痛点**：
    1. **架构极大简化**：**用 Failover 机制统一了 Switchover 和 Failover**，不再依赖管控面的繁琐编排与配合，彻底砍掉了跨组件协同带来的复杂状态机与长耗时风险；
    2. **成功率大幅跃升**：引入**“事务断点续传”**机制，大幅提升了活跃事务场景下的无感切换成功率——但也同样暴露出新的物理边界（依赖物理复制速度，高写入压力下依然可能失败）。
  - **延伸思辨（理论自洽 vs 现实价值）**：既然无法保证 100% 成功，按逻辑应用侧终究有必要加重试，而一旦加了重试，“连接保活”似乎就没必要了；但重新审视现实世界——客户因人员交接、历史包袱等客观原因往往做不到全量改造，服务端尽力压低故障概率、帮客户降低现实风险依然具备不可替代的工程与商业价值。
- **1.2 拆解“高可用需求极高”的典型场景**
  - **场景一：客户侧容灾能力弱**（遗留买断代码、强状态长连接、缺乏退避重试机制）。
  - **场景二：云数据库高速演进期的自身容灾**（底层硬件更替、OS/内核高频安全补丁与版本升级，即 *Planned Maintenance*）。
  - **场景三：新架构与强合规场景**（Serverless 弹性调度、跨 AZ 容灾、金融级严苛 RPO/RTO 要求）。
- **1.3 引出核心追问**
  - 为什么一个功能会在十余年间“诞生 → 砍掉 → 复活”？
  - 数据库的高可用究竟该做到什么程度？为什么 Oracle 能做到近乎极致的“无感”，而云数据库却总像隔靴瘙痒？

---

### 二、边界的真相：为什么 Oracle 能做到极致，而云厂商卡在 Proxy？（约 1,800 字）
*核心参考：[oracle-maa.md](vendors/oracle-maa.md)、[azure-sql.md](vendors/azure-sql.md)、[client-ecosystem-and-proxy-boundary.md](topics/client-ecosystem-and-proxy-boundary.md)*
- **2.1 统一概念坐标系（采用 Oracle 标准术语）**
  - **Planned Maintenance（计划内运维 → Switchover）** vs **Unplanned Outage（计划外故障 → Failover）**。
  - **Graceful Draining（优雅排空）** 与 **Drain Timeout** 的工程含义：先排空再切换，而非暴力断连。
- **2.2 云厂商的死穴：为什么不敢轻易动客户端生态？**
  - 云数据库普遍兼容 MySQL/PostgreSQL 开源生态，客户端分散在 Java/Go/Python/PHP/C++ 等数十种驱动与 ORM 框架中。
  - 改造客户端的不可控风险：发布周期、Bugfix 推送、版本碎片化完全不受云厂商掌控，一旦驱动出 Bug，爆炸半径与排障成本极高。
  - **反面佐证**：AWS Advanced JDBC Wrapper 仅覆盖 JVM 生态，且其 Failover/EFM 插件与 RDS Proxy 存在明显冲突。
- **2.3 天花板标杆：Oracle MAA 的全栈闭环**
  - Oracle 掌控 **驱动（JDBC/OCI/ODP.NET）+ 连接池（UCP）+ 主动事件总线（FAN/ONS）+ 数据库内核（RAC/ADG）** 全栈。
  - **FAN（Fast Application Notification）** 的价值：绕过被动的 TCP 超时等待，由数据库集群主动向客户端连接池广播 `UP/DOWN/DRAIN` 事件，实现毫秒级感知与排空。
- **2.4 Proxy 的能力边界与宿命**
  - 无法触达客户端的云厂商，只能在 **Proxy 往后** 做文章（如 PolarProxy、AWS RDS Proxy）。
  - **无法回避的硬伤**：**Client ↔ Proxy 这一段依然无法彻底消灭闪断**（Proxy 自身升级、进程崩溃、LB 切换、宿主机抖动）。
  - **Azure SQL 的务实对比**：Gateway 的 `Proxy` 模式（多一跳延迟）vs `Redirect` 模式（客户端直连后端，追求性能）；微软官方毫不讳言，直接将 **Transient Fault Handling（客户端瞬态故障重试）** 定为上云铁律。
- **建议配图/表格**：*全栈容灾控制边界对比图（Oracle 全栈闭环 vs 云数据库 Proxy 边界 vs Azure Redirect 直连）*。

---

### 三、底座与拓扑：复制技术演进与“部署架构”埋下的坑（约 1,600 字）
*核心参考：[aws-aurora-rds.md](vendors/aws-aurora-rds.md)、[google-cloud-db.md](vendors/google-cloud-db.md)、[aliyun-polardb-rds.md](vendors/aliyun-polardb-rds.md)、[cloud-native-ha-and-migration.md](papers/cloud-native-ha-and-migration.md)*
*(写作原则：轻写共识算法数学原理，重写不同复制/存储拓扑对切换 RTO、RPO 与流量的真实影响)*
- **3.1 三条复制与存储演进路线对 HA 切换的影响**
  - **传统主备与日志复制**：MySQL 半同步、Oracle **Active Data Guard (ADG)** + **FSFO（Fast-Start Failover）** + Observer（含 Reinstate 自动重建旧主）。痛点在于大事务/高负载下的复制延迟与故障后日志回放（Crash Recovery）耗时。
  - **分布式共识（Paxos/Raft）**：AliSQL/PolarDB-X X-Paxos、MGR、CockroachDB、Google Spanner（Multi-Paxos + TrueTime，从架构上消解了传统“整实例主备切换”，转化为分片级 Leader 漂移）。代价是跨 AZ 多数派写延迟与选主窗口抖动。
  - **云原生共享存储（Log is the Database）**：AWS Aurora（6 副本 Quorum，SIGMOD '17/'18）、Azure SQL Hyperscale（Socrates，SIGMOD '19）、阿里云 PolarDB（PolarFS + ParallelRaft，VLDB '18）、Google AlloyDB。将持久化与计算解耦，大幅压缩 Failover 时的崩溃恢复与数据追平时间。
- **3.2 部署拓扑带来的隐性 HA 灾难：剖析 Aurora “1 主多从、无独立备库”**
  - 传统“1 主 1 备（不承接读流量）+ 多只读” vs Aurora 式“1 主多从（无独立备库）”。
  - **灾难链路一：从升主瞬间的流量暴升**——被选中的 RO 节点原本就承载着高并发读流量，升主瞬间又要接管全部写流量，且其内存 Buffer Pool 缓存的是读热点而非写热点，极易在切换瞬间被打挂。
  - **灾难链路二：复制关系重建窗口期的流量集中**——在旧主下线、新主与其余 RO 重新建立主从复制并追平 LSN 之前，读写分离降级，所有流量被迫涌向新主，进一步放大雪崩风险。
  - **业界的补丁方案**：Aurora PG 的 **CCM（Cluster Cache Management）**、PolarDB 的 **热备 RO 全局预热（Buffer Pool / Undo / Redo / Binlog）**。
- **建议表格**：*主流数据库 HA 底座对比表（Oracle ADG / Aurora / Azure SQL / Google Spanner & AlloyDB / PolarDB / MGR）*。

---

### 四、探测的困境：从 TCP Keepalive 死穴到云上组织孤岛（约 1,600 字）
*核心参考：[detection-and-tcp-pitfalls.md](topics/detection-and-tcp-pitfalls.md)、[failure-detection-and-gray-failure.md](papers/failure-detection-and-gray-failure.md)、[opensource-ha.md](vendors/opensource-ha.md)*
- **4.1 故障探测的理论极限**
  - FLP 不可能性与 Chandra-Toueg *Unreliable Failure Detectors*（JACM '96）、*Phi Accrual Failure Detector*（SRDS '04）：在异步网络中，无法完美区分“节点已死”与“节点/网络极慢”。
  - 超时参数永远在**漏报（RTO 变长）**与**误报（误切/脑裂/反复震荡）**之间走钢丝。
- **4.2 尚不能彻底解决的死穴：对端静默宕机（Silent Peer Failure）与 TCP Keepalive**
  - 典型不可感知故障：节点突然断电、网卡硬件损坏、中间网络设备静默丢包（无 FIN/RST 包返回），存活方停留在 `ESTABLISHED` 陷入死等。
  - OS 默认 TCP Keepalive 探测周期极长；激进调小参数又会在微突发抖动时引发大规模误判。
  - 即便引入 `TCP_USER_TIMEOUT`，也仅在“发送缓冲区有数据且未收到 ACK”时生效，对空闲长连接或只读等待场景依然无能为力。
  - **对比主动式租约与事件机制**：Oracle **FAN/ONS** 主动广播、Patroni（etcd DCS Lease）、PolarDB **Voting Disk（1~5s 租约选主）**，以及底层 Fencing（防脑裂隔离）的必要性。
- **4.3 为什么 HA 探测总是“隔靴瘙痒”？**
  - **技术与架构层面**：探活路径与真实数据面路径分离（管理面 `SELECT 1` 正常，数据面因锁/IO/线程池打满已瘫痪）；为防误切，探测间隔和连续失败阈值被层层加码。
  - **云上深软件栈与组织架构（康威定律）**：物理硬件、虚拟化/Hypervisor、SDN 网络、分布式存储、OS、数据库内核分属不同团队维护，各自拥有独立的监控体系与 SLA 边界。底层故障被层层“消化”或隐藏，传到数据库 HA 控制面时只剩下模糊的延迟毛刺，成为“探测盲区”。

---

### 五、无感切换的极限：状态保持、Application Continuity 与 Serverless 联动（约 2,000 字）
*核心参考：[oracle-maa.md](vendors/oracle-maa.md)、[state-preservation-and-serverless.md](topics/state-preservation-and-serverless.md)、[aliyun-polardb-rds.md](vendors/aliyun-polardb-rds.md)*
- **5.1 标杆深度拆解：Oracle Application Continuity (AC / TAC)**
  - 从 TAF → FCF → AC → TAC 的演进脉络。
  - **五大核心原语**（业界最完备的理论与工程框架）：
    1. **Request Boundaries（请求边界）**：连接池借出与归还明确界定重放单元。
    2. **Transaction Guard & LTXID（逻辑事务 ID）**：持久化提交状态，彻底解决“超时未知提交结果”导致的重复扣款/脏写难题。
    3. **Mutable Values 与 `KEEP` 机制**：对 `SYSDATE`、`SYSTIMESTAMP`、`SYS_GUID`、Sequence 等非确定性函数，在重放时保持与首次执行完全一致的返回值。
    4. **Recoverable vs Non-Recoverable Errors**：严格界定可重放的系统级错误与不可重放的业务逻辑错误。
    5. **Side Effects（外部副作用）的诚实边界**：明确指出发送邮件、调用外部 HTTP/RPC 等外部副作用无法被数据库重放掩盖。
- **5.2 云厂商的“无感切换”现状与实战破局**
  - **AWS**：Aurora **Zero-Downtime Patching (ZDP)**（官方明确标注 *best-effort*，遇到活跃事务、临时表、锁或 Prepared Statements 即降级放弃）与 RDS Proxy 的 **Session Pinning（会话钉死）** 限制。
  - **阿里云 PolarDB 与 A3 二次重构的工程启示**：
    - 拆解 PolarProxy 的连接保持、事务拆分、Safe Point 寻找与无感秒切实践（结合参考文章分析其适用前提与边界）。
    - **呼应笔者亲历的二次架构演进**：
      - **去管控化统一路径**：用 Failover 统一 Switchover 与 Failover，消除管控面参与编排的复杂度与抖动，根治早期切换 Hang 住 50 秒的顽疾；
      - **事务断点续传的威力与天花板**：通过事务断点续传大幅拉升无感切换成功率，但该机制**强依赖底层的物理复制速度（日志同步与回放追平速率）**——在**高写入吞吐场景**下，备节点/新主来不及追平物理日志断点，切换依然会失败。
- **5.3 状态保持的五大技术高墙（为什么 Proxy 做不到 100%）**
  1. **活跃未提交事务（*In-flight Transactions*）与物理复制速度瓶颈**：即便引入事务断点续传，高写入负载下的物理复制延迟仍会导致断点无法在超时窗口内对齐而失败；
  2. 隐式会话状态（临时表、用户变量 `@var`、Prepared Statements、`LAST_INSERT_ID()`、会话级锁 `GET_LOCK`）；
  3. 非确定性函数与外部副作用；
  4. 切换瞬间海量并发连接的状态重建风暴；
  5. **复杂度反噬警示**：对比早期依赖管控协同导致 Hang 50 秒的教训与后期“去管控、统一路径”的演进，说明 Proxy 状态机必须保持极简克制。
- **5.4 与 Serverless 的爱恨纠葛**
  - **为什么 Serverless 倒逼连接保活复活？** 弹性扩缩容（*Scale-out / Scale-in*）是高频常态化事件，必须在不断开业务连接的前提下将流量与会话平滑迁移至新节点（参考 PolarDB Serverless SIGMOD '21、*ElasTraS / Zephyr / Albatross* 经典在线迁移论文）。
  - **天然的结构性矛盾**：长连接保活与 Serverless 的 **Scale-to-Zero（缩容到零）** 冲突（如 AWS Aurora Serverless v2 的 `max_connections` 随 ACU 动态变化，长连接池会直接卡死缩容）。

---

### 六、撕开“亚健康”的伪命题：盲切雪崩与端到端可观测性（约 1,500 字）
*核心参考：[gray-failure-and-observability.md](topics/gray-failure-and-observability.md)、[failure-detection-and-gray-failure.md](papers/failure-detection-and-gray-failure.md)*
- **6.1 “亚健康”为什么是个伪命题？**
  - 结合微软 HotOS '17 经典论文 ***Gray Failure***（提出 **Differential Observability 差异化可观测性**——应用视角的故障与监控视角的健康发生背离）、OSDI '18 ***Panorama***、FAST '18 ***Fail-Slow at Scale***、FAST '23 ***Perseus*** 以及 Oracle 的 **Brownout（棕断/降级故障）** 概念。
  - 工程真相：所谓“亚健康”，核心就是**观测性不足**。从表层现象（RT 飙升、连接堆积）到底层根因（慢 SQL、锁争用、脏页刷盘抖动、网卡软中断、分布式存储单盘慢 IO）的因果链极深；团队定位不清楚，便统统扣上“亚健康”的帽子，妄图用**“一招鲜”（触发主备切换）**包治百病。
- **6.2 盲目切换如何引爆稳态雪崩（Metastable Failures）？**
  - 引入 HotOS '21 / OSDI '22 ***Metastable Failures*** 理论：
  - **典型死亡螺旋**：当根因是业务流量突变、热点锁或共享存储抖动时，盲目切换到一个 **Buffer Pool 为空的新节点** → 缓存命中率归零、海量物理读打爆 I/O → 查询 RT 指数级恶化 → 业务端超时触发重试风暴 → 即使原触发因素消失，系统也被死死锁在雪崩态中无法自愈。
- **6.3 破局之道：用端到端可观测性取代“盲切”**
  - 打通“客户端/连接池 → Proxy → 数据库内核（等待事件/锁/BP/Redo） → OS → 虚拟化/网络/存储”的全链路诊断数据。
  - **定位越清晰，处置越精准**：区分哪些该限流/熔断、哪些该杀慢查询/解热点锁、哪些该踢出故障存储盘，而**主备切换只应是确认计算节点自身不可逆故障时的最后手段**。

---

### 七、结语与思辨：数据库究竟需要怎样的高可用？（约 1,200 字）
*核心参考：[author-notes.md](notes/author-notes.md)、[azure-sql.md](vendors/azure-sql.md)、[state-preservation-and-serverless.md](topics/state-preservation-and-serverless.md)*
- **7.1 笔者的三条工程铁律**
  1. **敬畏切换的代价与物理边界**：Switchover 必然伴随延迟抖动，即便用上了“事务断点续传”等极致手段，高写入下的物理复制瓶颈仍决定了 Failover 永远无法保证 100% 无感成功——**应用层的幂等设计与退避重试（Retry with Exponential Backoff & Jitter）永远是不可替代的最后防线**。
  2. **警惕 HA 自身的复杂度反噬**：高可用架构必须克制（如用 Failover 统一 Switchover、去掉对管控配合的强依赖），绝不能为了追逐最后 0.1% 的“无感体验”引入过度复杂的跨组件状态机与代码路径，把 HA 组件本身变成新的最大稳定性风险。
  3. **可观测性 > 自动化切换**：不存在一招解决所有问题的银弹；看得清、定位准，远比切得快更重要。
- **7.2 商业现实的无奈与坦诚沟通之道**
  - 现实困境：行业长期的营销宣传已经教育了客户（如游戏行业把“连接保活”视为标配），真出故障时再向客户科普技术边界，解释与信任成本极高。
  - **务实解法**：数据库研发团队一方面仍需把连接保活、无感切换等兜底能力做到工程极致；另一方面必须**把丑话说在前面**——向 Oracle（明确列出 AC 的 *Non-Recoverable Errors* 与 *Side Effects*）和 AWS（明确标注 ZDP 为 *best-effort*）看齐，诚实、清晰地划定“哪些场景能保、哪些场景一定不 OK”，与客户共建端到端的高可用，而不是兜售虚假的“100% 无感承诺”。

---

### 附录：数据库高可用落地与选型自查清单（Checklist）*(试加，成文时按节奏决定保留或精简)*
- **面向业务与架构侧（客户端与拓扑）**
  - [ ] 是否具备带指数退避与随机抖动（Exponential Backoff + Jitter）的瞬态错误重试机制？
  - [ ] 关键写接口是否具备业务层幂等键（防切换窗口未知提交状态导致的重复写入）？
  - [ ] 连接池是否配置了合理的连接最大存活时间（MaxLifetime）、空闲检测与断连快速摘除？
  - [ ] 是否避免在核心在线链路中重度依赖临时表、会话变量、`GET_LOCK` 等破坏无感切换的强会话状态？
  - [ ] 读写分离架构下，是否评估过“从升主”瞬间的缓存冷启动与流量回流主库容量？
- **面向数据库平台与运维侧（内核、Proxy 与管控）**
  - [ ] Switchover 流程是否实现了优雅排空（*Graceful Draining*）与可控的 *Drain Timeout*？
  - [ ] 故障探测是否覆盖真实数据面路径，且具备可靠的 Fencing 机制防脑裂？
  - [ ] 面对“慢/卡顿”告警，是否具备穿透 Proxy、内核等待事件、OS 与底层存储的端到端诊断手段，而非一律盲目触发 Failover？
  - [ ] 是否定期演练 Failover 与冷 Buffer Pool 场景下的降级预案？
  - [ ] 是否已向业务方/客户以书面文档明确声明连接保活与无感切换的**不支持边界**？
