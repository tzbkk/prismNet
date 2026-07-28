# 04 — 必读参考资料清单

> 按优先级排序。Tier S 必须在写代码前精读，Tier A 在 v0 实现期间读，Tier B 在 v1 设计时读。

## Tier S — 必读（v0 实现前）

### 1. **Merraria** ⭐⭐⭐⭐⭐
- **仓库**：https://github.com/calimero-network/merraria
- **类型**：2D Terraria 式多人沙盒，CRDT tile 状态
- **数据模型**：400×200 tile，`UnorderedMap<"x,y", {t, updatedAt}>` 每 tile LWW
- **必读原因**：你的项目的**最直接原型**。Merraria + 政区 = 你 v0 目标
- **要学**：seed+diff 优化、2D flood-fill 光照、库存系统、CRDT tile 实现细节

### 2. **Mero-Blocks** ⭐⭐⭐⭐⭐
- **仓库**：https://github.com/calimero-network/mero-blocks
- **类型**：3D voxel 多人沙盒，无游戏服务器
- **数据模型**：128×64×128 voxel，seed + override diff
- **必读原因**：Merraria 的 3D 版，对比学习 seed+diff 优化
- **要学**：UnorderedMap 实现细节、room clock 解决 skew、加入只花 2 次查询的实现

### 3. **Territory Wars** ⭐⭐⭐⭐⭐
- **仓库**：https://github.com/balegas/territory-wars
- **类型**：多人领地游戏，Yjs Y.Map
- **数据模型**：512×512 = **262,144 cell** Yjs Y.Map + 每 cell LWW
- **必读原因**：**大规模 cell-CRDT 实战验证**
- **要学**：territory fill algorithm、awareness streams for presence、性能数据

### 4. **The Powder Toy (TPT) Lua API** ⭐⭐⭐⭐⭐
- **文档**：https://powdertoy.co.uk/Wiki/W/Lua_API:Elements.html
- **属性文档**：https://powdertoy.co.uk/Wiki/W/Element_Properties.html
- **仓库**：https://github.com/The-Powder-Toy/The-Powder-Toy
- **类型**：2D 物理沙盒 + 自定义元素
- **必读原因**：自定义元素系统的**黄金标准**设计
- **要学**：`elements.allocate()` API、property system（`PROP_CONDUCTS` 等）、`Update` callback 模式、玩家如何 author 新元素

### 5. **Figma Multiplayer Architecture** ⭐⭐⭐⭐⭐
- **博客**：https://www.figma.com/blog/how-figmas-multiplayer-technology-works/
- **类型**：协作画布的多玩家架构
- **必读原因**：成熟的实时协作思想
- **要学**：属性级 LWW（`Map<ObjectID, Map<Property, Value>>`）、fractional indexing for z-order、presence 与 durable state 分离

---

## Tier A — v0 实现期间读

### 6. **CivMC Plugin 源码** ⭐⭐⭐⭐
- **组织**：https://github.com/civmc
- **关键仓库**：
  - `CivMC/Citadel`：方块加固（阻挡放置/破坏）
  - `CivMC/Bastion`：区域保护
  - `CivMC/NameLayer`：组管理与权限层
  - `CivMC/JukeAlert`：监控
  - `CivMC/ExilePearl`：玩家监禁
- **必读原因**：玩家治理**最深的实现**
- **要学**：plugin 协作模式（虽然我们要做成 game feature 而非 plugin）、事件拦截 → 权限检查流程

### 7. **Discord 权限系统** ⭐⭐⭐⭐
- **文档**：https://docs.discord.com/developers/topics/permissions
- **类型**：角色级联权限
- **必读原因**：权限模型参考
- **要学**：base → role → channel → member 的级联、Allow/Deny/Neutral、audit log、role hierarchy（防政变）

### 8. **Wurm Online 权限继承** ⭐⭐⭐⭐
- **文档**：https://www.wurmpedia.com/index.php/Permissions
- **类型**：50+ 权限类型精细化
- **必读原因**：避免漏掉边界情况
- **要学**：动物管理、NPC guards、branding、per-item 权限覆盖

### 9. **OpenSimulator Hypergrid Protocol** ⭐⭐⭐
- **规范**：http://opensimulator.org/wiki/Hypergrid_Protocol
- **实现细节**：http://opensimulator.org/wiki/Hypergrid_Implementation
- **参考指南**：https://ics.uci.edu/~lopes/opensim/HypergridReferenceGuide.html
- **必读原因**：联邦协议的成熟设计参考
- **要学**：Gatekeeper、User Agent VerifyAgent、HGAssetBroker、suitcase inventory

