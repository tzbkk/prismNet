# frontier 重建设计文档

> 本文档固化全部重建设计决策。旧实现（Tauri WebView + TypeScript + Canvas2D）全部废弃。
> 唯一保留的资产：git 历史、确定性约束理念、物质世界设计目标。

---

## 1. 核心理念

- **Tag 是唯一实体类型**。恒星、行星、碎片、飞船、领地、子世界——全部是 Tag。
- **指令与运算分离**。网络只传 Command，每个节点本地跑确定性模拟，无状态同步。
- **分片世界**。可扩展的分布式大世界，每个节点托管一个子世界。
- **物质世界**。天体由真实材料像素组成，属性从化学式纯函数推导。
- **游戏优先于仿真**。物理公式为玩法服务，不为学术正确性服务。

---

## 2. 技术栈

| 层 | 选择 | 理由 |
|----|------|------|
| 语言 | 纯 Rust | 单语言单构建，无 TS/JS |
| 窗口/输入 | winit | Rust 标准窗口库 |
| GPU 渲染 | **wgpu**（Linux 底层即 Vulkan） | 开放标准、AI 训练数据最充分、生态最好 |
| UI | egui | 即时模式，叠加在游戏画面上 |
| 网络 | tokio + WebSocket | 全序 Command 广播 |
| 构建 | cargo only | 无 pnpm/Vite |
| 平台 | Linux | 不支持 Mac（拒绝 Metal） |

**废弃**：Tauri、WebView、TypeScript、Canvas2D、pnpm。WebKitGTK 在 WSLg 的崩溃问题随之消失。

**确定性约束（保留）**：ChaCha20Rng（禁 thread_rng）、BTreeMap（禁 HashMap）、f64（禁 f32）、`target-cpu=x86-64`、禁 CRDT/LWW、禁 lockstep/rollback、禁 ECS、禁 state snapshots。

---

## 3. Tag 数据结构

```rust
struct Tag {
    // --- 生成元数据（不可变，自证 ID）---
    id: TagId,                      // = xxhash64(creator_id, birth_tick, birth_ox, birth_oy, retry)
    creator_id: u64,                // 世界生成=seed / 碎裂=parent TagId / 玩家建造=PlayerId
    birth_tick: u64,                // 创建时的 tick（自定义计数器，非 Unix 时间戳）
    birth_origin: (f64, f64),       // 创建瞬间的世界坐标
    retry: u64,                     // ID 碰撞重试次数（≈0）

    // --- 空间（线框模型）---
    origin: (f64, f64),             // 线框左上角，当前世界坐标（随运动变化）
    width: u32, height: u32,        // 线框尺寸
    grid: Vec<u64>,                 // 稠密网格。0=空，低熵=[0,2^56)=MaterialId，
                                    //        高熵=[2^56,2^64)=子 Tag 引用
    angle: f64,                     // 旋转角（grid 数据在本地坐标系永远轴对齐）

    // --- 物理量（变更时重算，缓存避免重放）---
    com_offset: (f64, f64),         // 质心相对 origin 的偏移
    vel: (f64, f64),                // 质心速度
    angular_vel: f64,               // 角速度
    mass: f64,                      // Σ 像素质量
    temperature: f64,               // 核心温度（恒星演化用）

    // --- 元数据 ---
    name: String,
    owner: Option<PlayerId>,
    rules: Vec<RuleId>,             // 挂在 Tag 上的规则（智能合约）
}
```

**归档**（挖空/死亡的 Tag）：

```rust
struct ArchivedTag {
    id, creator_id, birth_tick, birth_origin, death_tick, name
    // 无 grid/物理量——全是 0 或无意义
}
```

```
World {
    active_tags: BTreeMap<TagId, Tag>,           // 物理循环只迭代这里
    archived_tags: BTreeMap<TagId, ArchivedTag>, // 冷存储，永不参与计算
}
```

**像素 = 圆**（旋转幂等）：grid 数据在本地轴对齐系，`angle` 只在世界坐标变换时使用。像素无朝向属性。

---

## 4. ID 系统

### TagId = u64（高熵区 [2^56, 2^64)）

```
TagId = xxhash64(creator_id, tick, origin_x, origin_y, retry)

retry 机制：若 hash 落入低熵区（< 2^56，MaterialId 领地），retry+1 重 hash。
碰撞概率 1/256，绝大多数 retry=0。确定性不破坏（所有节点同输入同循环）。
```

