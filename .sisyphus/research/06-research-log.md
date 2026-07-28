# 06 — 调研日志（时序记录）

> 本文件按时间顺序记录每轮调研的主题、关键结论、撤回/修正。
> 用于未来 sessions 理解"为什么这样决定"以及避免重复研究。

---

## 调研轮次总览

| # | 时间 | 任务 ID | 主题 | 时长 |
|---|---|---|---|---|
| 1 | T1 | bg_92202f00 | 去中心化游戏后端全景观（37 项目） | 2m52s |
| 2 | T1 | bg_7cc41d46 | 实时多人网络构建块 | 12m53s |
| 3 | T1 | bg_0d3e3021 | 联邦虚拟世界先行者（OpenSim/Croquet/HF） | 5m17s |
| 4 | T1 | bg_41d60b0b | 独立 MMO 后端竞品（Nakama/Colyseus 等） | 4m23s |
| 5 | T2 | bg_cd5c7c0a | 可玩联邦/虚拟世界游戏清单 | 3m22s |
| 6 | T2 | bg_d2831be3 | 可玩开源沙盒 MMO 清单 | 2m51s |
| 7 | T2 | bg_f456b3b8 | 可玩商业沙盒 MMO 清单 | 3m3s |
| 8 | T2 | bg_2fd63de5 | Web3/元宇宙可玩游戏 | 3m48s |
| 9 | T3 | bg_bd3f42af | Pixels.xyz 实际架构深度核查 | 2m49s |
| 10 | T3 | bg_04e962ce | 严格区分 Web3 vs Federation | 3m39s |
| 11 | T4 | bg_2285651b | 真无缝拼接 vs Portal 联邦 | 4m12s |
| 12 | T4 | bg_c56a5a1c | 学科/标准级空间 handoff | 4m3s |
| 13 | T5 | bg_b155f4c7 | **Oracle 架构审查** | 1m27s |
| 14 | T6 | bg_eddcf981 | 2D cell 沙盒竞品（Powder Toy 生态） | 2m48s |
| 15 | T6 | bg_c5778d17 | 玩家治理沙盒 MMO 深度 | 8m39s |
| 16 | T6 | bg_01b3568d | CRDT 在游戏/协作编辑中的应用 | 7m55s |
| 17 | T6 | bg_bde4d7d3 | 多运营方共管的非游戏模式 | 2m34s |

**总耗时**：约 78 分钟（17 个 librarian 任务并行）

---

## 关键认知演化（按时序）

### T1：广度扫描（4 任务）

**核心结论**：
- "联邦" 在游戏后端界被滥用——所列 7 个"联邦"项目实际只是 self-hostable
- OpenSimulator Hypergrid 是唯一活着的真联邦 MMO（portal-based）
- Indie 开发者想要的是"生存"（vendor lock-in）不是"联邦"

**误判**：把 Pixels / Decentraland 等放进"联邦"分类（T3 撤回）

### T2：可玩游戏调研（4 任务）

**核心结论**：
- 真正能玩的联邦 MMO 只有 OpenSim grids（Kitely 等）
- 中心化 baseline：Second Life 仍有 26-44k 并发
- Web3 游戏中只有 Pixels 真规模化（1.5M DAU），但架构是中心化单运营方
- Hathora 2026-05 关停（商业托管死亡案例）

### T3：Pixels 架构核查 + Web3 vs Federation 严格区分（用户挑战触发）

**用户挑战**："你去看看 pixelsxyz是怎么和联邦架构搭上边的"

**结论**：
- **撤回**：Pixels 不是联邦，是 Model 3（区块链背书单运营）
- Web3 ≠ Federation：解的是正交问题
- 4 层严格分类：M1 中心化 / M2 多 shard / M3 区块链单运营 / M4 真联邦
- 同时撤回 Decentraland / Sandbox / Voxels 的"联邦"归类

### T4：用户挑战"Hypergrid 不可拼在一起"

**用户挑战**："hypergrid不可把grid拼在一起。你去看看有没有可以拼在一起的"

