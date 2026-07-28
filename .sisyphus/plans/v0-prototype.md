# Frontier v0 — 太空政区策略 Prototype

## TL;DR

> **目标**：构建 frontier v0 prototype——局域网多人 2D 太空政区策略游戏，验证画笔政区、影响力竞争、恒星炼金三个核心玩法。
>
> **核心架构原则**：**指令与运算分离**。网络只传指令（Command），每个节点本地各自跑确定性模拟。零状态同步，零权威服务器。
>
> **技术栈**：Tauri 2.x（Rust 确定性模拟引擎 + TypeScript Canvas2D 渲染）+ WebSocket 指令中继
>
> **拓扑**：v0 listen-server 作为**指令中继**（不是权威），v1 替换为 gossipsub 纯 P2P
>
> **交付物**：
> - 仓库从 pacPrism 重命名为 frontier，旧代码归档到 pacprism-memorial 分支
> - 可运行的 Tauri 桌面应用
> - 2-4 玩家局域网多人
> - 种子生成的确定性星图世界
> - 飞船实时移动（指令同步 + 本地运算）
> - 矢量多边形画笔政区
> - 影响力扩散 + 重叠竞争 + 实占区计算
> - 天体系统（恒星/行星圆面，seed 生成）
> - 材料系统 + 资源开采（确定性事件）
> - 恒星炼金（投掷材料 → 反应 → 新元素）
> - UGC 材料管理
>
> **预计工时**：Medium-Large（~3 个月 1 人全职）
> **并行执行**：YES - 7 waves
> **关键路径**：T1 → T2 → T3 → T5 → T7 → T8 → T9 → T10 → F1-F4

---

## Context

### Original Request

用户要构建一个"二维空间宇宙"游戏——广阔星图探索、粒子颗粒度物理、无缝行星穿梭、自由建造、往恒星扔材料收集新元素、元素可自定义、画笔工具画边界、有影响力/经济/自定义规则/宣称强度竞赛。

经过多轮面试，v0 聚焦验证三个独特机制：**画笔政区 + 影响力竞争 + 恒星炼金 UGC**。粒子物理/建造/经济/多行星/联邦留 v1+。

### 核心架构原则（用户明确要求）

以下五条是用户的硬约束，贯穿整个设计：

1. **指令与运算分离**
   - 网络只传指令（Command）
   - 运算全在本地各自做
   - 不传运算结果（状态）
   - "既然知道条件就能自动推导出一致结果，那过程就不必网络同步了"

2. **禁止中心化服务器（v1+）**
   - v0 listen-server 可以，但只做**指令中继**，不做权威模拟
   - v1 替换为 gossipsub 纯 P2P，模拟逻辑零改动
   - "我禁止未来的版本还存在中心化服务器"

3. **种子生成世界**
   - 所有节点用相同 seed 各自生成相同世界
   - 零世界数据传输
   - 新节点加入：seed + 指令历史 → 生成 → 重放 → 追上

4. **确定性模拟**
   - 相同输入 → bit 级别完全相同的输出
   - 必须用 seeded RNG（ChaCha20Rng），不能用 thread_rng
   - 跨平台浮点一致性（v0 局域网同架构基本没问题）

5. **像素世界（长期目标）**
   - 底层是像素/粒子级（Noita 式）
   - v0 先做星图级别（天体圆面 + 矢量政区），留确定性模拟的接口
   - 确定性推导让未来的粒子物理也不需要传输粒子状态

### 架构推导

从"指令与运算分离"推出的完整架构：

```
每个节点都运行：
  1. 本地确定性模拟引擎（纯函数，零 IO）
  2. 输入队列（本地输入 + 远程指令）
  3. 渲染器（渲染本地模拟状态）

网络层只做一件事：中继指令
  - 本地玩家操作 → 生成 Command → 广播
  - 收到远程 Command → 放入输入队列 → 模拟应用

模拟引擎：
  - 每 tick：从输入队列取 Command → 应用 → 更新 SimState
  - 所有节点跑相同的模拟 → 相同的状态
```

**数据流**：
```
玩家点击 → TS input → 生成 Command
  → Tauri Channel → Rust
  → 两条路同时走：
     ① net/ 中继给其他节点（带序号，全序广播）
     ② sim/ 本地应用 → 更新 SimState
  → sim 状态推回 TS → 渲染

远程节点：
  net/ 收到 Command → 放入 sim 输入队列 → sim 应用 → 渲染
```

### 项目背景

- **前身**：pacPrism（C++23 去中心化包缓存系统），已放弃，旧代码归档到 `pacprism-memorial` 分支
- **EULOGY.md**：pacPrism 的悼亡词，放在 memorial 分支
- **GitHub**：pacPrism repo 重命名为 frontier
- **保留**：`.sisyphus/` 研究文档、`.git/` 历史（在 memorial 分支）

### Metis Review（已处理）

- 项目位置/名称 → 用户决定：pacPrism → frontier
- 拓扑模型 → 指令中继 listen-server（用户约束：禁止权威服务器）
- Canvas2D vs WebGL → 默认 Canvas2D
- 目标玩家数 → 2-4

### Oracle Review（已处理）

- Tauri 2.x Channel API 用于本地客户端通信（不用 emit/listen）
- Rust 固定步长模拟（30Hz tokio task）
- TS 60FPS 渲染（rAF + 插值）
- tokio-tungstenite 做 WS 服务器
- 全状态 JSON 快照 @ 20Hz → **改为**：指令流中继（不传状态）

### 文件布局

```
frontier/
├── Cargo.toml                  # workspace 根
├── package.json
├── AGENTS.md
│
├── src-tauri/                  # Rust：模拟 + 网络
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── src/
│       ├── main.rs             # Tauri 入口
│       ├── lib.rs
│       │
│       ├── protocol.rs         # Command enum（所有指令类型）
│       ├── seed.rs             # seeded RNG + 世界生成入口
│       │
│       ├── sim/                # ★ 确定性模拟引擎（纯函数，零 IO）
│       │   ├── mod.rs          #   SimState + step(state, commands) -> state
│       │   ├── world.rs        #   世界状态（星图 / 天体 / 玩家）
│       │   ├── ship.rs         #   飞船 Euler 物理
│       │   ├── zone.rs         #   政区 + 影响力场
│       │   ├── alchemy.rs      #   恒星炼金反应
│       │   └── mining.rs       #   资源开采
│       │
│       ├── net/                # ★ 指令中继（不做模拟，不做权威）
│       │   ├── mod.rs          #   Relay trait: broadcast(cmd) / recv() -> cmd
│       │   ├── ws_relay.rs     #   v0: WebSocket 中继（全序广播）
│       │   └── libp2p.rs       #   v1: gossipsub（预留，不实现）
│       │
│       └── commands.rs         # Tauri commands（TS ↔ Rust 桥梁）
│
├── src/                        # TS：渲染 + 输入 + UI
│   ├── main.ts
│   ├── render/                 # Canvas2D 渲染本地 SimState
│   ├── input/                  # 玩家操作 → 生成 Command
│   └── ui/                     # HTML/CSS UI
│
└── test/
    └── smoke.sh                # 集成冒烟测试
```

---

## Work Objectives

### Core Objective

验证 frontier 的三个独特玩法机制（画笔政区 + 影响力竞争 + 恒星炼金）在"指令同步 + 本地确定性运算"架构下是否可行且有趣。

### Definition of Done

- [ ] pacPrism 重命名为 frontier，旧代码在 pacprism-memorial 分支
- [ ] EULOGY.md 在 memorial 分支
- [ ] 2 个 Tauri 实例在同一局域网能互连
- [ ] 两个玩家看到相同的种子生成世界
- [ ] 两个玩家能看到对方的飞船实时移动（指令同步）
- [ ] 玩家能画矢量多边形宣称区
- [ ] 影响力场正确计算并产生实占区
- [ ] 多玩家宣称重叠时竞争可见
- [ ] 能从行星开采材料
- [ ] 能往恒星扔材料触发反应产出新元素
- [ ] 能查看/管理自定义材料
- [ ] 断开一个客户端再重连，通过 seed + 指令重放追上当前状态

