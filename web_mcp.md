# AGENT_MASTER_PLAN.md — 纯 Web 全功能像素游戏引擎与原生 MCP 协同平台架构宪章

> **致执行 AI（Autonomous Coding Agent）的最高指令：**
> 你正在从零构建一套**工业级纯 Web 2D/2.5D 像素游戏引擎、浏览器端现代集成编辑器（Web IDE）以及原生 MCP（Model Context Protocol）多智能体协同服务端**。
> 本文件是本仓库的最高架构宪章。在编写任何一行代码之前，你必须完整阅读并严格遵守本文档中的所有技术选型、架构红线、数据结构契约与分阶段验收门禁。

---

## 0. 执行代理工作流协议（Agent Operating Protocol）

1. **契约先行（Schema-First Single Source of Truth）：**
   任何引擎组件、编辑器面板、序列化文件或 MCP Tool 的开发，**必须**首先在 `packages/schema` 中使用 `Zod` 定义严格的数据契约。运行时校验、Web 编辑器属性表单（Inspector）与 MCP 工具 JSON Schema 必须 100% 由同一份 Zod 定义自动推导，严禁手写重复且易失步的双轨数据结构。
2. **零占位符与零伪造策略（Zero-Stub & Zero-Mock Policy）：**
   严禁提交空函数、`// TODO: implement later`、硬编码假返回值或仅为了绕过测试的断言。所有算法（自动瓦片求解、A* 动态寻路、逐帧判定盒、Y-Sort 渲染队列、事务逆向补丁）必须完整实现。
3. **里程碑硬门禁推进（Gate-Driven Execution）：**
   严格按照本文档第 5 节的 `M0 -> M6` 顺序执行。每完成一个阶段，必须真实运行自动化测试套件（Vitest 无头单元测试 + Playwright WebGL/WebGPU 离屏像素黄金图像比对测试），全部通过后更新根目录 `PROGRESS.md`，严禁带病跨阶段开发。
4. **首条执行动作：**
   当人类向你投喂本文件并下达启动指令时，请立即从 **Milestone 0（M0）** 开始执行，直至 M0 验收门禁全绿通过。

---

## 1. 四大核心架构红线（不可违背的设计铁律）

### 红线一：Web 编辑器与外部 AI 同权共创（非黑盒一次性生成器）
* 本项目是**专业级 Web 游戏引擎编辑器 + 标准 MCP 协同接口**，绝不是拼凑低劣代码的“一句话小游戏生成器”。
* 人类在浏览器编辑器画布中的每一次鼠标绘制/拖拽，与外部 AI（Claude、Cursor、自定义 Agent）通过 MCP 发起的每一次工具调用，**必须汇入同一个事务型命令总线（Transactional Command Bus）**，操作同一份内存文档模型，共享无限级 `Undo / Redo` 历史栈与实时协作光标/高亮反馈。

### 红线二：严禁程序化代码绘图伪造美术资产（Zero Procedural Art）
* **绝对禁止**编写任何 `Canvas2D ctx.fillRect / arc`、SVG 几何拼接或着色器噪点代码来伪造角色、树木、建筑、怪物或图标等正式游戏美术资产。
* 引擎渲染管线只接受标准像素栅格纹理资产（PNG / WebP SpriteSheet、Aseprite 导出 JSON + 图集、规则瓦片集 PNG、Bitmap Font 位图字体）。
* 当某个实体、瓦片或装备槽尚未绑定纹理 URI 或纹理加载失败时，渲染器必须统一回退显示引擎内置的**标准诊断占位贴图（紫黑棋盘格 + 1px 实体包围盒边框 + 锚点十字准星）**。正式像素美术一律由人类在 Web 编辑器拖拽导入，或由外部专业像素生成 MCP（如 PixelLab 等外部精灵/瓦片生成工具）生成 PNG 后调用本引擎资产导入接口注册。

### 红线三：纯 Web 原生架构与三端严格解耦（Core / Web-Editor / MCP-Bridge）
* **`core-runtime` 零浏览器 API 耦合：** 核心运行时只能使用标准纯净 TypeScript / ES2023 与 TypedArray，不得引用 `window`、`document`、`HTMLCanvasElement` 或 React。它必须既能在浏览器主线程 / Web Worker 中以 60Hz 跑实时渲染，也能在 Node.js（供 MCP Server 无头仿真与 CI 测试）中以每秒数万帧的速度执行零窗口无头步进（Headless Stepping）。
* **纯 Web 持久化与零安装体验：** Web 编辑器在浏览器中直接运行，支持 **File System Access API**（直接读写本地磁盘上的 Git 友好型拆分工程目录）、**IndexedDB / OPFS（Origin Private File System）** 浏览器本地沙盒秒开缓存，以及**一键打包导出独立静态 Web 游戏包（Single-Folder / Zip HTML5 Build）**，可直接部署至 GitHub Pages、Cloudflare Pages、itch.io 或任意静态服务器。

### 红线四：像素纯粹性与确定性渲染（Pixel-Perfect Determinism）
* 渲染管线必须采用**内部原生低分辨率逻辑离屏缓冲（Internal Native Pixel Framebuffer，如 `320x180` 或 `480x270`）**，最终上屏合成阶段强制使用 `Nearest-Neighbor`（最近邻采样）与整数倍视口缩放（Integer Scaling + 可选平滑亚像素相机视口偏移补偿）。
* 纹理采样强制 `NEAREST` 过滤并禁用 Mipmap；图集构建管线强制执行 `1px ~ 2px` 边缘像素挤出（Edge Extrusion），彻底根除瓦片接缝漏光（Tile Bleeding）、像素蠕动抖动（Pixel Shimmering）与半像素旋转/缩放糊边。