**两轮调研结论**：
- **生产环境零先例**：真"跨运营方无缝空间拼接"不存在
- 最接近：Second Life Mainland（单运营方）、OpenSim VarRegions（单 grid 内）、EVE Tranquility（单运营方）
- 军用 DIS/HLA 有跨机构空间联邦，但假设单一指挥层级
- 学术界：Voronoi (VAST/Kiwano) / NPSNET AOIM 解决单运营方分布式，非跨运营方
- **真正 greenfield**：跨运营方无缝拼接是无人区

### T5：Oracle 架构审查（用户主动选择 A）

**Oracle 结论**：不要做 stitching，做 portal 联邦
- 1-3 年 solo 不可行（5 个博士论文级难题）
- 主要担心：需求假设错（indie 想要生存不是联邦）
- CAP@交互延迟是物理墙
- 经济逆向（成功者不想联邦）
- 推荐转向：BungeeCord 但跨运营方

### T5.5：用户继续挑战"是我想做一个无限大世界地图的沙盒游戏"

**重大重构**：项目从"B2D 后端工具"重新定义为"具体游戏"

### T6：分层架构突破（用户连续两个关键问题）

**用户问题 1**："分片不可重叠吗"
- 我承认传统假设是约定不是定理
- 提出 5 种重叠模型：软边界 / 分层 / 按方面 / 实例栈 / 加权
- 推荐 A + B 组合（软边界 + 分层）

**用户问题 2**："为何不能有共管区"
- 进一步突破：永久共管完全可行
- 列出 5 种共管机制：CRDT / OT / LWW / Multi-sig / 2PC
- **关键洞察**：共管让边界 handoff 问题消失
- 提出"基于 CRDT 共管的多运营方沙盒"作为核心架构贡献

### T7：最终竞品深挖（4 任务）

**重大发现**：CRDT 游戏不是 greenfield
- **Territory Wars**：26 万 cell Yjs 已验证
- **Mero-Blocks**：voxel CRDT 沙盒 + seed+diff 优化
- **Merraria**：2D Terraria 式 CRDT tile 状态——**直接原型**
- **HyperToken**：整个状态是 CRDT 的引擎

**修正 Oracle 判断**：
- Oracle 假设需要从零发明 → 实际多个零件已验证
- 6 个月单运营方 MVP 可行（站在 Merraria 肩上）
- 真正剩余 hard parts 集中在联邦 + 自定义元素 + 政区作为 game feature

---

## 撤回/修正记录

| 撤回项 | 原因 | 影响文档 |
|---|---|---|
| ~~Pixels 作为联邦参考~~ | Model 3（区块链单运营），非 Model 4 | 02-competitors.md 已修正 |
| ~~Decentraland/Sandbox/Voxels 作为联邦谱系~~ | 同上，全是 Model 3 | 02-competitors.md 已修正 |
| ~~Second Life 接近联邦~~ | Model 1（中心化单运营），Linden Lab 全控 | 02-competitors.md 已修正 |
| ~~Web3 = 联邦一种~~ | 正交问题，不要混 | 02-competitors.md 加入 4 层严格分类 |
| ~~CRDT 游戏几乎不存在~~ | Merraria/Mero-Blocks/Territory Wars 证明存在 | 02-competitors.md / 04-references.md 已更新 |
| ~~完全 greenfield 项目~~ | 多个零件已被独立验证 | 01-project.md / 02-competitors.md 已更新 |
| ~~Oracle 推荐转向 portal 联邦~~ | 基于错误前提（项目已从 B2D 工具转为具体游戏） | 01-project.md / 05-roadmap.md 不采纳米 Oracle 建议 |

---

## 待研究问题（v0 实现期间可能要再调研）

- [ ] Merraria 具体源码精读（FFI 路径、性能瓶颈、扩展点）
- [ ] Y-CRDT Rust→C++ FFI 的实战案例
- [ ] Lua 沙箱化的最佳实践（sol2 + sandbox）
- [ ] 政区规章 DSL 的设计参考（受限语言）
- [ ] 跨运营方身份联邦的具体协议（参考 Matrix + OpenSim）

不要现在就调研，**等到 v0 实现到对应阶段再查**。
