# 09 — 架构决策：混合 CRDT 栈

> 决策时间：2026-07-28  
> 决策者：用户 + Sisyphus  
> 状态：**待用户最终确认**（基于 07/08 调研结论）  
> 替代了：03-architecture.md 中「单一 calimero 平台」的初步想法

---

## 一、决策背景

### 演化路径

```
2024 最初想法: 用 calimero 做底座（联邦 CRDT 平台）
    ↓
2026-07 实测 merraria: 60Hz heartbeat 烧 20% CPU，发现 ephemeral 缺失
    ↓
调研 calimero 公司/社区: 0 真实用户，团队萎缩，跑道 12-18 月
    ↓
调研 Automerge-RS: 历史爆炸问题，不适合 tile 世界
    ↓
最终决策: 混合架构，每个数据类型用最适合的工具
```

### 核心原则

1. **不依赖单一平台**——避免供应商/项目死亡带来的系统性风险
2. **每个组件可独立替换**——抽象层隔离
3. **复用成熟库**——优先 MIT/Apache 主流库
4. **只 vendor 必要的代码**——calimero 的 storage 设计好但其他不要
5. **自建关键差异化部分**——瞬时层、政区治理是项目核心

---

## 二、目标架构

```
┌──────────────────────────────────────────────────────────────┐
│                   pacprism-game（v0）                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  持久层 - Tile 世界（百万 cells，高频改动）          │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • Vendored calimero-storage + calimero-dag         │     │
│  │  • UnorderedMap<"x,y", LwwRegister<TileType>>       │     │
│  │  • DAG pruning（保留最近 4096 deltas）              │     │
│  │  • 不累积无限历史                                    │     │
│  │  • Apache-2.0，copy 代码到我们 repo                  │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  持久层 - 小文档（玩家/政区/规章/元素定义）          │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • Automerge-RS（每实体一份独立文档）               │     │
│  │  • 玩家 profile: < 100 ops，永不爆炸                │     │
│  │  • 政区规章: 中等文档，可审计历史                   │     │
│  │  • 元素/物品定义: 联邦级共享                        │     │
│  │  • MIT，成熟稳定                                    │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  瞬时层 - 玩家位置/动作/动画（60Hz 高频）            │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • 自建 WebSocket / WebRTC                          │     │
│  │  • Push 模型（不走 CRDT）                            │     │
│  │  • 不持久化（内存 only）                             │     │
│  │  • 容忍丢包（丢了下帧再发）                         │     │
│  │  • 客户端预测 + 服务器调和                          │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  网络层（跨节点同步）                                │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • rust-libp2p 直接用（不走 calimero network）      │     │
│  │  • gossipsub: 持久层 CRDT delta 广播                │     │
│  │  • 直连 stream: 瞬时层 push                         │     │
│  │  • Kademlia DHT: 节点发现                           │     │
│  │  • 自建 relay（NAT 穿透 fallback）                  │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  身份层                                              │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • 独立 ed25519（参考 calimero 但自己实现）         │     │
│  │  • 玩家 → 公钥作为唯一 ID                            │     │
│  │  • 运营方 → 节点身份证书                            │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  治理层（政区/规章/访问控制）                        │     │
│  │  ──────────────────────────────────────────────     │     │
│  │  • 自建（参考 calimero governance-types 设计）       │     │
│  │  • 玩家声明的政区是 overlay shard                    │     │
│  │  • 规章文档走 Automerge（持久 + 可审计）             │     │
│  │  • 访问控制基于 ed25519 签名                         │     │
│  │  • 长期：评估迁移到 Keyhive（当它成熟时）             │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 三、组件选型理由

### 3.1 Tile 世界：Vendor calimero-storage

**为什么不用 Automerge/Yrs**：历史爆炸。百万 tiles × 多次修改 = 单文档 GB 级，有真实生产案例。

**为什么不用 Loro**：值得后续验证，但当前还不够成熟（社区比 Yjs 小，游戏场景无验证）。

**为什么 vendor calimero-storage**：
- `UnorderedMap<K, LwwRegister<V>>` 是 tile 世界的天然数据结构
- DAG pruning 避免历史累积
- 99% 操作 O(1)
- Apache-2.0，可以 copy
- 代码量可控（storage + dag + primitives 三个 crate）

**Vendor 范围**：
- ✅ `calimero-storage`（CRDT 集合）
- ✅ `calimero-store`（RocksDB 抽象）
- ✅ `calimero-dag`（causal delta DAG）
- ✅ `calimero-primitives`（基础类型）
- ❌ 其他所有 crate

**Vendor 后的清理工作**：
- 删除 WASM 相关代码（我们要 native Rust）
- 删除 TEE attestation（暂不需要）
- 删除 NEAR 残留（已经基本没有）
- 改命名空间为 `pacprism_storage::*`
- 加自己的 CI + 测试

### 3.2 小文档：Automerge-RS

**为什么用 Automerge 不用 Yrs**：
- JSON 文档模型天然适配玩家/政区数据
- 历史保留 → 可审计（政区规章需要审计 trail）
- 文档小（KB 级）→ 不会爆炸
- 学术背书 + Ink & Switch 团队稳定

**每个实体一份独立文档**：
- 玩家 profile：1 个文档（< 100 ops 一生）
- 政区规章：1 个文档（中等，可审计修改历史）
- 元素定义：1 个联邦级文档（极少改动）

**为什么不把所有东西放一个文档**：跨玩家性能隔离 + 避免「上帝文档」膨胀。

### 3.3 瞬时层：自建

**为什么不用任何 CRDT**：
- 玩家位置是 60Hz × N 玩家的高频数据
- 每秒产生 60N 个 ops，CRDT 会爆炸
- 位置数据本质是「最新的才重要，旧的没意义」
- 容忍丢包（丢一帧位置无所谓，下帧就来）

**实现选择**：
- **WebRTC datachannel**（浏览器 ↔ 浏览器直连，延迟最低）
- **WebSocket**（浏览器 ↔ 节点，节点间 libp2p 转发）
- **混合**：浏览器内 WS 到节点，节点间 libp2p stream push

**架构**：
```
Alice 浏览器 ─── WS ──→ Node A ─── libp2p stream ──→ Node B ←── WS ─── Bob 浏览er
```

**关键设计**：
- 不写 RocksDB，只写内存
- 60Hz 上限（节流，防止恶意客户端）
- 客户端预测：本地立即响应，远端有延迟但平滑插值

### 3.4 网络：直接 rust-libp2p

**为什么不通过 calimero network**：
- calimero 已经切了 NEAR，但还有自己的复杂抽象
- 直接用 rust-libp2p 上游，跟 calimero 解耦
- 我们自己掌控 NAT 穿透策略、relay 部署

**协议栈**：
- gossipsub：CRDT delta 广播（持久层）
- direct stream：瞬时数据 push
- Kademlia DHT：节点发现 + blob 寻址
- ping/identify：基础协议

**NAT 穿透策略**：
- 优先 DCUtR（直连）
- 失败时走自建 relay 节点
- 长期：评估集成 Iroh 的 NAT 穿透（95% vs libp2p 70%）

### 3.5 治理：自建

**为什么不用 calimero governance-types**：
- 跟 calimero-storage 耦合太深
- 我们政区模型是 overlay shard，跟 calimero 的 group 模型不同
- 需要支持玩家声明的政区（不是运营方预定义的）

**为什么不用 Keyhive**：
- pre-alpha，「expect things to be very broken」
- 设计目标是 E2EE 群组，不是政区治理
- 没有 production 时间表

**自建方案**：
- Signed ops DAG（参考 calimero 设计）
- 政区声明 = signed op（玩家公钥签名）
- 规章修改 = signed op + Automerge 文档
- 访问控制 = capability list（基于公钥）
- 长期评估迁移到 Keyhive（如果它成熟）

---

## 四、抽象层设计原则

### 4.1 必须做的抽象

每个外部依赖都通过 trait 调用，不直接耦合：

```rust
// 网络层 trait
trait NetworkTransport {
    async fn broadcast(&self, topic: &str, msg: &[u8]) -> Result<()>;
    async fn send(&self, peer: &PeerId, msg: &[u8]) -> Result<()>;
    async fn subscribe(&self, topic: &str) -> Result<Stream<Vec<u8>>>;
}