---

## 2. 纯 Web 确定性技术栈与 Monorepo 工程拓扑

### 2.1 技术选型锁定
* **包管理与构建：** `pnpm` Workspace + `Turborepo` + `Vite 6` + `TypeScript 5.x (strict: true, noUncheckedIndexedAccess: true)`。
* **单一数据契约：** `Zod` + `zod-to-json-schema`（统一生成工程文件校验器、编辑器表单 Schema、MCP Tool 输入输出 Schema）。
* **像素渲染管线：** 自定义轻量级 **WebGPU（首选）+ WebGL2（自动无缝降级）** 2D/2.5D 批处理像素渲染器（严禁引入重量级 3D 黑盒引擎掩盖像素管线控制权；支持多渲染目标 MRT、2D 法线光照 Shader、LUT 调色盘 Shader 与 OffscreenCanvas 无头渲染）。
* **Web 编辑器工作台：** `React 19` + `Dockview`（专业级 Web 多面板自由停靠/分屏系统）+ `Zustand`（UI 瞬态存储）+ `Tailwind CSS`（定制高对比度极客工业风设计令牌）+ `@xyflow/react`（对话图/行为树/状态机可视化连线节点编辑器）+ `cmdk`（`Cmd/Ctrl + K` 全局命令面板）。
* **编辑器美学规范：** 严格对标 **Linear 与 LDtk**——深色低饱和度中性灰底色（`#0D0E11` / `#14161B`）、`1px` 高精度边框分割、等宽字体数值对齐（JetBrains Mono / Geist Mono）、紧凑高信息密度属性面板、全快捷键驱动，**严禁**大面积廉价蓝紫渐变背景、圆润臃肿卡片与 AI 模板感装饰。
* **Web 与本地 MCP 双向协同桥接：**
  * `packages/mcp-server` 基于 `@modelcontextprotocol/sdk` 构建，同时支持 **`stdio`**（供 Claude Desktop / Cursor / Claude Code 本地拉起）与 **`Streamable HTTP / SSE`**（供云端或外部多 Agent 并发接入）。
  * 内置 **WebSocket 实时同步网关（Live Bridge）**：当浏览器打开 Web 编辑器时，Web 端自动连接本地/远程 MCP Bridge，外部 AI 的每一次 MCP 工具调用毫秒级同步至浏览器画布并进入 Undo 栈；当浏览器未打开时，MCP Server 自动挂载 Node.js 端无头 `core-runtime` 直接读写工程目录并执行仿真验证。
* **自动化测试体系：** `Vitest`（内核逻辑、确定性帧哈希、寻路、RPG 数值、MCP 协议测试）+ `Playwright`（真实无头 Chromium WebGL2/WebGPU 渲染快照与交互端到端验收）。

### 2.2 仓库目录结构（强制规范）
```text
pixel-web-engine/
├── AGENT_MASTER_PLAN.md          # 本架构宪章
├── PROGRESS.md                   # 执行 AI 实时维护的里程碑验收进度账本
├── ARCHITECTURE.md               # 模块边界、命令流向与渲染管线说明
├── pnpm-workspace.yaml
├── turbo.json
├── packages/
│   ├── schema/                   # 单一数据源：全量 Zod Schema、工程拆分格式定义、JSON Schema 导出
│   ├── command-bus/              # 事务型命令总线：原子 Command、嵌套 Transaction、逆向 Patch、Undo/Redo、WS 同步协议
│   ├── core-runtime/             # 纯净无头内核：SoA ECS、60Hz 固定步长、Seeded PRNG、碰撞、动态 A*/流场寻路、战斗帧、RPG/模拟系统
│   ├── renderer-web/             # WebGPU/WebGL2 像素渲染器：低分帧缓冲、Y-Sort+Z高度、纸娃娃多层合成、2D法线光影、粒子、紫黑诊断贴图
│   ├── asset-pipeline/           # Web/Node 双端资产管线：Aseprite JSON 解析、图集打包挤边(Extrude)、帧切片校验、OPFS/FS 存储适配
│   ├── runtime-exporter/         # 纯静态 Web 游戏一键打包器：将工程数据与精简 Player 打包为可独立部署的 HTML5 静态产物
│   └── mcp-server/               # 原生 MCP 服务端（stdio + Streamable HTTP）+ 浏览器编辑器实时 WebSocket 桥接网关
├── apps/
│   ├── web-editor/               # 纯浏览器端全功能像素游戏 IDE（支持本地目录挂载、OPFS 沙盒、实时联机 MCP 协同、一键导出 Web 包）
│   └── web-player/               # 独立轻量级纯 Web 游戏运行时宿主（支持桌面/移动端响应式整数缩放、手柄 Web Gamepad API 与触摸虚拟摇杆）
└── examples/
    └── vertical-slice/           # 标准 Git 友好拆分格式样板工程（非现代奇幻/古风村落、动态网格建造、野外生态刷怪区、双轨换装、地牢入口）
```

---

## 3. 引擎八大核心子系统全量功能规格

执行 AI 必须完整实现以下全部引擎子系统，确保原生支撑**俯视角 ARPG、模拟经营/种田建造、横版像素动作、回合/战棋 RPG** 四大主流像素品类：

