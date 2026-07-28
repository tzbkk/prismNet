# 01 — 项目定义与演化

## 项目演化时间线

| 阶段 | 定位 | 评估 |
|---|---|---|
| 起点 | pacPrism = 烂尾练手项目（Debian 缓存代理） | 抛弃 |
| v1 设想 | 开源联邦 MMO 后端（B2D 工具，面向 indie 开发者） | ❌ Oracle 否决：indie 想要生存不是联邦；且 Web3≠Federation |
| v2 设想 | 跨运营方无缝空间拼接协议 | ❌ 难度极高，且生产环境零先例 |
| v3 设想 | 联邦 + CRDT 共管 | ⚠️ 仍是 greenfield，但 Merraria 等小规模验证存在 |
| **当前** | **2D cell 沙盒游戏 + 自定义元素/物品/政区/规章 + CRDT 共管联邦平台** | ✅ 多个零件已被独立验证 |

## 当前项目本质

**不是后端框架，是一个具体的游戏 + 配套联邦协议**。

### 7 个核心特性

1. **2D cell 沙盒**：物理/化学元素级模拟（Powder Toy / Noita 路线）
2. **自定义元素合成**：玩家运行时定义新元素 + 反应规则（TPT Lua API 模式）
3. **自定义物品**：玩家组合元素制作物品，物品可携带
4. **自定义政区边界**：玩家声明领土范围（overlay shard）
5. **自定义规章**：政区内可定义法规（CivMC / Wurm 模式，但作为 game feature）
6. **社区贡献拼接领土**：多个运营方托管的空间相邻领土
7. **联邦平台**：任何运营方都能起节点（Matrix/Mastodon 模式）

### 关键技术决策（详见 03-architecture.md）

- **联邦模型**：CRDT 共管（不是 portal 也不是硬拼接）
- **状态同步**：Y-CRDT 或 Automerge
- **数据模型**：每 cell LWW-Register + 集合类型用 OR-Set
- **政区**：作为 overlay shard，过滤玩家动作
- **元素系统**：参考 TPT 的 Lua callback API

## 目标用户

**不是** indie 游戏开发者（之前 Oracle 推翻的定位）。

**真正目标用户分层**：

| 层 | 用户 | 价值主张 |
|---|---|---|
| **玩家** | 喜欢 Powder Toy / Minecraft / Wurm 的沙盒玩家 | "无限世界 + 自定义规则 + 真实玩家政府" |
| **服主** | 想运营自己领土的社区运营者 | "可以贡献一块领土到无限世界，自己定规矩" |
| **mod 作者** | 想定义新元素的创作者 | "运行时创建新元素，跨服同步给所有玩家" |

## 不是什么（明确边界）

- ❌ 不是 Web3 / 区块链游戏（资产所有权在协议层处理，不上链）
- ❌ 不是 voxel 3D MMO（Dual Universe / Starbase 都死在这条路上）
- ❌ 不是 "Minecraft 联邦版"（沙盒玩法深度更接近 Powder Toy + Wurm 的混合）
- ❌ 不是工具/SDK（不是 Nakama/Colyseus 替代品，是终端游戏产品）
- ❌ 不是完全 greenfield（站在 Merraria / TPT / CivMC 肩上）

## 项目命名

**pacPrism 这个名字完全不匹配新方向**。新名字待定，候选方向：

- 反映"无限拼接领土"（Continuum / Stitchwork / Tessera）
- 反映"自定义规则"（Lexicon / Pact / Covenant）
- 反映"沙盒元素"（Powder / Lattice / Matrix）
- 完全新命名（无 baggage）

建议：**先做 v0，名字后定**。代码库暂时用占位名。
