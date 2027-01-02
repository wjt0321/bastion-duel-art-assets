# BastionDuel 像素美术开源素材包（Art & Animation Pack）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Format](https://img.shields.io/badge/Format-PNG_RGBA-blue)
![Engine](https://img.shields.io/badge/Engine-Godot_%7C_Unity_%7C_Web-green)
![Scale](https://img.shields.io/badge/Manifest_Keys-153_units_%7C_159_buildings_%7C_61_VFX_%7C_1104_action_clips-orange)

一套完整、开箱即用的 **2D 俯视角奇幻策略 / 塔防 / MOBA 兵线游戏美术资源**：包含 **153 兵种基础逐帧动画 + 全量 8 状态高清扩展动作帧（1,104 组动作 / 4,718 帧）**、**159 座建筑**、**10 张十族专属主堡**、**61 组 / 370 帧法术特效与弹道像素动画**、**28 枚功能徽章与 71 枚 UI/属性/商店/状态微图标**、**4 套原创战场背景（含 3 张 3840×1080 超宽单幅）**，以及配套的 **1024×1024 高清立绘与主堡原稿**。

> 提示：上方展示图使用固定版本 CDN 加速地址加载；若你的网络访问图片较慢，也可直接在本仓库 `previews/` 目录或 [Releases](https://github.com/wjt0321/bastion-duel-art-assets/releases/tag/v1.0.0) 页面查看原图。

全部素材均为 **原创自产美术**（AI 辅助概念绘制 + 自研管线切分、去底、锚点对齐与质检），**不含任何第三方商业游戏解包或提取素材**，可直接用于个人或商业项目。

![BastionDuel 像素美术开源素材包](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/banner.png)

---

## 🎨 在线素材画廊

不想逐个文件夹点开看图？直接打开 **[`GALLERY.md` 全素材在线画廊](https://github.com/wjt0321/bastion-duel-art-assets/blob/main/GALLERY.md)**：用 **17 张预先拼排好的高清画册海报**展示十族主堡、全部 140 套兵种立绘与步态序列、**全量 153 兵种 8 状态动作帧精选**、159 座建筑、全部 99 枚徽章与微图标、**4 套战场背景**以及 **61 组 / 370 帧法术与弹道特效**，海报源文件位于 `gallery-sheets/`（也可直接本地打开查看）。

---

## ✨ 素材亮点

> **v1.7.1 更新**：精修 43 张特殊生物头部取景立绘（126 胸像 + 14 宽体整体）与 `index.json`；修正 201 张兵种帧（爬行赶路朝向/错帧与底边露白清理），并同步刷新受影响的 49 张 `sprite-sheets/` 精灵表；`status_sheep.png` 升级为 128×128 绵羊立绘图标。其余未变画册与预览图仍沿用既有 tag 的 CDN 链接。

- **全量基础 4 帧 + 153 兵种 8 状态扩展动作帧**：每兵种既保留 `walk`/`attack`（及可选 `cast`/`death`）经典 4 帧，又在 `manifest.json` 的 `actionSet.clips` 完整附带 **S1–S8 多段高清序列帧（1,104 组动作 / 4,718 帧，涵盖 `spawn` 登场、`move` 走路、`run` 奔跑、`attackWindup` 起手、`attackStrike` 打击、`attackRecover` 收手、`hit` 受击、`death` 死亡与空军 `crash` 坠毁）**，单兵种全槽位共享 128 色无抖动调色板。
- **十族完整阵营风格**：人類、夜精靈、精靈、機械、獸人、北方、納迦、混亂、不死、墮落——十族各有专属主堡建筑与独立兵种立绘，阵营辨识度拉满。
- **双重交付形态**：
  - `frames/`：**已去底、已对齐脚底锚点的透明 PNG 逐帧序列**（RGBA），拿来即可逐帧播放；
  - `frames/portraits/`：**游戏内统一取景立绘**（140 兵种，每兵种 `_head` 128×128 取景立绘——**126 胸像 + 14 宽体整体**，其中 **43 张特殊生物单独核定头部方框**保证头部/主体特征入画——加 `_full` 256×256 全身，附 `index.json` 取景参数（含 `headSource`/`headFrame`）与 `LICENSE.md`），可直接当卡面立绘用；游戏客户端另为 13 个召唤/变体 ID 配置 13 条立绘别名复用 5 张已有立绘，不改变本目录 280 张 PNG 文件数；
  - `sprite-sheets/`：为每个兵种物理目录预切一张 **4 列网格精灵表**（PNG），并附 `layout.json` 行映射，方便 Atlas 切图导入；
  - `hd/`：未经像素化压缩的 **1024×1024 高清原稿立绘与专属主堡原稿**，适合做卡面立绘、宣传海报、Live2D 底图或自行重新像素化。
- **跨引擎零绑定**：不含特定引擎私有格式，纯 PNG + 标准 JSON（UTF-8），Godot、Unity、Unreal、Cocos、Web Canvas 均可直接读取。
- **无需 Git LFS**：所有单文件均在 10 MB 以下，直接 `git clone` 即可全量拉取。

---

## 🖼️ 素材画廊

### 1. 十族专属主堡（10 Castles）

十族主堡各有独立建筑造型与阵营配色：蓝白城邦人類、紫晶尖塔夜精靈、白金圣殿精靈、蒸汽机甲機械、红黑图腾獸人、冰晶王座北方、珊瑚海塔納迦、黑曜熔岩混亂、暗石骨冢不死、紫黑深渊墮落。

![十族专属主堡](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/castles_showcase.png)

### 2. HD 高清立绘原稿

`hd/portraits/` 收录全部 **140 套兵种目录对应的高清立绘**（其中 114 张为 `1024×1024` 单角色原稿，26 张基线兵种为原生 `512×512` 立绘格无损裁切），白底干净、轮廓完整，非常适合制作英雄/兵种卡牌与详情面板。

![HD 高清立绘展示](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/hd_portraits_showcase.png)

### 3. 动作帧序列（Walk / Attack / Cast / Death）

每一套兵种帧都经过统一脚底锚点（`footAnchorY = 88`）对齐，同角色 4 个动作帧之间不会发生人物大小跳变或上下漂移：

![兵种动作帧序列网格](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/units_frames_grid.png)

### 4. 动态 GIF 预览

以下为多兵种步态循环与施法/攻击/倒地动作实播效果（GIF 内衬草地背景便于观看，实际交付的 `frames/` 均为透明底 PNG）：

| 步态循环 `walk` | 施法 / 攻击 / 死亡 `cast · attack · death` |
| --- | --- |
| ![walk 步态演示 GIF](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/walk_demo.gif) | ![cast/attack/death 演示 GIF](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/action_states_demo.gif) |

### 5. 建筑贴图与图标

![建筑与徽章图标](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.0.0/previews/buildings_icons_showcase.png)

### 6. 法术特效与弹道像素帧（61 组 / 370 帧）

涵盖**箭、实体弹、魔法球**三类轮廓隔离的飞行弹道、近战刀光、发射闪光、4 类命中爆炸、持续结界/光环、核爆冲击云及 **37 种独立法术专属多帧特效**（6 帧常规法术 + 8 帧大招，纯透明 RGBA 中心锚点）：

![法术特效与弹道像素帧精选](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.3.0/previews/fx_showcase.png)

### 7. 全量 153 兵种 8 状态动作帧（1,104 组 / 4,718 帧）与四套战场背景

每个兵种均配备由 `manifest.json` → `units.<id>.actionSet.clips` 索引的多段高清序列帧（`96×96` 透明底 RGBA、共享 128 色无抖动调色板），覆盖登场、走路、高速奔跑、攻击起手/打击/收手、受击硬直、倒地死亡与空军坠毁：

![全量 153 兵种 8 状态动作帧精选](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.7.1/previews/action_8state_showcase.png)

![四套原创战场背景总览](https://gcore.jsdelivr.net/gh/wjt0321/bastion-duel-art-assets@v1.5.0/gallery-sheets/sheet_15_backgrounds.jpg)

---

## 📁 目录结构与资产规模

```text
bastion-duel-art-assets/
├── README.md                  # 本说明文档
├── LICENSE                    # Creative Commons Attribution 4.0 (CC BY 4.0)
├── frames/                    # 逐帧透明像素素材 + 全局索引（游戏内同款成品）
│   ├── manifest.json          # 全局资产索引 JSON（兵种/建筑/主堡/UI 图标路径与元数据）
│   ├── units/                 # 基础 140 套 4 帧目录（1,644 张）+ 全量 153 兵种 8 状态扩展帧（action/ & actions/ 共 4,718 张）
│   │   └── <unitDir>/
│   │       ├── walk_0.png ~ walk_3.png       # 行走 4 帧（基础目录必备）
│   │       ├── attack_0.png ~ attack_3.png   # 攻击 4 帧（基础目录必备）
│   │       ├── cast_0.png ~ cast_3.png       # 施法 4 帧（35 个基础目录具备）
│   │       ├── death_0.png ~ death_3.png     # 死亡 4 帧（96 个基础目录具备）
│   │       └── actions/ (及部分 action/)     # 8 状态高清多帧（spawn/move/run/attackWindup/attackStrike/attackRecover/hit/death/crash）
│   ├── buildings/             # 159 张建筑贴图（128×128 RGBA）
│   ├── castles/               # 10 张十族专属主堡（256×256 RGBA）
│   ├── icons/                 # 28 枚功能建筑徽章（64×64 RGBA）
│   ├── ui_icons/              # 71 枚菜单、十族种族、属性、道具商店与状态芯片图标（22 枚 status_*：21 枚 32×32 + 1 枚 128×128 绵羊）
│   ├── fx/                    # 61 组法术特效与弹道像素动画，共 370 张透明 RGBA 帧 PNG
│   └── backgrounds/           # 4 套原创战场背景（1920×1080 草甸 + 3 张 3840×1080 雪峡/熔城/潮汐）
├── sprite-sheets/             # 140 张预切 4 列精灵表 + layout.json 行序配置
│   ├── layout.json
│   └── <unitDir>.png
├── hd/                        # 高清源素材原稿
│   ├── portraits/             # 140 张高清兵种立绘（114 张 1024×1024 + 26 张原生 512×512）
│   ├── castles/               # 8 张新增专属主堡 1024×1024 原稿
│   ├── backgrounds/           # meadow_source_2560x1440.png（2560×1440 高清场景原稿）
│   ├── building-sheets/       # 28 张建筑/徽章高清 3×3 源群图（1024×1024）
│   └── icon/                  # 专属游戏盾徽 Logo 原稿（1024² / 256² / 多分辨率 .ico）
└── previews/                  # README 展示拼板与 GIF（不参与游戏运行，可自由用于介绍页）
```

> **为什么 `manifest.json` 有 153 个兵种键，但 `units/` 只有 140 个目录？**
> 游戏内存在部分「共用同一套美术的兵种变体 / 召唤衍生物」（例如九头蛇的不同蛇头共享一套立绘，或骷髅战士系变体共享模型）。它们在 `manifest.json` 中各自有独立的兵种键（rawcode 风格的 4 字符 ID），但 `frames` 路径指向同一个物理目录。具体共享关系见下方 [§共享目录对照](#-共享目录对照表)。

### 精确数量总表

| 类别 | 数量 | 尺寸规格 | 所在目录 |
| --- | --- | --- | --- |
| 兵种 manifest 键 | **153** 个键（对应 **140** 个物理目录） | — | `frames/manifest.json` → `units` |
| 兵种基础逐帧 PNG | **1,644** 张 | `96×96` RGBA 透明 | `frames/units/<dir>/` |
| **兵种 8 状态扩展动作帧 (`actionSet`)** | **153 兵种 · 1,104 组（4,718 张 PNG）** | `96×96` RGBA 透明（共享 128 色） | `frames/units/<uid>/actions/`（及 `action/`） |
| 兵种 `walk` 帧 | **140 / 140** 目录（100%） | 每套 4 帧 | `walk_0.png` ~ `walk_3.png` |
| 兵种 `attack` 帧 | **140 / 140** 目录（100%） | 每套 4 帧 | `attack_0.png` ~ `attack_3.png` |
| 兵种 `cast` 帧 | **36** 个 manifest 键（**35** 个物理目录） | 每套 4 帧 | `cast_0.png` ~ `cast_3.png` |
| 兵种 `death` 帧 | **107** 个 manifest 键（**96** 个物理目录） | 每套 4 帧 | `death_0.png` ~ `death_3.png` |
| 精灵表 PNG | **140** 张 | 宽 `384`，高 `192`/`288`/`384` | `sprite-sheets/` |
| 建筑贴图 | **159** 张 | `128×128` RGBA | `frames/buildings/` |
| 十族专属主堡 | **10** 张 | `256×256` RGBA | `frames/castles/` |
| 功能建筑徽章 | **28** 枚 | `64×64` RGBA | `frames/icons/` |
| UI / 属性 / 商店 / 状态微图标 | **71** 枚 | 透明底像素图标（含 18 枚属性/道具与 22 枚 `status_*`：21 枚 32×32 状态微图标 + 1 枚 128×128 `status_sheep.png` 绵羊图标） | `frames/ui_icons/` |
| 战场背景 | **4** 套 | 1 张 `1920×1080` + 3 张 `3840×1080` PNG | `frames/backgrounds/` |
| 法术特效与弹道 | **61** 组（**370** 张逐帧 PNG） | `64²`/`96²`/`128²`/`128×64`/`160×96` RGBA 中心锚点 | `frames/fx/<key>/` |
| 兵种高清立绘 | **140** 张（114 张 `1024²` + 26 张原生 `512²`） | RGB 白底（无透明通道） | `hd/portraits/<dir>.png` |
| 专属主堡高清原稿 | **8** 张 `1024×1024` | RGB 白底（另 2 张基线成品见说明） | `hd/castles/` |

---

## 📐 规格与锚点参数

| 参数 | 兵种（units） | 普通建筑（buildings） | 十族主堡（castles） |
| --- | --- | --- | --- |
| 画布尺寸 | `96 × 96` | `128 × 128` | `256 × 256` |
| `footAnchorY`（像素行号） | `88` | `120` | 城门底约 `y = 236`（可按底部留空微调） |
| 绘制锚点比例 `anchorRatio = (footAnchorY + 1) / H` | **`89 / 96 ≈ 0.9271`** | **`121 / 128 ≈ 0.9453`** | 参考 `237 / 256 ≈ 0.9258` |
| 朝向约定 | **原图面朝右**；向左行进/敌方单位做水平镜像（FlipX / FlipH） | 正面视角 | 正面视角 |

**统一的绘制落位公式**（以角色脚底世界坐标 `(cx, footY)` 为准，精灵绘制边长为 `S`）：

```text
left = round(cx - S / 2)
top  = round(footY - S * anchorRatio)
```

`S` 可按你的游戏缩放自由取值：原项目近景 1:1 用 `96`，远景地图缩放常用 `72` 或 `80`，在像素画中依然保持清晰（关闭纹理线性过滤 / 开启 Nearest 过滤效果最佳）。

### 高清原稿（`hd/`）使用须知

- `hd/portraits/` 为 **白底 RGB 图（非透明底）**。如果用于深色背景卡牌，可直接放入带白色/浅色卡面的卡框，或用混合模式（正片叠底 Multiply）/ 抠图工具处理。
- 114 张新兵立绘是原生 `1024×1024` 单角色原稿；其余 **26 张基线兵种目录**（`e005`、`h00U`、`h00W`、`h00Y`、`h013`、`h016`、`h027`、`h02M`、`h03A`、`h03B`、`h03C`、`h05C`、`h07B`、`h0A2`、`hfoo`、`hmtm`、`hrif`、`n005`、`n006`、`n00Y`、`n01Y`、`n022`、`n023`、`n02A`、`n02H`、`n02U`）因最初以 2×2 四宫格群图绘制、未单独留存单角色 1024² 文件，这里提供的是**从原群图原生裁切的 `512×512` 单格（1:1 不放大、不插值）**，像素同样清晰可用。
- `hd/castles/` 收录了 8 张新增主堡的 `1024×1024` 原稿；基线 `human`（人類）与 `elf`（精靈）两张主堡最初同样出自四宫格群图，因此未在 `hd/castles/` 重复存放，可直接使用 `frames/castles/human.png` 与 `elf.png`（`256×256`）。
- 建筑高清原稿以 **3×3 群图（`1024×1024`）** 形式保存在 `hd/building-sheets/`（文件名含 `bld`/`bgrid`/`badge`），切分对齐后的单张 `128×128` 成品请以 `frames/buildings/` 与 `frames/icons/` 为准。
- 原始 2×2 动作群图（每兵种 walk/attack 各一张 1024²）未收入本仓库——切分后的透明底逐帧序列与精灵表已完整保留其有效内容，可避免仓库膨胀至半 GB 以上。

---

## 🎞️ 动作帧播放契约（实战验证过的节奏参数）

以下参数来自本套素材在原策略游戏项目中的实机调优结果。下面 `tick` 以 **60 Hz** 逻辑帧计（`1 tick ≈ 16.67 ms`），你可以等比例换算成自己的游戏帧率或秒数：

| 动作 | 帧序 | 各帧持续 tick | 总时长 | 播放方式与细节 |
| --- | --- | --- | --- | --- |
| `walk` 行走 | `0 → 1 → 2 → 3` 循环 | 每帧 `4` tick（约 15 fps） | 16 tick 一轮 | **位移驱动**：仅在角色实际移动时累加 `walkAccum` 并取 `(walkAccum / 4) % 4`；停止移动时定格第 `0` 帧接触站姿，避免原地空滑步。 |
| `attack` 攻击 | **`1 → 2 → 3 → 0`** | `3 / 3 / 4 / 3` | `13` tick（≈217 ms） | **事件驱动单向播**：收到攻击事件时开始播放；故意跳过前摇过长的 0 帧起步、直接以第 1 帧起势，第 `6` tick 起进入 `attack_3` 爆发打击帧（时长 4 tick），末段 3 tick 回到 `attack_0` 收势。这样第 6 tick 正好是投射物发射/伤害结算点，动作与打击感严丝合缝。 |
| `cast` 施法 | `0 → 1 → 2 → 3` | `4 / 4 / 4 / 3` | `15` tick（≈250 ms） | **事件驱动单向播**：由真实技能施放事件触发。若同一单位在同一逻辑帧同时存在攻击事件与施法事件，**`cast` 优先于 `attack`**（时间更新鲜的事件优先，同 tick 则 cast 优先）。 |
| `death` 死亡 | `0 → 1 → 2 → 3` | 前 4 帧共 `16` tick（每帧 4）→ 定格第 3 帧 `50` tick → 线性淡出 `20` tick | **`86` tick（≈1.43 s）** | **残影生命周期**：单位逻辑死亡立即移除碰撞，但把该单位最后一帧位置生成一个「死亡残影（Death Ghost）」独立播放这段动画并在第 86 tick 销毁。绘制残影时与活兵一起按 Y 坐标做画家算法排序，视觉效果自然。 |

### 没有 `death` / `cast` 的单位如何处理？

这是有意为之的美术与机制匹配设计，而不是缺漏：

- **`death` 豁免对象**：纯飞行单位（在空中飞行，倒地动作不合常理）、载具/器械（如弩砲，爆炸消失即可）、四足巨兽/多头蛇/旋翼单位等。这类单位死亡时可以直接缩放淡出（例如 10–15 tick 内缩小到 80% 并降低 alpha 至 0）或爆一团烟尘特效。
- **`cast` 挂载原则**：本套素材只为**游戏里真实会频繁自触发技能施放事件**的兵种挂载了 `cast`。部分法师虽然设定上有蓝耗，但若 AI 或技能机制下极少触发施法表现（或普攻即技能），挂一套几乎不播的 `cast` 帧只会占包体——所以没有 `castFrames` 的法师直接用 `attack` 帧施法即可。

---

## 🗂️ `manifest.json` 字段说明

`frames/manifest.json` 是整个素材包的中央索引，所有 `image` / `frames` 路径均为**相对于 `frames/` 目录**的相对路径（例如 `units/hfoo/walk_0.png`），跨平台可直接拼接。

| 顶层字段 | 类型 | 说明 |
| --- | --- | --- |
| `version` | int | 清单版本号（当前为 `2`） |
| `style` | string | 风格标签（`hd_pixel`） |
| `frameWidth` / `frameHeight` | int | 兵种帧画布尺寸（`96` / `96`） |
| `footAnchorY` | int | 兵种脚底锚点像素行（`88`） |
| `buildingCanvasSize` / `buildingFootAnchorY` | int | 建筑画布边长（`128`）与底锚行（`120`） |
| `background` | string | 默认背景图相对路径 |
| `units` | object | `兵种键 → 兵种条目` 字典（共 153 键） |
| `buildings` | object | `建筑键 → 建筑条目` 字典（共 159 键） |
| `castles` | object | `阵营英文键 → { nameZh, image }`（共 10 键：`human, nightelf, elf, mech, orc, north, naga, chaos, undead, fallen`） |
| `uiIcons` | object | `图标键 → 图标相对路径` 字典（共 71 键，含 22 枚 `status_*`：21 枚 32×32 状态微图标 + 1 枚 128×128 绵羊图标） |
| `backgrounds` | object | `背景键 → 背景相对路径` 字典（共 4 键：`meadow, snowgorge, forgeworks, tidalcourt`） |
| `fx` | object | `特效键 → { kind, anchor, frameWidth, frameHeight, frames }` 字典（共 61 键 / 370 帧） |

**兵种条目示例**（真实 `hfoo` 数据，`castFrames` 仅在该兵种有施法帧时存在）：

```json
{
  "nameZh": "步兵",
  "side": "human",
  "frames": [
    "units/hfoo/walk_0.png",
    "units/hfoo/walk_1.png",
    "units/hfoo/walk_2.png",
    "units/hfoo/walk_3.png"
  ],
  "attackFrames": [
    "units/hfoo/attack_0.png",
    "units/hfoo/attack_1.png",
    "units/hfoo/attack_2.png",
    "units/hfoo/attack_3.png"
  ],
  "deathFrames": [
    "units/hfoo/death_0.png",
    "units/hfoo/death_1.png",
    "units/hfoo/death_2.png",
    "units/hfoo/death_3.png"
  ]
}
```

| 兵种字段 | 说明 |
| --- | --- |
| `nameZh` | 兵种中文名（沿用项目内繁体/命名习惯，如 `步兵`、`骷髏戰士`、`娜迦皇后`，可按需自行替换本地化） |
| `side` | 所属阵营英文标识（如 `human` / `undead` / `nightelf` 等） |
| `frames` | 行走帧路径数组（4 张） |
| `attackFrames` | 攻击帧路径数组（4 张） |
| `castFrames` | **可选**，施法帧路径数组（4 张）；不存在该字段表示未挂载施法帧 |
| `deathFrames` | **可选**，基础死亡帧路径数组（4 张） |
| `actionSet` | **全 153 兵种完备**，包含 `template`、`disableBodySquash`、`separateRotor` 与 `clips` 字典（每 clip 含 `frames`、`weights`、`loop`、`contactIndex`、`recoverIndex` 及可选枪口锚点 `muzzle`） |

### 共享目录对照表

以下 5 组 `manifest` 兵种键分别共享同一个物理目录，合计 `153` 个键映射到 `140` 个物理目录。若你的项目按兵种键分别管理单位，直接读各自的 `frames` 数组即可（会自动指向同一目录）；若按贴图资源去重缓存，以目录名做 key 即可避免重复加载纹理：

| 物理目录 | 共享该目录的 manifest 兵种键 |
| --- | --- |
| `n01P` | `n01P`, `n01Q`, `n01R`（多头蛇主头与蛇头变体） |
| `n02F` | `n02F`, `n00M`, `n00N`, `n00O`, `n00P`, `n00Q`, `n00R`（同系召唤/变体共用立绘） |
| `u002` | `u002`, `u00B`, `n00C`, `n01M`（骷髅系近战单位） |
| `n00D` | `n00D`, `n01L` |
| `u00A` | `u00A`, `u003` |

### `sprite-sheets/layout.json` 说明

每张精灵表宽 `384`（4 列 × 每列 96 px），行顺序**只包含该目录实际存在的动作**，固定按 `walk` → `attack` → `cast` → `death` 顺序排列（因此有 2、3、4 行三种高度：`192` / `288` / `384` px）。具体每个精灵表第几行是什么动作，请直接查 `layout.json` 的 `sheets[<dir>].rows`：

```json
{
  "cellWidth": 96,
  "cellHeight": 96,
  "columns": 4,
  "footAnchorY": 88,
  "sheets": {
    "hfoo": {
      "image": "hfoo.png",
      "rows": ["walk", "attack", "death"],
      "rowCount": 3,
      "width": 384,
      "height": 288,
      "manifestUnitIds": ["hfoo"]
    }
  }
}
```

---

## 🚀 引擎接入示例

### 方式 A：Python / Pillow 读取 manifest 验证或二次打包

```python
import json
from pathlib import Path
from PIL import Image

root = Path("frames")
mf = json.loads((root / "manifest.json").read_text(encoding="utf-8"))

entry = mf["units"]["hfoo"]
walk_imgs = [Image.open(root / p).convert("RGBA") for p in entry["frames"]]
print(entry["nameZh"], len(walk_imgs), walk_imgs[0].size)  # 步兵 4 (96, 96)

# 把某兵种所有动作横向拼成预览条
actions = [entry[k] for k in ("frames", "attackFrames", "castFrames", "deathFrames") if entry.get(k)]
strip = Image.new("RGBA", (96 * 4, 96 * len(actions)), (0, 0, 0, 0))
for r, rels in enumerate(actions):
    for c, rel in enumerate(rels):
        strip.alpha_composite(Image.open(root / rel).convert("RGBA"), (c * 96, r * 96))
strip.save("hfoo_strip.png")
```

### 方式 B：Godot 4（C# 或 GDScript）逐帧 `SpriteFrames` 配置

**GDScript 示例**（放在 `Node2D` 下的 `AnimatedSprite2D`）：

```gdscript
func build_unit_sprite_frames(root_dir: String, entry: Dictionary) -> SpriteFrames:
    var sf := SpriteFrames.new()
    sf.remove_animation("default")
    var add := func(anim: String, paths: Array, fps: float, loop: bool):
        sf.add_animation(anim)
        sf.set_animation_speed(anim, fps)
        sf.set_animation_loop(anim, loop)
        for rel in paths:
            sf.add_frame(anim, load(root_dir + "/" + rel))
    add.call("walk", entry["frames"], 15.0, true)          # 每 4 tick 一帧 -> 15 fps
    add.call("attack", entry["attackFrames"], 60.0, false) # 精确帧序建议用代码按 tick 指定帧号
    if entry.has("castFrames"):
        add.call("cast", entry["castFrames"], 16.0, false)
    if entry.has("deathFrames"):
        add.call("death", entry["deathFrames"], 15.0, false)
    return sf
```

> 若追求 `1 → 2 → 3 → 0` 精确帧序，建议不要直接用线性 `play()`，而是和原项目一样维护一个逻辑 tick 计时器，每帧设置 `sprite.frame = [1, 2, 3, 0][stage]`，`texture` 按当前动作组切换；脚底落位使用 `offset = Vector2(0, -96 * (89.0/96.0))` 或在节点上统一设置底部对齐锚点。

### 方式 C：Web Canvas / Unity 通用思路

- **Web**：预加载 `entry.frames` 等数组的 `Image` 对象后，在 `requestAnimationFrame` 中按上面的 tick 公式算出当前帧索引与 `globalAlpha`，执行 `ctx.drawImage(img, Math.round(x - s/2), Math.round(footY - s*0.9271), s, s)`。向左移动时 `ctx.save(); ctx.translate(x,0); ctx.scale(-1,1); ...`。
- **Unity**：导入 PNG 时将 `Texture Type` 设为 `Sprite (2D and UI)`、`Pixels Per Unit` 设为 `96`、`Filter Mode` 设为 `Point (no filter)`；若用 `sprite-sheets/` 导入，切图模式选 `Grid By Cell Size` 并填入 `96 × 96`（无需设置 Offset，按 `layout.json` 的 `rows` 取行即可）。

---

## ❓ 常见问题（FAQ）

1. **可以商用吗？** 可以。本素材包采用 **CC BY 4.0** 许可，允许商业使用、修改与二次分发，只需按许可证要求署名即可（见下方授权章节）。
2. **为什么没有 `.import` 文件或 Unity `.meta`？** 为了让素材包保持跨引擎中立，避免不同项目路径或 Godot 版本产生冲突导入配置。首次拖入你自己的工程时由引擎自动生成即可。
3. **`nameZh` 有繁体字怎么办？** 素材包忠实保留了原项目的中文命名（部分为繁体字形如「軍營」「骷髏」），如果你的游戏使用简体中文，在 UI 层用自己的本地化文案覆盖即可，贴图内本身不含文字，不受影响。
4. **主堡 `human` / `elf` 为什么没有 1024² 高清原稿？** 这两张属于项目早期基线批次，原图保存在当时的 3×3/群图合辑里（部分基线源群图见 `hd/building-sheets/baseline_*`），没有单独命名的单堡 1024² 文件，因此仓库如实提供 256×256 成品。其余 8 族均有完整 1024² 单堡原稿。
5. **素材里的像素风格是什么样的？** `style` 标签为 `hd_pixel`——介于高清手绘与经典像素之间的细腻像素风（非大颗粒 16-bit 复古像素），色块过渡柔和、细节丰富，在 `64–96 px` 显示尺寸下效果最佳。

---

## 📄 授权与署名

本仓库所有美术素材（`frames/`、`sprite-sheets/`、`hd/`）及说明配图（`previews/`）均以 **[Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)** 授权发布。完整法律文本见 [LICENSE](LICENSE)。

**署名方式（建议在游戏的「设置 → 制作人员 / 致谢」或资源说明文档中注明）：**

> 像素与高清美术素材来自 **BastionDuel Art Assets**（https://github.com/wjt0321/bastion-duel-art-assets），作者 **wjt0321**，基于 CC BY 4.0 许可使用。

**原创与合规声明**：
- 本素材包为独立原创美术合集，全部图像由项目作者通过 AI 辅助生成概念原稿后，经自研 Python 脚本完成切分、透明底处理、尺寸归一、脚底锚点对齐与质量检查制成。
- 本素材包不包含、也不派生自任何第三方商业电子游戏的解包模型、贴图、图标或受版权保护的精灵素材。
- 对本素材包进行修改（改色、拼接、重绘）后分发时，请在说明中注明「基于原素材修改」。

## 🔗 相关项目

- 配套游戏项目（开源脱敏版策略对战游戏）：[wjt0321/bastion-duel](https://github.com/wjt0321/bastion-duel)