### 3.1 确定性 ECS 内核与快照时间机器（`core-runtime/ecs`）
* 采用面向数据缓存友好的组件存储结构，支持实体生命周期管理、组件查询迭代器、事件队列（Event Queue）与系统执行拓扑排序。
* **60Hz 固定逻辑时间步（Fixed Timestep `dt = 1 / 60`）**与浏览器 `requestAnimationFrame` 可变刷新率（60Hz / 120Hz / 144Hz）彻底解耦，渲染层支持上一帧与当前帧逻辑位置插值，同时强制对齐最终像素栅格。
* 内置可设种子的确定性伪随机数发生器（`Mulberry32 / PCG`），严禁在游戏逻辑中使用非确定性的 `Math.random()` 或系统墙上时钟。
* 支持全世界状态毫秒级二进制/JSON 序列化快照（World Snapshot）：一键实现游戏存档/读档、Web 编辑器 `Play-in-Editor` 停止后瞬间无损还原编辑态、以及 MCP 模拟预测后的状态回滚。

### 3.2 2D/2.5D 像素纯粹渲染与动态光影管线（`renderer-web`）
* **多分辨率视口适配：** 支持配置游戏原生像素尺寸（如 `320x180`、`384x216`、`480x270`），内置 `Integer Scale`（严格整数倍黑边居中）与 `Pixel-Crisp Expand`（保持像素整数倍前提下动态扩展视野边界）两种纯正像素适配模式。
* **Y-Sort + Z 轴逻辑高度（2.5D Elevation）：** 所有可渲染实体按 `footY`（脚底基准线）实时动态深度排序，完美处理角色绕到树木/房屋后方的遮挡关系；原生支持逻辑 `zHeight` 属性（表现跳跃浮空、投掷物抛物线、高低多层悬崖地形），并在地面高度自动投射随高度缩放的像素椭圆阴影。
* **2D 像素光影与环境氛围：** 支持带法线贴图（Normal Map）的 2D 点光源、方向光与火把摇曳光效；支持阶梯化色带衰减（Posterized Lighting，避免廉价平滑渐变破坏像素感）；内置基于 24 小时游戏时钟驱动的昼夜色温 LUT 调色盘过渡，以及支持地面碰撞反弹的轻量像素粒子发射器（雨滴水花、落叶、篝火余烬、刀剑火花）。

### 3.3 多层纸娃娃合成与「数值/外观双轨分离」换装系统（`core-runtime/paperdoll`）
* 支持 4 方向与 8 方向多图层帧同步角色精灵合成器（标准层序示例：地面阴影 -> 背部披风 -> 躯干基底 -> 腿部/鞋靴 -> 护甲衣饰 -> 头部/表情 -> 发型/头饰 -> 主副手武器 -> 挥砍刀光特效层，且不同朝向可动态翻转特定层前后次序）。
* **核心机制——双轨装备槽原生隔离：**
  * **属性装备槽（Stat Equipment Slots）：** 决定角色攻击、防御、暴击、词条套装效果，**默认不强制覆盖**外观，或仅作为底层回退外观。
  * **外观时装槽（Costume / Vanity Override Slots）：** 专用于控制视觉渲染图层，穿戴时装后立即覆写对应身体部位的精灵图集，完全不影响底层战斗属性数值；卸下时装则平滑回退显示属性装备外观或裸装基底。
* **逐帧挂点插槽（Pixel Sockets）：** 每帧动画可定义命名像素坐标锚点（如 `hand_r`、`hand_l`、`head_top`、`muzzle`），使单独立绘的武器、盾牌或头顶气泡随呼吸/奔跑/挥砍动作实现严丝合缝的逐像素位移同步。

### 3.4 规则自动瓦片地图、无缝分块与运行时网格建造（`core-runtime/world`）
* **类 LDtk 规则自动瓦片求解器（Autotile Engine）：** 原生支持 `47-Tile Blob`、王氏瓦片（Wang Tiles）与多层地形优先级边缘覆盖规则（如草地压沙地、沙地压浅水、海岸动态拍浪动画帧、悬崖自动生成立面墙体与顶部边缘碰撞）。
* **大世界分块与独立副本切换：** 大地图按固定网格分块（Chunk，如 `32x32` 瓦片/块）按需加载与合批缓存；内置跨场景传送门（Portal）与建筑室内/地下城独立场景无缝过渡管理器。
* **运行时动态建造与结构放置（Runtime Grid Placement）：**
  * 房屋、工坊、围栏、农田、家具等结构均定义为带多格占地掩码（Footprint Mask，区分阻挡格、可通行门廊格、交互触发格）的预制体。
  * 提供统一的放置合法性校验 API（地形类型限制、碰撞重叠检测、资源消耗检查），**编辑器刷建筑与游戏内玩家自由建造调用完全相同的内核逻辑**。
  * 支持室内外屋顶自动消隐（Roof Cutaway）：当玩家实体踏入建筑内部区域掩码时，屋顶瓦片层平滑淡出显示室内陈设。

### 3.5 动作级逐帧判定盒战斗与行为 AI（`core-runtime/combat` & `ai`）
* 原生解析 Aseprite 导出的动作标签（Animation Tags）、帧持续毫秒数与切片框（Slices）。
* **帧精确三盒分离判定架构：**
  * `Pushbox`（物理挤推盒：防止角色重叠穿模与地形阻挡）；
  * `Hurtbox`（受击盒：支持翻滚动作期间临时关闭产生无敌帧 `i-Frames`，或部位弱点倍率）；
  * `Hitbox`（攻击盒：仅在动作指定活跃帧区间激活，携带伤害倍率、元素标签、击退方向冲量 `Knockback`、受击硬直帧数 `Hitstun` 与命中顿帧 `Hitstop`）。
