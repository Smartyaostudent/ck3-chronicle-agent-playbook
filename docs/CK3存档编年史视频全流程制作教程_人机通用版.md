# 《十字军之王3》存档编年史视频全流程制作教程（人机通用实战版）

> **文档定位**：本教程基于完整 V3 东西双天朝史诗编年史工程实战复盘整理（公开开源脱敏版），兼顾**人类制作者理解全局架构**与 **AI Agent 开箱即用快速复刻**。
>
> **参考工程实测基准**：输入真实 CK3 存档（公元 867.01.01 — 1175.04.18），零手动剪辑软件介入，全自动生成交互式网页播放器 + `1920×1080` / `60 fps` / `246.00 秒`（`14,760` 帧）成片 MP4（`855.43 MB`）+ `1920×1080` 合规封面图 + 平台发布文案。

> [!WARNING]
> **Token 消耗预估与谨慎使用提醒**
>
> 本项目本质上是由 AI 从零编写约 **250 KB** 数据/音频/Canvas/并发导出工程代码，并经历 30～80+ 轮工具调用与多模态看图自查，**总体 Token 消耗不算低，请结合自身账号额度或 API 预算谨慎开启。**
>
> | 制作规格 | 累计输入 Tokens（未扣缓存粗估） | 累计输出 Tokens（粗估） | 适用人群 |
> |---|---|---|---|
> | **轻量纯画面极简版**（3～5 幕、无配音/无复杂 Mod 解析、少返工） | 约 **80 万 ～ 250 万** | 约 **8 万 ～ 20 万** | 先试跑流程、控制额度用户 |
> | **完整史诗投稿版**（全旧大陆多 Mod、双轨配音混音、20 幕精修与排错） | 约 **300 万 ～ 1,000 万+** | 约 **20 万 ～ 60 万+** | 追求高质量投稿成片用户 |
>
> *注：以上为按多轮工具调用与代码体积推算的数量级参考；实际扣费受提示词缓存（Prompt Caching）命中率、模型定价及改稿次数影响很大。*
>
> **省流（降本）建议**：① 严禁让 AI 直接读取 `.ck3` 存档原文本，务必用脚本汇总；② 先用 3～5 幕轻量无声版跑通模板，再决定是否加配音与精修；③ 尽量在“分析定调 → 搭建验证 → 导出交付”大阶段之间主动新建会话或执行 `/compact` 压缩上下文；④ 关键帧目检每轮精选 4～6 张重点图即可，避免一次性全量灌入高分辨率 PNG。

---

## 目录