### Must Have

- Tauri 2.x + Rust + TS + Canvas2D 技术栈
- **指令与运算分离**：网络只传 Command，本地各自模拟
- **确定性模拟引擎**：`step(SimState, Vec<Command>) -> SimState`，纯函数，零 IO
- **seeded RNG**（ChaCha20Rng）：世界生成 + 所有随机性
- **种子世界生成**：相同 seed → 相同星图/天体/资源
- **Relay trait**：指令中继抽象，v0 WS 实现，v1 libp2p 替换
- **全序指令广播**：所有节点按相同顺序应用 Command
- 飞船 Euler 物理（确定性）
- 矢量多边形画笔工具
- 解析影响力公式（`strength = base / (1 + dist²·decay)`）
- rstar 空间索引
- 材料属性 schema
- 恒星炼金反应规则（预设配方 v0，确定性）
- JSON Command 协议

### Must NOT Have（Guardrails）

- ❌ **状态快照同步**（只传指令，不传状态）
- ❌ **权威服务器**（v0 listen-server 只中继指令，不跑权威模拟；所有节点各自模拟）
- ❌ CRDT/LWW/冲突解决（确定性模拟不需要合并）
- ❌ libp2p/gossipsub/Kademlia（v0 用 WS 中继，v1 再换）
- ❌ 粒子物理模拟（Noita 式）—— v0 是星图级别
- ❌ 3D 渲染/行星表面/无缝过渡
- ❌ ECS 框架（用 plain structs）
- ❌ 自定义物理引擎（Euler 积分够了）
- ❌ lockstep/rollback netcode
- ❌ 客户端预测/lag 补偿
- ❌ delta encoding（指令流不需要）
- ❌ 经济系统/交易/价格
- ❌ auth/accounts/加密/anti-cheat
- ❌ AI/bot 玩家
- ❌ 音效/音乐/asset pipeline
- ❌ 评论/注释（除非明确要求）
- ❌ WebGL（Canvas2D 先验证）
- ❌ 多语言（只用 Rust + TypeScript）
- ❌ 多 Cargo crate / 多 npm package（单 workspace）
- ❌ 非确定性随机（禁止 rand::thread_rng）

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed.

### Test Decision
- **Infrastructure exists**: NO（新项目）
- **Automated tests**: NO（手动测试为主）
- **Framework**: 无单元测试框架。验证通过 agent 执行的 QA 场景。

### QA Policy
每个任务包含 agent-executed QA 场景。
Evidence 保存到 `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`。

- **网络/API**: Bash (curl / wscat / Node.js ws) — 发指令，断言响应
- **渲染/UI**: Playwright — 加载 Tauri WebView, 操作, 截图
- **确定性验证**: Bash (cargo test) — 相同 seed + 相同 Command → 相同 SimState
- **集成**: Bash — 启动 host + N 个 fake WS client，验证指令中继 + 各自模拟一致

### 确定性验证（特殊）
每个涉及模拟的任务必须验证：两个独立 SimState 实例，喂相同 seed + 相同 Command 序列，产出 bit 级别相同的结果。

---

## Execution Strategy

### Vertical Slice 结构

```
Slice 1 — 架构脊柱（验证指令+运算分离可行）
├── T1: 仓库重构（pacPrism → frontier + EULOGY + memorial 分支）
├── T2: 类型 + Command enum + seeded RNG
├── T3: 确定性模拟引擎（纯函数 step）
├── T4: 种子世界生成
├── T5: Relay trait + Tauri Channel 中继
├── T6: WebSocket 指令中继
├── T7: TS Canvas2D 渲染本地 SimState
└── T8: 输入处理 → Command 生成 + 广播
→ Milestone: 2 玩家局域网，相同世界，看到对方飞船移动

Slice 2 — 领土政区（验证核心独特玩法 1）
├── T9: 画笔多边形工具
├── T10: 影响力场 + 实占区计算（确定性）
└── T11: 政区可视化
→ Milestone: 玩家能画边界，影响力竞争可见

Slice 3 — 资源 + 炼金（验证核心独特玩法 2 + 3）
├── T12: 材料系统 + schema
├── T13: 资源开采（确定性事件）
├── T14: 恒星炼金反应引擎（确定性）
└── T15: UGC 材料管理 UI
→ Milestone: 完整玩法循环可玩

Final Verification（4 并行 review）
├── F1: Plan compliance audit [oracle]
├── F2: Code quality review [unspecified-high]
├── F3: Real manual QA [unspecified-high]
└── F4: Scope fidelity check [deep]
```

### Parallel Execution Waves

```
Wave 1 (Start):
└── T1: 仓库重构 [quick]

Wave 2 (After T1 — foundation):
└── T2: 类型 + Command + seeded RNG [quick]

Wave 3 (After T2 — core, parallel):
├── T3: 确定性模拟引擎 [deep]
├── T4: 种子世界生成 [quick]
└── T12: 材料系统 + schema [quick]

Wave 4 (After T3 — networking, parallel):
├── T5: Relay + Tauri Channel 中继 [quick]
└── T6: WebSocket 指令中继 [quick]

Wave 5 (After T5+T6+T4 — rendering):
├── T7: TS Canvas2D 渲染 [visual-engineering]
├── T13: 资源开采（依赖 T3+T4+T12）[unspecified-high]
└── T14: 恒星炼金（依赖 T3+T4+T12）[deep]

Wave 6 (After T7):
├── T8: 输入处理 → Command [unspecified-high]
└── T15: UGC 材料管理 UI（依赖 T12+T14）[visual-engineering]

Wave 7 (After T8):
├── T9: 画笔多边形工具 [visual-engineering]
├── T10: 影响力场 + 实占区（依赖 T9）[deep]
└── T11: 政区可视化（依赖 T10）[visual-engineering]

Wave FINAL (After ALL):
├── F1: Plan compliance audit [oracle]
├── F2: Code quality review [unspecified-high]
├── F3: Real manual QA [unspecified-high]
└── F4: Scope fidelity check [deep]
```

Critical Path: T1 → T2 → T3 → T5 → T7 → T8 → T9 → T10 → F1-F4
Max Concurrent: 3 (Wave 3 & 5)

### Dependency Matrix

| Task | Depends On | Blocks |
|---|---|---|
| T1 | - | T2 |
| T2 | T1 | T3, T4, T12 |
| T3 | T2 | T5, T6, T13, T14 |
| T4 | T2 | T7(世界数据), T13, T14 |
| T5 | T3 | T7 |
| T6 | T3 | T7 |
| T7 | T4, T5, T6 | T8, T9, T11 |
| T8 | T7 | T9 |
| T9 | T7, T8 | T10, T11 |
| T10 | T9, T3 | T11 |
| T11 | T10 | - |
| T12 | T2 | T13, T14, T15 |
| T13 | T3, T4, T12 | - |
| T14 | T3, T4, T12 | T15 |
| T15 | T12, T14 | - |

### Agent Dispatch Summary

| Wave | Tasks | Profiles |
|---|---|---|
| 1 | T1 | quick |
| 2 | T2 | quick |
| 3 | T3, T4, T12 | deep, quick, quick |
| 4 | T5, T6 | quick × 2 |
| 5 | T7, T13, T14 | visual-engineering, unspecified-high, deep |
| 6 | T8, T15 | unspecified-high, visual-engineering |
| 7 | T9, T10, T11 | visual-engineering, deep, visual-engineering |
| FINAL | F1-F4 | oracle, unspecified-high × 2, deep |

---

## TODOs

> Implementation + QA = ONE Task. Never separate.
> EVERY task MUST have: Recommended Agent Profile + Parallelization info + QA Scenarios.

(_tasks appended below in batches_)