* 配套命中反馈管线：攻击命中瞬间自动触发双方帧冻结（Hitstop）、受击角色纯白闪光 Shader 脉冲、相机方向微震动（Screen Shake）与像素伤害跳字。
* **混合 AI 决策架构：** 内置分层有限状态机（HFSM，管控角色移动/攻击/受击/死亡底层动作互斥）与可视化行为树（Behavior Tree，管控怪物巡逻、视野扇形索敌、侧翼包抄、残血逃跑、阶段狂暴技能释放）。

### 3.6 像素物理碰撞与动态局部重烘焙寻路（`core-runtime/physics` & `nav`）
* 亚像素累积移动 + 逐像素步进扫描（Pixel-Sweep AABB）碰撞解算，支持角落自动微滑移修正（Corner Nudging，避免玩家卡在 1~2 像素墙角边缘，极大提升俯视角操作手感）、单向跳跃平台与斜坡。
* 基于空间哈希网格（Spatial Hash Grid）的高性能邻近实体查询与触发器检测。
* **动态增量寻路引擎：** 内置支持不同体型半径的双向 A* 寻路与面向百级怪物的共享流场寻路（Flow-Field）。当玩家或外部 AI 在运行时动态放置/拆除建筑或开关城门时，仅对受影响 Chunk 进行毫秒级局部导航网格重标记，无需全图重算。

### 3.7 数据驱动 RPG、生态刷怪与模拟经营套件（`core-runtime/gameplay`）
* **可扩展属性与 Buff 管线：** 标准四乘区公式 `(Base + FlatAdd) * (1 + PercentAdd) * FinalMul`，支持周期性跳伤（DoT）、护盾吸收、控制状态标签互斥与装备词条动态挂载。
* **野外生态刷怪与特殊稀有刷新器（Spawn & Encounter Director）：**
  * 支持划定多边形/矩形生态刷怪区（如森林狼群领地、矿洞史莱姆群），配置最大存活上限、脱离仇恨归位半径与击败后冷却重生计时；
  * 原生支持**特殊条件触发刷新（Special / Rare Spawn Rules）**：如“仅在雨天夜晚刷新幽灵精英”、“累计清理区域内 20 只普通怪后触发区域头目降临”或“携带特定信物靠近祭坛召唤”。
* **NPC 日程与模拟生活：** 内置游戏世界时钟（年/季/日/时/分）与天气状态机；NPC 可绑定每日时间表（如 `07:00` 从自宅起床寻路至铁匠铺 -> `08:00-17:00` 播放打铁工作循环并开放商店对话 -> `18:00` 前往酒馆落座 -> `22:00` 归家睡眠）。
* **背包、合成与叙事演出：** 支持堆叠/耐久/随机词条的通用物品容器、工坊配方合成校验、权重随机掉落表（Loot Table）、带条件判断与变量读写分支的节点式对话图，以及轻量级镜头/移动/对白过场演出序列器（Cutscene Timeline）。

### 3.8 像素 UI、Web Audio 空间音效与一键 Web 导出（`core-runtime/ui-audio` & `runtime-exporter`）
* **像素 UI 组件集：** 位图字体（BMFont / 等宽像素图集字体）零模糊排版渲染器（支持逐字打字机速度节奏、`<shake>` 震动字、`<wave>` 波浪字与颜色标签）、像素 9-Slice 九宫格缩放面板、血条缓冲扣血动画条、快捷物品栏与对话气泡。
* **纯 Web Audio API 混音器：** 支持主音量 / BGM / SFX / 环境音独立总线、跨场景 BGM 双轨交叉淡入淡出（Crossfade）、2D 距离空间音量衰减，以及脚步声/挥剑声自动微幅随机音高偏移（`±8% Pitch Variance`）。
* **一键纯静态 Web 打包导出器（`runtime-exporter`）：** 在 Web 编辑器内点击 `Export Web Build`，直接在浏览器端（或通过 CLI）将工程 JSON、压缩后的纹理图集与预编译的 `web-player` 组装成一个零后端依赖的静态目录或 `.zip` 压缩包，解压后用任意静态托管服务即可满帧游玩，原生支持键盘鼠标、Xbox/PS 手柄（Gamepad API）及移动端自适应虚拟按键覆盖层。

---

## 4. 原生 MCP 协同服务端与浏览器实时桥接规格

`packages/mcp-server` 是连接外部大模型与本 Web 引擎的神经网络，必须针对大语言模型操作空间与视觉数据的短板进行专门的工程优化：

### 4.1 三大 AI 协同核心机制
1. **浏览器编辑器实时联机 + 无头离线双模自动切换（Dual-Mode Live Bridge）：**
   * MCP Server 启动时同时暴露 MCP 协议端口与本地 WebSocket 协同端口（默认 `ws://127.0.0.1:4399`）。
   * 若人类已在浏览器打开 `web-editor` 并加载该工程：MCP Server 将工具生成的 Command 转发至浏览器端 `CommandBus` 实时执行，人类在屏幕上即时看到地形生长、建筑落成与碰撞框更新，且人类可随时按 `Ctrl + Z` 一键撤销 AI 刚刚执行的整批事务。
   * 若浏览器未打开：MCP Server 直接在 Node.js 内存挂载 `core-runtime` 与工程文件系统，完成全量修改、落盘与无头测试。