1. [全流程总览：我们到底在造一条什么管线？](#一全流程总览我们到底在造一条什么管线)
2. [制作环境清单与安装校验（区分必选与可选）](#二制作环境清单与安装校验区分必选与可选)
3. [AI Agent 能力、Skill / 规则配置与自动查盘回执机制](#三ai-agent-能力skill--规则配置与自动查盘回执机制)
4. [六阶段实战流程详解（从解析存档到 RTX 并发出片）](#四六阶段实战流程详解从解析存档到-rtx-并发出片)
5. [项目标准目录树与命令速查表](#五项目标准目录树与命令速查表)
6. [AI 快速上手提示词模板（直接复制即可开工）](#六ai-快速上手提示词模板直接复制即可开工)
7. [AI 执行防踩坑 10 条铁律](#七ai-执行防踩坑-10-条铁律)

---

## 一、全流程总览：我们到底在造一条什么管线？

与传统“手操录屏 + 剪映手动拉关键帧 + 逐句手写字幕”不同，本工作流的核心思想是 **“存档数据直驱 + 无状态渲染 + 无头浏览器并发导出 + GPU 硬编码合流”**。配音与背景音乐则作为**可选增强模块（默认留空，按需开启）**。

这样做有四大好处：
1. **对普通用户极其友好**：拿到文档后 AI 先自动帮你在电脑里找游戏本体、Mod 与存档并汇报匹配结果；只想要简洁版地图演变视频时，不用额外部署任何配音引擎或语音 Skill 也能直接出片。
2. **绝对零录屏穿帮**：全片画面由 HTML5 Canvas 从游戏原始 `provinces.png`、地形浮雕与存档快照实时绘制，支持任意机位推拉、全旧大陆视角切换、战时敌国高亮与右侧档案卡片弹窗，像素级锐利。
3. **开启配音时音画天然 100% 同步**：先合成全片配音测得每句精确毫秒数，再自动把精确时长回写给前端剧本 `scenes.js`，彻底消除配音抢拍或画面留白过多。
4. **修改成本极低**：先花 14 秒输出 12 张关键帧 PNG 目检排版，确认无误后再启动 RTX 独显并发导出全片 MP4。

```mermaid
flowchart TD
    S0["阶段 0：用户把文档/Skill 丢给 AI"] --> S0B["自动查盘回执：探测本体/Mod/存档（以 Steam 为例并兼容非 Steam）"]
    S0B --> S1["阶段 1：输出文件匹配结果 + 存档画面分析；配音/BGM 默认留空单独询问"]
    S1 --> S2["阶段 2：build-data.js 提取全地图拓扑、地形浮雕与编年快照"]
    S2 --> S3["阶段 3：按用户确认结果生成双轨配音混音（可选，默认可跳过走纯画面时间轴）"]
    S3 --> S4["阶段 4：engine.js 渲染与 export-video.js --keyframes（14秒快检12张关键帧）"]
    S4 --> Q{"视觉目检通过？无字卡重叠、避头标点、敌国标签遮挡"}
    Q -- "发现瑕疵：微调坐标/排版" --> S4
    Q -- "全部通过" --> S5["阶段 5：export-video.js --workers=6 启动 RTX 独显并发分段编码与无缝合流"]
    S5 --> S6["阶段 6：ffprobe 校验 + 接缝抽帧复查 + 按需封面/文案交付"]
```

---

## 二、制作环境清单与安装校验（区分必选与可选）

### 1. 硬件参考配置
本流程可在普通电脑上降级用 CPU 导出，但若要高效出片（`60 fps` `1080p` 4 分钟全片从 ~70 分钟压缩到 ~30 分钟），强烈建议使用带 NVIDIA 独显与较大内存的机器：
- **CPU & 内存**：多核 CPU + **建议 16 GB 以上内存**（实测参考机为 32 逻辑线程、`31.3 GB` 内存；解析大型 CK3 存档和 `9216×4608` 省份图时 Node 需要分配 `--max-old-space-size=4096`）。
- **显卡**：NVIDIA GeForce 独显（实测参考为 RTX 5060 Laptop 8GB 显存 + 核显双显卡笔记本；无独显时可通过 `--cpu` 走 `libx264` 软编码）。
  - **关键提醒**：Windows 双显卡笔记本默认会把后台无头浏览器调度到集显/CPU 软光栅化，且若编码器默认写 `libx264` 会完全不用独显。必须在浏览器启动参数和 FFmpeg 参数里显式启用 D3D11 与 `h264_nvenc`。

### 2. 基础运行环境（逐项排查与校验）

| 组件 | 级别 | 推荐版本 / 用途说明 | 快速检验命令（PowerShell） |
|---|---|---|---|
| **Node.js** | **必选** | **v22+ 均可用**（实测 `v26.15.0`）：解析 `.ck3`、跑本地静态服务器、原生 `WebSocket` 与 `fetch` 驱动 Edge CDP | `node -v` |
| **FFmpeg（Full 版）** | **必选** | **必须完整构建版**（实测 `9.1-full_build` by `gyan.dev`）：GIF/MP4 编码、分段无损拼接及音频混音滤镜 | `ffmpeg -version; ffprobe -version` |
| **Microsoft Edge** | **必选** | Windows 自带现代版即可：`--headless=new` + Canvas 2D 渲染每一帧 | `Test-Path "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` |
| **CK3 游戏与存档** | **必选** | 提取汉化词条、`provinces.png` 底图与存档；**后文以 Steam 版为例，也支持非 Steam 路径** | 见下节「自动探测脚本」 |
| **配音依赖（`msedge-tts` / 本地引擎）** | **可选（默认留空）** | 只有用户明确需要配音时才安装 `msedge-tts`（`^2.1.1`）或接用户本地语音工具；**只想简单做纯画面视频无需安装任何配音组件** | 询问用户后再决定是否 `npm.cmd install` |
| **背景音乐（`<BGM_DIR>`）** | **可选（默认留空）** | 只有用户明确要求配乐并指定目录时才混入；默认留空不强制要求准备音乐库 | 询问用户后再决定 |

#### 必做环境校验命令（在 Windows PowerShell 5.1 中逐条验证）

> **注意 Windows PowerShell 5.1 两大常见报错坑**：
> 1. **不要用 `&&` 或 `||`**：PowerShell 5.1 不支持 POSIX 链式语法，必须改用分号 `;` 并配合 `$LASTEXITCODE` 判断。
> 2. **`npm.ps1` 执行策略拦截**：如果执行 `npm -v` 报错 `running scripts is disabled on this system`，有两种解法：临时直接调用 **`npm.cmd`**，或者运行一次 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。

```powershell
# 1. 验证 Node.js 与 npm
node -v
npm.cmd -v

# 2. 验证 FFmpeg 是否支持 NVIDIA h264_nvenc（若选配音/BGM 同时检查音频滤镜）
ffmpeg -hide_banner -encoders | Select-String "h264_nvenc|libx264"
ffmpeg -hide_banner -filters | Select-String "loudnorm|sidechaincompress|acrossfade|alimiter"

# 3. 实地空跑 0.1 秒测试 RTX 独显 NVENC 是否真能工作（必须返回 NVENC_EXIT=0）
ffmpeg -hide_banner -loglevel error -f lavfi -i color=c=black:s=1920x1080:d=0.1 -c:v h264_nvenc -preset p5 -rc vbr -cq 19 -pix_fmt yuv420p -f null -; Write-Output "NVENC_EXIT=$LASTEXITCODE"
```

#### 为何不需要装 Puppeteer / Playwright？
现代 Node.js（v22+）已经原生内置全局 `WebSocket` 与 `fetch`。只需几十行代码通过 Edge 的 `--remote-debugging-port=0` 连上页面 DevTools WebSocket 发送 `Runtime.evaluate`，就能零依赖完成 `window.renderAtTime()` 抽帧，省去数百 MB 浏览器二进制下载与版本冲突问题。

### 3. 本地游戏文件自动探测协议（以 Steam 版为例，兼容非 Steam）

**强制约定**：当 AI Agent 读完本教程后，**不得直接把 `<CK3_GAME_DIR>` 甩给用户自己填**，而应当主动运行探测命令查找本机能对应起来的相关游戏文件：

```powershell
# 1. 探测文档目录下的存档与本地 Mod（Steam / Xbox / GOG 等通用文档目录）
$doc = [Environment]::GetFolderPath('MyDocuments')
$ck3User = Join-Path $doc 'Paradox Interactive\Crusader Kings III'
Get-ChildItem (Join-Path $ck3User 'save games') -Filter '*.ck3' -ErrorAction SilentlyContinue |
  Sort-Object LastWriteTime -Descending | Select-Object Name, LastWriteTime, FullName
Get-ChildItem (Join-Path $ck3User 'mod') -Filter '*.mod' -ErrorAction SilentlyContinue | Select-Object Name

# 2. 探测游戏本体与工坊 Mod（注意：此处以 Steam 版为例，非 Steam 版需视平台或由用户指定目录）
$steam = (Get-ItemProperty 'HKCU:\Software\Valve\Steam' -ErrorAction SilentlyContinue).SteamPath
if ($steam) {
  $vdf = Join-Path $steam 'steamapps\libraryfolders.vdf'
  if (Test-Path $vdf) {
    $libs = [regex]::Matches((Get-Content $vdf -Raw), '"path"\s+"([^"]+)"') | ForEach-Object { $_.Groups[1].Value -replace '\\\\','\' }
    foreach ($lib in $libs) {
      $gameDir = Join-Path $lib 'steamapps\common\Crusader Kings III\game'
      $wsDir   = Join-Path $lib 'steamapps\workshop\content\1158310'
      if (Test-Path $gameDir) { Write-Output "FOUND_GAME=$gameDir" }
      if (Test-Path $wsDir)   { Write-Output "FOUND_WORKSHOP=$wsDir" }
    }
  }
}
```

- **关于非 Steam 版本的说明**：以上脚本以最常见的 **Steam 版 CK3**（注册表 + `libraryfolders.vdf` + `workshop\content\1158310`）作为查找示例。如果用户使用的是 **Xbox Game Pass、GOG、Epic 或绿色免安装硬盘版**，Steam 路径会显示“未找到”；此时 AI 必须在首轮回复中清晰注明“按 Steam 默认结构未找到”，并请用户补一句本地 `Crusader Kings III\game` 路径即可，不影响后续任何流程。
- **如果游戏本体与存档都不止一个**：列出扫描到的目录和最近 `.ck3` 存档列表（按时间倒序），让用户确认要制作哪一个存档。

---

## 三、AI Agent 能力、Skill / 规则配置与自动查盘回执机制

很多人上手时会问：“做这种复杂视频工程，是不是要先去应用市场装一大堆插件或语音 Skill？”

**明确答案：完全不需要安装任何外部付费插件或特殊 MCP Server；也绝不强制用户部署本地语音引擎或额外 Skill！**
如果某个用户只想要一个**“纯粹展示版图扩张 + 文字/时间轴”的轻量视频**，只要电脑有 Node、FFmpeg、Edge 和游戏文件，AI 就能直接做成；只有当用户想要投稿级配音、复杂克隆音色或自定义规则时，才按需叠加对应模块。

### 1. AI Agent 所需的核心基础能力（4 项）
1. **文件读写与局部编辑能力**：用于编写与迭代 JS 解析、渲染及导出脚本。
2. **本地终端执行与后台任务追踪**：用于自动搜盘、执行 Node 数据构建、启动多路导出并接收完成通知。
3. **多模态直接看图能力（关键！）**：AI 直接读取关键帧 PNG 与封面 PNG（可对照本仓库 `docs/images/` 标杆图），抓字卡重叠、避头标点孤立与标签遮挡。
4. **大存档流式解析思维**：通过 Node 分块解析 `.ck3`，不把几十 MB 的纯文本存档硬塞进上下文窗口。

### 2. Skill 与插件清单排查（要装什么？什么不用装？）

| 类别 | 名称 | 是否需要安装 | 用途与说明 |
|---|---|---|---|
| **外部 Marketplace 插件** | Figma / Canva / Notion / 第三方视频插件等 | **不需要** | 地图、浮雕、文字、档案侧卡与封面均由脚本与 Canvas 原生合成。 |
| **本地配音引擎 / 声音 Skill** | 参考音色克隆、外部 TTS MCP 等 | **不需要默认安装** | 配音与 BGM 默认留空；用户明确要求后才按需选用轻量 `msedge-tts` 或用户自备方案。 |
| **Antigravity 内置 Skill** | `agy-customizations` / `plugin` | **内置无需安装，按需阅读** | 仅当你想修改 Skill 发现路径或打包分发插件时参考。 |
| **Antigravity 其他内置 Skill** | `browser` / `image-generator` | **本流程不需要** | 导出渲染用脚本直连 Edge CDP（可控帧同步），封面直接截 Canvas 原图，不用 AI 幻觉生图。 |
| **本地项目规则（按需配置）** | `AGENTS.md` | **建议投稿用户配置（见 `templates/AGENTS.example.md`）** | 约束 1080p/60s、封面 16 字 3 色与发布文案；纯个人演示也可省略。 |
| **本项目附带 Skill（推荐挂载）** | `ck3-chronicle-video` | **仓库已自带，放入目录即可用** | 位于 `.agents/skills/ck3-chronicle-video/SKILL.md`，挂载后 AI 会自动按标准 6 步（含自动查盘回执 + 单独询问附加项）执行。 |

### 3. AI 读完文档后的「首轮标准输出回执模板」（非常重要！）

当用户把教程或仓库直接丢给 AI Agent 后，AI 在读取完文档与运行完探测脚本后，**首轮必须按如下结构清晰向用户交底**：

```markdown
### 一、本机游戏文件与运行环境探测结果
> 注：以下自动查找以 Steam 版结构为例；若你使用的是非 Steam 版（如 Xbox / GOG / 自定义磁盘目录），请直接告诉我对应的 `game/` 文件夹路径。

| 检查项目 | 状态 | 识别到的路径 / 说明 |
|---|---|---|
| 运行环境（Node / FFmpeg / NVENC / Edge） | 已就绪 / 缺某项 | `Node v...`、`FFmpeg (h264_nvenc OK)`、`msedge.exe OK` |
| CK3 游戏本体 (`game/`) | 已找到 / 未找到 | `<匹配到的 game/ 路径，或说明未找到请补充>` |
| Mod 目录 (`workshop/1158310` 或本地 `mod/`) | 已找到 / 未找到 / 未启用 | `<匹配到的 Mod 路径，或注明若玩原版无需 Mod>` |
| 目标存档 (`.ck3`) | 已找到 N 个 / 未找到 | `<列出最近修改的 1~3 个 .ck3 存档文件名供确认>` |

### 二、存档历史与画面主线分析（可直接推进）
- 只要上述「游戏本体 + 存档」已确认，我就可以直接开始解析历代君主、疆域扩张阶段（亲征/开边/封臣宣战）、敌对国与外部大势。

### 三、附加功能设置（默认留空，请单独确认是否需要）
考虑到不同用户的环境（并非人人都会装语音插件或备好音乐库，有些只需生成简洁版视频），以下附加项**默认全部留空**，请告诉我你的选择：
1. **配音设置**（默认：无配音纯画面）：需要「无配音极简版」、「轻量免费 EdgeTTS 旁白（只需 `msedge-tts`）」还是「你有指定本地音色/配音工具」？
2. **背景音乐 BGM**（默认：无音乐）：保持「纯静音画面」，还是由你指定本地音乐文件夹/具体曲目？
3. **额外交付物**（默认：仅输出 MP4 / 网页预览）：是否顺带按规范制作 `1920×1080` 投稿封面 PNG 与 `发布文案.md`？
```

---

## 四、六阶段实战流程详解（从解析存档到 RTX 并发出片）

以下以真实实战打磨出的 V3 全旧大陆双天朝编年史管线为例（具体技术契约代码模板同步整理在 `templates/architecture-blueprints.md`），拆解每一步的设计逻辑与关键取舍。

### 阶段 1：文件定位回执、存档分析与附加项定调（磨刀不误砍柴工）

接到文档与任务后，**先出探测回执 + 存档分析方案，并与用户单独确认配音/BGM 等附加项，再动代码**：

1. **先把“游戏本体 + 存档”对上号**（见上一节自动探测机制）：这一步决定了能否正确读取地图 `provinces.png` 与中文词条，**不要与配音/BGM 混为一谈**。只要底图和存档能对上，画面与史实时间线分析就能立刻展开。
2. **解决“版图混为一谈”的问题**：
   - CK3 玩家帝国中后期大量领土其实来自**开边工程（Grand Campaign）**或**强势封臣自主对外宣战**，并非君主本人打下。
   - **最佳处理**：地图疆域颜色保持国境统一完整（不切碎成五花八门的小块），改为在**底部导语、箭标标签（及可选口播）**上精准点出扩张属性（如“某年第6次开边北伐”、“总督自主破神罗夺汉堡”）。
3. **解决“只看玩家、不见天下”的问题**：
   - 将裁剪框从局部战区扩大至**全旧大陆**（`provinces.png` 整图 `9216×4608` 按 3 倍整数缩放为 `3072×1536` 网格，覆盖欧亚非全境 `3,534` 个地图伯爵领），并加入动态疆域查询器，同步抽出东方天朝、神圣罗马帝国、波斯、阿拉伯、拜占庭、高丽、日本、室利佛逝等关键势力版图。
   - **特别注意 Mod 虚拟庄园头衔**：含天朝/庄园机制 Mod 的存档中，`h_china`（如大冀 `617` 领地 = `590` 实土 + `27` 个 `c_nf_*` 庄园）、`e_japan`（`61` 实土 + `25` 庄园）、`e_goryeo`（`108` 实土 + `1` 庄园）存在非地图多边形虚拟头衔，统计时务必核实区分。
4. **解决“离开地图跳 PPT 很出戏”的问题**：
   - 提取存档及 Mod 中的非军事档案数据——例如教改教义原话、文化 7 项传统、科举殿试三甲记录、内阁六部改制、黑死病/天花等大疫、玩家宝物与神话传奇——全部封装成**悬浮在地图右侧的「历史档案卡」**，画面始终保留地图行军推演，不切黑屏、不换界面。
5. **史书体文本与纪年格式统一**：
   - 确立统一规范：**阿拉伯数字**展示年份与数据，**东西年号并列且不加括号**（例如 `公元867年，唐咸通8年`、`公元1173年，大明中统44年、大冀永兴6年`）。

---

### 阶段 2：构建静态地理与编年数据库（`scripts/build-data.js`）

`build-data.js` 分 6 步运行，必须带足内存参数执行：
```powershell
node --max-old-space-size=4096 scripts/build-data.js
```

核心处理流水线：
- **`[1/6]` 多源汉化合并**：先读取游戏本体 `localization\simp_chinese`（titles、culture、religion、dynasties、dlc\tgp、nicknames、historical_characters），再按优先级覆盖读取相关 Mod 的 `simp_chinese` 词典，执行 **3 轮嵌套变量展开**（`$KEY$`）并用 `cleanCk3Markup()` 清除 CK3 富文本控制符（如 `\x15ONCLICK:...` / `TOOLTIP:...`）。
- **`[2/6]` 解码地图像素栅格**：读取 `9216×4608` 的 `provinces.png` RGB 色值与 `definition.csv` 省份 ID 映射，经 `SCALE = 3` 降采样为精确整数倍 `3072×1536` 网格，确保渲染既快又保留细腻海岸线与国界。
- **`[3/6]` 流式解析 `.ck3` 存档**：边读取 ZIP/gamestate 边抽取历代头衔持有变更历史、战争与战役列表、宗教信条、文化传统、宝物清单、人物记忆与称号。
- **`[4/6]` & `[5/6]` 拓扑共享弧与地形浮雕提取**：把数千个县边界拆成去重拓扑弧与陆地外环（参考工程共提取 `3,534` 郡、`17,218` 条弧、`996` 个陆地环），同时烘焙高对比度深色浮雕底图 `public/data/terrain-relief.png`（`3072×1536`）。这样前端无需逐像素重算地形阴影，帧渲染速度大幅提升。
- **`[6/6]` 生成轻量 JSON 数据库**：导出 `public/data/map-geo.json` 与 `public/data/chronicle.json`（含时间轴疆域快照、战役标点、各分幕敌对国家郡县集合与非军事档案卡条目）。

---

### 阶段 3：按需音频管线（轻量无声直出 vs 双轨配音 BGM 混音）

本阶段**完全取决于用户在阶段 1 单独询问时的选择**：

#### 分支 A：用户保持默认留空（只要简洁纯画面/无配音无 BGM 视频）
- 无需运行 `build-narration.js`，无需安装 `msedge-tts`，也无需找任何本地音乐文件。
- 直接在 `public/scenes.js` 按节奏为每幕设定展示时长（例如每幕 `6~10s`，保留底部史书字幕框同步推进），`export-video.js` 检测到不存在 `chronicle-master.m4a` 时会自动导出干净的无声 60fps MP4。

#### 分支 B：用户明确选定配音与 BGM（完整投稿级音画同步版）
```powershell
node scripts/build-narration.js
```
1. **`{ sub, tts }` 双轨字幕口播分离设计**：
   - CK3 史书体文本里有大量年份与数量词（如 `867`、`1175`、`550郡`、`17岁`）。如果直接把 `公元867至1175年` 丢给 TTS，语音引擎很容易念成数字串“八百六十七”而非史书习惯读法。
   - **解法**：同一句拆成两字段——`sub` 用来渲染字幕（`公元867至1175年，基甸氏自东非2郡流亡万里，终立波兰大明550郡。`），`tts` 用来发音（`公元八六七至一一七五年，基甸氏自东非两郡流亡万里，终立波兰大明五百五十郡。`）。
   - 若采用轻量 EdgeTTS，参考可用 `zh-CN-YunjianNeural`（`rate: '+22%'`, `pitch: '-3Hz'`）；若用户有自备配音工具则接入对应输出。
2. **Audio-First 自动时间轴对齐**：
   - 对每句合成的音频调用 `ffprobe` 获取精确长度，累加句间呼吸停顿与每幕句尾缓冲 `padTail`（并取不低于 `minDur` 的最大值），随后脚本**自动正则回写 `public/scenes.js` 中各幕的 `duration`** 并生成 `public/audio/manifest.json`。音画天然严丝合缝。
3. **FFmpeg 四重奏混音链（实测响度参考 `mean_volume: -16.8 dB`, `max_volume: -1.2 dB`）**：
   - **分段叙事换乐**：Part 1（前期开拓）播放第一首 BGM；到重大改制/转折分幕用 `acrossfade=d=3.5:c1=tri:c2=tri` 平滑交叉过渡到第二首宏大主题曲。两段 BGM 均先做 `loudnorm=I=-17.2:TP=-2.0:LRA=10`。
   - **人声频段避让**：在 BGM 轨上挂 `equalizer=f=2600:t=q:w=1.3:g=-2.2`，略微挖空人声清晰度最敏感的中高频，给旁白留空间。
   - **温和侧链闪避（Ducking）**：`sidechaincompress=threshold=0.045:ratio=2.2:attack=35:release=380:makeup=1`，人声一出口 BGM 自动微降、话音一停稳步回升，避免“压过解说”或“BGM 小到听不见”两种极端。
   - **动态音效铺底与限幅防爆**：高潮/开战/转折节点可按需叠加钟鼓与转场声，总输出末端挂 `alimiter=limit=0.92` 并编码为 `48000 Hz` 立体声 `224 kbps` AAC（`chronicle-master.m4a`）。

---

### 阶段 4：前端交互引擎与 `--keyframes` 14 秒快检闭环

交互播放器由 `public/index.html`、`public/styles.css`、`public/scenes.js` 与核心渲染器 `public/engine.js` 构成（运行 `node scripts/serve.js` 即可在 `http://127.0.0.1:4175/` 拖动进度条实时预览）。

1. **导出友好的纯函数架构**：
   - `window.renderAtTime(tSec)` 必须做到**严格无状态（Pure/Deterministic）**：给定任意秒数 `tSec`，只根据当前时间戳重新计算插值相机、年份、版图快照、箭头进度、数字 KPI 与卡片淡入，**不依赖上一帧的任何变量累加**。
   - 这样才能在下一阶段安全把上万帧切片分给多路浏览器并发渲染，接缝处丝毫不差！
2. **必须用 `--keyframes` 跑完视觉自查闭环再出全片**：
   ```powershell
   node scripts/export-video.js --keyframes
   ```
   这套命令只用 **~14 秒**就能渲染出重点分幕关键帧 + 封面 PNG。AI Agent（或制作者本人）务必用看图工具把每张抽检图看一遍，抓出并修复常见排版问题：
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
| **帧率与总耗时** | ~3.4 fps，预计 **70 分钟+** | ~8.1 fps，实测 `14,760` 帧 **30.5 分钟（`1832.2s`）完结** |
| **回退兼容性** | 无并发选择 | 仍保留 `--workers=N`（1～8 可调）与 `--cpu` 回退模式 |

#### 实现高稳态并发导出的 4 个关键代码细节
1. **显式唤醒浏览器硬件路径**：Edge 启动参数加入 `'--ignore-gpu-blocklist'`, `'--use-gl=angle'`, `'--use-angle=d3d11'`。每个 worker 使用独立的 `os.tmpdir()` 临时用户目录与 `--remote-debugging-port=0`，互不抢锁。
2. **控制合理并发数防止 NVENC 报错**：消费级 GeForce 显卡通常对并发 NVENC 会话数有限制（一般为 8 路），默认设置 `--workers=6` 兼顾极限吞吐与高稳定性。
3. **统一视频时间基对齐（极其重要！）**：每个分段 FFmpeg 编码必须显式指定一致的 GOP、B 帧和最关键的 `-video_track_timescale 60000`（60fps 整数倍时间基），否则最后使用 `-c:v copy` 无损拼接各片段时可能出现音画轻微漂移或接缝卡顿。
4. **先切后合 + 自动清理**：全部分段编码落盘后，写入 `concat.txt` 调用 `ffmpeg -f concat -safe 0 -i concat.txt`（检测到音频时附带 `-i chronicle-master.m4a -c:a aac -b:a 224k -shortest`）用 `-c:v copy -movflags +faststart` 仅十几秒完成合流并删除临时切片。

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

### 阶段 6：成片严格核验与按需发布包装

切忌导出文件刚生成就直接宣布完工！必须走完以下硬验证：

1. **`ffprobe` 校验流格式与总帧数**：
   ```powershell
   ffprobe -v error -show_format -show_streams "<成品文件名>.mp4"
   ```
   确认 `width=1920`, `height=1080`, `r_frame_rate=60/1`, `nb_frames` 与 `duration` 严丝合缝（有音轨时同步确认 `aac` `48000` Hz）。
2. **`volumedetect` 响度校验（若含音频）**：
   ```powershell
   ffmpeg -i "<成品文件名>.mp4" -af volumedetect -f null -
   ```
   实测参考标准：`mean_volume: -16.8 dB`、`max_volume: -1.2 dB`（音量饱满且留有余量未爆音）。
3. **跨分段接缝 + 核心画面实图抽检**：
   利用已知切分边界（例如 6 路切分点 `2460 帧 / 60 fps = 41.0s`），专门抽取 **`t=40.9s` 和 `t=41.1s`** 两个相邻切片末尾/开头帧，以及高密度文字/双朝同框帧，用看图工具目检，确认无黑帧、无闪烁、无标点截断、无标签覆盖，检毕删除临时 `spotcheck` 目录。
4. **按需产出封面与文案**：若用户在阶段 1 选择生成投稿配套，则验证封面 PNG 宽高（`1920,1080`）、总字数（≤ 16 字）、颜色数（≤ 3 色）、视觉面积占比（≤ 30%）与无禁止装饰元素，并输出 `发布文案.md`（含 3 个 ≤ 30 字标题、简介与 `#话题` 标签）与 `README.md`。

---

## 五、项目标准目录树与命令速查表

### 1. 标准项目文件结构
```text
<项目目录>/
├── package.json                       # 项目脚本入口（无配音需求时可零第三方依赖）
├── start-player.bat                   # 一键启动本机交互播放器并打开浏览器
├── README.md                          # 工程结构、源存档、交互与导出指南
├── 发布文案.md                         # （按需）标题（≤30字）/简介/标签/成片核验台账
├── 封面.png                           # （按需）1920×1080 合规投稿封面
├── 成品编年史.mp4                      # 1920×1080 60fps 最终成片
├── scripts/
│   ├── build-data.js                  # 存档/Mod/地图解析与 json/浮雕 生成器
│   ├── build-narration.js             # （按需）双轨脚本 + TTS + FFmpeg 四重混音器
│   ├── serve.js                       # 原生 Node HTTP Range 服务器（如端口 4175）
│   └── export-video.js                # 封面 / 关键帧 / GPU 6路并发 MP4 导出器
├── public/
│   ├── index.html                     # 1920×1080 Canvas 舞台 + 交互控制栏
│   ├── styles.css                     # 暗金史诗 UI 样式
│   ├── scenes.js                      # 分幕剧本定义
│   ├── engine.js                      # Canvas 2D 渲染与碰撞避让引擎
│   ├── data/
│   │   ├── map-geo.json               # 郡县、拓扑弧与陆地环几何数据
│   │   ├── terrain-relief.png         # 3072×1536 暗色地形浮雕底图
│   │   └── chronicle.json             # 历史时间快照、战史、敌国与档案卡数据
│   └── audio/                         # （按需启用配音/BGM 时生成）
│       ├── chronicle-master.m4a       # 混音后全片主音轨
│       └── manifest.json              # 时间轴与双轨字幕元数据
└── out/
    └── keyframes/                     # 快速审核关键帧 PNG
```

### 2. 日常高频命令速查（PowerShell 5.1）
```powershell
# 1) （若启用 EdgeTTS 配音）安装 msedge-tts；纯无声极简版可跳过
npm.cmd install

# 2) 从 CK3 存档重建地图与历史数据包
node --max-old-space-size=4096 scripts/build-data.js

# 3) 仅更新剧本/统计数据，跳过耗时的地形图提取（快速迭代常用）
node --max-old-space-size=4096 scripts/build-data.js --chronicle-only

# 4) （仅启用配音或 BGM 时运行）合成旁白/混音并自动同步 scenes.js 时长
node scripts/build-narration.js

# 5) 14秒极速渲染关键帧（+封面）用于视觉排查
node scripts/export-video.js --keyframes

# 6) 启动本机网页播放器实时预览（浏览器访问 http://127.0.0.1:4175）
node scripts/serve.js

# 7) 使用 RTX 独显 + 6路并发导出 1080p 60fps 全片 MP4（无独显加 --cpu）
node scripts/export-video.js --workers=6
```

---

## 六、AI 快速上手提示词模板（直接复制即可开工）

为了避免 AI 一上来就瞎改代码，也不用自己提前手动翻文件夹找路径，推荐按 **3 个短轮次**推进：

### 提示词 1：让 AI 先自动查盘汇报 + 体检存档 + 单独询问附加设置（第 1 轮）
```text
请先完整阅读本教程（以及同仓库里的 SKILL.md、AGENTS.example.md 和 architecture-blueprints.md）。
读完后请先不要开始搭建完整工程或渲染，先执行以下三件事：
1. 自动检查本机环境（Node、FFmpeg、NVENC 独显、Edge）并自动查找我电脑上的《十字军之王3》游戏本体目录、Mod 目录与 .ck3 存档目录（注意：以 Steam 版为例查找即可，如果找不到请向我说明，我可能用的非 Steam 版或自定义路径）；
2. 在回复最前面清晰输出一份“是否找到能对应起来的相关游戏文件”的核对结果；只要本体和存档能对应上，请直接分析我指定（或最近）存档的历代君主、扩张归因、外部大势与非军事事件；
3. 对于配音方案、背景音乐（BGM）以及是否额外制作投稿封面和文案等附加设置，请默认留空，并单独列出来询问我的需求（我可能只是想简单先出一个视频）。
```

### 提示词 2：确认选择后构建工程并跑完关键帧目检（第 2 轮）
```text
分析方案与我的附加设置选择已确认。请按约定搭建完整独立工程：
1. 纪年与字幕格式：屏幕字幕和 HUD 年份/数值全部用阿拉伯数字，东西方或双年号对照时直接并列且不要加括号；
2. 地图与叙事联动：不离开地图切 PPT，非军事细节放右侧档案卡；交战分幕显示敌对国轮廓与敌国名牌；世界大势展现结果即可；
3. 音频模式：若我选了无配音无 BGM 极简模式，则直接用纯视觉时间轴出无声视频；若启用配音与 BGM，则严格先测语音时长再回写 scenes.js，BGM 用侧链闪避护住人声；
4. 请先跑完 build-data.js（及按需 build-narration.js）和 export-video.js --keyframes，并用看图工具亲自逐张检查关键帧，确认无字卡挡图、标点避头异常等问题后再汇报给我。
```

### 提示词 3：关键帧过审后启动 RTX 独显并发导出与验收（第 3 轮）
```text
关键帧检查全部通过，现在开始正式导出 1080p 60fps MP4。
请使用 RTX 独显的 h264_nvenc + 6 路并发分段渲染导出（Edge 开启 D3D11 硬件路径，片段编码加 -video_track_timescale 60000 后无损合流；无独显请自动切 --cpu）。
导出完成后请实测 ffprobe 参数、在分段交界处抽帧目检（若有音频请同步测 volumedetect），并按我之前的确认交付最终文件与所需文案。
```

---

## 七、AI 执行防踩坑 10 条铁律

1. **读完文档先交“找盘回执”，不要盲目直接报错或等用户手填路径**：先按 Steam 示例路径和系统文档目录自查一遍，并贴心提示非 Steam 版本的兼容方式。
2. **主干与附加项解耦，配音和 BGM 默认留空**：绝不能因为用户没装语音克隆引擎、没开相关 Skill 或没配本地音乐就卡住主线，必须把配音/BGM/封面做成单独询问的可选分支。
3. **禁止盲跑全片**：未运行 `--keyframes` 并亲眼读取 PNG 检查布局前，绝不启动动辄半小时的 MP4 导出。
4. **开启配音时禁止让 AI 猜时长**：`public/scenes.js` 的每幕 `duration` 必须由 `build-narration.js` 测得音频后自动回写，禁止拍脑袋手写秒数；无声极简模式则不受此限。
5. **禁止用通用 GPU 参数却实际跑着 CPU 软编**：写完导出脚本后，必检查 ffmpeg 编码器是否真的走了 `h264_nvenc`，发现独显闲置且编码器为 `libx264` 要立刻切换到 D3D11 + 并发 NVENC。
6. **注意 GeForce NVENC 并发限制**：NVIDIA 家用显卡通常有并发会话限制，`--workers` 设为 `4～6` 最稳妥，切忌一口气开到 12～16 路打爆会话池。
7. **注意 PowerShell 5.1 命令语法**：在 Windows 终端里严禁输出 `cmd1 && cmd2` 或 `grep` / `rm -rf`，一律使用 `;` 衔接、检查 `$LASTEXITCODE`、调用 PowerShell 原生 cmdlet（如 `Select-String`、`Remove-Item`）。
8. **大存档必开大内存 + 庄园虚拟郡去水**：调用 `build-data.js` 必加 `--max-old-space-size=4096`；统计包含 `c_nf_*` 庄园机制的国家时如实区分实土与庄园数量。
9. **防中文字幕数字读音失真 & 中文排版避头**：配音模式下保留 `{ sub, tts }` 双轨结构；渲染侧卡与导语务必处理 `。”`、`》`、`」` 等连续闭合标点防孤立掉行。
10. **成品必过边界抽帧与规则对照**：并发导出完成后，至少在**第一个切片交界点前后 ±0.1 秒**各抽 1 帧肉眼确认接缝连续，若需发布则严格核对封面 16 字 / 3 色与标题 30 字上限并如实披露音色或审校限制。
