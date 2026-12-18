---
name: ck3-chronicle-video
description: >-
  当用户提供《十字军之王3》（CK3）.ck3 存档并要求制作地图演变编年史视频、
  全旧大陆史诗播放器或投稿成片与封面时启用此 Skill。
---

# CK3 编年史视频标准生产管线

在制作新的 CK3 编年史视频前，先读取工作区的 `AGENTS.md`（可参照 `templates/AGENTS.example.md`）与完整教程 `docs/CK3存档编年史视频全流程制作教程_人机通用版.md`，严格遵循“自动探测并汇报游戏资产 → 存档分析定调并单独询问配音/BGM → 建库与按需音频 → 关键帧目检 → GPU 并发出片 → 核验交付”六步流程。

## 第一步：自动探测游戏文件、输出匹配回执并单独询问附加项（先汇报与分析，暂不渲染）

1. **读完文档后立即自动探测本机游戏资产**：
   - **存档目录**：探测系统文档目录 `[Environment]::GetFolderPath('MyDocuments')\Paradox Interactive\Crusader Kings III\save games\`（若为空，检查用户是否开启了云盘目录迁移或询问路径）。
   - **游戏本体与 Mod 目录**（**以 Steam 版为例，但务必兼容非 Steam 版**）：
     - 先读取 `HKCU:\Software\Valve\Steam` 的 `SteamPath` 并解析 `steamapps\libraryfolders.vdf`，排查所有库目录下的 `steamapps\common\Crusader Kings III\game` 与创意工坊 `steamapps\workshop\content\1158310`，以及本地 `<Documents>\Paradox Interactive\Crusader Kings III\mod`。
     - 若通过 Steam 路径未找到，必须考虑用户可能运行的是 **Xbox Game Pass / GOG / 独立离线目录 / 无 Mod 原版**，直接向用户说明未定位到并请求补充实际游戏路径。
2. **首轮回复必须输出「资产匹配检查表」**：
   - 明确逐项写出检查结果，例如：
     - **游戏本体 (`game/`)**：`已找到（路径）` 或 `未找到（以 Steam 为例未探测到，如为非 Steam 版或自定义盘符请补充路径）`
     - **Mod 目录 / 本地化**：`已找到` 或 `未找到 / 本存档无需 Mod`
     - **目标存档 (`.ck3`)**：列出最近存档路径或说明未找到，请用户指定要做的那一个 `.ck3`
3. **主干与附加项分离询问原则（核心！）**：
   - **画面与存档分析可直接推进**：只要游戏本体与目标存档匹配成功，即可直接用 Node 流式脚本完成存档历史分析，**不要被附加工具阻塞**。
   - **配音与背景音乐等附加设置默认留空，必须单独列出询问用户**：因为不是所有用户都安装了本地配音引擎、相关语音 Skill 或本地音乐库，也有用户只需要先生成一个简洁干净的地图演变无声/轻量视频。必须主动单独询问：
     1. **配音方案**（默认无配音 / 轻量免费 `msedge-tts` / 使用用户自备本地配音或参考音色引擎）；
     2. **背景音乐（BGM）**（默认无 BGM / 指定本地音乐路径或仅生成纯画面）；
     3. **额外交付物**（默认出 MP4 视频，是否同步生成合规封面 PNG 与各平台 `发布文案.md`）。
4. **存档深度分析与叙事定调（与用户确认）**：
   - **归因区分在文案，不在底图碎片**：主势力境内直辖、开边工程与封臣扩张保持统一视觉填色，在字幕/口播/侧卡写清扩张来源。
   - **战时敌国显形**：交战分幕提取敌对国家版图轮廓并在地图边缘标示敌国名牌。
   - **非军事与世界史同框**：不离开地图切换 PPT，用右侧史书档案卡穿插非军事细节；同步呈现外部大国（含东亚天朝更迭）的关键节点疆域结果。
   - **纪年格式**：按用户确认格式执行（例如“公元867年，唐咸通8年”，屏幕采用阿拉伯数字且年号不加括号）。

## 第二步：搭建静态数据与地形底图
1. 按 `templates/architecture-blueprints.md` 编写或适配 `scripts/build-data.js`，以 `node --max-old-space-size=4096 scripts/build-data.js` 生成 `map-geo.json`、`terrain-relief.png` 与 `chronicle.json`。
2. 核实虚拟庄园头衔（如 `c_nf_*`）与地图实土郡数量的区分口径，确保统计不虚高且如实表达。

## 第三步：按需配音与混音（或轻量纯画面模式）
- **若用户在第一步选择“无配音且无 BGM”（轻量极简模式）**：跳过本步骤的音频合成与混音，直接按纯视觉节奏确定 `public/scenes.js` 每幕时长；导出脚本通过检查音频文件是否存在，自动生成无声高画质 MP4，无需强迫用户安装 `msedge-tts` 或部署本地语音引擎。
- **若用户需要配音和/或 BGM**：
  1. `scripts/build-narration.js` 采用 `{ sub, tts }` 双轨结构：`sub` 严格使用屏幕规范数字与史书简笔；`tts` 转写为自然中文读音。
  2. 合成每句语音并用 `ffprobe` 读取精确时长，自动计算每幕耗时与起点并回写 `public/scenes.js` 与 `public/audio/manifest.json`。
  3. 混音使用 `loudnorm`、`equalizer` 人声避让槽与温和 `sidechaincompress` 侧链闪避，混音后执行 `ffmpeg -af volumedetect` 验证响度与防削波。

## 第四步：14 秒关键帧视觉过审闭环
1. **严禁未看关键帧就直接导出全片！**
2. 必须先执行 `node scripts/export-video.js --keyframes`，使用多模态看图工具逐张检视重点关键帧与封面 PNG（可对标 `docs/images/`）：
   - 检查右上角 KPI、左侧事件列表、右侧档案卡、敌国名牌与底部字幕之间是否存在遮挡冲突。
   - 检查中文换行避头规则（连续闭合标点如 `。”` 不得拆散掉行）。
   - 检查封面是否满足 `1920×1080`、≤16 字、≤3 色、≤30% 面积、无箭头/表情包/马赛克、不挡主体。

## 第五步：GPU 并发导出全片 MP4
1. 先用 `ffmpeg` 验证 `h264_nvenc` 可用性（Windows PowerShell 5.1 下用 `;` 分隔命令并检查 `$LASTEXITCODE`，不用 `&&`）。
2. 启动并发分段导出：`node scripts/export-video.js --workers=6`（Browser 启用 `--ignore-gpu-blocklist --use-gl=angle --use-angle=d3d11`，分段编码带 `-video_track_timescale 60000` 后使用 `-c:v copy` 无损拼接合流音画）。无 NVIDIA 独显时自动提供 `--cpu` 回退模式。

## 第六步：验收与合规交付
1. 执行 `ffprobe` 核实分辨率、帧率、总帧数、总时长与流参数；从成品 MP4 的**分段接缝前后 ±0.1 秒**与重点分幕抽帧目检。
2. 按用户选定范围输出 `README.md` 与 `发布文案.md`（若包含发布文案，附 3 个 ≤ 30 字标题、简介、话题标签与实测指标/规则差异说明）。