// 持久层 trait
trait TileStore {
    fn get(&self, x: i32, y: i32) -> Option<TileType>;
    fn set(&self, x: i32, y: i32, t: TileType);
    fn delta_since(&self, cursor: Cursor) -> Vec<TileDelta>;
}

// 身份层 trait
trait Identity {
    fn public_key(&self) -> PublicKey;
    fn sign(&self, msg: &[u8]) -> Signature;
    fn verify(sig: &Signature, msg: &[u8], pk: &PublicKey) -> bool;
}
```

### 4.2 替换路径

每个组件都有 plan B：

| 组件 | v0 | 替代选项 |
|---|---|---|
| Tile 存储 | vendored calimero-storage | Loro（待验证）/ 自研最小 CRDT |
| 小文档 CRDT | Automerge-RS | Yrs / 自研 |
| 瞬时层 | 自建 WS | WebRTC mesh / 第三方（Ably/Pusher） |
| P2P 网络 | rust-libp2p | Iroh / 自建 QUIC |
| 治理 | 自建 | Keyhive（成熟后） |

---

## 五、风险与缓解

### 5.1 主要风险

| 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|
| Vendor calimero-storage 维护成本 | 中 | 中 | 只 copy 必要部分，加测试覆盖 |
| Automerge-RS pre-1.0 breakage | 中 | 低 | 锁版本 + trait 隔离 |
| 瞬时层工程量超预期 | 高 | 中 | v0 先用简单 WS，WebRTC 留 v1 |
| libp2p NAT 穿透不够 | 中 | 高 | 部署自建 relay + 长期评估 Iroh |
| 治理设计过于复杂 | 高 | 高 | v0 只做基础（声明 + 规章），高级治理留 v1 |

### 5.2 失败回退

如果 v0 跑不通：
- 简化为单节点 + SQLite（不做联邦）
- 用 Yjs 跑浏览器间同步（牺牲性能换简单）
- 推迟政区系统到 v1

---

## 六、工程量估算

### v0 范围（最小可玩 demo）

| 模块 | 工时 | 累计 |
|---|---|---|
| Vendor calimero-storage + 清理 | 2-4 周 | 4 周 |
| Tile 世界 schema + 业务逻辑 | 2-3 周 | 7 周 |
| 集成 Automerge-RS（玩家/政区） | 1-2 周 | 9 周 |
| libp2p 网络基础（gossipsub + Kademlia） | 3-4 周 | 13 周 |
| 瞬时层 v0（WebSocket） | 2 周 | 15 周 |
| 身份系统（ed25519） | 1 周 | 16 周 |
| 基础治理（政区声明） | 2 周 | 18 周 |
| 渲染 + 客户端 | 4-6 周 | 24 周 |
| 集成测试 + 调优 | 2-3 周 | 27 周 |
| **v0 总计** | **~6 个月**（1 人全职） | |

### v1 增量

| 模块 | 工时 |
|---|---|
| WebRTC mesh（替代 WS） | 3-4 周 |
| 完整治理（投票/执法） | 4-6 周 |
| NAT relay 部署 | 2 周 |
| 元素合成系统 | 4-6 周 |
| 多区域联邦测试 | 2-3 周 |
| **v1 增量** | **~4 个月** |

---

## 七、待决定事项

### 用户需要确认

1. **接受混合架构**？还是想再调研其他选项（Loro、Iroh）？
2. **优先级排序**：先做 tile 世界 + 网络，还是先做政区治理？
3. **技术栈确认**：纯 Rust？还是 Rust 后端 + TS 前端？
4. **v0 目标**：2 玩家本地 demo？还是 N 玩家公网联邦？

### 还需调研

- **Loro CRDT**：可能比 calimero 更现代、比 Automerge 更适合 tile
- **Iroh 网络**：NAT 穿透更好，可能替代 libp2p
- **WebRTC 具体实现**：浏览器 mesh 上限 + 信令设计
- **calimero-storage vendor 难度**：实际剥离代码看复杂度

---

## 八、决策日志

| 日期 | 决策 | 理由 |
|---|---|---|
| 2026-07-28 | 放弃「单一 calimero 平台」方案 | 公司不可持续 + 0 用户 + 缺 ephemeral |
| 2026-07-28 | 放弃「Automerge-RS 全栈」方案 | 历史爆炸对 tile 世界致命 |
| 2026-07-28 | 选择混合架构 | 每个数据类型用最适合的工具 |
| 2026-07-28 | Vendor calimero-storage 而非 fork 整个项目 | 只要好的设计，不要平台包袱 |
| 2026-07-28 | 自建瞬时层而非等 Keyhive | ephemeral 是关键差异化，不能等 |
| 2026-07-28 | 直接用 rust-libp2p 而非通过 calimero | 跟 calimero 解耦 |

---

*上一份：[08-crdt-comparison.md](./08-crdt-comparison.md) — CRDT 详细对比*
