# Oracle 数据库高可用体系（MAA & Application Continuity 深度指南）

> **本文档权重说明**：在所有数据库厂商中，Oracle 对高可用切换、故障感知、事务幂等与业务连续性的思考最为系统、边界定义最为严密。Oracle 之所以能把容灾做到业界极致，核心在于其**掌控了从客户端驱动（OCI/JDBC/ODP.NET）、连接池（UCP/WebLogic）、事件通知通道（ONS/FAN）到数据库内核（Transaction Guard/ADG/RAC）的全栈闭环**。本文的诸多核心概念与标准术语（如 *Drain Timeout*、*Request Boundaries*、*Transaction Guard*、*Mutable Values*、*Brownout*、*Recoverable Errors*）均可直接引入《数据库需要怎样的高可用》作为全篇的专业话语体系。

---

## 1. Oracle MAA（Maximum Availability Architecture）全栈协同全景

与云厂商通常只能在“Proxy 之后”做文章不同，Oracle 将高可用拆解为**五大协同层**：

```text
[应用层 / 连接池 (UCP / WebLogic / OCI / ODP.NET)]
        ▲                                    │
        │ 1. ONS 实时推送 FAN 拓扑/故障事件     │ 2. AC/TAC 驱动记录请求上下文
        │    (瞬间打断 TCP 死等)               │    并在切换后查 LTXID + 透明重放
        │                                    ▼
[Oracle Clusterware / Data Guard Broker (FSFO Observer 仲裁)]
        │                                    │
        │ 3. Planned Maintenance 优雅排水     │ 4. Active Data Guard (SYNC/ASYNC)
        │    (Drain Timeout)                 │    + Transaction Guard (LTXID 持久化)
        ▼                                    ▼
[Primary DB] ══════════════════════════▶ [Physical Standby DB]
```

---

## 2. 核心王牌：Application Continuity (AC) 与 Transparent Application Continuity (TAC)

Oracle 的 **Application Continuity (AC)** 与 **Transparent Application Continuity (TAC)** 是目前工业界对“如何在数据库断连后实现业务无感（Masking Outages）”最彻底、最严谨的工程实现。

### 2.1 它解决什么问题？
当发生计划内维护（Planned Maintenance）或计划外宕机（Unplanned Outage）时，不仅重建数据库连接，还**在客户端驱动层将中断的在途数据库请求（包括读查询与未提交的写事务）安全、透明地重放（Replay）到新主库**，让终端用户只感受到一次短暂的延迟（Delayed Execution），而不是报错或数据不一致。

### 2.2 五大核心技术支柱（深度拆解）

#### (1) Request Boundaries（请求边界）
- **痛点**：绝不可能从连接建立之初把整个会话历史上执行过的所有 SQL 都重放一遍（既低效又有副作用）。因此必须界定一个“逻辑工作单元（Request）”的起止点。
- **AC（显式边界）**：依赖 Oracle 连接池（UCP、WebLogic、ODP.NET、OCI Session Pool）在 `borrow/checkout`（借出连接）和 `return/checkin`（归还连接）时自动标记请求边界。
- **TAC（隐式边界，19c/23ai 演进）**：不再强求应用使用特定连接池 API，驱动与服务端协同持续追踪会话状态。只要检测到**当前无活跃事务、游标已关闭/缓存、会话状态干净（Pristine）**，TAC 就会自动隐式打下一个安全检查点作为新的重放起点。

#### (2) Transaction Guard 与 LTXID（逻辑事务 ID）—— 解决“幽灵提交”
- **痛点**：客户端发出 `COMMIT` 后网络突然断了，客户端不知道数据库到底提交成功了没有。盲目重试会造成重复扣款，不重试则会丢单。
- **机制**：
  - 数据库为每个请求/事务分配全局唯一的 **LTXID (Logical Transaction ID)** 并随会话追踪、持久化在数据库内部；
  - 发生故障切换后，AC/TAC 驱动先通过 **Transaction Guard** API 向新主库查询该 LTXID 的最终状态（*Committed / Rolled Back / Unknown*）；
  - **At-Most-Once（至多一次）保证**：若确认已提交，则直接向应用返回成功，绝不重复执行；若确认未提交，才安全发起重放。