2. **语义自动瓦片接口（拒绝让 AI 猜瓦片图集坐标）：**
   * 严禁仅提供底层 `setTileIndex(x, y, tileId)` 让 AI 盲猜图集第几格是左上内转角。
   * 必须提供高级语义绘制接口 `tilemap_paint_semantic`，AI 只需传入单字符图例矩阵（如 `.` 草地、`#` 石板路、`~` 河流、`^` 高台悬崖），引擎自动运行规则瓦片求解器生成全部边缘过渡、悬崖高度墙体与碰撞阻挡层。
3. **Token 极简压缩与多模态视觉闭环自检（Visual Loop QA）：**
   * 读取地图时返回 RLE（游程编码）+ 实体坐标索引表，将数万瓦片压缩在千余 Token 内。
   * 提供 `sim_capture_debug_frame` 工具（基于无头 Chromium / WebGL2 Offscreen 渲染或已连接浏览器的帧抓取），支持开启 `[Grid, Collision, Hitbox, Hurtbox, YSortPivot, NavPath]` 调试叠加层并返回 Base64 PNG 图像，让多模态 AI 自行检查“剑气判定框是否对齐刀刃像素”、“桥梁是否真正连通两岸”。

### 4.2 必须完整实现的 MCP 原语清单

#### A. MCP Resources（结构化工程感知上下文）
* `pixel://project/manifest` — 工程元数据、原生像素分辨率、PPU（每格像素数，如 `16x16`）、图层栈、全局昼夜与输入映射配置。
* `pixel://assets/catalog` — 已导入的所有精灵图集、Aseprite 动作帧标签、纸娃娃可用部位图层、规则瓦片集与音效 ID 清单（仅含结构化元数据与尺寸锚点，绝不倾倒原始图片 Base64 污染上下文）。
* `pixel://scenes/{sceneId}/overview` — 指定场景的 ASCII/RLE 压缩语义地形图、已放置建筑坐标与占地、传送门连接拓扑、刷怪区及实体列表。
* `pixel://defs/{collection}` — 读取结构化游戏数据表（`items`、`equipments`、`costumes`、`enemies`、`recipes`、`quests`、`dialogues`）。
* `pixel://diagnostics/report` — 全工程健康度扫描报告（缺失贴图回退实体列表、孤立对话节点、不可达传送门、未配置 Hitbox 的攻击动作警告）。

#### B. MCP Tools（原子操作与批处理事务工具集）
1. **事务控制类**
   * `tx_execute_batch`：在一个原子事务中顺序执行多条引擎命令，任意一步校验失败则整体无副作用回滚；成功后合并为编辑器 Undo 栈中的单一历史记录。
2. **外部像素资产接入类（对接外部生图 MCP）**
   * `asset_import_spritesheet`：注册外部生成的 PNG 图集路径或 URL，自动执行边缘挤出（Extrude）、配置网格帧切分或读取同名 Aseprite JSON、设置脚底中心锚点（Pivot）与逐帧挂点（Socket）。
   * `asset_register_autotile_ruleset`：将标准 47-Tile 或 Wang 瓦片集 PNG 注册为命名语义地形规则，绑定行走速度修正与碰撞属性。
   * `asset_register_paperdoll_layer`：将角色部位图集注册至指定纸娃娃图层槽位（区分基础体型、属性装备视觉、纯外观时装 Costume）。
3. **场景、语义地图与动态建造类**
   * `scene_upsert`：创建或更新城镇、野外、室内或地下城场景配置（尺寸、环境光照预设、背景音乐）。
   * `tilemap_paint_semantic`：使用字符图例矩阵绘制/局部修改地形，自动解算过渡瓦片、悬崖高度与导航阻挡。
   * `world_place_structure`：调用运行时同款网格建造校验器，在指定网格放置房屋、围栏、工作台或装饰物（若存在占地冲突则精确返回冲突坐标原因）。
   * `world_configure_portal`：配置跨场景出入口及出生点朝向（如村落北门连接野外森林、地下城石阶入口连接地牢一层）。
4. **实体、帧精确战斗与生态刷怪类**
   * `prefab_upsert_entity`：创建或修改玩家、NPC、普通怪、精英/Boss 或可交互物件预制体。
   * `combat_configure_action_frames`：为角色或怪物的指定动画动作精确绑定每帧的 `Hitbox / Hurtbox / Pushbox` 像素矩形、无敌帧区间、顿帧时长与击退向量。
   * `world_upsert_spawn_zone`：在野外或地牢划定固定怪物生态刷新区，并配置常态刷怪池与特殊稀有怪触发规则（时间段/天气/击杀计数触发）。
   * `ai_upsert_behavior`：使用结构化节点树 JSON 为怪物或 Boss 配置索敌、追击、技能连招与阶段转换行为逻辑。
5. **RPG 数值、双轨换装与模拟叙事类**
   * `rpg_upsert_equipment_or_costume`：定义带词条修饰器的属性装备，或定义仅覆写渲染图层的纯外观时装（Costume）。
   * `rpg_upsert_loot_and_recipe`：配置怪物掉落权重表与工作台合成配方。
   * `narrative_upsert_dialogue_and_quest`：创建带分支选项、好感度/物品检查与任务状态流转的对话图。
   * `sim_upsert_npc_schedule`：配置 NPC 全天各时段的目标场景、网格坐标与工作/休闲动作状态。