选择 xxHash64 的理由：跨平台位级确定（大小端一致）、工业验证（MySQL/ClickHouse/RocksDB/CoD/Minecraft）、SMHasher 质量 10/10、固定种子下纳秒级。

### MaterialId = u64（低熵区 [0, 2^56)，PoW）

```
MaterialId = xxhash64(formula_bytes, nonce)
约束：前 8 bit 为零（0x00XXXXXXXXXXXXXX）
期望搜索 256 次（亚毫秒），仅作命名空间分离，不作反垃圾。
材料容量 2^56 ≈ 7.2×10^16（CAS 现有 2.7 亿种化合物，余量巨大）。
```

**未来命名空间扩展**从 MaterialId 区低位切分，TagId 区 [2^56, 2^64) 永不触碰。

### 唯一性论证

同一 tick 两个新 Tag 不可能同 origin（空间互斥：碎片不重叠、建筑不能叠放）。四参数全 intrinsic，无人造序号，无竞争风险。

---

## 5. 世界结构（分片）

```
Root World Tag
  └── SubWorld Tag（每节点托管一个）
        ├── 恒星 Tag、行星 Tag、碎片 Tag、飞船 Tag、领地 Tag ...
        └── （Tag 可嵌套：合并后的天体是子 Tag）
```

**SubWorld Tag 专有字段**：

```rust
total_mass: f64,           // Σ 子 Tag 质量（每 tick 重算）
com: (f64, f64),           // 子 Tag 质心
com_vel: (f64, f64),       // 质心速度
host_node: NodeId,         // 托管节点
neighbors: Vec<TagId>,     // 相邻子世界（无边界的衔接）
```

### 层级引力

```
自己子世界内：完整 N-body（所有 Tag 两两）
其他所有子世界：质点近似（用其 total_mass + com）
```

- **所有**子世界参与引力（1/r² 自动让远场贡献趋零），不只是邻居。
- 每子世界每 tick 广播 3 个 f64（mass, com_x, com_y）= 24 字节。
- 消费侧用 tick-(N-K) 的滞后数据（K = 传播跳数）。
- **数据缺失时 dead reckoning 外推，绝不阻塞**：`com_est = com_last + vel_last × dt`。COM 广播走全序 relay → 所有节点 last-known 相同 → 外推相同 → 确定性保持。
- 长时间无响应（30 tick）→ 冻结贡献 + 标记降级。
- 代价：重放需要 seed + Command + 跨分片通信日志。

### 重叠区

相邻子世界边界各延伸一段，宿主完整模拟重叠区物体，邻居收到质点信息。越中线时所有权移交。

---

## 6. 物理系统

| 项 | 决策 |
|----|------|
| 引力定律 | **1/r²**（开普勒轨道，游戏性选择）|
| 软化 | `F = G·m₁·m₂·s/(s²+ε²)^(3/2)`，**ε = 1 像素尺寸，纯数值参数**（不假装物理标高）|
| 积分器 | **Velocity Verlet**（KDK：kick半步→drift→算力→kick半步），辛积分器，能量有界 |
| 天体维持 | **材料强度 σ_bond**（像素键），非自引力。2D 网格无坍缩矛盾 |
| 碎片独立判据 | ε_orbital = v²/2 − GM/r；ε>0 逃逸独立，ε<0 束缚回归（1/r² 下成立）|

**为何 1/r² 而非纯 2D 的 1/r**：调研证实零个成功商业游戏用 1/r；1/r 无逃逸速度（对数势阱无限深）、轨道进动不闭合（Bertrand 定理）、玩家无法规划轨道机动。KSP/Starsector/所有 2D 太空游戏全用 1/r²。文档标注"3D 物理投影到 2D，刻意设计选择"。

**2D 定位**（三层各取所长，不追求物理统一）：

```
渲染层：伪 3D 球面着色（日夜分界线，业界标准）
交互层：2D 像素网格（可见全部材料分层，可挖矿）
物理层：1/r² 引力（开普勒轨道好玩）
```

---

## 7. Tick 管线

**SIM_HZ = 20**（dt = 50ms）。分布式计算游戏的节拍：每 tick 预算宽裕、跨分片通信缓冲充足。业界参照：LoL 30Hz、Minecraft 20Hz、SC2 16-22Hz。

