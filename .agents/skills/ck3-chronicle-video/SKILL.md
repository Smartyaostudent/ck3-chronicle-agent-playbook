---
name: ck3-chronicle-video
description: >-
  当用户提供《十字军之王3》（CK3）.ck3 存档并要求制作地图演变编年史视频、
  全旧大陆史诗播放器或投稿成片与封面时启用此 Skill。
---

# CK3 编年史视频标准生产管线

在制作新的 CK3 编年史视频前，先读取工作区的 `AGENTS.md`（可参照 `templates/AGENTS.example.md`）与完整教程 `docs/CK3存档编年史视频全流程制作教程_人机通用版.md`，严格遵循“先分析定调 → 再建库调音 → 关键帧目检 → RTX 并发出片 → 核验交付”六步流程。

## 第一步：存档体检与编辑定调（先出方案，确认后再写代码）
1. 通过 Node 流式脚本定位用户的 `.ck3` 存档、CK3 本体与 Workshop Mod 路径，统计起止年份、关注家族历代君主、版图增长阶段、世界格局变化与非军事事件（宗教改革、文化传统、科举、疫病、宝物与传奇）。
2. 与用户确认核心叙事原则：
   - **归因区分在文案，不在底图碎片**：主势力境内直辖、开边工程与封臣扩张保持统一视觉填色，在口播与档案侧卡写清扩张来源。
   - **战时敌国显形**：交战分幕提取敌对国家版图轮廓并在地图边缘标示敌国名牌。
   - **非军事与世界史同框**：不离开地图切换 PPT，用右侧史书档案卡穿插非军事细节；同步呈现外部大国（含东亚天朝更迭）的关键节点疆域结果。
   - **纪年格式**：严格对齐用户指定的纪年格式（例如“公元867年，唐咸通8年”，屏幕采用阿拉伯数字且年号不加括号）。

## 第二步：搭建静态数据与地形底图
1. 按 `templates/architecture-blueprints.md` 编写或适配 `scripts/build-data.js`，以 `node --max-old-space-size=4096 scripts/build-data.js` 生成 `map-geo.json`、`terrain-relief.png` 与 `chronicle.json`。
2. 核实虚拟庄园头衔（如 `c_nf_*`）与地图实土郡数量的区分口径，确保统计不虚高且如实表达。

## 第三步：双轨文案、TTS 配音与 BGM 混音
1. `scripts/build-narration.js` 必须采用 `{ sub, tts }` 双轨结构：`sub` 严格使用屏幕规范数字与史书简笔；`tts` 转写为自然中文读音。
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
2. 启动并发分段导出：`node scripts/export-video.js --workers=6`（Browser 启用 `--ignore-gpu-blocklist --use-gl=angle --use-angle=d3d11`，分段编码带 `-video_track_timescale 60000` 后使用 `-c:v copy` 无损拼接合流音频）。无 NVIDIA 独显时自动提供 `--cpu` 回退模式。

## 第六步：验收与合规交付
1. 执行 `ffprobe` 核实分辨率、帧率、总帧数、总时长与音频参数；从成品 MP4 的**分段接缝前后 ±0.1 秒**与重点分幕抽帧目检。
2. 输出 `发布文案.md` 与 `README.md`，并在最终回复中附带可复制的 3 个标题（均 ≤ 30 字）、简介、话题标签与实测指标/规则差异说明。
