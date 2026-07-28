# 07 — Calimero 深度评估

> 完整调研时间：2026-07-28  
> 调研方式：4 轮并行 agent 调研（共 14 个 task），本地代码审查，merraria 实测  
> 结论修正：calimero 作为整体平台**不适合**作为依赖，但其 storage crate 设计优秀可考虑 vendor

---

## 一、Calimero 是什么

### 一句话定位

**Calimero 是一个 P2P 应用平台**：CRDT-backed 共享状态 + WASM 运行时 + libp2p 网络 + 本地治理 DAG。

### 关键数字

| 维度 | 数值 | 来源 |
|---|---|---|
| 版本 | `0.11.0-rc.18`（2026-07-24） | GitHub Releases |
| License | **Apache-2.0**（LICENSE.md 实测） | 本地 checkout |
| 语言 | Rust（核心）+ TypeScript（SDK-JS） | Cargo.toml |
| 团队规模 | 6-7 人（2026-03） | LinkedIn/Tracxn |
| GitHub stars | 165 / 37 forks（core repo，2.5 年） | GitHub |
| GitHub org | 55 repos, 51 followers | GitHub |
| 公司 | Calimero Limited（UK #14091132，2022-05 创立） | Tracxn |
| 融资 | $8.5M 种子轮（2023-01） | The Block |

### 架构组成（自下而上）

```
┌────────────────────────────────────────────────┐
│  merod（节点守护）+ meroctl（CLI）              │
├────────────────────────────────────────────────┤
│  server（Axum HTTP/WS/SSE）                    │
├────────────────────────────────────────────────┤
│  context（生命周期）+ node（编排）             │
├────────────────────────────────────────────────┤
│  governance-store + governance-types           │
│    └─ Signed ops DAG, group membership, ACL    │
├────────────────────────────────────────────────┤
│  runtime（Wasmer + 50+ host functions）        │
├────────────────────────────────────────────────┤
│  storage（CRDT: LwwRegister, UnorderedMap...） │
│    └─ DAG-backed, HLC timestamps, root hash    │
├────────────────────────────────────────────────┤
│  store（RocksDB column-family KV）             │
├────────────────────────────────────────────────┤
│  network（libp2p: gossipsub/Kad/stream/relay） │
└────────────────────────────────────────────────┘
```

---

## 二、技术评估

### 2.1 CRDT 实现（优秀）

**核心数据结构**：`CausalDelta { id, parents, payload, hlc, expected_root_hash, kind }`

**写入路径**：
```
SDK call → push_action(HLC timestamp) → commit_causal_delta
  → SHA256(parents + actions) as ID
  → persist to RocksDB
  → broadcast via gossipsub
```

**合并算法**（按 CRDT 类型分发）：
- `LwwRegister<T>`：HLC 大的赢
- `UnorderedMap<K,V>`：逐 key 合并（结构化 add-wins）
- `Counter`：per-executor max
- `RGA`：按时间戳交错
- `Custom`：应用层回调

**关键设计差异（vs Automerge/Yjs）**：
- 99% 操作：O(1) DAG + element ID 处理
- 1% 操作：根冲突触发显式合并（O(F×E)）
- **历史不无限累积**：DAG pruning（保留最近 4096 deltas）

### 2.2 性能（实测 + 文档）

**官方文档数据**：

| 指标 | 数值 |
|---|---|
| 单 context 吞吐 | 100-1000 deltas/sec |
| 同步延迟（gossipsub） | 100-200ms |
| 内存/context | ~10MB / 1000 deltas |
| 合并耗时 | <2ms |

**我们 merraria 实测（60Hz heartbeat × 2 玩家）**：

| 指标 | 空载 | 负载（120 ops/sec） |
|---|---|---|
| CPU/节点 | 0.06-0.25% | **~20%** |
| RAM/节点 | 107-111MB | 107-111MB（不变） |
| 网络 | 17KB/s | 25KB/s |

**推算容量上限**：单节点 ~600 ops/sec = ~5 玩家 @ 60Hz 持续移动

### 2.3 网络/治理/SDK

**libp2p 栈**：完整（gossipsub, Kademlia, rendezvous, mDNS, relay, DCUtR, AutoNAT）  
**NAT 穿透**：libp2p 默认 ~70%（Iroh 实测 95%）  
**Governance**：signed ops DAG，group hierarchy（namespace → group → subgroup），三角色（Admin/Member/ReadOnly）  
**TEE attestation**：完整（TDX），mandatory app-hash binding  
**WASM 运行时**：Wasmer 6.1 + Cranelift，~50 host functions  
**同步协议**：4 种（hash compare / level-wise / snapshot / delta sync）

### 2.4 致命缺陷：没有 ephemeral 通道

**所有触网数据走 CRDT**。完整 host function 清单（40+ 函数）扫描结论：

| 类别 | 是否走 CRDT |
|---|---|
| Main storage (`storage_write/remove`) | ✅ 写 DAG |
| JS CRDT collections（map/set/lww/...） | ✅ 全写 |
| Persistence (`persist_root_state`) | ✅ 写 |
| Private storage | ❌ 节点本地，不同步 |
| Blob ops | ⚠️ 持久 blob 存储 |
| Events (`emit`) | ❌ 只写 Outcome 收据 |
| HTTP fetch | 🚫 **`const BLOCKED: bool = true`** |

