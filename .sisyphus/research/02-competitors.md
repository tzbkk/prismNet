# 02 — 竞品全景与市场定位

## 4 层"去中心化"严格分类（避免概念混淆）

历史调研最大教训：**"Web3"≠"联邦"**。必须严格区分：

| 模型 | 控制 | 例子 | 跨运营方互动？ | indie 可起节点？ |
|---|---|---|---|---|
| **M1: 中心化单运营** | 一家公司 | Fortnite / Minecraft Realms / Roblox / VRChat / Second Life | ❌ | ❌ |
| **M2: 中心化多 shard** | 一家公司多世界 | Runescape / FFXIV / EVE Online / Albion | ❌ | ❌ |
| **M3: 区块链背书单运营** | 游戏逻辑=单公司，资产=公链 | Pixels / Decentraland / Sandbox / Voxels | ❌ | ❌ |
| **M4: 真联邦多运营** | 多运营方协议互联 | OpenSim Hypergrid / Matrix 游戏 / Mastodon / InterMUD I3 | ✅ | ✅ |

**Pixels 不是联邦**（撤回之前归类）——Pixels Inc. 单运营，仅资产在 Ronin 链。

## 完整竞品矩阵（按 7 个特性维度）

| 项目 | 2D cell | 沙盒 | CRDT | 政区 | 规章 | 联邦 | 共管 | 自定义元素 | 开源 |
|---|---|---|---|---|---|---|---|---|---|
| **Merraria** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Mero-Blocks** | ❌(3D) | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Territory Wars** | ✅(grid) | 部分 | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **The Powder Toy** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅(Lua) | ✅ |
| **Noita** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌(mod) | ❌ |
| **Sandspiel** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅(Rust) | ✅ |
| **CivMC** | ❌ | ✅ | ❌ | ✅ | ✅(plugin) | ❌ | ❌ | ❌ | ✅(plugin) |
| **Wurm Online** | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **EVE Online** | ❌ | 部分 | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Foxhole** | ❌ | 部分 | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **OpenSim Hypergrid** | ❌ | 部分 | ❌ | ❌ | ❌ | ✅(portal) | ❌ | ❌ | ✅ |
| **Matrix** | ❌ | ❌ | 部分 | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| **Mastodon** | ❌ | ❌ | 部分 | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| **本项目** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**市场空缺确认**：**所有 9 列打勾的项目不存在**。本项目占据该交集。

## 分领域竞品深度

### 2D cell 沙盒（按"自定义元素 + 多人"排序）

| 项目 | 元素系统 | 多人 | 借鉴价值 |
|---|---|---|---|
| **The Powder Toy** | Lua 完全可脚本 | TPTMP（Lua 脚本，20 人房） | ⭐⭐⭐⭐⭐ Lua API 设计 |
| **Noita** | XML 限定 modding | Entangled Worlds mod（Rust proxy） | ⭐⭐⭐ 商业成功案例 |
| **Sandspiel** | Rust/WASM update fn | ❌ | ⭐⭐⭐ 元素 authoring ergonomics |
| **Pyxis Engine** | JSON 定义 + C++ | Steamworks P2P | ⭐⭐⭐ JSON 加载模式 |
| **Cortex Command** | INI 定义 | 4 人原生 | ⭐⭐ 物品系统 |
| **Sand:box / Sandtrix** | 硬编码 | ❌ | ⭐ 移动端参考 |

### CRDT 游戏（按相关度）

| 项目 | 类型 | 数据模型 | 借鉴价值 |
|---|---|---|---|
| **Merraria** | 2D Terraria 式 | `UnorderedMap<"x,y",{t,updatedAt}>` LWW | ⭐⭐⭐⭐⭐ 直接原型 |
| **Mero-Blocks** | 3D voxel | `UnorderedMap<"x,y,z",{b,updatedAt}>` + seed+diff | ⭐⭐⭐⭐ 优化模式 |
| **Territory Wars** | 网格领地 | 512×512 Yjs Y.Map + LWW | ⭐⭐⭐⭐ 大规模验证 |
| **HyperToken** | 引擎 | Automerge + Token/Stack/Space CRDT | ⭐⭐⭐ 架构思想 |
| **Marathon** | P2P 引擎 | Bevy + QUIC + gossip + SQLite | ⭐⭐⭐ 网络层参考 |
| **FlowSync** | 同步引擎 | Socket.io + CRDT + Redis | ⭐⭐ 后端模式 |