- [ ] 1. 仓库重构：pacPrism → frontier + memorial 分支

  **What to do**:
  - **Step 1: 归档旧代码到 pacprism-memorial 分支**
    ```bash
    cd /home/hxue/projets/pacPrism
    git add EULOGY.md
    git commit -m "docs: add eulogy for pacPrism"
    # 创建 memorial 分支并压缩所有历史成一个提交
    git checkout -b pacprism-memorial
    git reset --soft $(git commit-tree HEAD^{tree} -m "archive: pacPrism C++ transparent proxy (squashed, see EULOGY.md)")
    git checkout main
    ```
  - **Step 2: 重命名仓库**
    ```bash
    cd /home/hxue/projets
    mv pacPrism frontier
    cd frontier
    ```
  - **Step 3: GitHub repo 重命名**
    - 在 GitHub 设置里把 `tzbkk/pacPrism` 重命名为 `tzbkk/frontier`
    - 旧 URL 自动 redirect
    - 更新 git remote：`git remote set-url origin git@github.com:tzbkk/frontier.git`
  - **Step 4: 删除 C++ 代码和附属文件**
    ```bash
    rm -rf src/ include/ test/ config/ build/ cmake/ cxxopts/ scripts/ docs/ devlog_zh/ assets/
    rm -f Makefile CMakeLists.txt CMakePresets.json vcpkg.json .gitmodules package.json package-lock.json
    # 保留：.git/ .sisyphus/ AGENTS.md EULOGY.md README.md（待重写） LICENSE
    ```
  - **Step 5: 初始化 Tauri 2.x 项目**
    ```bash
    pnpm create tauri-app .  # 选 Rust + TypeScript 模板
    ```
  - **Step 6: 更新 AGENTS.md**
    - 从 C++ 规范改为 Rust + TS 规范
    - 保留：snake_case functions, PascalCase types, m_ prefix, K&R braces, 4 spaces, no comments
  - **Step 7: 重写 README.md**
    - frontier 项目说明（2D 太空政区策略游戏）
  - **Step 8: 初始提交**
    ```bash
    git add -A
    git commit -m "initial: frontier (rename from pacPrism, clean start)"
    git push origin main
    git push origin pacprism-memorial
    ```

  **Must NOT do**:
  - 不删除 .sisyphus/（研究文档 + plans）
  - 不删除 pacprism-memorial 分支
  - 不删除 EULOGY.md
  - 不保留任何 C++ 构建产物
  - 不创建多于一个 Cargo crate 或 npm package

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: [`git-master`]
    - `git-master`: 复杂 git 操作（squash, branch, remote rename）

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 1 (solo)
  - **Blocks**: T2（所有后续）
  - **Blocked By**: None

  **References**:
  - **EULOGY.md**: `/home/hxue/projets/pacPrism/EULOGY.md` — 已写好的悼亡词
  - **保留的文件**: `.sisyphus/research/*.md`（9 份）、`.sisyphus/plans/v0-prototype.md`（本 plan）
  - **Tauri 2.x setup**: `https://tauri.app/start/`
  - **AGENTS.md**: 当前是 C++ 规范，需改为 Rust+TS

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: pacprism-memorial 分支存在且有 EULOGY
    Tool: Bash
    Steps:
      1. git branch --list pacprism-memorial
      2. git log pacprism-memorial --oneline
      3. git show pacprism-memorial:EULOGY.md | head -5
    Expected Result: 分支存在，1 个提交（squashed），EULOGY.md 可读
    Evidence: .sisyphus/evidence/task-1-memorial-branch.txt

  Scenario: Tauri 项目编译成功
    Tool: Bash
    Steps:
      1. cd /home/hxue/projets/frontier
      2. cargo build --release
    Expected Result: exit 0，target/release/frontier 存在
    Evidence: .sisyphus/evidence/task-1-cargo-build.txt

  Scenario: Tauri dev 启动窗口
    Tool: Bash
    Steps:
      1. pnpm tauri dev &（timeout 15s）
      2. 等待 10s
      3. pgrep -f "tauri" 检查存活
      4. kill
    Expected Result: 进程存活 ≥10s
    Evidence: .sisyphus/evidence/task-1-tauri-dev.txt

  Scenario: C++ 代码完全清除
    Tool: Bash
    Steps:
      1. find /home/hxue/projets/frontier -name "*.cpp" -o -name "*.hpp" -o -name "CMakeLists.txt"
    Expected Result: 零个 C++ 文件残留
    Evidence: .sisyphus/evidence/task-1-no-cpp.txt

  Scenario: .sisyphus 研究文档保留
    Tool: Bash
    Steps:
      1. ls .sisyphus/research/*.md | wc -l
    Expected Result: 9（或更多）个 .md 文件
    Evidence: .sisyphus/evidence/task-1-research-preserved.txt
  ```

  **Commit**: YES
  - Message: `initial: frontier (rename from pacPrism, clean start)`
  - Pre-commit: `cargo build && pnpm build`

- [ ] 2. 类型定义 + Command enum + seeded RNG

  **What to do**:
  - 在 `src-tauri/src/protocol.rs` 定义所有指令类型：
    - `Command` enum（**网络只传这个**）：
      ```rust
      #[derive(Serialize, Deserialize, Clone, Debug)]
      pub enum Command {
          Hello { name: String },
          Move { player: PlayerId, target: Vec2 },
          PaintZone { player: PlayerId, polygon: Vec<Vec2> },
          Mine { player: PlayerId, body_id: u64 },
          ThrowMaterial { player: PlayerId, star_id: u64, material_id: MaterialId, amount: f64 },
      }
      ```
    - `PlayerId = u64`
    - `MaterialId = u64`
    - `Vec2 { x: f64, y: f64 }`（derive Serialize/Deserialize/Clone/Copy/Debug/PartialEq）
    - `Tick = u64`（全局单调递增序号）
    - `Seed = u64`（世界种子）
  - 在 `src-tauri/src/seed.rs` 定义 seeded RNG：
    ```rust
    use rand_chacha::ChaCha20Rng;
    use rand::SeedableRng;
    pub type WorldRng = ChaCha20Rng;
    pub fn from_seed(seed: Seed) -> WorldRng { ChaCha20Rng::seed_from_u64(seed) }
    ```
  - 定义常量：`SIM_HZ = 30`、`MAP_SIZE = 10000.0`、`SHIP_SPEED = 200.0`、`INFLUENCE_DECAY = 0.0001`、`INFLUENCE_BASE = 100.0`
  - 定义 `OrderedCommand { tick: Tick, seq: u64, cmd: Command }`（全序广播用，host 打序号）
  - 所有类型 derive `Serialize, Deserialize`（serde_json）
  - **不定义 GameSnapshot**（不传状态，只传指令）

  **Must NOT do**:
  - 不定义 GameSnapshot / StateSnapshot / 任何状态同步类型
  - 不定义 CRDT/LWW 类型
  - 不用 rand::thread_rng（禁止非确定性随机）
  - 不加注释

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 2 (solo)
  - **Blocks**: T3, T4, T12
  - **Blocked By**: T1

  **References**:
  - **架构原则**: 本 plan Context — "指令与运算分离"、"确定性模拟"
  - **rand_chacha**: `https://docs.rs/rand_chacha` — 确定性 PRNG
  - **serde**: `https://serde.rs/derive.html`

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Command JSON round-trip
    Tool: Bash (cargo test)
    Steps:
      1. 创建 Command::Move { player: 1, target: Vec2 { x: 500.0, y: 300.0 } }
      2. serde_json::to_string → from_str
      3. assert_eq
    Expected Result: round-trip 后完全一致
    Evidence: .sisyphus/evidence/task-2-command-roundtrip.txt

  Scenario: seeded RNG 确定性
    Tool: Bash (cargo test)
    Steps:
      1. rng_a = from_seed(42), rng_b = from_seed(42)
      2. 各取 100 个随机数
      3. assert 完全相同
    Expected Result: 两个 RNG 产出完全相同的序列
    Evidence: .sisyphus/evidence/task-2-rng-deterministic.txt

  Scenario: 不同 seed 产出不同序列
    Tool: Bash (cargo test)
    Steps:
      1. rng_a = from_seed(42), rng_b = from_seed(999)
      2. 各取 100 个随机数
      3. assert 不完全相同
    Expected Result: 不同 seed → 不同序列
    Evidence: .sisyphus/evidence/task-2-rng-different-seeds.txt

  Scenario: 拒绝无效 Command
    Tool: Bash (cargo test)
    Steps:
      1. JSON: {"InvalidVariant":{}}
      2. from_str::<Command>
      3. assert is_err
    Expected Result: 反序列化失败
    Evidence: .sisyphus/evidence/task-2-invalid-command.txt
  ```

  **Commit**: YES
  - Message: `feat(protocol): Command enum + seeded RNG types`
  - Files: `src-tauri/src/protocol.rs`, `src-tauri/src/seed.rs`, `src-tauri/Cargo.toml`
  - Pre-commit: `cargo build`

- [ ] 3. 确定性模拟引擎（纯函数）

  **What to do**:
  - 在 `src-tauri/src/sim/mod.rs` 定义核心类型和引擎：
    ```rust
    pub struct SimState {
        pub tick: Tick,
        pub seed: Seed,
        pub ships: HashMap<PlayerId, Ship>,
        pub bodies: HashMap<u64, CelestialBody>,
        pub zones: HashMap<u64, Zone>,
        pub materials: HashMap<MaterialId, MaterialDef>,
        pub inventories: HashMap<PlayerId, HashMap<MaterialId, f64>>,
        pub next_entity_id: u64,
    }

    pub struct Ship {
        pub pos: Vec2,
        pub vel: Vec2,
        pub angle: f64,
        pub target: Option<Vec2>,
    }

    pub struct CelestialBody {
        pub pos: Vec2,
        pub radius: f64,
        pub body_type: BodyType, // Star | Planet
        pub owner: Option<PlayerId>,
        pub resources: HashMap<MaterialId, f64>,
    }

    pub struct Zone {
        pub polygon: Vec<Vec2>,
        pub claimant: PlayerId,
        pub influence_radius: f64,
    }
    ```
  - 实现 `step` 核心函数：
    ```rust
    /// 纯函数。相同输入 → 相同输出。零 IO。
    pub fn step(state: &mut SimState, commands: &[OrderedCommand], dt: f64) {
        // 1. commands 已按 seq 排序（Relay 层保证）
        // 2. 逐个应用 command
        for oc in commands {
            apply_command(state, &oc.cmd);
        }
        // 3. 更新物理
        update_physics(state, dt);
        // 4. tick += 1
        state.tick += 1;
    }
    ```
  - 实现 `apply_command`（在 `sim/commands.rs`）：
    - `Hello`：创建新 Ship（位置用 seeded RNG 确定性选取），分配 PlayerId
    - `Move`：设置 ship.target
    - `PaintZone`：创建/覆盖 Zone
    - `Mine`：设置 mining_target（实际开采在 update_physics 中每 tick 处理）
    - `ThrowMaterial`：扣减库存，查询反应表，产出新材料
  - 实现 `update_physics`（在 `sim/physics.rs`）：
    - 飞船 Euler 积分：有 target → 朝 target 加速 → 到达后停止
    - 开采：有 mining_target → 检查距离/实占权 → 扣资源/加库存
    - **所有计算用 f64（不用 f32，确保精度一致）**
    - **无随机性**（或用 seeded RNG，状态存在 SimState 里确保确定性）
  - 实现 `init_state(seed: Seed) -> SimState`：创建空状态 + 生成世界（调用 T4）

  **Must NOT do**:
  - 不做 IO（不读文件、不碰网络、不 print）
  - 不用 thread_rng / SystemTime / 任何非确定性源
  - 不做 ECS 框架
  - 不做碰撞检测（v0）
  - 不做影响力计算（T10 的任务）
  - 不做恒星炼金反应表（T14 的任务，但 apply_command 要有占位调用）

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: 核心模拟引擎，确定性保证，多文件交互
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T4、T12 并行）
  - **Parallel Group**: Wave 3
  - **Blocks**: T5, T6, T13, T14
  - **Blocked By**: T2

  **References**:
  - **架构原则**: 本 plan — "确定性模拟"、"step 是纯函数"
  - **协议类型**: T2 的 `Command`, `OrderedCommand`, `Vec2`, `PlayerId`
  - **seed**: T2 的 `from_seed()`, `WorldRng`

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: step 是确定性纯函数
    Tool: Bash (cargo test)
    Steps:
      1. state_a = init_state(42), state_b = init_state(42)
      2. commands = [Move{player:1, target:(100,0)}, Move{player:2, target:(200,0)}]
      3. step(&mut state_a, &commands, 1.0/30.0)
      4. step(&mut state_b, &commands, 1.0/30.0)
      5. assert_eq!(state_a, state_b)  // bit 级别相同
    Expected Result: 两个独立 state 完全一致
    Failure Indicators: 任何字段不同（浮点不一致、随机不一致）
    Evidence: .sisyphus/evidence/task-3-deterministic-step.txt

  Scenario: 飞船向目标移动
    Tool: Bash (cargo test)
    Steps:
      1. ship at (0,0), target = (1000, 0)
      2. step 10 次（dt = 1/30）
      3. 检查 ship.pos.x
    Expected Result: pos.x ≈ 66.7（200 * 10/30）
    Evidence: .sisyphus/evidence/task-3-ship-move.txt

  Scenario: 不同 Command 序列 → 不同结果
    Tool: Bash (cargo test)
    Steps:
      1. state_a = init_state(42), state_b = init_state(42)
      2. step(&mut state_a, &[Move{player:1, target:(100,0)}])
      3. step(&mut state_b, &[Move{player:1, target:(0,100)}])
      4. assert state_a.ships[1].pos != state_b.ships[1].pos
    Expected Result: 不同指令 → 不同状态
    Evidence: .sisyphus/evidence/task-3-different-commands.txt

  Scenario: Hello 创建确定性飞船
    Tool: Bash (cargo test)
    Steps:
      1. state_a = init_state(42), state_b = init_state(42)
      2. step(&mut state_a, &[Hello{name:"Alice".into()}])
      3. step(&mut state_b, &[Hello{name:"Alice".into()}])
      4. assert_eq!(state_a.ships, state_b.ships)  // 初始位置相同（seeded）
    Expected Result: 飞船初始位置确定性生成
    Evidence: .sisyphus/evidence/task-3-hello-deterministic.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): deterministic simulation engine (pure step function)`
  - Files: `src-tauri/src/sim/mod.rs`, `src-tauri/src/sim/commands.rs`, `src-tauri/src/sim/physics.rs`
  - Pre-commit: `cargo test`

- [ ] 4. 种子世界生成

  **What to do**:
  - 在 `src-tauri/src/sim/world_gen.rs` 实现：
    ```rust
    pub fn generate_bodies(seed: Seed) -> Vec<CelestialBody> {
        let mut rng = from_seed(seed);
        let mut bodies = Vec::new();
        let star_count = 3; // 固定数量（v0）
        let planet_count = 7;
        // 生成恒星：大半径（200-500），随机位置（最小间距）
        // 生成行星：中半径（50-150），随机位置，分配材料资源
        bodies
    }

    pub fn generate_base_materials() -> Vec<MaterialDef> {
        // 固定的 10 种基础材料（无随机性）
        // Iron, Water, Carbon, Silicon, Copper, Hydrogen, Oxygen, Helium, Gold, Uranium
    }

    pub fn assign_resources(body: &mut CelestialBody, rng: &mut WorldRng) {
        // 用 seeded RNG 给行星分配 2-4 种材料 + 储量（100-10000）
        // 相同 seed → 相同分配
    }
    ```
  - 天体生成约束：
    - 3 颗恒星（大圆面，radius 200-500）
    - 7 颗行星（中圆面，radius 50-150）
    - 位置在 MAP_SIZE 范围内随机分布
    - 最小间距：bodies 之间不重叠（distance > r1 + r2 + 100）
    - 用 Poisson disk sampling 或简单的 rejection sampling（v0 后者够了）
  - 在 `init_state(seed)` 中调用 `generate_bodies(seed)` 填充 `state.bodies`

  **Must NOT do**:
  - 不用 thread_rng（必须 seeded）
  - 不做天体物理（轨道/引力）
  - 不做程序化纹理/外观
  - 不做 LOD

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T3、T12 并行）
  - **Parallel Group**: Wave 3
  - **Blocks**: T7（渲染需要世界数据）, T13, T14
  - **Blocked By**: T2

  **References**:
  - **seed**: T2 的 `from_seed()`, `WorldRng`, `Seed`
  - **类型**: T2 的 `CelestialBody`, `BodyType`, `MaterialDef`（MaterialDef 在 T12 定义，这里用占位或前向声明）

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: 相同 seed 生成相同世界
    Tool: Bash (cargo test)
    Steps:
      1. bodies_a = generate_bodies(42)
      2. bodies_b = generate_bodies(42)
      3. assert_eq!(bodies_a, bodies_b)
    Expected Result: bit 级别相同
    Evidence: .sisyphus/evidence/task-4-same-seed.txt

  Scenario: 不同 seed 生成不同世界
    Tool: Bash (cargo test)
    Steps:
      1. bodies_a = generate_bodies(42)
      2. bodies_b = generate_bodies(999)
      3. assert bodies_a != bodies_b
    Expected Result: 不同
    Evidence: .sisyphus/evidence/task-4-different-seed.txt

  Scenario: 天体不重叠
    Tool: Bash (cargo test)
    Steps:
      1. bodies = generate_bodies(42)
      2. 检查所有 body 对之间 distance > r1 + r2 + 100
    Expected Result: 零重叠
    Evidence: .sisyphus/evidence/task-4-no-overlap.txt

  Scenario: 行星有资源
    Tool: Bash (cargo test)
    Steps:
      1. bodies = generate_bodies(42)
      2. 检查每个 Planet 类型的 body.resources 非空（2-4 种）
    Expected Result: 每个行星都有材料资源
    Evidence: .sisyphus/evidence/task-4-planet-resources.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): seeded world generation (bodies + resources)`
  - Files: `src-tauri/src/sim/world_gen.rs`
  - Pre-commit: `cargo test`

- [ ] 5. Relay trait + Tauri 本地桥接

  **What to do**:
  - 在 `src-tauri/src/net/mod.rs` 定义中继抽象：
    ```rust
    /// 指令中继 trait。v0 WS 实现，v1 libp2p 替换。
    /// 不做模拟，不做权威。只转发 Command。
    pub trait Relay: Send + Sync {
        async fn broadcast(&self, cmd: &OrderedCommand);
    }
    ```
  - 在 `src-tauri/src/net/local_bridge.rs` 实现本地桥接：
    - **Command 收集**：Tauri command `send_command(cmd: Command)` → 推入本地输入队列
    - **SimState 推送**：模拟引擎每 tick 后，把渲染相关的 SimState 子集推给 TS（通过 Tauri Channel）
    - 注意：**这是本地渲染推送，不是网络状态同步**。每个节点各自推给自己的 TS。
  - 定义 `RenderState`（从 SimState 提取的渲染子集）：
    ```rust
    pub struct RenderState {
        pub tick: Tick,
        pub ships: Vec<ShipSnap>,    // 所有飞船的位置/朝向
        pub bodies: Vec<BodySnap>,   // 天体
        pub zones: Vec<ZoneSnap>,    // 政区
        pub control_grid: Vec<Option<PlayerId>>, // 实占区网格
        pub inventory: HashMap<MaterialId, f64>,  // 本地玩家库存
    }
    ```
  - 定义 Tauri command：
    - `subscribe_state(on_state: Channel<RenderState>) -> PlayerId`
    - `send_command(cmd: Command)`
    - `get_seed() -> Seed`
  - 在 `lib.rs` 注册 commands

  **Must NOT do**:
  - 不在本地桥接里做模拟（sim 在 T3）
  - 不用 emit/listen（用 Channel）
  - 不做网络通信（WS 在 T6）
  - 不传完整 SimState（只传 RenderState 子集）

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T6 并行）
  - **Parallel Group**: Wave 4
  - **Blocks**: T7
  - **Blocked By**: T3

  **References**:
  - **Oracle 建议**: 本 plan — "Tauri Channel API"
  - **sim 类型**: T3 的 `SimState`
  - **协议**: T2 的 `Command`, `OrderedCommand`
  - **Tauri Channel**: `https://v2.tauri.app/develop/calling-rust/#channels`

  **Acceptance Criteria**:

  **QA Scenarios**:

  ```
  Scenario: TS 收到 RenderState
    Tool: Playwright
    Steps:
      1. 加载 Tauri WebView
      2. invoke('subscribe_state', { onState: channel })
      3. 等待 500ms
      4. 检查 window.__renderState
    Expected Result: renderState 不为 null，tick > 0
    Evidence: .sisyphus/evidence/task-5-render-state.png

  Scenario: 本地 Command 到达 sim
    Tool: Playwright
    Steps:
      1. invoke('send_command', { cmd: Move{player:1, target:(500,300)} })
      2. 等待 1s
      3. 检查 RenderState 中飞船位置
    Expected Result: 飞船朝 (500,300) 移动
    Evidence: .sisyphus/evidence/task-5-local-command.png

  Scenario: get_seed 返回确定性种子
    Tool: Playwright
    Steps:
      1. invoke('get_seed')
      2. 两次启动获取 seed
    Expected Result: 相同 seed（或可配置）
    Evidence: .sisyphus/evidence/task-5-seed.txt
  ```

  **Commit**: YES
  - Message: `feat(net): Relay trait + Tauri local bridge (Channel + commands)`
  - Files: `src-tauri/src/net/mod.rs`, `src-tauri/src/net/local_bridge.rs`, `src-tauri/src/commands.rs`
  - Pre-commit: `cargo build`

- [ ] 6. WebSocket 指令中继

  **What to do**:
  - 在 `src-tauri/src/net/ws_relay.rs` 实现 WS 中继：
    - **星型拓扑**：host 开 WS 服务器，其他玩家连接到 host
    - host 模式：监听 `0.0.0.0:<PORT>`，接受连接
    - client 模式：连接到 `ws://<host-ip>:<PORT>`
    - 配置：Tauri 启动时指定 `--host`（当 host）或 `--connect <ip>`（当 client）
  - **全序广播**（host 端）：
    ```rust
    // host 收到 Command（本地或远程）后：
    // 1. 打全局递增 seq 序号
    // 2. 广播 OrderedCommand { tick, seq, cmd } 给所有连接的客户端
    // 所有节点按 seq 顺序应用 → 确定性
    ```
  - **client 端**：
    - 把本地 Command 发给 host（未打序号）
    - 从 host 收 OrderedCommand → 放入本地 sim 输入队列
  - **host 端自己的 Command**：
    - 本地生成 → 自己打序号 → 放入本地 sim 输入队列 + 广播给远程客户端
  - 连接管理：客户端断开时清理，不影响其他客户端
  - 用 `tokio_tungstenite` + `tokio`

  **Must NOT do**:
  - 不做 WSS/TLS（局域网明文）
  - 不做 auth/token
  - 不做 ping/pong 心跳
  - 不做重连
  - 不传状态快照（只传 Command）
  - 不在 WS 层做模拟

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T5 并行）
  - **Parallel Group**: Wave 4
  - **Blocks**: T7
  - **Blocked By**: T3

  **References**:
  - **架构原则**: 本 plan — "指令中继"、"全序广播"
  - **协议**: T2 的 `OrderedCommand`
  - **tokio-tungstenite**: `https://docs.rs/tokio-tungstenite`

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: client 连接 host 并收到序号 Command
    Tool: Bash (Node.js ws)
    Preconditions: host Tauri 运行，WS 服务器在 :9876
    Steps:
      1. ws 连接 ws://localhost:9876
      2. 发送 {"Hello":{"name":"Bob"}}
      3. 等待 500ms
      4. 读取收到的消息
    Expected Result: 收到 OrderedCommand（带 tick + seq），不是裸 Command
    Evidence: .sisyphus/evidence/task-6-ws-connect.txt

  Scenario: 全序广播保证
    Tool: Bash (Node.js ws × 2)
    Steps:
      1. client A 和 B 都连接 host
      2. A 发送 3 个 Command，B 发送 2 个
      3. 检查 A 和 B 收到的 OrderedCommand 序列
    Expected Result: A 和 B 收到完全相同的 seq 序列（全序一致）
    Evidence: .sisyphus/evidence/task-6-total-order.txt

  Scenario: 客户端断开不影响其他客户端
    Tool: Bash (Node.js ws × 2)
    Steps:
      1. A 和 B 连接
      2. A 断开
      3. B 继续发送 Command
      4. 检查 B 是否仍收到广播
    Expected Result: B 不受影响，继续收 OrderedCommand
    Evidence: .sisyphus/evidence/task-6-disconnect-resilience.txt

  Scenario: 不传状态快照
    Tool: Bash (grep)
    Steps:
      1. grep -r "GameSnapshot\|StateSnapshot\|RenderState" src-tauri/src/net/ws_relay.rs
    Expected Result: 零匹配（WS 层只传 Command/OrderedCommand）
    Evidence: .sisyphus/evidence/task-6-no-state-sync.txt
  ```

  **Commit**: YES
  - Message: `feat(net): WebSocket command relay (star topology, total-order broadcast)`
  - Files: `src-tauri/src/net/ws_relay.rs`, `src-tauri/src/net/mod.rs`, `src-tauri/Cargo.toml`
  - Pre-commit: `cargo build`

- [ ] 7. TS Canvas2D 渲染本地 SimState

  **What to do**:
  - 在 `src/render/mod.ts` 实现 Canvas2D 渲染器：
    - 从 Tauri Channel 接收 `RenderState`（30Hz，T5 推送）
    - 维护双快照缓冲（snap_old, snap_new），在两者之间线性插值
    - `requestAnimationFrame` 60FPS 循环：获取插值状态 → 清屏 → 渲染
  - 渲染顺序：
    1. 星空背景（黑色 + seeded 随机白点，seed 来自 RenderState）
    2. 天体（恒星 = 径向渐变大圆；行星 = 纯色圆面 + 名称标签）
    3. 飞船（三角形 + 方向指示 + 玩家名称）
  - 相机系统：跟随本地玩家飞船，鼠标滚轮缩放（0.1x-5x），右键拖拽平移
  - 世界坐标 ↔ 屏幕坐标转换

  **Must NOT do**:
  - 不用 WebGL（Canvas2D）
  - 不用 PixiJS/Three.js/konva
  - 不做粒子效果
  - 不在 TS 里做模拟逻辑（TS 只渲染）

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
  - **Skills**: [`playwright`]

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T13、T14 并行，Wave 5）
  - **Blocks**: T8, T9, T11
  - **Blocked By**: T4, T5, T6

  **References**:
  - **RenderState**: T5 的 `RenderState` 类型
  - **世界数据**: T4 的 `generate_bodies`
  - **Canvas2D**: MDN Canvas API

  **Acceptance Criteria**:

  **QA Scenarios**:

  ```
  Scenario: Canvas 渲染天体和飞船
    Tool: Playwright
    Steps:
      1. 加载 Tauri WebView
      2. 等待 1s
      3. 截图
    Expected Result: 截图显示星空背景 + 天体圆面 + 飞船
    Evidence: .sisyphus/evidence/task-7-render.png

  Scenario: 双快照插值平滑
    Tool: Playwright
    Steps:
      1. 飞船正在移动
      2. 连续截图 T=0, T=200ms
      3. 对比位置
    Expected Result: 飞船位置平滑变化
    Evidence: .sisyphus/evidence/task-7-interpolation.png

  Scenario: 相机跟随
    Tool: Playwright
    Steps:
      1. 飞船有远处 target
      2. 等待 2s
      3. 截图
    Expected Result: 飞船仍在视口中心附近
    Evidence: .sisyphus/evidence/task-7-camera.png

  Scenario: 60FPS 渲染
    Tool: Playwright (Performance trace)
    Steps:
      1. 记录 5 秒 performance trace
      2. 分析 FPS
    Expected Result: ≥45 FPS
    Evidence: .sisyphus/evidence/task-7-fps.json
  ```

  **Commit**: YES
  - Message: `feat(render): Canvas2D renderer + RenderState interpolation`
  - Files: `src/render/mod.ts`, `src/render/bodies.ts`, `src/render/ships.ts`
  - Pre-commit: `pnpm build`

- [ ] 8. 输入处理 → Command 生成 + 广播

  **What to do**:
  - 在 `src/input/mod.ts` 实现输入处理：
    - 左键点击 → 世界坐标 → `invoke('send_command', { cmd: Move { target } })`
    - 空格 → `invoke('send_command', { cmd: Move { target: 当前位置 } })`（停止）
    - 右键拖拽 → 相机平移（不发 Command）
    - 滚轮 → 缩放（不发 Command）
  - **关键设计**：TS 不直接操作飞船。TS 只生成 Command，交给 Rust sim 引擎处理。
  - 输入节流：Move 最多 10Hz
  - 鼠标世界坐标计算：用相机变换矩阵逆

  **Must NOT do**:
  - 不在 TS 里做飞船物理
  - 不直接修改 RenderState（那是只读的）
  - 不做键盘 WASD 移动（v0 只点击）
  - 不做客户端预测

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: [`playwright`]

  **Parallelization**:
  - **Can Run In Parallel**: YES（与 T15 并行，Wave 6）
  - **Blocks**: T9
  - **Blocked By**: T7

  **References**:
  - **渲染器**: T7 的相机矩阵（screen-to-world 转换）
  - **Command 类型**: T2 的 `Command::Move`
  - **Tauri command**: T5 的 `send_command`

  **Acceptance Criteria**:

  **QA Scenarios**:

  ```
  Scenario: 点击生成 Move Command
    Tool: Playwright
    Steps:
      1. 点击 Canvas (400, 300)
      2. 等待 2s
      3. 截图
    Expected Result: 飞船朝点击位置移动
    Evidence: .sisyphus/evidence/task-8-click-move.png

  Scenario: 输入节流
    Tool: Playwright
    Steps:
      1. 100ms 内快速点击 10 次
      2. 检查 invoke('send_command') 调用次数
    Expected Result: 最多 2 次（10Hz 节流）
    Evidence: .sisyphus/evidence/task-8-throttle.txt

  Scenario: 远程玩家看到移动
    Tool: Bash (Node.js ws)
    Steps:
      1. Node.js ws 连接 host
      2. 发送 Hello
      3. host 玩家点击移动
      4. 检查远程是否收到 Move OrderedCommand
    Expected Result: 远程收到相同 OrderedCommand → 本地 sim 应用 → 飞船移动
    Evidence: .sisyphus/evidence/task-8-remote-sees-move.txt

  Scenario: 空格停止
    Tool: Playwright
    Steps:
      1. 飞船移动中
      2. 按空格
      3. 等待 1s
      4. 检查飞船速度
    Expected Result: 速度归零
    Evidence: .sisyphus/evidence/task-8-stop.png
  ```

  **Commit**: YES
  - Message: `feat(input): mouse → Command generation + broadcast`
  - Files: `src/input/mod.ts`, `src/main.ts`
  - Pre-commit: `pnpm build`

- [ ] 9. 画笔多边形工具

  **What to do**:
  - TS（`src/tools/paint.ts`）：
    - 按 P 进入画笔模式
    - 左键点击 → 添加多边形顶点（世界坐标）
    - 显示虚线连接 + 半透明填充预览
    - Enter / 点击第一个顶点 → 闭合 → `invoke('send_command', { cmd: PaintZone { polygon } })`
    - Escape → 取消
    - 限制：3-50 顶点，阻止自相交（简单检测）
  - Rust（`sim/commands.rs` 扩展）：
    - `apply_command` 处理 `PaintZone`：创建/覆盖 Zone（每玩家一个宣称区）
    - 设置 influence_radius = 多边形外接圆半径

  **Must NOT do**:
  - 不做布尔运算 / 贝塞尔曲线 / 孔洞
  - 不做多政区（每玩家一个）

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
  - **Skills**: [`playwright`]
  - **Parallelization**: Wave 7 | Blocks: T10, T11 | Blocked By: T7, T8

  **References**: T7 渲染器, T2 `Command::PaintZone`, T3 `apply_command`

  **QA Scenarios**:
  ```
  Scenario: 画三角形政区
    Tool: Playwright
    Steps: 按 P → 点击 3 点 → Enter → 等待 500ms → 截图
    Expected Result: 三角形多边形可见
    Evidence: .sisyphus/evidence/task-9-paint-triangle.png

  Scenario: 最少顶点验证
    Steps: 按 P → 点击 2 点 → Enter
    Expected Result: 不发送 Command（< 3 顶点）
    Evidence: .sisyphus/evidence/task-9-min-vertices.txt

  Scenario: 远程玩家看到相同政区
    Steps: host 画三角形 → 远程收到 PaintZone OrderedCommand → 远程 sim 应用
    Expected Result: 两个节点的 zones 完全相同（确定性）
    Evidence: .sisyphus/evidence/task-9-deterministic-zone.txt
  ```

  **Commit**: YES
  - Message: `feat(tools): paint-brush polygon zone creation`
  - Files: `src/tools/paint.ts`, `src-tauri/src/sim/commands.rs`

- [ ] 10. 影响力场 + 实占区计算（确定性）

  **What to do**:
  - 在 `src-tauri/src/sim/influence.rs`：
    - 解析影响力公式：`influence(source, point) = INFLUENCE_BASE / (1.0 + dist_sq * INFLUENCE_DECAY)`
    - source = Zone 多边形 centroid
    - 实占区网格：`GRID_W × GRID_H`（200×200，每格 50 单位）
    - 每格 `argmax_player(influence)` = 实占者；相等按 PlayerId 字典序 tiebreak
    - **确定性保证**：相同 zones → 相同 control_grid
    - 每 10 ticks 更新一次（在 `update_physics` 中调用）
  - 在 SimState 中存储 `control_grid: Vec<Option<PlayerId>>`
  - RenderState 中加入 control_grid（T5 的 RenderState 扩展）

  **Must NOT do**:
  - 不做 PDE 扩散 / 自适应网格
  - 不用非确定性随机

  **Recommended Agent Profile**:
  - **Category**: `deep`
  - **Skills**: []
  - **Parallelization**: Wave 7 | Blocks: T11 | Blocked By: T9, T3

  **References**: T3 `SimState`, T9 `Zone`, T2 `INFLUENCE_DECAY/BASE`

  **QA Scenarios**:
  ```
  Scenario: 确定性——相同 zones → 相同 control_grid
    Tool: Bash (cargo test)
    Steps: state_a/b = init(42) + 相同 PaintZone → update_physics → assert control_grid 相同
    Expected Result: bit 级别一致
    Evidence: .sisyphus/evidence/task-10-deterministic.txt

  Scenario: 两玩家重叠竞争
    Steps: A 宣称 (0,0), B 宣称 (1000,0) → 检查 (500,0) 实占者
    Expected Result: 影响力高的赢，相等时 PlayerId tiebreak
    Evidence: .sisyphus/evidence/task-10-overlap.txt

  Scenario: 网格更新性能
    Steps: 4 玩家各 1 Zone → 更新 200×200 → 测耗时
    Expected Result: < 5ms
    Evidence: .sisyphus/evidence/task-10-perf.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): deterministic influence field + control grid`
  - Files: `src-tauri/src/sim/influence.rs`, `src-tauri/src/sim/physics.rs`

- [ ] 11. 政区可视化

  **What to do**:
  - TS（`src/render/zones.ts`）：
    - 渲染宣称区边界：多边形描边（玩家颜色，虚线）
    - 渲染实占区：control_grid 着色（每格按实占者颜色半透明填充）
    - 玩家颜色：PlayerId hash → 固定调色板
    - 重叠争议区：影响力差值 < epsilon → 特殊纹理

  **Must NOT do**:
  - 不做热力图渐变 / 动画过渡

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
  - **Skills**: [`playwright`]
  - **Parallelization**: Wave 7 | Blocks: None | Blocked By: T10

  **References**: T10 `control_grid`, T7 渲染器

  **QA Scenarios**:
  ```
  Scenario: 单玩家政区显示
    Tool: Playwright | 截图 | Expected: 三角形描边 + 半透明填充
    Evidence: .sisyphus/evidence/task-11-single.png

  Scenario: 两玩家重叠
    Steps: A/B 各画重叠三角形 → 截图
    Expected: 两色区域 + 争议区标记
    Evidence: .sisyphus/evidence/task-11-overlap.png

  Scenario: 远程节点看到相同政区
    Steps: host 画政区 → 远程 sim 算出相同 control_grid → 截图对比
    Expected: 两节点渲染相同政区
    Evidence: .sisyphus/evidence/task-11-deterministic-render.png
  ```

  **Commit**: YES
  - Message: `feat(render): zone visualization + control grid coloring`
  - Files: `src/render/zones.ts`, `src/render/mod.ts`

- [ ] 12. 材料系统 + schema

  **What to do**:
  - 在 `src-tauri/src/sim/materials.rs`：
    - `MaterialDef { id: MaterialId, name: String, density: f64, melting_point: f64, reactivity: f64, color: [u8;3], is_custom: bool }`
    - 10 种基础材料（Iron/Water/Carbon/Silicon/Copper/Hydrogen/Oxygen/Helium/Gold/Uranium）
    - `generate_base_materials() -> Vec<MaterialDef>`（固定，无随机）
    - 在 `init_state` 中初始化 `state.materials`
  - 行星资源分配已在 T4 的 `assign_resources` 中完成

  **Must NOT do**:
  - 不做材料物理模拟 / 交互反应 / decay

  **Recommended Agent Profile**:
  - **Category**: `quick` | **Skills**: []
  - **Parallelization**: Wave 3（与 T3/T4 并行）| Blocks: T13, T14, T15 | Blocked By: T2

  **References**: T2 `MaterialId`, T4 `assign_resources`, T3 `SimState.materials`

  **QA Scenarios**:
  ```
  Scenario: 基础材料加载
    Tool: cargo test | 10 种材料，完整属性
    Evidence: .sisyphus/evidence/task-12-base-materials.txt
  Scenario: 材料确定性
    Steps: state_a/b = init(42) → assert materials 相同
    Evidence: .sisyphus/evidence/task-12-deterministic.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): material system + 10 base materials`
  - Files: `src-tauri/src/sim/materials.rs`

- [ ] 13. 资源开采（确定性事件）

  **What to do**:
  - 在 `src-tauri/src/sim/mining.rs`：
    - 在 `update_physics` 中处理开采（每 tick）：
      1. 检查 mining_target（在 apply_command Mine 时设置）
      2. 验证距离（飞船 < body.radius + 100）
      3. 验证实占权（control_grid 查询，T10）
      4. 开采量 = `BASE_RATE / material.density`（确定性公式）
      5. 扣 body.resources，加 inventory
    - 资源耗尽 → 从 body 移除该材料
  - **确定性保证**：相同 tick + 相同 Mine Command → 相同产出

  **Must NOT do**:
  - 不做开采动画 / 工具升级 / 多人协作

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` | **Skills**: [`playwright`]
  - **Parallelization**: Wave 5（与 T7/T14 并行）| Blocks: None | Blocked By: T3, T4, T12

  **References**: T3 `update_physics`, T4 `CelestialBody.resources`, T10 `control_grid`, T12 `MaterialDef.density`

  **QA Scenarios**:
  ```
  Scenario: 开采成功
    Tool: Playwright | 飞船靠近行星 → 发 Mine → 等 3s → 库存增加
    Evidence: .sisyphus/evidence/task-13-mine.png
  Scenario: 距离太远被拒
    Steps: 远离行星 → Mine → 库存不变
    Evidence: .sisyphus/evidence/task-13-too-far.txt
  Scenario: 非实占者被拒
    Steps: 玩家 B 在 A 的实占区开采 → 被拒
    Evidence: .sisyphus/evidence/task-13-not-owner.txt
  Scenario: 确定性
    Steps: state_a/b 相同 → 相同 Mine → 相同库存变化
    Evidence: .sisyphus/evidence/task-13-deterministic.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): deterministic resource mining`
  - Files: `src-tauri/src/sim/mining.rs`, `src-tauri/src/sim/physics.rs`

- [ ] 14. 恒星炼金反应引擎（确定性）

  **What to do**:
  - 在 `src-tauri/src/sim/alchemy.rs`：
    - 在 `apply_command` 中处理 `ThrowMaterial`：
      1. 验证飞船靠近恒星
      2. 扣 inventory
      3. 查反应规则表 → 产出
      4. 新材料注册到 state.materials（is_custom=true）
    - 8 条预设反应规则（确定性查找，无随机）：
      - H + H → He（核聚变）
      - C + O → CO2（新元素）
      - Fe + C → Steel（新元素）
      - Cu + C → Bronze
      - H + O → Water（已知）
      - U + U → 能量（v0 无产出）
      - Si + C → SiC（新元素）
      - Au + H → ？？？（随机属性，**用 SimState 的 seeded RNG 确定性生成**）
    - 反应成功率：基于 reactivity（确定性，用 seeded RNG）
    - **关键**：随机性来源是 SimState 内部的 WorldRng（不是 thread_rng）

  **Must NOT do**:
  - 不做恒星粒子模拟 / 玩家自定义公式 / 反应链

  **Recommended Agent Profile**:
  - **Category**: `deep` | **Skills**: []
  - **Parallelization**: Wave 5（与 T7/T13 并行）| Blocks: T15 | Blocked By: T3, T4, T12

  **References**: T3 `SimState`（含 WorldRng）, T4 `Star`, T12 `MaterialDef`

  **QA Scenarios**:
  ```
  Scenario: 氢聚变
    Tool: cargo test | 投入 100 H → 产出 ~50 He
    Evidence: .sisyphus/evidence/task-14-fusion.txt
  Scenario: 新元素首次创建
    Steps: Fe + C → Steel 出现在 materials（is_custom=true）
    Evidence: .sisyphus/evidence/task-14-new-element.txt
  Scenario: 材料不足被拒
    Steps: 库存 5 H → ThrowMaterial 100 → 被拒
    Evidence: .sisyphus/evidence/task-14-insufficient.txt
  Scenario: 确定性——相同 RNG 状态 → 相同反应
    Steps: state_a/b 相同 → 相同 ThrowMaterial → 相同产出（含随机属性的新元素）
    Evidence: .sisyphus/evidence/task-14-deterministic.txt
  ```

  **Commit**: YES
  - Message: `feat(sim): deterministic stellar alchemy (8 recipes)`
  - Files: `src-tauri/src/sim/alchemy.rs`, `src-tauri/src/sim/commands.rs`

- [ ] 15. UGC 材料管理 UI

  **What to do**:
  - TS（`src/ui/materials.ts`）：
    - 按 M 打开材料面板（HTML overlay）
    - 左侧：所有已知材料列表（基础 + 炼金发现的）
    - 右侧：详情（属性条形图 + 颜色预览）
    - is_custom 材料有"★ 自定义"徽章
    - 库存显示
    - 已发现配方提示

  **Must NOT do**:
  - 不做编辑器（v0 只查看）/ 交易 / 拖拽

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering` | **Skills**: [`playwright`]
  - **Parallelization**: Wave 6（与 T8 并行）| Blocks: None | Blocked By: T12, T14

  **References**: T12 `MaterialDef`, T14 炼金发现, T5 `RenderState.inventory`

  **QA Scenarios**:
  ```
  Scenario: 打开面板
    Tool: Playwright | 按 M → 面板可见 → ≥10 材料
    Evidence: .sisyphus/evidence/task-15-open.png
  Scenario: 材料详情
    Steps: 点击 Iron → 显示 density=7.87 等
    Evidence: .sisyphus/evidence/task-15-detail.png
  Scenario: 发现新材料后更新
    Steps: 炼金发现 Steel → 重开面板 → Steel 可见 + ★ 徽章
    Evidence: .sisyphus/evidence/task-15-new-material.png
  Scenario: 库存显示
    Steps: 开采 Iron → 面板显示库存 > 0
    Evidence: .sisyphus/evidence/task-15-inventory.png
  ```

  **Commit**: YES
  - Message: `feat(ui): material management panel + inventory`
  - Files: `src/ui/materials.ts`, `src/ui/styles.css`

---

## Final Verification Wave

> 4 review agents run in PARALLEL. ALL must APPROVE.

- [ ] F1. **Plan Compliance Audit** — `oracle`
  Read the plan end-to-end. For each "Must Have": verify implementation exists. For each "Must NOT Have": search codebase for forbidden patterns. 特别检查：是否有状态快照同步？是否有权威服务器？是否有非确定性随机？
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **Code Quality Review** — `unspecified-high`
  Run `cargo build --release` + `cargo clippy` + `pnpm build`. Review all changed files for AI slop.
  Output: `Build [PASS/FAIL] | Lint [PASS/FAIL] | Files [N clean/N issues] | VERDICT`

- [ ] F3. **Real Manual QA** — `unspecified-high` (+ `playwright` skill)
  Start from clean state. Launch host + 2 fake WS clients. Exercise full loop: fly→paint→overlap→mine→alchemy. **验证确定性**：两个节点的 SimState 完全一致。Screenshot key moments.
  Output: `Scenarios [N/N pass] | Determinism [PASS/FAIL] | VERDICT`

- [ ] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual diff. Verify 1:1. 特别检查："指令与运算分离"是否被违反（任何状态同步代码都是违规）。
  Output: `Tasks [N/N compliant] | Contamination [CLEAN/N issues] | VERDICT`

---

## Commit Strategy

- 每个 Task 完成后一个 atomic commit
- Commit message 格式：`feat(scope): description`
- Slice 完成后打 tag：`slice-1-spine`, `slice-2-territory`, `slice-3-alchemy`
- Pre-commit：`cargo build && pnpm build`

---

## Success Criteria

### Verification Commands
```bash
cd /home/hxue/projets/frontier
cargo build --release           # Expected: exit 0
pnpm build                      # Expected: exit 0
./target/release/frontier &     # Expected: opens window
# WS 中继服务器启动
ss -lnt | grep <port>           # Expected: LISTEN
# 从另一个 Tauri 实例或 wscat 连接
wscat -c ws://localhost:<port>  # Expected: connection succeeds
```

### 确定性验证
```bash
# 两个独立 SimState，相同 seed + 相同 Command 序列 → 相同结果
cargo test determinism_check
# Expected: PASS（bit 级别一致）
```

### Final Checklist
- [ ] 所有 "Must Have" 存在
- [ ] 所有 "Must NOT Have" 不存在
- [ ] 零状态快照同步代码
- [ ] 零权威服务器代码
- [ ] 零非确定性随机
- [ ] 2 玩家局域网能互连并看到相同世界
- [ ] 完整玩法循环可演示（飞→画→竞争→开采→炼金）
- [ ] 确定性验证通过（两节点 SimState 一致）