**BroadcastMessage 网络层枚举**（network_event.rs:51-200）：所有变体都是 CRDT 或 governance，**零 ephemeral 变体**。

**根因（不是 bug，是哲学）**：
> "One DAG structure, one fold, one scope root, one sync engine — applied uniformly"  
> — concepts.mdx

签名验证、授权、可审计性、确定性 replay——**全部依赖持久化操作日志**。Ephemeral 数据会破坏整个安全模型。

### 2.5 NEAR 切割（已发生）

**2026-03-25（v0.10.1-rc.9）**：移除所有 NEAR relayer infrastructure  
**2026-06-24（v0.11.0-rc.7）**：移除 NEAR wallet auth、所有 `near-*` crate 依赖

**当前代码状态**（explore agent 实测）：
- `near-sdk/primitives/crypto/jsonrpc-client`：**零依赖**
- 当前活跃 auth provider：**只有 `user_password`**
- 身份系统：独立 ed25519 keypair
- calimero 已经是**完全独立于 NEAR 的 P2P 平台**

---

## 三、公司评估

### 3.1 团队与融资

| 维度 | 状态 |
|---|---|
| 创始人 | Sandi Fatić（CEO，ex-NEAR SRE Lead）+ Mario Halambek（**已离职 2024-01**） |
| 投资人 | Khosla Ventures, NEAR Foundation, Lyrik Ventures（联合领投）; GSR, FJ Labs, Warburg Serres, NetZero Capital（参投） |
| 后续融资 | **无 Series A**（42 个月，仅种子轮） |
| 团队规模 | 15（2023-01）→ **6-7**（2026-03，-53.8% YoY） |
| 地理 | Croatia 67%, Portugal 17%, UK 17%（成本友好） |
| 推算跑道 | $8.5M / ~36 个月已用 ≈ **剩余 12-18 个月** |

### 3.2 三种倒闭情景（12-24 个月内）

| 情景 | 概率 | 触发条件 |
|---|---|---|
| **关停 / Acqui-hire** | 45% | 2026 Q4 仍无 Series A；现金耗尽；团队被 Web3 大厂收购 |
| **Pivot / 战略收购** | 30% | 转 AI P2P 基础设施；被 ICP/Starknet 收购；估值 $10-25M |
| **Bootstrap 存活** | 25% | 缩到 3-4 人，转咨询/开源基金会；像 Yjs/Automerge 那样小而稳 |

### 3.3 NEAR 接手概率：5-15%

**之前估的 30-50% 是错的**。证据：

| 因素 | 影响 |
|---|---|
| NEAR 自建 Confidential Intents（2026-05 主网） | ↓↓ calimero 战略价值归零 |
| NEAR 历史收购/救援记录：**0 次** | ↓↓ 无先例 |
| Wintermute 事件：NEAR 拒绝兑现承诺 | ↓ 即使合同义务都不履行 |
| NEAR 战略重心：AI + Chain Abstraction | ↓ P2P 不再是优先级 |
| calimero 主动切割 NEAR（代码层） | ↓ 双向放弃 |
| NEAR 生态自有替代品（SIP Protocol, NOVA, ConfidIntent-TEE 等） | ↓ 多个备选 |

---

## 四、社区评估

### 4.1 公开渠道数据

| 渠道 | 数据 | 评价 |
|---|---|---|
| Twitter | 22.9K 关注，每推 5-30 赞 | 🟡 加密空投党为主，互动低 |
| GitHub core | 165 stars / 37 forks（2.5 年） | 🔴 严重偏低（同类 500-5000+） |
| GitHub org | 51 followers | 🔴 |
| Website | 1,574 月访问，全球排名 #11.5M | 🔴 |
| Reddit | 没有 r/calimero | 🔴 完全缺席 |
| Stack Overflow | 零问题（被同名 KNX 库干扰） | 🔴 |
| YouTube | 1 个视频 1.2K 观看 | 🔴 |

### 4.2 真实采用数据（残酷）

| 维度 | 数值 |
|---|---|
| **npm 周下载**（calimero-sdk-js） | **11** |
| 对比：Yjs | 920,000 |
| 对比：Automerge | 85,000 |
| 对比：Loro | 12,000 |
| crates.io 总下载 | 7,059（11 个月，~26/天） |
| dependents | 2（内部） |
| Docker 每 release 拉取 | 28-39 |
| **GitHub 独立依赖仓库** | **0** |
| **"Powered by Calimero" 网站** | **0** |
| 客户案例 | 0 |
| 学术引用 | 0 |
| 招聘岗位（要 calimero 经验） | 0 |
| 第三方对比文章 | 0 |

### 4.3 Hackathon 数据（最可能产生用户的渠道）

