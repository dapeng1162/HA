# Microsoft Azure SQL 数据库高可用体系（General Purpose / Business Critical / Hyperscale & Gateway 架构）

> 对应文章要点：云数据库多档 HA 架构设计、**Gateway Proxy vs Redirect 连接策略（极具价值的 Proxy 边界案例）**、微软对**客户端瞬态重试（Transient Fault Handling）**的坦诚要求，以及 Socrates (Hyperscale) 存算分离架构。

---

## 1. 三档服务层级的高可用架构全景

Azure SQL Database（以及 Managed Instance）按成本与 SLA 提供了三种截然不同的底层 HA 架构：

| 维度 | General Purpose (GP，通用型) | Business Critical (BC，业务关键型) | Hyperscale (HS，超大规模 / Socrates) |
| :--- | :--- | :--- | :--- |
| **存储架构** | 远程 Azure Premium Storage（网络挂载） | 本地高速 NVMe SSD（与计算耦合） | 四层彻底存算分离：计算节点 + 独立日志服务（Log Service）+ 页缓存服务（Page Servers）+ Azure Blob 存储 |
| **HA 复制模型** | **无热备计算节点**：单无状态计算节点 + 远程多副本存储。故障时在别处拉起新计算节点并挂载存储（类似无热备的 K8s Pod 重建） | **Always On 可用性组（AG）**：1 主 + 最多 3 个同步本地副本，内建强一致复制 | 计算节点与存储解耦，支持配置 1~4 个 **HA 热备计算节点** + 最多 30 个独立命名只读副本（Named Replicas） |
| **切换速度 (RTO)** | 较慢（需拉起新进程并挂盘，通常 30~60s+） | 极快（Always On 同步热备秒级接管，通常 < 15s） | 极快（配置 HA 副本时秒级切换，且存储层页缓存常驻 Page Servers，大幅缓解冷启动） |
| **读写分离** | 默认不支持 | 内建 1 个免费只读副本（`ApplicationIntent=ReadOnly`） | 原生支持大规模只读横向扩展 |
| **区域冗余（Zone-Redundant）** | 支持（跨 AZ 存储 + 跨 AZ 重拉计算） | 支持（Always On 副本跨 3 AZ 部署） | 支持（跨 AZ 计算与 Page Servers） |

---

## 2. 核心亮点：Azure SQL Gateway 的 `Proxy` vs `Redirect` 连接策略

> **与作者 Note #2（云厂商不动客户端生态、Proxy 边界局限）高度呼应！**

所有发往 Azure SQL 逻辑服务器（`*.database.windows.net:1433`）的连接，都要经过全球分布式前端组件 **Azure SQL Gateway**（负责 TDS 协议握手、鉴权与防火墙检查）。之后 Azure 提供两种截然不同的连接路由策略：

### 2.1 `Proxy` 模式（Gateway 留在数据链路上）
- **路径**：`Client ──▶ Azure SQL Gateway (Proxy) ──▶ DB Node`
- **优缺点**：
  - 优点：防火墙配置简单（只需放行 1433 端口），后端数据库节点 IP 变化对客户端隐藏；
  - 缺点：**增加一跳网络延迟与吞吐瓶颈**，且 Gateway 自身成为数据面链路上的潜在抖动源。
- **Failover 表现**：后端主节点切换时，Gateway 内部路由表更新，但**客户端现有连接依然可能收到瞬态错误（如 Error `40613`: Database is opening / connection routing）或断连**，并非完全无感。

### 2.2 `Redirect` 模式（生产环境官方默认推荐）
- **路径**：
  1. 首次建连：`Client ──▶ Azure SQL Gateway:1433`（鉴权）；
  2. Gateway 返回**后端真实 DB 节点的内部 IP 与端口（11000~11999）**；
  3. 后续所有查询：`Client ──▶ DB Node`（**彻底绕过 Proxy 直连数据库**）。
- **Failover 表现**：
  1. 后端主节点切换后，客户端直连的旧节点断开或超时；
  2. 客户端驱动捕获错误，重新连回 Gateway（1433 端口）；
  3. Gateway 识别出新主节点，下发新的 Redirect 地址，客户端重建直连。
- **架构启示**：微软在生产环境默认推荐绕过 Proxy 的 `Redirect` 模式，本质上是在**“去掉 Proxy 额外延迟与单点复杂度”**与**“客户端感知拓扑变化”**之间做出了务实权衡——因为微软同时掌控了 `.NET SqlClient` / ODBC / JDBC 等官方驱动（支持 TDS 7.4+ Redirect 协议）。

---

## 3. 微软的坦诚哲学：把 Transient Fault Handling（瞬态故障重试）作为云数据库第一定律

与部分国内云厂商过度营销“连接永不断、完全无感”不同，Azure SQL 官方文档在架构设计指南中**极其坦诚且强硬地明确了责任边界**：
- **明确告知客户云上闪断是常态**：在多租户云环境下，负载均衡、OS 补丁、负载均衡重排、硬件切换、Failover 必然产生短暂的瞬态错误（Transient Errors，如 `40613`、`40197`、`40501`、`49918` 等）；
- **官方强制要求应用侧实现重试逻辑（Retry Logic）**：推荐在驱动/ORM 层开启内置重试（如 `Microsoft.Data.SqlClient` 可配置重试策略、Entity Framework Core `EnableRetryOnFailure()`），采用指数退避（Exponential Backoff）+ 随机抖动（Jitter）；
- **对应作者 Note #11a & #12**：Azure SQL 是“事前诚实沟通边界、不神话服务端保活、坚持应用侧重试不可或缺”的典型工业界范例。

---

## 4. 核心参考白皮书与论文清单

1. **Microsoft Learn**: *High availability for Azure SQL Database and Azure SQL Managed Instance*
2. **Microsoft Learn**: *Azure SQL Database connectivity architecture (Proxy vs. Redirect)*
3. **Microsoft Learn**: *Troubleshoot transient connection errors in Azure SQL Database (Transient Fault Handling)*
4. **SIGMOD 2019 论文**: *Socrates: The New SQL Server in the Cloud*（详见 [papers/cloud-native-ha-and-migration.md](../papers/cloud-native-ha-and-migration.md)）