#### (3) Mutable Values（可变函数值锁定）
- **痛点**：如果一条 SQL 里包含 `SYSDATE`、`SYSTIMESTAMP`、`SYS_GUID()` 或 `SEQUENCE.NEXTVAL`，在原节点执行一半失败、切换到新节点重放时，这些函数会返回**新值**，导致业务逻辑错乱（例如订单号或时间戳变化）。
- **机制**：AC/TAC 在首次执行时拦截并记录这些可变函数的原始返回值；重放时强制数据库复用原始记录值（SQL 层可变函数自动支持，PL/SQL 或 Sequence 可通过 `GRANT KEEP` 显式授权锁定）。

#### (4) Drain & Drain Timeout（计划内维护的优雅排水）
- **核心理念**：Oracle 将**计划内维护（Switchover / 补丁 / 迁移）**与**计划外宕机（Failover）**严格区分——**计划内操作优先用“优雅排水（Drain）”而非“硬切 + 重放”**！
- **流程**：
  1. 维护开始前，通过 FAN 通知连接池停止向待维护节点分发新请求；
  2. 已在执行中的请求继续跑完，完成后连接被平滑迁走；
  3. **Drain Timeout** 设定严格的时间上限（防止个别长事务无限期卡死维护窗口）；超时后若仍有活跃请求，再交由 TAC 兜底重放或受控中断。

#### (5) 严密的错误分类与不可重放边界（诚实定义极限）
Oracle 从不吹嘘 AC/TAC 可以 100% 解决所有问题，而是明确划分了边界：
- **Recoverable Errors（可恢复错误）**：实例崩溃、节点驱逐、网络闪断、计划内服务迁移、FAN Down 事件 —— **触发重放**。
- **Non-Recoverable Errors（不可恢复错误）**：SQL 语法错（`ORA-00933`）、非空约束（`ORA-01400`）、主键冲突（`ORA-00001`）等应用逻辑错误 —— **绝不重放，直接抛给应用**。
- **External Side Effects（外部副作用限制）**：如果数据库调用触发了外部动作（如发邮件、写 OS 文件、通过 `UTL_HTTP` 调外部 REST API），盲目重放会导致重复发邮件或重复扣费。因此含外部副作用的操作必须隔离在重放边界之外，或交由 TAC 自动识别并禁用重放。

---

## 3. 故障探测与通知：FAN / ONS 与 Brownout（灰故障）应对

### 3.1 FAN（Fast Application Notification）、ONS 与 Exadata 硬件级探测（IFD）
- **明确区分“通知侧”与“探测侧”**：
  - **FAN / ONS 本身是纯软件事件通知机制**（不强制依赖专用硬件，普通 x86 服务器也可用）：一旦集群确认节点宕机，Clusterware 通过 **ONS** 向客户端驱动与连接池**带外主动广播 FAN 事件**（`INSTANCE DOWN` / `SERVICE DOWN`），让客户端**毫秒级打断僵尸 TCP 连接**，绕过客户端侧漫长的 TCP Keepalive 死等；
  - **但“探测节点是否真的断电”在普通硬件上依然受限于软件心跳**：在通用服务器上，Oracle Clusterware (`ocssd`) 依赖网络心跳 + Voting Disk 磁盘心跳，为了防止 OS 抖动/CPU 抢占误判，默认 `misscount` 仍需 **30 秒**左右才能确认驱逐并发出 FAN；
  - **真正做到亚秒级感知断电靠的是硬件——Exadata Instant Failure Detection (IFD)**：在 Exadata（X8M 及以上）一体机上，Oracle 利用 **InfiniBand / RoCE 的 RDMA 硬件能力**，通过多条冗余 HCA 路径（通常 4 条并发路径）直接向目标节点发起**绕过远端 OS 与 CPU 的硬件级 RDMA Read**。若所有冗余 RDMA 路径同时无响应，即可在**亚秒级**确认为硬宕机，直接跳过 30 秒软件心跳等待，瞬间驱逐节点并触发 FAN 通知客户端。

### 3.2 Brownout（灰故障/性能退化）处理
- Oracle 在 MAA 体系中专门使用 **Brownout** 一词描述“节点未完全宕机、但性能严重退化/高延迟/偶发丢包”的状态（即业界俗称的“亚健康”）；
- Oracle 结合 **Runtime Connection Load Balancing (RLB)** 与 FAN 负载建议事件（Load Advisory），在检测到节点出现 Brownout 时，引导连接池将新请求动态倾斜到健康节点，而非直接粗暴触发全量硬切。

---

## 4. 底层复制与自动切换：Active Data Guard (ADG) 与 FSFO