6. **无头仿真、连通性验证与视觉自检类**
   * `sim_verify_navigation`：在无头内核中运行 A* 寻路，验证场景所有传送门、出生点、NPC 工作点与任务交互物之间是否 100% 连通可达，输出阻断瓶颈坐标。
   * `sim_run_headless_frames`：加载指定场景，注入确定性随机种子与虚拟玩家输入序列（移动、挥砍、换装、交互、建造），高速无头步进 `N` 帧并返回结构化事件日志（命中伤害明细、死亡掉落、状态变更、异常报错）。
   * `sim_capture_debug_frame`：渲染指定场景与相机视口（支持叠加碰撞框、攻击判定框、Y-Sort 基准线与寻路路径），返回清晰缩放后的 PNG 截图供多模态视觉审查。
   * `project_export_web_bundle`：一键将当前工程编译导出为可直接在浏览器打开游玩的静态 HTML5 发布目录。

#### C. MCP Prompts（内置标准化协同 SOP 模板）
* `sop_design_playable_region`：引导外部 AI 按「查询已有资产目录 -> 开启事务绘制语义地形 -> 放置村落建筑与室内屋顶消隐 -> 划定野外普通与特殊刷怪区 -> 运行寻路连通性验证 -> 抓取调试帧视觉复核」的标准流程闭环构建区域。
* `sop_integrate_external_pixel_art`：引导多 Agent 编排系统先调用外部专业像素生成工具产出 PNG，再通过 `asset_import_spritesheet` 无缝挂载到本引擎纸娃娃或瓦片规则中，严禁手写程序化绘图代码。

---

## 5. 工程文件存储规范（Git 友好型拆分 JSON）

为支持人类与多个 AI Agent 并行协作且零合并冲突，严禁将整个项目塞入单一巨型 JSON 文件。工程目录必须采用如下确定性键排序（Canonical Key Ordering）拆分结构：

```text
my-pixel-game/
├── project.pxmanifest.json       # 全局分辨率、图层定义、时间天气配置、入口场景 ID
├── assets/
│   ├── sprites/                  # 原始与挤边处理后的 PNG 图集及 Aseprite 元数据
│   ├── tilesets/                 # 瓦片集 PNG
│   ├── audio/                    # OGG/WAV 音效与 BGM
│   └── catalog.pxassets.json     # 资产注册表（Pivot、Socket、Autotile 规则、纸娃娃部位映射）
├── defs/
│   ├── stats-and-buffs.json      # 基础属性与状态定义
│   ├── equipments.json           # 属性装备表
│   ├── costumes.json             # 纯外观时装表（双轨分离）
│   ├── items-and-recipes.json    # 道具、掉落池与建造/合成配方
│   ├── dialogues.json            # 节点式对话图集合
│   └── quests.json               # 任务状态机定义
├── prefabs/
│   ├── actors/                   # 玩家、NPC、怪物预制体（含逐帧 Hitbox/Hurtbox 与 AI 树引用）
│   └── structures/               # 房屋、工坊、围栏、家具多格占地预制体
└── scenes/
    ├── village_haven.scene.json  # 村落场景（瓦片分块 RLE 数据、已放置建筑实例、NPC 初始点、传送门）
    ├── wild_whisper_woods.scene.json
    └── dungeon_ancient_crypt.scene.json
```

---

## 6. 分阶段实施路线图与自动化硬验收门禁（Milestones & Gates）

你必须严格按顺序逐阶段推进，每阶段完成后运行测试并在 `PROGRESS.md` 登记测试输出摘要：

### Milestone 0（M0）：Monorepo 基座、单一 Zod 契约、事务命令总线与确定性 ECS
* **开发内容：**
  1. 搭建 `pnpm + Turborepo + TypeScript Strict + Vitest` 基础工程结构。
  2. 完成 `packages/schema` 全量核心数据结构定义、拆分工程读写序列化器（支持稳定键排序 JSON 输出）以及自动导出 JSON Schema 工具函数。
  3. 实现 `packages/command-bus`：支持注册强类型命令处理器、单步执行、嵌套批处理事务（`Transaction`）、基于逆向操作的 `Undo / Redo` 栈，以及用于 Web 编辑器与 MCP 同步的序列化消息协议。
  4. 实现 `packages/core-runtime` 的确定性时钟、Seeded PRNG、ECS 实体组件存储与全状态快照（Snapshot）导出/恢复。
* **M0 自动化验收门禁（必须全绿）：**
  * **测试 1（万级实体确定性）：** 生成 10,000 个含位置、速度与计时器组件的实体，使用相同随机种子在无头模式下分别独立运行 600 帧（模拟 10 秒），两次运行最终世界快照的 SHA-256 哈希值必须 **100% 相同**。
  * **测试 2（百步事务无损回滚）：** 对一份初始场景数据连续执行 100 次包含增删实体、绘制瓦片与修改属性的随机嵌套事务，随后连续执行 100 次 `Undo`，最终导出的 JSON 字符串与初始状态必须**字节级完全相等**；再执行 100 次 `Redo`，必须与第 100 步状态字节级完全相等。

