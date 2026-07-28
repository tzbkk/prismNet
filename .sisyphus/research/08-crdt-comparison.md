# 08 — CRDT 选型对比：Automerge-RS vs Yrs vs Calimero

> 调研时间：2026-07-28  
> 调研方式：3 个并行 librarian 任务 + 实测性能数据  
> 结论：**三者各有用场，但没有一个能单独满足我们的所有需求——混合架构是答案**

---

## 一、对比背景

我们的核心数据需求：

| 数据类型 | 规模 | 频率 | 持久性 |
|---|---|---|---|
| **Tile 世界**（百万 cells） | 1M+ keys | 改动密集（玩家挖矿） | 持久，但旧版本可丢 |
| **玩家档案/库存** | KB 级 | 偶尔改 | 永久 |
| **政区边界/规章** | 中等文档 | 低频改 | 永久 + 可审计 |
| **元素/物品定义** | 联邦级共享 | 极低频 | 永久 |
| **玩家位置/动作** | 高频流 | 60Hz × N 玩家 | **瞬时**（不是 CRDT） |

**关键挑战**：tile 世界的「百万 keys × 高频改动 × 持久但不需历史」是 CRDT 选型的决定性约束。

---

## 二、三者核心定位

### Automerge-RS

- **来源**：Ink & Switch 研究室（Martin Kleppmann 团队）
- **算法**：JSON CRDT + RGA lists/maps，正式学术论文背书
- **License**：MIT
- **版本**：`0.10.0`（2026-06-05，**Rust 版仍 pre-1.0**，JS 版已 3.2.x）
- **核心抽象**：可序列化的 JSON 文档 + 完整历史

### Yrs（Yjs Rust port）

- **来源**：Kevin Jahns（Yjs 原作者）+ Bartosz Sypytkowski（Yrs 维护者）
- **算法**：YATA（Yet Another Transformation Approach）
- **License**：MIT
- **版本**：`0.21.x`（活跃迭代）
- **核心抽象**：shared types（Map/Array/Text），一切皆 list

### calimero-storage

- **来源**：calimero-network/core（Apache-2.0，可 vendor）
- **算法**：DAG + per-key LWW + Merkle root hash 对比
- **License**：Apache-2.0
- **版本**：`0.11.0-rc.18`
- **核心抽象**：独立 CRDT 集合（`UnorderedMap`, `LwwRegister`, `Counter`...）+ DAG-backed sync

---

## 三、详细对比

### 3.1 算法质量

| 维度 | Automerge-RS | Yrs | calimero |
|---|---|---|---|
| 学术背书 | ⭐⭐⭐⭐⭐ Kleppmann 论文 | ⭐⭐⭐⭐ YATA 论文 | ⭐⭐⭐ 工程驱动 |
| 冲突解决 | JSON 路径 + RGA tombstone | YATA 双向链表 + delete tombstone | per-key LWW + 应用层 merge |
| Move 操作 | ✅ 2023 论文支持 | ⚠️ 需要应用层模拟 | ❌ 不原生（应用层） |
| 嵌套结构 | ✅ JSON 原生 | ⚠️ 一切皆 list | ✅ UnorderedMap 嵌套 |

### 3.2 性能（HoloScript benchmark + 多源）

| 操作 | Automerge-RS | Yrs | calimero（无 benchmark） |
|---|---|---|---|
| set ops/sec | 5,536 | **152,244** | - |
| increment ops/sec | 4,167 | **220,075** | - |
| add ops/sec | 637 | 8,335 | - |
| remove ops/sec | 130,263 | **2,100,076** | - |
| 内存 / 100K ops | 4.22 MB | **3.82 MB** | - |
| Snapshot size（200K ops） | **124 KB** | 174-311 KB | - |
| 加载时间（50K ops） | 378 ms | **332 ms** | - |

**关键发现**：之前流传的「Yjs 比 yrs 快 17x」**已经过时**。现代 yrs 性能跟 Yjs 持平，**显著快于 Automerge-RS**（2-50x）。

### 3.3 致命问题：历史膨胀

**这是决定性的对比维度。**