**固定顺序（11 步，不可调换）**：

```
1.  清除力累加器
2.  应用 Command          ← 推力/挖矿/建造，必须在物理前（否则延迟一 tick）
3.  算引力                ← N-body + 其他子世界质点
4.  Velocity Verlet 积分  ← 力→速度→位置
5.  碰撞检测              ← AABB 相交 → 像素级重叠（用新位置，否则隧道穿透）
6.  碰撞响应              ← 能量稳态判定 → 合并/碎裂
7.  潮汐应力              ← 用碰撞后的最终位置（穿透位置应力算错）
8.  像素脱离 + 碎片化      ← 连通分析 → 新 Tag
9.  挖矿处理              ← 移除像素、更新库存
10. 重算派生量            ← mass/COM，mass=0 → 归档
11. 广播子世界聚合量       ← COM+mass 给邻居，永远最后
```

---

## 8. 碰撞与碎裂

### 稳态判定（能量）

```
E_binding = G·m₁·m₂/(r₁+r₂)
E_kinetic = ½·μ·v_rel²        μ = m₁m₂/(m₁+m₂)

E_kinetic < E_binding → 合并（等价 v_rel < v_esc = √(2G(m₁+m₂)/(r₁+r₂))）
E_kinetic ≥ E_binding → 碎裂
```

### 合并方式（质量比决定）

```
γ = m_小/m_大 > 0.1（质量接近）→ 新建父 Tag C，A、B 都成 C 的子 Tag
                                   C.grid 只放 2 个 TagId 引用，无像素搬运
γ ≤ 0.1（一大一小）              → 大 Tag 的 grid 加一个 cell 放小 TagId
                                   小 Tag 挂为子 Tag，不再独立物理
```

### 碎裂

```
1. 潮汐应力/碰撞 → 像素脱离父 grid
2. 连通区域分析（flood fill）成团——不是一个像素一个 Tag
3. 团 ≥ MIN_FRAGMENT_SIZE → 新建碎片 Tag（继承 v_body + ω×r_offset）
4. 团 < MIN_FRAGMENT_SIZE → 并入最近碎片
5. 物理接管：ε_orbital<0 绕回来重新合并，ε>0 飞走独立
```

**防 Tag 爆炸**：连通成团（行星碎裂 5-20 碎片而非 300）+ 最小尺寸 + 自然归并（引力重聚）+ 空间哈希（Tag 多时碰撞检测 O(N²)→O(N)）。

---

## 9. 材料系统

### 属性 = 化学式的纯函数（元素加和模型）

```rust
// 密度：质量分数加权  ρ = Σ(wᵢρᵢ) / Σ(wᵢ·Vᵢ/ρᵢ)
// 熔点：摩尔分数加权  Tm ≈ Σ(xᵢ·Tmᵢ)
// 颜色：质量加权 RGB  color = Σ(mᵢ·colorᵢ)/Σ(mᵢ)
// 强度：键密度近似    ∝ bond_count/MW × element_factor
```

- 只需硬编码 118 元素性质表，任意化合物无需注册条目。
- **可重放**（纯函数）+ **有理有据**（材料学一阶近似）+ **可自动拓展**（任意公式）。
- 新材料发现 = PoW 验证 → 所有节点独立 compute_properties(formula) → 属性天然一致，无需同步。

### 玩家核反应（环境绑定）

- 轻元素聚变 → 恒星环境（能量来自恒星）
- r-process（Au/Pb/U）→ 中子星环境
- 普通太空 → 只能化学合成，不能核反应

### 化合物创建

玩家提交 (formula, nonce) → PoW 验证 → MaterialId → 属性推导。（具体创建交互待定）

---

## 10. 恒星演化（Level 2，涌现式）

**每像素温度驱动核合成**，无独立恒星模块：

```
聚变链（温度阈值）：
H→He 10⁷K · He→C 10⁸K · C→O 2×10⁸K · O→Ne 6×10⁸K
Ne→Mg 1.2×10⁹K · Mg→Si 1.5×10⁹K · Si→Fe 3×10⁹K · Fe 停止（吸能）

每 N tick（低频）对恒星 Tag 像素：
  温度 > 阈值 → pixel.material = next_element
  Fe 比例 > 0.9 且 mass > 1.4 M☉（钱德拉塞卡极限）→ 坍缩

坍缩（质量决定命运）：
  8~25 M☉ → 超新星（外层像素弹射成 debris Tags，~10⁴ km/s）+ 中子星残骸
  > 25 M☉ → 超新星 + 黑洞残骸
```