### 玩家治理 MMO（按治理深度）

| 项目 | 声明机制 | 规章能力 | 执行模型 | 借鉴价值 |
|---|---|---|---|---|
| **CivMC** | Reddit 帖子（非约束）+ 基础设施 | 阻挡/区域/聊天/监禁 | 5 个 plugin 协作（NameLayer/Citadel/Bastion/JukeAlert/ExilePearl） | ⭐⭐⭐⭐⭐ 最深 |
| **EVE Equinox** | SovHub + Orbital Skyhooks | 税/升级/资源路由 | 服务端状态机 + Power/Workforce/Reagents | ⭐⭐⭐⭐ 大规模案例 |
| **Wurm Online** | Deed stake 购买 | 50+ 权限类型 | 每物品权限继承 | ⭐⭐⭐⭐ 权限精细化 |
| **Foxhole** | Town Hall 占领 | 出生点/科技树 | Garrison Size + decay | ⭐⭐⭐ 后勤模式 |
| **Mortal Online 2** | Claiming Stone | 税/建筑 | Supply line 验证 | ⭐⭐ 失败教训 |
| **Discord（非游戏）** | Server 创建 | 60+ 权限 | 角色级联 + audit log | ⭐⭐⭐⭐ 权限模型参考 |

### 联邦平台（按真联邦程度）

| 项目 | 联邦模型 | 真无缝？ | 借鉴价值 |
|---|---|---|---|
| **OpenSimulator Hypergrid** | 传送门 | ❌（portal） | ⭐⭐⭐⭐ 协议设计参考 |
| **JanusXR** | 网页 portal | ❌ | ⭐⭐⭐ 现代化联邦 |
| **InterMUD I3** | 多路由网络 | N/A（纯文字） | ⭐⭐⭐ 30 年验证 |
| **Matrix** | DAG + 签名 | N/A | ⭐⭐⭐⭐ 联邦协议范本 |
| **Mastodon/ActivityPub** | 服务端联邦 | N/A | ⭐⭐⭐ 信任模型 |

## 真正的"市场空缺"清单

把已验证零件拿掉，本项目**真正独创**的部分：

1. **跨运营方联邦 + CRDT 共管**（Territory Wars/Mero-Blocks 都是单运营方）
2. **运行时玩家自定义元素 + 跨服同步**（TPT 是离线 modding）
3. **政区/规章作为 game feature**（CivMC 靠 plugin 拦事件）
4. **跨服法规冲突仲裁**（Ostrom 理论 + CRDT 实践结合）

这 4 点是项目的真正护城河。

## 历史失败案例（避免重蹈）

| 项目 | 死因 | 教训 |
|---|---|---|
| **Dual Universe**（2025-08 关服） | 单 shard voxel MMO 经济撑不住 | 不要做 3D 单 shard |
| **Starbase**（僵尸开发） | 物理沙盒 MMO 复杂度爆表 | 不要做完全可破坏物理 |
| **High Fidelity**（2019 关） | VR 硬件没普及 + 世界太空 | 不要等硬件 |
| **Neos VR**（2025 云关停） | 中心化云依赖 | 必须自托管一等公民 |
| **Cable Beach**（Linden Lab 2009 弃） | 复杂度无价值 | 用现成协议（Hypergrid）够用 |
| **Aurora Sim IWC**（2014 死） | 自造协议反标准 | 不要分叉标准 |
| **Hathora**（2026-05 关） | 商业托管不可持续 | indie 拒绝商业托管 |
| **Crowfall / Camelot Unchained** | 长期开发地狱 | 不要做 13 年才发布的项目 |