### Milestone 1（M1）：纯 Web 像素纯粹渲染器、双轨纸娃娃合成与资产管线
* **开发内容：**
  1. 实现 `packages/asset-pipeline`：Aseprite JSON 解析器、图集 `1px` 边缘像素挤出（Extrude）处理器、位图字体解析器、浏览器 OPFS / File System Access API 与 Node.js `fs` 双环境统一存储适配器。
  2. 实现 `packages/renderer-web`：WebGPU / WebGL2 双后端批处理渲染管线、原生低分辨率离屏帧缓冲 + 整数倍最近邻上屏合成器、`Y-Sort + Z-Elevation` 排序队列、缺失贴图「紫黑棋盘格 + 包围框」内置纹理生成器（确认全仓库零程序化伪造美术代码）。
  3. 实现多方向多图层帧同步纸娃娃合成器、逐帧 `Socket` 挂点跟随、2D 法线点光源 + 昼夜 LUT 调色盘 Shader 与地面反弹粒子系统。
* **M1 自动化验收门禁（Playwright 无头真实 GPU 渲染验证）：**
  * **测试 1（零半像素模糊）：** 当相机处于亚像素浮点坐标（如 `x = 14.37, y = 89.62`）时截取渲染输出，逐像素扫描颜色直方图，验证输出图像仅包含源调色盘精确颜色，**混色模糊像素数量严格为 0**。
  * **测试 2（Y-Sort 与双轨换装）：** 验证角色站在大树南侧与北侧时遮挡层级自动翻转正确；验证修改角色「属性装备槽」时仅属性面板数值变化而渲染画面不变，修改「外观时装槽」时画面角色服装图层精准替换而属性数值不变。

### Milestone 2（M2）：规则自动瓦片、动态网格建造、帧精确战斗与增量寻路
* **开发内容：**
  1. 实现 `47-Tile Blob` 与 `Wang` 规则自动瓦片求解器、多层悬崖高度碰撞自动生成与地图 Chunk 分块脏标记更新机制。
  2. 实现运行时网格结构放置系统（占地掩码合法性校验、门廊通行格、玩家步入室内屋顶平滑透明消隐）。
  3. 实现像素级 AABB 扫描碰撞（含墙角微滑移优化）、逐帧 `Hitbox / Hurtbox / Pushbox` 战斗判定引擎（前摇、活跃帧、后摇、无敌帧、顿帧 Hitstop、受击闪白、击退冲量）。
  4. 实现支持动态建筑放置局部毫秒级重更新的双向 A* 寻路与群体流场寻路，以及 HFSM + 行为树执行内核。
* **M2 自动化验收门禁：**
  * **测试 1（语义自动瓦片准确率）：** 输入包含孤岛、内凹角、外凸角、十字交叉小径的 `32x32` 字符地形矩阵，自动解算出的瓦片图集索引与标准黄金真值表匹配率 **100%**。
  * **测试 2（帧级战斗精度）：** 模拟一段 10 帧挥剑动画（第 1-3 帧前摇，第 4-6 帧活跃攻击框，第 7-10 帧收招），靶子在第 2 帧处于攻击区域内不受伤，第 4 帧精准触发 1 次伤害、3 帧顿帧与预期击退位移，活跃帧期间不重复结算同一段攻击。
  * **测试 3（动态建造实时改道）：** 在 `128x128` 地图上动态放置一栋阻断原最短路径的房屋结构，局部导航更新 + 重新求得绕行路径总耗时在单核测试中 **< 3ms**。

### Milestone 3（M3）：数据驱动 RPG、野外特殊刷怪、NPC 日程与一键 Web 导出
* **开发内容：**
  1. 完成四乘区属性与状态修饰器管线、通用背包容器、掉落表与合成配方校验器。
  2. 完成野外生态刷怪区（固定容量 + 冷却重生 + 归位逻辑）与条件触发特殊稀有怪刷新器（时间/天气/击杀计数触发）。
  3. 完成 24 小时游戏世界时钟、天气切换、NPC 跨场景日程寻路与状态调度、节点式分支对话图、任务状态机、过场演出时间轴、像素 9-Slice UI 与 Web Audio 2D 混音器。
  4. 完成 `apps/web-player` 与 `packages/runtime-exporter`，支持将任意工程打包为独立零依赖静态 HTML5 游戏目录。
* **M3 自动化验收门禁：**
  * 无头高速模拟完整 2 个游戏日（48 游戏小时）：验证 NPC 准时跨场景上下班与入睡、夜晚雨天精确触发特殊精英怪刷新、角色击杀拾取材料并在工作台合成装备、导出后的静态 Web 包在 Playwright 独立静态服务器下零报错加载并稳定运行。

### Milestone 4（M4）：Linear / LDtk 级纯 Web 集成编辑器工作台（`apps/web-editor`）
* **开发内容：**
  1. 基于 `React 19 + Dockview` 构建高对比度深色工业风多面板可停靠 Web IDE，内置 `Cmd/Ctrl + K` 全局命令搜索面板与全套快捷键提示。
  2. 实现核心可视化工作面板：
     * **主场景画布视口：** 平滑缩放平移、语义自动瓦片画笔/矩形填充/吸管、多格建筑实时红绿占地合法性预览放置、生态刷怪区多边形绘制、调试叠加层一键开关。
     * **动作与逐帧判定盒编辑器：** Aseprite 动画帧时间轴、鼠标拖拽绘制每帧 `Hitbox（红）/ Hurtbox（绿）/ Pushbox（蓝）` 与 `Socket` 挂点、洋葱皮残影预览。
     * **纸娃娃与双轨换装预览台：** 实时切换 4/8 朝向与动作，独立测试属性装备与外观时装组合效果。
     * **可视化节点图编辑器（`@xyflow/react`）：** 分支对话编辑器与怪物行为树连线编辑器。
     * **Schema 自动驱动属性检查器（Auto-Inspector）：** 读取 `packages/schema` 自动渲染类型安全表单。
  3. 实现浏览器本地目录直接挂载读写（File System Access API + OPFS 自动备份）、**一键 `Play-in-Editor`（当前视口原地热启动试玩，按 `Esc` 瞬间从快照还原编辑态）**，以及顶部状态栏的 **MCP Live Connection 实时连接指示灯与 AI 操作历史审计流**。