温度来源：`T_core ≈ G·M·m_p/(R·k_B)`——质量大自然热、烧得深、寿命短（涌现）。

**人造中子星可行**：堆积 >1.4 M☉ 质量 → 坍缩条件自然触发。造星是 late-game 玩法。

---

## 11. 渲染管线

### 全屏单 draw call

```
全屏四边形 → 片段着色器逐像素：
  screen → world → find_tag_at(world)
  → inverse_rotate(world - tag.origin, -tag.angle) → grid cell
  → MaterialId → 材料颜色 → ×光照 → HDR 输出

所有 Tag 的 grid 拼成一个大 Storage Buffer 上传。
无纹理切换、无多 draw call。
```

**屏幕像素永远是轴对齐方块**（旋转发生在采样位置，不在像素本身）——任何视角角度像素都是正的，天然解决像素旋转问题。

### HDR + Bloom

```
恒星 ~10000 · 行星 ~0.5 · 深空 ~0.001 · 超新星 ~10⁶
Pass 1: 场景 → float16 HDR
Pass 2: bright pass(>1.0) + 降采样高斯模糊 → bloom
Pass 3: 合成 + ACES 色调映射 → LDR
Pass 4: egui UI
```

### 光照（伪 3D 球面着色，业界标准）

```
d = (world - com)/radius
z = √(1 - dot(d,d))                    // 2D 位置伪造 3D 球面法线
normal = normalize(vec3(d, z))
light = AMBIENT(0.15) + Σ_stars intensity × max(0, n·l)
```

- 向光面亮、晨昏线过渡、背光面只剩环境光（不纯黑）
- 自发光材料（熔岩/恒星表面）跳过光照
- 大气辉光（Fresnel）、日食遮挡（2D 射线）可选增强
- 依据：Starsector/Factorio SA/Godot 教程全部此方案；无人用真 2D 光线追踪照行星

### LOD

远距离 Tag < 几像素 → 纯色圆点；中距离 → 降采样；近距离 → 完整采样。（细节待定）

---

## 12. 光 = 能量（玩法机制）

光照系统与能量采集共用同一公式：

```
渲染：light = Σ star.intensity × n·l / r²          （GPU）
玩法：energy = Σ star.intensity × cos(θ) / r² × A   （CPU，确定性 f64）
```

- **太阳能板 Tag**：深蓝低反照率（吸收光），发光强度 ∝ 发电量（HDR 辉光 = 功率指示器）
- 恒星附近 = 战略资源（光强随距离平方衰减）
- 板朝向影响效率（cos 入射角）；日食 = 停电（真实遮挡）
- 能量用途：熔炼/炼金/工厂供电、飞船充电、微波传输（有损耗）、电池储备
- 人造恒星（Level 2 造星）→ 自己发光自己采，闭环

---

## 13. 玩法系统

| 系统 | 决策 |
|------|------|
| 领地 | **领地就是 Tag**（grid 涂归属标记）。旧 zone/influence/control_grid 系统全部删除 |
| 规则/智能合约 | **规则挂在 Tag 上**（`rules: Vec<RuleId>`）。领地 Tag 的规则决定开采权。具体 DSL/数据驱动形式待定 |
| 飞船 | **飞船是 Tag**，玩家用像素搭建，能力从像素配置涌现（挖矿距离=像素组件决定，非硬编码常量）|
| 挖矿 | 查飞船 Tag 像素配置 → 判距离 → 找目标 Tag → 规则判定 → grid[cell]=0 → 库存+mass 更新 |
| 天体碰撞 | 永远走物理规则（非自定义规则）|
| 归档 | mass=0 → active→archived，物理循环永碰死 Tag |

---

## 14. 待定项

1. 规则系统形式（DSL / 数据驱动 / WASM）
2. 世界生成（seed → 初始 Tag 树的具体算法）
3. 网络协议细节（Command 编码、relay 分片路由）
4. egui UI 面板布局
5. LOD 细节策略
6. 化合物创建的玩家交互方式
7. 大气/云层/城市灯光等渲染增强
8. 能量的具体数值单位与经济平衡