- **Active Data Guard (ADG)**：物理 Redo 日志实时传输与备库只读打开（Real-Time Apply），提供三种保护模式：
  - *Maximum Protection*（强同步 RPO=0，备库全挂则主库停写）；
  - *Maximum Availability*（默认强同步，备库异常时自动降级异步保主库可用）；
  - *Maximum Performance*（异步传输，主库零额外延迟）。
- **Fast-Start Failover (FSFO) & Observer**：
  - 独立部署的轻量化仲裁进程 **Observer** 监控主备状态；
  - 只有 Observer 与备库同时确认主库失联超过 `FastStartFailoverThreshold` 才触发自动 Failover；
  - **Reinstate（自动回切/重同步）**：原主库恢复后自动校验状态并作为新备库重新加入，避免双主脑裂。

---

## 5. 连接容灾演进对比：TAF → FCF → AC / TAC

| 演进代际 | 技术名称 | 依赖组件 | 能力边界 |
| :--- | :--- | :--- | :--- |
| **第一代** | **TAF** (Transparent Application Failover) | OCI 驱动（不支持标准 JDBC Thin） | 自动重建连接；仅支持恢复纯 `SELECT` 游标，**写事务直接报错回滚** |
| **第二代** | **FCF** (Fast Connection Failover) | UCP / WebLogic + FAN/ONS | 借助 FAN 秒级踢掉死连接、切流新主、支持计划内 Drain；**不重放活跃事务** |
| **第三代** | **AC / TAC** (Application Continuity / Transparent AC) | 驱动层 + Transaction Guard + FAN/ONS | 支持隐式/显式请求边界、LTXID 幂等校验、可变值锁定、**透明重放在途读写事务** |

---

## 6. 可直接引入文章的 Oracle 专业术语词典

在撰写《数据库需要怎样的高可用》时，借用 Oracle 经过几十年沉淀的标准术语，能极大提升文章的专业度与精准度：

| 英文术语 | 中文译法 | 精准含义与文章用法 |
| :--- | :--- | :--- |
| **Planned Maintenance vs. Unplanned Outage** | 计划内维护 vs 计划外宕机 | 严格区分 Switchover 与 Failover 的前提：前者可优雅排水，后者是突发容灾 |
| **Graceful Draining / Drain Timeout** | 优雅排水 / 排水超时 | Switchover 的正确姿势——先停新流量、等在途请求自然结束，而非一上来就强杀连接 |
| **Request Boundary** | 请求边界 | 状态保持与事务重放的最小安全单元，决定“从哪开始重放才不会错” |
| **Transaction Guard / LTXID** | 事务守卫 / 逻辑事务 ID | 解决 Failover 瞬间“幽灵提交（不知成败）”的核心机制，保障 At-Most-Once |
| **Mutable Values** | 可变函数值 | `SYSDATE` / `UUID` / 自增序列等，重放时若不锁定原始值会导致数据静默错乱 |
| **Recoverable vs. Non-Recoverable Error** | 可恢复错误 vs 不可恢复错误 | 区分基础设施故障与业务自身报错，避免把逻辑错误当故障反复重试 |
| **Side Effects** | 外部副作用 | 解释为什么“连接保活/事务续传”永远无法 100% 透明的铁律 |
| **Brownout** | 灰故障 / 局部性能退化 | 比“亚健康”更精准的工程术语，指节点未宕机但响应变慢/局部丢包 |
| **FAN (Fast Application Notification)** | 快速应用通知 | 带外事件主动推送，打破 TCP Keepalive 被动死等的教科书范例 |
| **Reinstate** | 自动重同步/回纳 | 旧主恢复后自动作为新备重新加入集群，彻底消除脑裂与人工重建成本 |

---

## 7. 核心参考白皮书清单（Oracle MAA 官方系列）

1. **Oracle Whitepaper**: *Application Continuity for the Oracle Database*（核心必读：AC/TAC、Request Boundaries、Transaction Guard、Mutable Values、Side Effects）
2. **Oracle Whitepaper**: *Client Failover Best Practices for Highly Available Oracle Databases*（FAN/ONS、TNS `RETRY_COUNT`/`CONNECT_TIMEOUT`、Drain Timeout、Brownout 处理）
3. **Oracle Whitepaper**: *Role Transition Best Practices: Data Guard and Active Data Guard*（Switchover vs Failover、FSFO Observer、`FastStartFailoverThreshold` 调优）
4. **Oracle Whitepaper**: *Oracle Active Data Guard — High Availability and Disaster Recovery*
