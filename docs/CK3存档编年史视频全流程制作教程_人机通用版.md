# 《十字军之王3》存档编年史视频全流程制作教程（人机通用实战版）

> **文档定位**：本教程基于完整 V3 东西双天朝史诗编年史工程实战复盘整理（公开开源脱敏版），兼顾**人类制作者理解全局架构**与 **AI Agent 开箱即用快速复刻**。
>
> **参考工程实测基准**：输入真实 CK3 存档（公元 867.01.01 — 1175.04.18），零手动剪辑软件介入，全自动生成交互式网页播放器 + `1920×1080` / `60 fps` / `246.00 秒`（`14,760` 帧）成片 MP4（`855.43 MB`）+ `1920×1080` 合规封面图 + 平台发布文案。

---

## 目录

1. [全流程总览：我们到底在造一条什么管线？](#一全流程总览我们到底在造一条什么管线)
2. [制作环境清单与安装校验（含 Windows / GPU 避坑）](#二制作环境清单与安装校验含-windows--gpu-避坑)
3. [AI Agent 能力与 Skill / 规则配置指南（事无巨细）](#三ai-agent-能力与-skill--规则配置指南事无巨细)
4. [六阶段实战流程详解（从解析存档到 RTX 并发出片）](#四六阶段实战流程详解从解析存档到-rtx-并发出片)
5. [项目标准目录树与命令速查表](#五项目标准目录树与命令速查表)
6. [AI 快速上手提示词模板（直接复制即可开工）](#六ai-快速上手提示词模板直接复制即可开工)
7. [AI 执行防踩坑 10 条铁律](#七ai-执行防踩坑-10-条铁律)

---

## 一、全流程总览：我们到底在造一条什么管线？

与传统“手操录屏 + 剪映手动拉关键帧 + 逐句手写字幕”不同，本工作流的核心思想是 **“存档数据直驱 + 音频驱动时间轴 + 无头浏览器并发渲染 + GPU 硬编码合流”**。

这样做有三大好处：
1. **绝对零录屏穿帮**：全片画面由 HTML5 Canvas 从游戏原始 `provinces.png`、地形浮雕与存档快照实时绘制，支持任意机位推拉、全旧大陆视角切换、战时敌国高亮与右侧档案卡片弹窗，像素级锐利。
2. **音画天然 100% 同步**：先合成全片配音测得每句精确毫秒数，再自动把精确时长回写给前端剧本 `scenes.js`，彻底消除配音抢拍或画面留白过多。
3. **修改成本极低**：改一句文案或一个镜头位置只需几秒重跑音频/关键帧；先花 14 秒输出 12 张关键帧 PNG 目检排版，确认无误后再启动 RTX 独显并发导出全片 MP4。

```mermaid
flowchart TD
    S0["阶段 0：准备存档、本体/Mod、音乐与工作区规则 AGENTS.md"] --> S1["阶段 1：解析 .ck3 存档与需求定调（先出分析方案，不动代码）"]
    S1 --> S2["阶段 2：build-data.js 提取全地图拓扑、地形浮雕与编年快照"]
    S2 --> S3["阶段 3：build-narration.js 双轨文案 + TTS 配音 + BGM 混音并回写场景时长"]
    S3 --> S4["阶段 4：engine.js 渲染与 export-video.js --keyframes（14秒快检12张关键帧）"]
    S4 --> Q{"视觉目检通过？无字卡重叠、避头标点、敌国标签遮挡"}
    Q -- "发现瑕疵：微调坐标/排版" --> S4
    Q -- "全部通过" --> S5["阶段 5：export-video.js --workers=6 启动 RTX 独显并发分段编码与无缝合流"]
    S5 --> S6["阶段 6：ffprobe 校验 + 接缝抽帧复查 + 封面验收 + 生成发布文案"]
```

---

## 二、制作环境清单与安装校验（含 Windows / GPU 避坑）

### 1. 硬件参考配置
本流程可在普通电脑上降级用 CPU 导出，但若要高效出片（`60 fps` `1080p` 4 分钟全片从 ~70 分钟压缩到 ~30 分钟），强烈建议使用带 NVIDIA 独显与较大内存的机器：
- **CPU & 内存**：多核 CPU + **建议 16 GB 以上内存**（实测参考机为 32 逻辑线程、`31.3 GB` 内存；解析大型 CK3 存档和 `9216×4608` 省份图时 Node 需要分配 `--max-old-space-size=4096`）。
- **显卡**：NVIDIA GeForce 独显（实测参考为 RTX 5060 Laptop 8GB 显存 + 核显双显卡笔记本）。
  - **关键提醒**：Windows 双显卡笔记本默认会把后台无头浏览器调度到集显/CPU 软光栅化，且若编码器默认写 `libx264` 会完全不用独显。必须在浏览器启动参数和 FFmpeg 参数里显式启用 D3D11 与 `h264_nvenc`。

### 2. 基础运行环境（逐项排查与校验）

| 组件 | 推荐版本 / 实测版本 | 用途说明 | 快速检验命令（PowerShell） |
|---|---|---|---|
| **Node.js** | **v22+ 均可用**（实测 `v26.15.0`） | 解析 `.ck3`、跑本地静态服务器、通过原生 `WebSocket` 与 `fetch` 驱动 Edge CDP | `node -v` |
| **FFmpeg（Full 版）** | **必须完整构建版**（实测 `9.1-full_build` by `gyan.dev`） | 音频响度标准化/混音/侧链闪避 + `h264_nvenc` 视频编码 + 分段无损拼接 | `ffmpeg -version; ffprobe -version` |
| **Microsoft Edge** | Windows 自带现代版即可 | `--headless=new` + Canvas 2D 渲染每一帧并导出高清图流 | `Test-Path "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` |
| **唯一 npm 包** | `"msedge-tts": "^2.1.1"` | 微软 Edge TTS 中文语音合成（全工程唯一第三方 npm 依赖） | `npm.cmd install` |
| **游戏与素材路径** | 正版 CK3 本体 + 创意工坊 + 音乐文件夹 | 提取汉化词条、`provinces.png` 地图底图、存档与 BGM 原声 | 检查路径是否存在 |

#### 必做环境校验命令（在 Windows PowerShell 5.1 中逐条验证）

> **注意 Windows PowerShell 5.1 两大常见报错坑**：
> 1. **不要用 `&&` 或 `||`**：PowerShell 5.1 不支持 POSIX 链式语法，必须改用分号 `;` 并配合 `$LASTEXITCODE` 判断。
> 2. **`npm.ps1` 执行策略拦截**：如果执行 `npm -v` 报错 `running scripts is disabled on this system`，有两种解法：临时直接调用 **`npm.cmd`**，或者运行一次 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。

```powershell
# 1. 验证 Node.js
node -v

# 2. 验证 npm（若 npm 报策略拦截改用 npm.cmd）
npm.cmd -v

# 3. 验证 FFmpeg 是否支持 NVIDIA h264_nvenc 与音频关键滤镜
ffmpeg -hide_banner -encoders | Select-String "h264_nvenc|libx264"
ffmpeg -hide_banner -filters | Select-String "loudnorm|sidechaincompress|acrossfade|alimiter"

# 4. 实地空跑 0.1 秒测试 RTX 独显 NVENC 是否真能工作（必须返回 NVENC_EXIT=0）
ffmpeg -hide_banner -loglevel error -f lavfi -i color=c=black:s=1920x1080:d=0.1 -c:v h264_nvenc -preset p5 -rc vbr -cq 19 -pix_fmt yuv420p -f null -; Write-Output "NVENC_EXIT=$LASTEXITCODE"
```

#### 为何不需要装 Puppeteer / Playwright？
现代 Node.js（v22+）已经原生内置全局 `WebSocket` 与 `fetch`。只需几十行代码通过 Edge 的 `--remote-debugging-port=0` 连上页面 DevTools WebSocket 发送 `Runtime.evaluate`，就能零依赖完成 `window.renderAtTime()` 抽帧，省去数百 MB 浏览器二进制下载与版本冲突问题。

### 3. 本地数据与音乐素材准备

在开工前核对以下 4 个本地路径（换台电脑复用时修改脚本顶部常量或配置文件即可）：
1. **`<CK3_GAME_DIR>`（游戏本体根目录）**：典型位于 `...\SteamLibrary\steamapps\common\Crusader Kings III\game`
   - 必需内部文件：`map_data\provinces.png`（实测 `9216×4608`）、`map_data\definition.csv`、`common\landed_titles\`、`localization\simp_chinese\`。
2. **`<WORKSHOP_DIR>`（创意工坊 Mod 目录）**：典型位于 `...\SteamLibrary\steamapps\workshop\content\1158310`
   - 若存档使用了大型文化/历史/天朝扩展 Mod（如历史年号、风味、本地化 Mod），解析脚本需要按加载顺序读取对应 Mod 的 `localization\simp_chinese` 目录，否则年号、教义、绰号或新头衔会变成英文 key。
3. **`<SAVE_PATH>`（目标存档路径）**：典型位于 `<你的文档目录>\Paradox Interactive\Crusader Kings III\save games\<存档名>.ck3`
   - 注：CK3 默认存档为 ZIP 压缩包封装（内含 ZIP 头 + `gamestate`），解析脚本需兼容解压读取或流式切分。
4. **`<BGM_DIR>`（背景音乐目录）**：自行准备 1～2 首与叙事节点契合的授权纯音乐（例如前期苍凉流亡风格 + 建国改制节点 `t=82.1s` 平滑交叉过渡至雄浑史诗纯音乐）。

---

## 三、AI Agent 能力与 Skill / 规则配置指南（事无巨细）

很多人上手时会问：“做这种复杂视频工程，是不是要先去应用市场装一大堆插件或特殊 Skill？”

**明确答案：完全不需要安装任何外部付费插件或特殊 MCP Server！**
本工作流靠的是**标准通用 AI Agent 自身能力 + 本地规则文件（Rule）+ 仓库自带的可复用 Skill** 就能 100% 跑通。下面逐条列明需要什么、不需要什么、以及如何配齐。

### 1. AI Agent 所需的核心基础能力（4 项）
只要你使用的 AI 编程工具（如 Antigravity）具备以下能力即可胜任：
1. **文件读写与局部编辑能力**：用于编写与迭代 JS 解析、音频、渲染及导出脚本。
2. **本地终端执行与后台任务追踪**：用于执行 Node 数据构建、FFmpeg 混音、启动 30 分钟级后台导出并接收完成唤醒。
3. **多模态直接看图能力（关键！）**：AI 必须能直接读取渲染出来的关键帧 PNG 与封面 PNG（可对照本仓库 `docs/images/` 标杆图），靠“亲眼看到图片”去抓字卡重叠、避头标点孤立、敌国标签盖脸等 bug，而不是靠猜。
4. **大存档解析的脚本思维**：能写 Node 流式/块状解析器处理上百 MB 的 `.ck3` 文本，不强行把整个存档直接塞进大模型上下文。

### 2. Skill 与插件清单排查（要装什么？什么不用装？）

| 类别 | 名称 | 是否需要安装 | 用途与说明 |
|---|---|---|---|
| **外部 Marketplace 插件** | Figma / Canva / Notion / 第三方视频插件等 | **不需要** | 全片地图、浮雕、文字、档案侧卡、封面均由脚本与 Canvas 原生合成，不依赖外部设计软件或云服务。 |
| **Antigravity 内置 Skill** | `agy-customizations` | **内置无需安装，按需阅读** | 当你需要调整本地 `Skill` 或 `Rule` 存放位置时，可让 AI 参照它的目录约定。 |
| **Antigravity 内置 Skill** | `plugin` | **按需使用（非必需）** | 只有当你改完本仓库 Skill 后想打包成团队便携插件分发时才需要。 |
| **Antigravity 其他内置 Skill** | `browser` / `image-generator` 等 | **本流程不需要** | 导出渲染用脚本直连 Edge CDP（可控帧同步、无多余 UI），封面直接截 Canvas 原图，不用 AI 幻觉生图（避免地图地理失真）。 |
| **本地项目规则（核心必配）** | `AGENTS.md` | **强烈建议配置（从 `templates/AGENTS.example.md` 复制）** | 用来约束视频最低时长、分辨率、封面红线、配音口径和交付清单，防止 AI 做偏。 |
| **本项目附带 Skill（推荐挂载）** | `ck3-chronicle-video` | **仓库已自带，直接放入即可用** | 位于本仓库 [`.agents/skills/ck3-chronicle-video/SKILL.md`](../.agents/skills/ck3-chronicle-video/SKILL.md)，挂载后 AI 每次遇到 `.ck3` 视频任务都会按标准化 6 步管线自动执行。 |

### 3. 必配规则层：`AGENTS.md` 怎么建、管什么？

把本仓库的 [`templates/AGENTS.example.md`](../templates/AGENTS.example.md) 复制到你的 `<视频工作区根目录>\AGENTS.md`（或 `.agents/rules/` 下），Antigravity 会在开启该目录对话时自动加载，核心固化以下红线：

1. **成品硬指标**：横屏分辨率至少 `1920 × 1080`；总时长不少于 `60` 秒；必须包含同步清晰的简体中文字幕、清晰配音与平衡 BGM。
2. **封面专项红线（极易退回项）**：
   - 分辨率 ≥ `1920 × 1080`；
   - 自定义文字总视觉面积 ≤ 30%，总字数 **≤ 16 字**（不含游戏自带 Logo）；
   - **禁止**马赛克、表情包、Emoji、箭头等装饰元素；
   - 文字颜色最多 **3 种**（描边与阴影颜色也计入），避免荧光色与红配黄/蓝配绿等强营销撞色；
   - 文字整齐居于上/下/左/右其中一处空白区，不得遮挡关键疆域或人物面部。
3. **文案合规与反模板化**：不能机械复述画面、不能用无剪辑纯录屏；禁止出现礼包码、互助、恶意利用 Bug、评论换奖品/激活码等诱导内容。
4. **配音一致性与差异声明**：全片保持同一主音色；若实际使用特定音色（如 EdgeTTS `zh-CN-YunjianNeural`）不同于默认预设音色，在交付文档与回复中**如实说明差异**。
5. **交付必带平台发布包**：每次成片完成后，在 `发布文案.md` 和最终回复里直接给出可直接复制的 **2～3 个作品标题（严格 ≤ 30 字）**、**真实贴合内容的简介**、**推荐 `#话题` 标签**。

### 4. 进阶配置：如何挂载自定义 Skill

根据 Antigravity 发现机制，将本仓库的 [`.agents/skills/ck3-chronicle-video/SKILL.md`](../.agents/skills/ck3-chronicle-video/SKILL.md) 放到任意以下两处之一即可生效：
- **工作区级（仅当前项目生效）**：`<项目根目录>\.agents\skills\ck3-chronicle-video\SKILL.md`
- **全局机器级（全电脑所有项目可用）**：`C:\Users\<用户名>\.gemini\config\skills\ck3-chronicle-video\SKILL.md`

---

## 四、六阶段实战流程详解（从解析存档到 RTX 并发出片）

以下以真实实战打磨出的 V3 全旧大陆双天朝编年史管线为例（具体技术契约代码模板同步整理在 [`templates/architecture-blueprints.md`](../templates/architecture-blueprints.md)），拆解每一步的设计逻辑与关键取舍。

### 阶段 1：存档分析与编辑定调（磨刀不误砍柴工）

接到存档后，**先用轻量解析探针摸清存档全貌，和观众/策划敲定表现规范，再动渲染代码**：

1. **解决“版图混为一谈”的问题**：
   - CK3 玩家帝国中后期大量领土其实来自**开边工程（Grand Campaign）**或**强势封臣自主对外宣战**，并非君主本人打下。
   - **最佳处理**：地图疆域颜色保持国境统一完整（不切碎成五花八门的小块），改为在**旁白口播、底部导语和箭标标签**上精准点出扩张属性（如“某年第6次开边北伐”、“总督自主破神罗夺汉堡”）。
2. **解决“只看玩家、不见天下”的问题**：
   - 将裁剪框从局部战区扩大至**全旧大陆**（`provinces.png` 整图 `9216×4608` 按 3 倍整数缩放为 `3072×1536` 网格，覆盖欧亚非全境 `3,534` 个地图伯爵领），并加入动态疆域查询器，同步抽出东方天朝、神圣罗马帝国、波斯、阿拉伯、拜占庭、高丽、日本、室利佛逝等关键势力版图。
   - **特别注意 Mod 虚拟庄园头衔**：含天朝/庄园机制 Mod 的存档中，`h_china`（如大冀 `617` 领地 = `590` 实土 + `27` 个 `c_nf_*` 庄园）、`e_japan`（`61` 实土 + `25` 庄园）、`e_goryeo`（`108` 实土 + `1` 庄园）存在非地图多边形虚拟头衔，统计时务必核实区分。
3. **解决“离开地图跳 PPT 很出戏”的问题**：
   - 提取存档及 Mod 中的非军事档案数据——例如教改教义原话、文化 7 项传统、科举殿试三甲记录、内阁六部改制、黑死病/天花等大疫、玩家宝物与神话传奇——全部封装成**悬浮在地图右侧的「历史档案卡」**，画面始终保留地图行军推演，不切黑屏、不换界面。
4. **史书体文本与纪年格式统一**：
   - 确立统一规范：**阿拉伯数字**展示年份与数据，**东西年号并列且不加括号**（例如 `公元867年，唐咸通8年`、`公元1173年，大明中统44年、大冀永兴6年`）。

---

### 阶段 2：构建静态地理与编年数据库（`scripts/build-data.js`）

`build-data.js` 分 6 步运行，必须带足内存参数执行：
```powershell
node --max-old-space-size=4096 scripts/build-data.js
```

核心处理流水线：
- **`[1/6]` 多源汉化合并**：先读取游戏本体 `localization\simp_chinese`（titles、culture、religion、dynasties、dlc\tgp、nicknames、historical_characters），再按优先级覆盖读取相关 Workshop Mod 的 `simp_chinese` 词典，执行 **3 轮嵌套变量展开**（`$KEY$`）并用 `cleanCk3Markup()` 清除 CK3 富文本控制符（如 `\x15ONCLICK:...` / `TOOLTIP:...`）。
- **`[2/6]` 解码地图像素栅格**：读取 `9216×4608` 的 `provinces.png` RGB 色值与 `definition.csv` 省份 ID 映射，经 `SCALE = 3` 降采样为精确整数倍 `3072×1536` 网格，确保渲染既快又保留细腻海岸线与国界。
- **`[3/6]` 流式解析 `.ck3` 存档**：边读取 ZIP/gamestate 边抽取历代头衔持有变更历史、战争与战役列表、宗教信条、文化传统、宝物清单、人物记忆与称号。
- **`[4/6]` & `[5/6]` 拓扑共享弧与地形浮雕提取**：把数千个县边界拆成去重拓扑弧与陆地外环（参考工程共提取 `3,534` 郡、`17,218` 条弧、`996` 个陆地环），同时烘焙高对比度深色浮雕底图 `public/data/terrain-relief.png`（`3072×1536`）。这样前端无需逐像素重算地形阴影，帧渲染速度大幅提升。
- **`[6/6]` 生成轻量 JSON 数据库**：导出 `public/data/map-geo.json` 与 `public/data/chronicle.json`（含时间轴疆域快照、战役标点、各分幕敌对国家郡县集合与非军事档案卡条目）。

---

### 阶段 3：双轨文案配音与专业级音频混音（`scripts/build-narration.js`）

```powershell
node scripts/build-narration.js
```

1. **`{ sub, tts }` 双轨字幕口播分离设计**：
   - CK3 史书体文本里有大量年份与数量词（如 `867`、`1175`、`550郡`、`17岁`）。如果直接把 `公元867至1175年` 丢给 TTS，语音引擎很容易念成数字串“八百六十七”而非史书习惯读法。
   - **解法**：同一句拆成两字段——`sub` 用来渲染字幕（`公元867至1175年，基甸氏自东非2郡流亡万里，终立波兰大明550郡。`），`tts` 用来发音（`公元八六七至一一七五年，基甸氏自东非两郡流亡万里，终立波兰大明五百五十郡。`）。
   - 配音音色使用 `msedge-tts` 的 `zh-CN-YunjianNeural`（`rate: '+22%'`, `pitch: '-3Hz'`），整片保持恒定清晰节奏。
2. **Audio-First 自动时间轴对齐**：
   - 对每句合成的音频调用 `ffprobe` 获取精确长度，累加句间呼吸停顿与每幕句尾缓冲 `padTail`（并取不低于 `minDur` 的最大值），随后脚本**自动正则回写 `public/scenes.js` 中各幕的 `duration`** 并生成 `public/audio/manifest.json`。音画天然严丝合缝。
3. **FFmpeg 四重奏混音链（实测响度 `mean_volume: -16.8 dB`, `max_volume: -1.2 dB`）**：
   - **分段叙事换乐**：Part 1（前期开拓）播放第一首 BGM；到重大改制/转折分幕（如 `t=82.1s`）用 `acrossfade=d=3.5:c1=tri:c2=tri` 平滑交叉过渡到第二首宏大主题曲。两段 BGM 均先做 `loudnorm=I=-17.2:TP=-2.0:LRA=10`。
   - **人声频段避让**：在 BGM 轨上挂 `equalizer=f=2600:t=q:w=1.3:g=-2.2`，略微挖空人声清晰度最敏感的中高频，给旁白留空间。
   - **温和侧链闪避（Ducking）**：`sidechaincompress=threshold=0.045:ratio=2.2:attack=35:release=380:makeup=1`，人声一出口 BGM 自动微降、话音一停稳步回升，避免“压过解说”或“BGM 小到听不见”两种极端。
   - **动态音效铺底与限幅防爆**：高潮节点叠加程序生成的钟鼓声、开战节点叠加战鼓、重大转折叠加丝绸转场风声，总输出末端挂 `alimiter=limit=0.92` 并编码为 `48000 Hz` 立体声 `224 kbps` AAC（`chronicle-master.m4a`）。

---

### 阶段 4：前端交互引擎与 `--keyframes` 14 秒快检闭环

交互播放器由 `public/index.html`、`public/styles.css`、`public/scenes.js` 与核心渲染器 `public/engine.js` 构成（运行 `node scripts/serve.js` 即可在 `http://127.0.0.1:4175/` 拖动进度条实时预览）。

1. **导出友好的纯函数架构**：
   - `window.renderAtTime(tSec)` 必须做到**严格无状态（Pure/Deterministic）**：给定任意秒数 `tSec`，只根据当前时间戳重新计算插值相机、年份、版图快照、箭头进度、数字 KPI 与卡片淡入，**不依赖上一帧的任何变量累加**。
   - 这样才能在下一阶段安全把 14,760 帧切片分给 6 个互不相通的浏览器并发渲染，接缝处丝毫不差！
2. **必须用 `--keyframes` 跑完视觉自查闭环再出全片**：
   ```powershell
   node scripts/export-video.js --keyframes
   ```
   这套命令只用 **~14 秒**就能渲染出 `12` 张重点分幕关键帧 + `1` 张最终封面 PNG。AI Agent（或制作者本人）务必用看图工具把每张抽检图看一遍（可对标 `docs/images/` 样例）。实测中正是靠 `--keyframes` 抓出并修复了多个细节：
   - **碰撞避让统一化**：将右侧史书档案卡、敌国名牌、地图地名、行军箭标全部注册进屏幕空间障碍物列表 `obsList`，标签自动寻空位摆放；如某世界大国标牌无空白位可摆，则按策略规避覆盖。
   - **连续中文标点避头排版**：修复 `wrapLines()` 在遇到 `。”` 连续闭合标点时只挂住第一个 `。` 导致 `”` 孤零零掉到最后一行行首的排版漏洞（改为遇 `NO_LINE_START` 字符继续拼入当前行末尾）。
   - **镜头与右卡防遮挡**：目检若发现东亚或西欧主体被右侧档案卡压住，只需微调该幕的 `cameraStart.cx` / `cameraEnd.cx` 即可露出完整疆域与标题。
   - **KPI 爬坡加速**：把数字统计从线性的 `prog` 提速到 `clamp(prog * 2.2, 0, 1)`，确保镜头中段就已经展现完整目标数字，观众看得见、记得住。

---

### 阶段 5：RTX 独显 + 6 路并发导出全片（`scripts/export-video.js`）

这是整个项目**决定效率从“煎熬等待”变为“快速生产”的核心工程优化**：

| 对比维度 | 原始单线程 CPU 架构（默认单路写法） | 升级后：RTX 独显 NVENC + 6 路并发架构 |
|---|---|---|
| **GPU 利用实测** | `nvidia-smi` 显示 RTX 独显仅 **2% 占用**，全靠单路 CPU 硬扛 | 浏览器启 D3D11 硬件路径 + 6 路 `h264_nvenc` 硬编直驱独显 |
| **编码器参数** | `-c:v libx264 -preset medium -crf 19` | `-c:v h264_nvenc -preset p5 -tune hq -rc vbr -cq 19 -b:v 0 -g 120 -bf 2` |
| **渲染进程数** | 1 个 Edge 串行渲染第 0～14,759 帧 | 6 个独立 `--user-data-dir` Edge 各自承接 `2,460` 帧切片并行推进 |
| **帧率与总耗时** | ~3.4 fps，预计 **70 分钟+** | ~8.1 fps，实测 `14,760` 帧 **30.5 分钟（`1832.2s`）完结含音频合流** |
| **回退兼容性** | 无并发选择 | 仍保留 `--workers=N`（1～8 可调）与 `--cpu` 回退模式 |

#### 实现高稳态并发导出的 4 个关键代码细节
1. **显式唤醒浏览器硬件路径**：Edge 启动参数加入 `'--ignore-gpu-blocklist'`, `'--use-gl=angle'`, `'--use-angle=d3d11'`。每个 worker 使用独立的 `os.tmpdir()` 临时用户目录与 `--remote-debugging-port=0`，互不抢锁。
2. **控制合理并发数防止 NVENC 报错**：消费级 GeForce 显卡通常对并发 NVENC 会话数有限制（一般为 8 路），默认设置 `--workers=6` 兼顾极限吞吐与高稳定性。
3. **统一视频时间基对齐（极其重要！）**：每个分段 FFmpeg 编码必须显式指定一致的 GOP、B 帧和最关键的 `-video_track_timescale 60000`（60fps 整数倍时间基），否则最后使用 `-c:v copy` 无损拼接各片段时可能出现音画轻微漂移或接缝卡顿。
4. **先切后合 + 自动清理**：6 个 `chunk_00.mp4`～`chunk_05.mp4` 全部编码落盘后，写入 `concat.txt` 调用 `ffmpeg -f concat -safe 0 -i concat.txt -i chronicle-master.m4a -map 0:v:0 -map 1:a:0 -c:a aac -b:a 224k -shortest -c:v copy -movflags +faststart` 仅用十几秒完成整片合流并删除临时切片。

导出命令：
```powershell
# 推荐默认：6 路并发 + RTX NVENC 硬件编码（先自动输出封面 PNG，再关闭临时窗口并开 6 路并发导出 MP4）
node scripts/export-video.js --workers=6

# 若只想单独重出封面 PNG
node scripts/export-video.js --cover

# 若在无独显机器运行，可切回 CPU 模式
node scripts/export-video.js --cpu --workers=4
```

---

### 阶段 6：成片严格核验与发布包装

切忌导出文件刚生成就直接宣布完工！必须走完以下 4 步硬验证：

1. **`ffprobe` 校验流格式与总帧数**：
   ```powershell
   ffprobe -v error -show_format -show_streams "<成品文件名>.mp4"
   ```
   确认 `width=1920`, `height=1080`, `r_frame_rate=60/1`, `nb_frames` 与 `duration` 严丝合缝，`codec_name=aac`, `sample_rate=48000`。
2. **`volumedetect` 响度校验**：
   ```powershell
   ffmpeg -i "<成品文件名>.mp4" -af volumedetect -f null -
   ```
   实测参考标准：`mean_volume: -16.8 dB`、`max_volume: -1.2 dB`（音量饱满且留有余量未爆音）。
3. **跨分段接缝 + 核心画面实图抽检**：
   利用已知切分边界（例如 6 路切分点 `2460 帧 / 60 fps = 41.0s`），专门抽取 **`t=40.9s` 和 `t=41.1s`** 两个相邻切片末尾/开头帧，以及高密度文字/双朝同框帧，用看图工具目检，确认无黑帧、无闪烁、无标点截断、无标签覆盖，检毕删除临时 `spotcheck` 目录。
4. **封面红线逐条核验 + 产出文案**：
   - 验证封面图片真实像素宽高（`1920,1080`）、总字数（≤ 16 字）、颜色数（≤ 3 色）、视觉面积占比（≤ 30%）、无禁止装饰元素且位于边角空白区不遮挡主体。
   - 生成 `发布文案.md`（提供 3 个 ≤ 30 字不同风格标题、真实简介、`#话题` 标签，以及差异披露与实测核验台账）和 `README.md`。

---

## 五、项目标准目录树与命令速查表

### 1. 标准项目文件结构
```text
<项目目录>/
├── package.json                       # 项目脚本入口与唯一依赖 msedge-tts
├── start-player.bat                   # 一键启动本机交互播放器并打开浏览器
├── README.md                          # 工程结构、源存档、交互与导出指南
├── 发布文案.md                         # 标题（≤30字）/简介/标签/成片核验台账
├── 封面.png                           # 1920×1080 合规投稿封面
├── 成品编年史.mp4                      # 1920×1080 60fps 最终成片
├── scripts/
│   ├── build-data.js                  # 存档/Mod/地图解析与 json/浮雕 生成器
│   ├── build-narration.js             # 双轨脚本 + EdgeTTS + FFmpeg 四重混音器
│   ├── serve.js                       # 原生 Node HTTP Range 服务器（如端口 4175）
│   └── export-video.js                # 封面 / 关键帧 / GPU 6路并发 MP4 导出器
├── public/
│   ├── index.html                     # 1920×1080 Canvas 舞台 + 交互控制栏
│   ├── styles.css                     # 暗金史诗 UI 样式
│   ├── scenes.js                      # 分幕剧本定义（时长由 build-narration 自动回写）
│   ├── engine.js                      # Canvas 2D 渲染与碰撞避让引擎
│   ├── data/
│   │   ├── map-geo.json               # 郡县、拓扑弧与陆地环几何数据
│   │   ├── terrain-relief.png         # 3072×1536 暗色地形浮雕底图
│   │   └── chronicle.json             # 历史时间快照、战史、敌国与档案卡数据
│   └── audio/
│       ├── chronicle-master.m4a       # 混音后全片主音轨
│       └── manifest.json              # 时间轴与双轨字幕元数据
└── out/
    └── keyframes/                     # 12 张快速审核关键帧 PNG
```

### 2. 日常高频命令速查（PowerShell 5.1）
```powershell
# 进入工程目录后按顺序操作：
# 1) 全新项目安装唯一依赖（若 npm 被拦截用 npm.cmd）
npm.cmd install

# 2) 从 CK3 存档重建地图与历史数据包
node --max-old-space-size=4096 scripts/build-data.js

# 3) 仅更新剧本/统计数据，跳过耗时的地形图提取（快速迭代常用）
node --max-old-space-size=4096 scripts/build-data.js --chronicle-only

# 4) 合成全片旁白、混音 BGM 并自动同步 scenes.js 时长
node scripts/build-narration.js

# 5) 14秒极速渲染 12 张关键帧 + 封面用于视觉排查
node scripts/export-video.js --keyframes

# 6) 启动本机网页播放器实时预览（浏览器访问 http://127.0.0.1:4175）
node scripts/serve.js

# 7) 使用 RTX 独显 + 6路并发导出 1080p 60fps 全片 MP4
node scripts/export-video.js --workers=6
```

---

## 六、AI 快速上手提示词模板（直接复制即可开工）

为了避免 AI 一上来就瞎改代码或者漏掉需求细节，推荐按 **3 个短轮次**推进：

### 提示词 1：让 AI 先体检存档并出分析方案（第 1 轮）
```text
我要基于新的《十字军之王3》存档制作一期“史书编年史版”地图演变视频。
请先阅读已挂载的 ck3-chronicle-video Skill、AGENTS.md、完整教程与 templates/architecture-blueprints.md，
检查本机环境（Node、FFmpeg h264_nvenc、Edge），然后写/跑轻量探针分析下面路径的存档与本地化数据：
- 存档路径：<填入你的 .ck3 路径>
- 游戏本体：<填入 Steam game 路径>
- Workshop 目录：<填入 1158310 路径>
- 背景音乐目录：<填入你的音乐路径>

要求【本轮先只输出分析方案，不要开始渲染】：
1. 梳理玩家/目标家族的起止年份、历代核心君主、迁徙或立国关键节点；
2. 梳理版图扩张来源（玩家亲征 / 开边或大型战役 / 封臣自主宣战），规划好如何在文案与口播上区分而不把地图切碎；
3. 提取同期的外部世界大国变化（含东方天朝兴替与主要竞争帝国）及可展示的非军事档案事件（教义、文化、制度、疫病、宝物/传奇）；
4. 推荐 1～2 首与节点情绪匹配的 BGM 方案及切换时刻点。
```

### 提示词 2：定调确认后构建工程并跑完关键帧目检（第 2 轮）
```text
分析方案确认，按以下口吻与视觉约定立刻搭建完整独立工程（参考 docs/images/ 中的视觉标杆图）：
1. 纪年与字幕格式：整体采用史书体，屏幕字幕和 HUD 年份/数值全部用阿拉伯数字，东西方或双年号对照时直接并列且不要加括号；
2. 地图与叙事联动：不离开地图切 PPT，非军事细节放右侧档案卡；交战分幕显示敌对国轮廓与敌国名牌；世界大势展开展现全局结果即可；
3. 音频节奏：严格先跑配音再自动同步每幕时长；BGM 音量饱满但用侧链闪避护住旁白人声；
4. 请先跑完 build-data.js、build-narration.js 和 export-video.js --keyframes，再用看图工具亲自逐张检查 12 张关键帧与封面图，确认没有字卡挡图、标点避头异常或封面超字数超色问题后再汇报给我。
```

### 提示词 3：关键帧过审后启动 RTX 独显并发导出与验收（第 3 轮）
```text
关键帧检查全部通过，现在开始正式导出 1080p 60fps MP4。
注意用 RTX 独显的 h264_nvenc + 6 路并发分段渲染导出（Edge 开启 D3D11 硬件路径，片段编码加 -video_track_timescale 60000 后无损合流）。
导出完成后请实测：
1. ffprobe 验证成片分辨率、帧率、总帧数、时长与音轨参数；
2. ffmpeg volumedetect 验证全片音量；
3. 专门在分段交界处抽帧并用看图工具目检确认无错帧拼接瑕疵；
4. 生成 README.md 与 发布文案.md（含 3 条严格不超过 30 字的标题、简介、话题标签及与规则差异的如实说明）。
```

---

## 七、AI 执行防踩坑 10 条铁律

1. **禁止盲跑全片**：未运行 `--keyframes` 并亲眼读取 PNG 检查布局前，绝不启动动辄半小时的 MP4 导出。
2. **禁止让 AI 猜时长**：`public/scenes.js` 的每幕 `duration` 必须由 `build-narration.js` 测得音频后自动回写，禁止拍脑袋手写秒数。
3. **禁止用通用 GPU 参数却实际跑着 CPU 软编**：写完导出脚本后，必跑一次 `nvidia-smi` 或检查 ffmpeg 编码器是否真的走了 `h264_nvenc`，发现 GPU 占用 1%～2% 且编码器为 `libx264` 要立刻停掉重构为独显并发架构。
4. **注意 GeForce NVENC 并发限制**：NVIDIA 家用显卡通常有并发会话限制，`--workers` 设为 `4～6` 最稳妥，切忌一口气开到 12～16 路把显存和会话池打爆。
5. **注意 PowerShell 5.1 命令语法**：在 Windows 终端里严禁输出 `cmd1 && cmd2` 或 `grep` / `rm -rf`，一律使用 `;` 衔接、检查 `$LASTEXITCODE`、调用 PowerShell 原生 cmdlet（如 `Select-String`、`Remove-Item`）。
6. **大存档必开大内存**：调用 `build-data.js` 时必加 `--max-old-space-size=4096`，避免解码全地图或大存档对象时 Node 默认堆内存溢出。
7. **防中文字幕数字读音失真**：永远保留 `{ sub, tts }` 双轨结构，屏幕上用清爽的 `1173年`、`550郡`，读音轨转写为 `一一七三年`、`五百五十郡`。
8. **中文排版避头细节**：侧卡/导语换行引擎务必处理连续闭合标点（如 `。”`、`》`、`」`），防止出现孤立右引号掉在最后一行。
9. **虚拟庄园头衔去水**：统计东亚等带有庄园机制（`c_nf_*`）的帝国体量时，务必向用户和文案如实说明“实土郡数 + 庄园/非地图领地”，不能把纯数值当成地图实地郡数。
10. **成品必过边界抽帧与规则对照**：并发导出完成后，至少在**第一个切片交界点前后 ±0.1 秒**各抽 1 帧肉眼确认接缝连续，并对照 `AGENTS.md` 核对封面 16 字 / 3 色与标题 30 字上限、实事求是写出音频或评审局限说明。
