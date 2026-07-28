# 03 — 架构决策

## 核心架构选择：CRDT 共管联邦

### 为什么不是其他模型

| 模型 | 优点 | 致命问题 | 结论 |
|---|---|---|---|
| **中心化单服** | 简单 | 不支持"无限世界" | ❌ |
| **Portal 联邦**（Hypergrid） | 有现成实现 | 加载屏，"两个世界用协议串" | ❌ 你已经否决 |
| **真无缝拼接（hard boundary）** | 体验最好 | CAP@交互延迟是物理墙，0 生产先例 | ❌ 不可行 |
| **CRDT 共管** | 边界 handoff 问题消失 | 共管区有协调开销 | ✅ 选择 |

### CRDT 共管的核心洞察

**边界 handoff 问题在共管模型下不存在**：
- 传统：玩家从 A 领土走到 B 领土，状态权威必须在某瞬间迁移 → 这是 CAP 墙
- 共管版：A-B 边界 N cell 是共管区，A 和 B 都是权威 → **没有 handoff，问题消失**
- 玩家走出共管区进入 B 内部：A 自然停止追踪

**火/水跨边界模拟问题同样消失**：
- 共管 cell 是 CRDT，A 和 B 都能写
- 火从 A 流入边界 cell：A 写"火"，B 自动合并
- **不需要边界协议，不需要握手**

## 分片（Shard）分类

### 5 种 shard 类型

| Shard 类型 | 权威模式 | 数据结构 | 例子 |
|---|---|---|---|
| **物理领土** | 单权威（默认）+ 共管（边界） | cell LWW-Register | 运营方 A 托管 (0,0)-(1000,1000) |
| **政区**（玩家声明） | overlay shard，玩家权威 | 版本化规章文档 | 玩家 X 的"王国"覆盖 (200,200)-(300,300) |
| **元素定义** | 联邦级 CRDT | OR-Set + 元数据 | "火" 的定义跨所有运营方同步 |
| **物品实例** | LWW（持有方权威） | 物品 ID + 状态 | 玩家库存中的"火把" |
| **玩家会话** | home operator 权威 | 玩家档案 + 当前位置 | 玩家 Y 的 home 在运营方 A，访问 B 时跟随 |

### 关键设计：**政区是 overlay shard**

传统 MMO 把政区等同于物理领土，所以走不通。

**本项目的模型**：
- 运营方 A 托管物理领土（一个 shard）
- 玩家 X 在该领土上**声明**政区（overlay shard，覆盖某 cell 范围）
- 玩家 X 的规章作为 overlay 作用于所有进入该范围的玩家
- 玩家离开范围：规章不再作用

**举例**：
- 物理模拟说"火在烧"
- 政区规章说"本区禁火"
- 规章层**否决**物理动作
- 玩家走出政区：恢复自由

### 重叠分片的 5 种模型（参考用）

1. **软边界缓冲区**：基本不重叠，边界 N cell 共管 → 用于火/水跨界
2. **分层分片**：同坐标多层（物理 + 政治 + 物品 + 天气）→ 用于政区
3. **按方面分权威**：不同运营方管不同方面 → 用于专业分工
4. **实例栈**：多并行实例 → 用于 PvP/PvE 分离
5. **加权权威**：Venn 图式重叠 → 学术原型

**本项目采用 A + B 组合**：物理边界用 A，政区/元素用 B。

## CRDT 选型

### 候选库对比

| 库 | 语言 | 性能 | 数据类型 | 许可证 | 借鉴价值 |
|---|---|---|---|---|---|
| **Yjs / Y-CRDT** | JS / Rust | 620K ops/s（最快） | Y.Map, Y.Array, Y.Text | MIT | ⭐⭐⭐⭐⭐ 推荐 |
| **Automerge** | Rust + WASM/C bindings | 35K ops/s | JSON-like | MIT | ⭐⭐⭐⭐ 备选 |
| **Loro** | Rust + WASM | 290K edits（最快文档） | Text, Tree, Movable | MIT | ⭐⭐⭐ 性能关键路径 |
| **AntidoteDB** | Erlang | DB 级 | Counter, Set, Map, Register | Apache 2.0 | ❌ 数据库不适合客户端 |

**推荐：Y-CRDT（Rust 实现的 Yjs）+ C++ FFI**

理由：
- Rust 核心可通过 FFI 被 C++23 调用
- 性能最好（620K ops/s）
- 生态最成熟（被 Territory Wars 验证过）
- 支持 Y.Map 用于 cell 状态

### Cell 状态 CRDT 数据模型

```cpp
// 每个 cell 是独立的 LWW-Register
struct CellState {
    CellType type;              // 元素类型 ID
    uint64_t timestamp;          // Lamport 时钟
    OperatorID authority;        // 权威运营方
    std::map<Aspect, Value> aspects; // 多方面数据（地形/物品/规章）
};

// 政区 overlay shard
struct TerritoryOverlay {
    PlayerID owner;
    BoundingBox bounds;
    RegulationSet rules;         // 规章集合
    uint64_t version;
};

// 规章（受约束的 DSL）
struct Regulation {
    RegulationID id;
    ActionType target_action;    // PLACE, BREAK, MOVE, FIRE, etc.
    Condition predicate;         // 触发条件
    Effect effect;               // ALLOW / DENY / TAX / LOG
};
```

## 联邦协议设计原则

### 借鉴 Matrix Server-Server API

- HTTPS + 加密签名
- Operator-to-Operator 直接通信
- 类型化消息（PDUs 持久化，EDUs 瞬时）
- DAG 状态解决算法（适配游戏事件流）

### 借鉴 OpenSim Hypergrid

- "Home operator 权威" 模型：玩家身份归 home
- "Suitcase" 模型：受控子集可跨服携带
- Gatekeeper 服务：访问控制
- User Agent VerifyAgent：跨服认证

### 借鉴 InterMUD I3

- 多路由网络（不要单点故障）
- 服务发现
- 信任分级

## 元素脚本系统选型

### 候选

| 方案 | 优点 | 缺点 |
|---|---|---|
| **Lua（TPT 模式）** | 成熟、TPT 30 年验证、易学 | 性能中等、沙箱需自己实现 |
| **WASM** | 安全沙箱、多语言支持、性能好 | 集成复杂、调试难 |
| **自定义 DSL** | 完全控制、性能可优化 | 重复造轮子、用户学习成本 |

**推荐：Lua（v0）→ WASM（v2）**

v0 用 Lua 快速验证玩法，借鉴 TPT API。后续如需更高性能或更严格沙箱，迁移到 WASM。

## 技术栈总览

| 层 | 技术 | 理由 |
|---|---|---|
| 语言 | **C++23** | 继承 pacPrism、性能、Boost 生态 |
| 构建 | **CMake**（保留） | 已有配置 |
| CRDT 核心 | **Y-CRDT (Rust) + FFI** | 最快、最成熟 |
| 传输 | **GameNetworkingSockets** 或 **ENet** | Valve QUIC 或简单 UDP |
| 持久化 | **SQLite + WAL** | indie 友好、零配置 |
| 元素脚本 | **Lua 5.4 + sol2**（v0） | TPT 验证、易学 |
| 后续脚本 | **WASM（Wasmtime）**（v2） | 安全沙箱 |
| 加密 | **OpenSSL**（继承） | 签名、TLS |
| 序列化 | **Protocol Buffers** 或 **FlatBuffers** | 二进制高效 |
| HTTP/JSON | **Boost.Beast + nlohmann-json**（继承） | 联邦协议用 |