* **M4 自动化验收门禁：**
  * 全仓库 `pnpm typecheck`、`pnpm lint`、`pnpm build` 零错误零警告；Playwright 自动化操作 Web 编辑器完成「新建场景 -> 语义画笔绘地形 -> 放置房屋 -> 调整动作帧 Hitbox -> 点击 Play 试玩移动攻击 -> 停止还原 -> Undo/Redo -> 一键导出 Web ZIP」全链路端到端通过。

### Milestone 5（M5）：原生 MCP 服务端与浏览器实时桥接闭环（`packages/mcp-server`）
* **开发内容：**
  1. 完整实现第 4.2 节定义的全部 MCP Resources、Tools 与 Prompts，同时支持 `stdio` 与 `Streamable HTTP` 传输层。
  2. 打通 `MCP Server <-> Web Editor` 的 WebSocket 实时事务桥接与离线无头自动降级机制。
  3. 实现 RLE 语义地图压缩器、无头调试线框截图渲染器（`sim_capture_debug_frame`）与全工程健康诊断扫描器。
* **M5 自动化验收门禁：**
  * 编写标准 MCP Client 集成测试脚本，在真实拉起 `web-editor` 与 `mcp-server` 的状态下，模拟外部 AI 连续调用全套 MCP 工具构建一张含地形、悬崖、桥梁、房屋、NPC 日程、普通/稀有刷怪区与自定义 Boss 判定帧的完整地图：
    1. 验证浏览器编辑器画面实时同步变更，且在浏览器触发 1 次事务级 Undo 可完整撤回整批 AI 变更；
    2. 验证 `sim_verify_navigation` 准确识别故意制造的断桥死路并在补齐桥梁后返回全绿连通；
    3. 验证 `sim_capture_debug_frame` 成功输出带清晰 Hitbox 与碰撞框标注的有效 PNG 图像。

### Milestone 6（M6）：垂直切片样板工程与外部多 AI 联调手册
* **开发内容：**
  1. 构建完整的 `examples/vertical-slice` 标准样板工程（采用干净的合规开源 CC0 像素图集或标准测试像素图集，**严禁任何代码画图伪造贴图**），包含：
     * **非现代奇幻/古风村落场景：** 含多栋可步入室内消隐屋顶的建筑、可自由网格放置的工坊与栅栏地块、按时间表生活作息的村民与铁匠 NPC；
     * **野外生态森林场景：** 含高低层悬崖地形、小溪桥梁、固定生态刷怪区、雨夜触发的特殊精英怪；
     * **古代地窟地下城入口与首层：** 含机关门、宝箱掉落与具备完整前摇/活跃判定帧/后摇/顿帧手感的守卫 Boss；
     * **主角完整双轨换装演示：** 预置多套属性护甲与独立外观时装可供即时切换测试。
  2. 编写根目录 `README.md` 与 `MCP_INTEGRATION_GUIDE.md`，提供一行命令启动 Web 编辑器与 MCP Server 的说明，以及接入 Claude Code、Cursor 与外部像素美术生成 MCP（如 PixelLab 等）的标准 `mcpServers` JSON 配置模板。
* **M6 最终总验收门禁：**
  * 全局静态代码扫描确认 `0` 处 `TODO/FIXME` 占位符、`0` 处程序化生成游戏美术脚本；全量单元测试与 Playwright E2E 测试 100% 通过；样板工程在 `web-editor` 与独立导出的 `web-player` 中均以稳定 60 FPS 流畅可玩。

---

## 7. 给人类开发者的快速投喂指令（Quick-Start Prompt）

> 将本文件保存至空仓库根目录命名为 `AGENT_MASTER_PLAN.md` 后，直接向你的执行 AI 发送以下指令即可开启全自动构建：
>
> ```text
> 请完整阅读根目录下的 AGENT_MASTER_PLAN.md，将其作为最高架构宪章严格执行。
> 请注意：本项目是 100% 纯 Web 架构（WebGPU/WebGL2 + React Web IDE + Node/Web 同构无头内核 + 原生 MCP Server），严禁引入任何桌面壳依赖，严禁使用程序化代码绘图充当像素美术资产，严禁留下任何 TODO 占位符。
>
> 现在请开始执行 Milestone 0（M0）：
> 1. 先向我简要列出 M0 将创建的包结构与核心 Schema 清单；
> 2. 初始化 pnpm + Turborepo + TypeScript Strict 工程，完整实现 packages/schema、packages/command-bus 与 packages/core-runtime 的 ECS/确定性时钟/快照底座；
> 3. 编写并真实运行通过 M0 要求的「10,000 实体 600 帧确定性 SHA-256 一致性测试」与「100 步随机嵌套事务 Undo/Redo 字节级一致性测试」；
> 4. 创建并更新 PROGRESS.md 记录测试通过结果。完成后向我汇报，等待指令进入 M1（或如果你具备长程自主执行模式，可在每阶段门禁全绿后自动推进至 M6）。
> ```