| 活动 | 报名 | 项目 | 后续 |
|---|---|---|---|
| Calimero x ICP（$40K） | 233 | 20 | **全部 abandoned**（CaliFusion 0★0fork，2025-01 后无更新） |
| Calimero x Starknet（$25K） | 115 | 9 | **全部 abandoned**（MeroDeck 0★0fork） |
| NEARCON Agent Wars | - | - | 无人跟进 |

**348 人接触过 calimero，0 人留下来。**

### 4.4 结论：calimero 没有产品市场契合

```
calimero 实际是什么：
  • 一个 6-7 人的团队在写代码（写得很认真）
  • 一个 CEO 在跑会
  • 一个博客作者在写技术文章
  • 偶尔办 hackathon

但：
  • 没有真实用户
  • 没有生产部署
  • 没有独立贡献者
  • 没有产品市场契合
```

---

## 五、"夺取" calimero 可行性

### 5.1 法律层面：✅ 完全可行

Apache-2.0 完全允许 fork、修改、商用、闭源衍生。唯一限制：

- ❌ 不能用 "Calimero" 名字（商标不在 license 范围内）
- ❌ 不能用 calimero.network 域名
- ❌ 不能用 logo / 视觉品牌
- ✅ 可以 "based on Calimero"（nominative fair use）
- ✅ 可以保留 LICENSE/NOTICE，加自己的 attribution

**UK 公司解散后**：IP 进入 "bona vacantia"（Crown 所有），从 [Bona Vacantia Division](https://www.gov.uk/government/organisations/bona-vacantia) 购买商标，每项 ≥ £1,000。

### 5.2 技术层面：✅ 可行（bus factor 3-4）

| 排名 | 贡献者 | commits |
|---|---|---|
| 1 | chefsale（Sandi Fatić, CEO） | 722 |
| 2 | miraclx（外部？） | 269 |
| 3 | frdomovic | 248 |
| 4 | MatejVukosav | 194 |

前 4 人占 73%。代码 1197 个 Rust 文件，文档完整。

### 5.3 战略层面：❌ 没意义

| 检查项 | 状态 |
|---|---|
| 原核心开发者跟随 | ❌ 没有 chefsale/miraclx 承诺 |
| 持续资金（$300-750k/年） | ❌ 没有着落 |
| 用户基础跟随 | ❌ **零用户** |
| NEAR 抢先 fork | ✅ 几乎不可能（5-15%） |
| 社区基础 | ❌ 165 stars |

**结论：夺取 calimero 等于接手一个零用户的研究项目。** 不是「夺取」的问题，是「值不值得接管」的问题。

---

## 六、最终判断

### 6.1 calimero 的真实画像

| 维度 | 评价 |
|---|---|
| 技术架构 | ⭐⭐⭐⭐ 优秀（DAG + LWW + pruning 设计精巧） |
| 代码质量 | ⭐⭐⭐⭐ 良好（活跃迭代，pre-1.0 但代码认真） |
| 公司可持续 | ⭐⭐ 高风险（12-18 月跑道，团队萎缩） |
| 社区采用 | ⭐ 几乎不存在（零真实用户） |
| 战略价值 | ⭐⭐ 仅作代码样本 |

### 6.2 对我们的意义

**calimero 不是「平台依赖」，是「代码样本」**。

- ✅ 学习它的 CRDT 设计（DAG + per-key LWW + pruning）
- ✅ 借鉴它的 governance DAG 概念
- ✅ **直接 vendor 我们需要的 crate**（Apache-2.0 允许）
- ❌ 不要把它作为运行时依赖
- ❌ 不要为「万一它倒闭」做迁移计划——**直接当它已经倒闭**

### 6.3 推荐 vendor 范围

值得 vendor 的 crate：
- `calimero-storage`（CRDT 集合 + 合并算法）
- `calimero-store`（RocksDB 抽象）
- `calimero-dag`（causal delta DAG）
- `calimero-primitives`（基础类型）

**不要** vendor：
- `calimero-network`（直接用 rust-libp2p 上游更好）
- `calimero-runtime`（不需要 WASM，我们的逻辑直接用 Rust）
- `calimero-context` / `calimero-node`（平台层，我们要自建）
- `calimero-governance-*`（设计可参考，但代码要重写以适配我们的场景）

---

## 七、引用证据

| 主张 | 来源 |
|---|---|
| Apache-2.0 | `/home/hxue/projets/calimero-core/LICENSE.md` |
| 0 真实用户 | librarian agent bg_a6ffd65c 完整调研 |
| 团队 6-7 人 | LinkedIn + Tracxn |
| NEAR 切割 | CHANGELOG v0.10.1-rc.9, v0.11.0-rc.7 |
| 60Hz 20% CPU | 本地 merraria docker stats 实测 |
| 无 ephemeral | librarian bg_49e4e8c3 + explore bg_da938ed5 + bg_002227f8 |
| 持久化是安全要求 | explore bg_6b61e7d5（TEE/governance 分析） |
| NEAR 救援 5-15% | librarian bg_c7eeb414（NEAR Foundation 战略分析） |
| 公司 12-18 月跑道 | librarian bg_1f53d1a7（财务分析） |

---

*下一份：[08-crdt-comparison.md](./08-crdt-comparison.md) — Automerge-RS vs Yrs vs calimero 详细对比*