| 库 | 历史保留策略 | 100 万 ops 后大小 | 真实案例 |
|---|---|---|---|
| Automerge-RS | **完整保留所有 op 历史** | 100MB-1GB+ | 生产案例单文档膨胀到 4GB+（来源：[Asadqi blog](https://www.asadqi.com/when-your-bandaid-needs-a-bandaid-migrating-away-from-automerge-in-production-1d71/)） |
| Yrs | 保留所有 op + tombstone | 类似规模 | 文档限制：必须手动 `encodeStateAsUpdate` 压缩 |
| **calimero** | **DAG pruning（默认保留 4096 deltas）** | **稳定（不累积）** | 每个 key 独立 LWW，旧版本自动丢 |

**这意味着**：
- Automerge-RS 用于 tile 世界 = 单文档很快膨胀到 GB 级
- Yrs 类似问题
- **calimero 的设计是唯一不会爆炸的**——因为它的设计假设就是「最新状态才重要」

### 3.4 Rust API 易用性

| 维度 | Automerge-RS | Yrs | calimero |
|---|---|---|---|
| 默认风格 | `doc.put(&["a","b"], val)` | `map.insert("k", v)` | `map.insert("k", v)?` |
| 类型安全 | 中（path-based） | 中 | **高**（`#[derive(Mergeable)]` 宏） |
| 异步 | ❌ 同步核心 | ❌ 同步核心 | ❌ 同步核心 |
| Struct binding | ✅ autosurgeon | ❌ 手动 | ✅ derive 宏 |
| 学习曲线 | 中 | 中 | **低**（如果只用 storage crate） |

### 3.5 持久化

| 维度 | Automerge-RS | Yrs | calimero |
|---|---|---|---|
| 格式 | 压缩 columnar binary | lib0 变长整数 | RocksDB column-family |
| 压缩/GC | `clone()` 重置历史 | 手动 `encodeStateAsUpdate` | **DAG 自动 pruning + RocksDB compaction** |
| 后端 | 文件 / 自定义 | 文件 / 自定义 | **RocksDB（生产级）** |
| 增量保存 | ✅ | ✅ | ✅ |

### 3.6 同步协议

| 维度 | Automerge-RS | Yrs | calimero |
|---|---|---|---|
| 内建 sync | ✅ SyncDoc trait | ✅ state vector + update | ✅ DAG sync（4 种协议） |
| 离线支持 | ✅ | ✅ | ✅ |
| P2P 网络 | 🔶 DIY（ Automerge Repo JS-only 成熟） | ✅ **20+ providers**（y-websocket/y-webrtc/y-libp2p/Matrix-CRDT...） | ✅ libp2p（gossipsub + 4 sync 协议） |
| NAT 穿透 | 🔶 应用层 | 🔶 应用层 | ⚠️ libp2p ~70% 成功率 |

### 3.7 生产成熟度

| 维度 | Automerge-RS | Yrs | calimero |
|---|---|---|---|
| 版本 | 0.10.0（Rust pre-1.0） | 0.21.x | 0.11.0-rc.18 |
| 团队 | Alex Good + Orion Henry 全职 + Kleppmann 顾问 | Kevin Jahns + Bartosz Sypytkowski + 社区 | 6-7 人公司 |
| 资金 | Ink&Switch + NLNet + ARIA $436K + 企业赞助 | 社区驱动（无企业资金） | $8.5M VC，跑道 12-18 月 |
| **生产用户** | 3-4（Bowtie, Fly.io, Prisma, Ducking） | **60+**（Jupyter, Evernote, AFFiNE, Huly, Gitbook, Linear, AppFlowy, AWS SageMaker） | **0** |
| Bus factor | 高（4+ 全职） | 高（社区 + 多维护者） | 低（3-4 核心人） |

### 3.8 License

全部宽松：MIT / MIT / Apache-2.0。**任何选择都没有法律障碍。**

---

## 四、我们的场景适配评估

### 4.1 Tile 世界（决定性维度）

**数据模型**：`UnorderedMap<"x,y", TileType>`

| 库 | 适配度 | 理由 |
|---|---|---|
| Automerge-RS | ❌ **差** | JSON 文档历史爆炸，百万 tiles × 多次改动 = GB 级 |
| Yrs | ⚠️ 中等 | 同样历史累积问题，比 Automerge 稍好但仍会膨胀 |
| **calimero** | ✅ **完美** | per-key LWW，DAG pruning，**就是为这种场景设计的** |

### 4.2 玩家档案/库存（小文档）

| 库 | 适配度 | 理由 |
|---|---|---|
| **Automerge-RS** | ✅ **优秀** | JSON 模型天然适配玩家数据，文档小（KB 级），历史不爆炸 |
| Yrs | ✅ 良好 | 同样适配 |
| calimero | ⚠️ 过度设计 | LWW + UnorderedMap 也行，但不如 Automerge 自然 |

### 4.3 政区/规章（需要可审计）

| 库 | 适配度 | 理由 |
|---|---|---|
| Automerge-RS | ⚠️ 可以 | 历史保留，可审计，但缺原生 governance |
| Yrs | ⚠️ 可以 | 同上 |
| **calimero** | ✅ **优秀** | 原生 governance DAG + signed ops + ACL |

### 4.4 瞬时数据（玩家位置）

**三者都不适合**。需要：
- WebRTC/WebSocket push 模型
- 不持久化
- 高频（60Hz）
- 容忍丢失

**结论**：自建 ephemeral 层，不用任何 CRDT。

---

## 五、生态成熟度对比

### 5.1 Automerge 生态（Ink & Switch 主导）

| 组件 | 状态 | 对我们的价值 |
|---|---|---|
| Automerge Core | ✅ 生产 | CRDT 库 |
| Automerge Repo（sync/storage） | ✅ JS 生产 / 🔶 Rust 实验（`samod`） | 同步层（如选 Automerge） |
| Beelay（新同步协议） | 🔴 研究 | 未来 |
| **Keyhive**（访问控制） | 🔴 **Pre-alpha** | **政区治理**（但还没准备好） |
| Peritext（富文本） | ✅ 生产 | 不需要 |

### 5.2 Yjs 生态

- 20+ sync providers（websocket, webrtc, libp2p, Matrix, ...）
- 多个 production 后端（Hocuspocus, y-sweet, y-postgresql）
- 大量社区工具

### 5.3 calimero 生态

- 完整平台（CRDT + 网络 + 治理 + WASM + TEE）
- 但 0 外部用户，0 第三方工具
- 公司可持续性风险高

### 5.4 「在 Automerge 上重建 calimero」工程量

| 组件 | 工作量 |
|---|---|
| CRDT 核心 | 0（用 Automerge） |
| P2P 网络（libp2p 等价） | 3-6 月 |
| Governance DAG（Keyhive 等价） | 6-12 月（或等 Keyhive） |
| 身份/访问控制/加密 | 4-12 月 |
| NAT 穿透 | 2-3 月 |
| **合计** | **19-38 月** |

---

## 六、Loro CRDT（荣誉提名）

之前对比遗漏了 **Loro**（`loro-dev/loro`）：
- 3,800 stars，12K 周下载
- Rust 实现，性能与 Yjs 接近
- 设计上**支持操作历史导出 + 可选 pruning**
- 比 Automerge 更现代，比 Yjs 更通用

**值得后续单独调研**：Loro 可能是 tile 世界的另一个候选（如果它的 pruning 机制能避免历史爆炸）。

---

## 七、决策矩阵

| 场景 | 最佳选择 | 次佳 | 不选 |
|---|---|---|---|
| **Tile 世界** | **calimero-storage (vendored)** | Loro（待验证） | Automerge（历史爆炸） |
| 玩家档案 | **Automerge-RS** | Yrs | calimero（过度） |
| 政区/规章 | **calimero-storage** | Automerge | Yrs（不适合） |
| 瞬时数据 | **自建 WebRTC/WS** | - | 任何 CRDT |
| 联邦同步 | **libp2p（直接用）** | Automerge Repo | - |

---

## 八、最终结论

### 没有单一赢家

| 选项 | 总分（5 星制） |
|---|---|
| Automerge-RS 全栈 | ⭐⭐（tile 场景致命缺陷） |
| Yrs 全栈 | ⭐⭐⭐（中等适配，但 tile 仍会膨胀） |
| calimero 全栈 | ⭐⭐⭐（技术好但公司/社区危险） |
| **混合架构** | **⭐⭐⭐⭐⭐**（详见 09-architecture-decision.md） |

### 核心洞察

1. **「单一 CRDT 解决所有问题」是错的**——不同数据有不同的访问模式
2. **「持久化所有历史」对 tile 世界是灾难**——calimero 的 pruning 设计反而是对的
3. **「生态成熟度」不等于「场景适配度」**——Yjs 最成熟但不适合 tile
4. **calimero 的技术架构值得借鉴**，即使公司本身不可持续
5. **混合架构**是务实选择：每个数据类型用最适合的工具

---

## 九、引用证据

| 主张 | 来源 |
|---|---|
| Automerge 4GB 案例 | [Asadqi blog](https://www.asadqi.com/when-your-bandaid-needs-a-bandaid-migrating-away-from-automerge-in-production-1d71/) |
| Yrs 性能数据 | [HoloScript benchmark](https://github.com/brianonbased-dev/HoloScript/blob/main/benchmarks/crdt-performance/RESULTS.md) |
| Automerge 3.0 内存优化 | [Automerge blog](https://automerge.org/blog/automerge-3/) |
| Yjs 60+ 生产用户 | [Yjs README](https://github.com/yjs/yjs/blob/main/README.md) |
| Keyhive pre-alpha | [Ink&Switch/keyhive](https://github.com/inkandswitch/keyhive) |
| calimero DAG pruning | `crates/context/src/lib.rs:234` |
| 「17x 过时」 | [Bartosz Sypytkowski blog 2023](https://www.bartoszsypytkowski.com/state-of-yrs-in-may-2023/) |

---

*上一份：[07-calimero-evaluation.md](./07-calimero-evaluation.md) — calimero 深度评估*  
*下一份：[09-architecture-decision.md](./09-architecture-decision.md) — 混合架构决策*