### 10. **Matrix Server-Server API** ⭐⭐⭐
- **规范**：https://spec.matrix.org/v1.19/server-server-api/
- **Room 版本**：https://spec.matrix.org/v1.19/rooms/v3/
- **必读原因**：现代联邦协议范本
- **要学**：PDU/EDU 区分、签名机制、DAG 状态解决算法、backfill API

### 11. **Sandspiel** ⭐⭐⭐
- **博客**：https://maxbittker.com/making-sandspiel/
- **仓库**：https://github.com/MaxBittker/sandspiel
- **类型**：web 落沙，Rust/WASM
- **必读原因**：元素 authoring ergonomics
- **要学**：每元素 `update()` 函数 + SandApi 邻居访问、WASM 性能

---

## Tier B — v1/v2 设计时读

### 12. **HLA / DIS 军用仿真标准** ⭐⭐⭐
- **DIS Tutorial**：https://github.com/open-dis/DISTutorial
- **HLA 概览**：https://en.wikipedia.org/wiki/High_level_architecture_(simulation)
- **类型**：跨机构联合仿真
- **必读原因**：联邦空间协议的几十年的经验
- **要学**：DDM 过滤、time management、RPR-FOM

### 13. **Voronoi 论文** ⭐⭐⭐
- **VAST (Hu & Liao, 2004)**：https://dl.acm.org/doi/10.1145/1326257.1326266
- **Kiwano (Inria)**：https://inria.hal.science/hal-01079507/document
- **类型**：P2P 空间分区
- **必读原因**：动态分区算法
- **要学**：Voronoi 邻居发现、dynamic zone reshaping

### 14. **Geo-CRDT** ⭐⭐⭐
- **仓库**：https://github.com/njleonzhang/Geo-CRDT
- **论文**：https://www.mdpi.com/2220-9964/14/12/468
- **类型**：几何感知 CRDT
- **必读原因**：空间约束 + CRDT 结合
- **要学**：topological anomaly detection、geometric vector clocks

### 15. **Elinor Ostrom — Governing the Commons** ⭐⭐⭐
- **类型**：诺贝尔奖工作，共有资源治理 8 设计原则
- **必读原因**：联邦运营方共管的理论框架
- **要学**：clear boundaries、collective choice、graduated sanctions、nested enterprises

### 16. **Marathon (P2P 引擎)** ⭐⭐
- **仓库**：https://github.com/sunbeamdotpt/marathon
- **CRFC 文档**：https://github.com/r3t-studios/marathon/blob/HEAD/crates/libmarathon/docs/rfcs/0001-crdt-gossip-sync.md
- **类型**：Rust + Bevy + QUIC + gossip
- **必读原因**：网络层参考

### 17. **HyperToken** ⭐⭐
- **仓库**：https://github.com/flammafex/hypertoken
- **类型**：整个状态是 CRDT 的引擎
- **必读原因**：架构思想参考

### 18. **tldraw 协作架构** ⭐⭐
- **文档**：https://tldraw.dev/docs/sync
- **架构**：https://deepwiki.com/tldraw/tldraw/4.1-collaboration-architecture
- **类型**：协作画布
- **必读原因**：record-based sync + diff 优化

---

## 论文/理论参考（按需读）

| 资料 | 主题 |
|---|---|
| Shapiro et al. 2011 — **A comprehensive study of CRDTs** | CRDT 数学基础 |
| Glenn Fiedler — **Gaffer On Games** 系列 | 状态同步、AOI、网络物理 |
| Quake 3 / Source Engine networking docs | 客户端预测 + 服务端协调 |
| **NPSNET Area of Interest Manager** (1990s) | 六边形 cell + multicast AOI |

---

## 工具/库直接采用清单

| 库 | 用途 | 仓库 |
|---|---|---|
| **Y-CRDT (y-crdt)** | CRDT 核心（Rust） | https://github.com/y-crdt/y-crdt |
| **Automerge** | 备选 CRDT | https://github.com/automerge/automerge |
| **GameNetworkingSockets** | UDP 传输（Valve） | https://github.com/ValveSoftware/GameNetworkingSockets |
| **ENet** | 简单 UDP 备选 | https://github.com/lsalzman/enet |
| **sol2** | Lua C++ binding | https://github.com/ThePhD/sol2 |
| **OpenSSL** | 加密（继承 pacPrism） | apt |
| **nlohmann-json** | JSON（继承） | apt |
| **Boost.Beast** | HTTP/WebSocket（继承） | apt |
