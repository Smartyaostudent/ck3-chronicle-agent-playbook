<div align="center">

<img src="docs/images/01_cover.jpg" width="880" alt="CK3 编年史成品封面预览" />

<h1>CK3 Chronicle Agent Playbook</h1>

<p>
  面向 <b>AI Agent</b> 的《十字军之王3》存档编年史视频全自动生产蓝图<br />
  <sub>无需手写代码、无需剪映拉轴 · 下载后直接投喂给你的 AI，一键复刻 1080p 60fps 史诗成片与合规封面</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Architecture-V3_史书双朝体-gold.svg" alt="V3 Architecture" />
  <img src="https://img.shields.io/badge/Output-1080p_60fps_MP4-success.svg" alt="1080p 60fps" />
  <img src="https://img.shields.io/badge/AI_Skill-即插即用-orange.svg" alt="AI Skill" />
</p>

<p>
  <a href="#核心特性">特性</a> ·
  <a href="#视觉效果预览">效果预览</a> ·
  <a href="#仓库内容与定位">文件清单</a> ·
  <a href="#前置环境与-skill-配置">环境与 Skill</a> ·
  <a href="#快速上手投喂-ai-agent">快速上手</a> ·
  <a href="#制作流程总览">工作流</a> ·
  <a href="#开源协议">开源协议</a>
</p>

</div>

---
## 序言
  这些内容，主要丢给AI即可，同时这份文件，仅仅是基于我个人的理解完成，事实上我对于这份内容也不是很满意，所以大家可以在这个基础上进一步改进，不必直接沿用该风格。群策群力，好的idea，总是诞生于人民群众，所以发挥你的想象力！
---
---

## 核心特性

- **AI 云盘蓝图定位，拿来即用**：本仓库不捆绑写死的个人存档或脆弱脚本，而是提供经过完整实战验证的 **Skill 工作流 + 技术架构蓝图 + 规则红线 + 视觉对标图**，下载后直接交由任意 AI Agent 按你的新存档动态生成整套工程。
- **全旧大陆数据直驱**：指导 AI 从游戏本体与 Workshop Mod 直接提取高清地形浮雕与郡县拓扑弧，兼顾欧亚非列强态势、东方天朝更迭、开边/封臣扩张归因与战时敌国轮廓标牌。
- **不离开地图的历史档案侧卡**：非军事内容（教改教义、文化传统、科举殿试、内阁改制、疫病、宝物与传奇）以右侧史书档案卡同框浮现，画面不断档、不切黑屏 PPT。
- **双轨字幕配音 + Audio-First 同步**：`{ sub, tts }` 分离设计，屏幕字幕统一阿拉伯数字与无括号双年号纪年，口播自动转自然中文读法；先测语音精确时长再回写分幕时间轴，彻底消灭音画错位。
- **14 秒关键帧视觉过审闭环**：支持先以 `--keyframes` 快速导出 12 张核心分幕 PNG + 封面给 AI 多模态自查，解决字卡重叠与中文连续标点避头问题后再出全片。
- **RTX 独显并发硬件加速**：提供 Chromium D3D11 + FFmpeg `h264_nvenc` 多路分段渲染 + `-c:v copy` 无损合流规范，相比单路 CPU 软编提速 **2 倍以上**（实测 4 分 06 秒 / 14,760 帧全片约 30.5 分钟出片）。
- **零外部收费插件依赖**：不要求安装第三方设计/MCP 插件，纯靠通用编程 AI Agent 自身能力即可完整跑通。

---

## 视觉效果预览

<div align="center">
  <img src="docs/images/preview_timelapse.gif" width="840" alt="867-1175 全史扩张延时预览" />
  <br />
  <sub><b>867—1175 全史扩张动态延时预览</b>（原片 0:00—3:26 15 倍速浓缩，止于 1175 年终局扩张）</sub>
</div>

<br />

多模态 AI 在复刻时，可直接读取下方参考图对标视觉风格、暗金地图质感、右侧档案卡边距与文字克制度：

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/02_dual_courts.jpg" alt="东西双朝同框与敌国标注" />
      <br />
      <sub><b>双天朝同框与战时敌国标牌</b>：公元与双年号无括号并列、红底敌国名牌与右侧历史侧卡自动避让</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/03_doctrine_card.jpg" alt="非军事档案侧卡与避头排版" />
      <br />
      <sub><b>非军事档案与中文排版标杆</b>：教义原话与科举档案不切屏展示，连续闭合标点不掉行</sub>
    </td>
  </tr>
</table>

---

## 仓库内容与定位

> 本仓库定位为 **AI Agent 复刻云盘**：人类用户只需下载（或把仓库地址发给 AI），无需手工改写底层代码。

| 文件路径 | 角色定位 | 给谁看 / 怎么用 |
|---|---|---|
| [`README.md`](./README.md) | 项目入口指南 | 了解整体能力、前置环境要求与 3 步快速启动词 |
| [`docs/CK3存档编年史视频全流程制作教程_人机通用版.md`](./docs/CK3存档编年史视频全流程制作教程_人机通用版.md) | **完整主教程（核心）** | 人类理解全链路原理 + AI 查阅详细参数、FFmpeg 混音滤镜与防踩坑清单 |
| [`.agents/skills/ck3-chronicle-video/SKILL.md`](./.agents/skills/ck3-chronicle-video/SKILL.md) | **标准化 AI Skill** | 放进 `.agents/skills/` 或全局 `~/.gemini/config/skills/` 后自动教 AI 按 6 步工作流开工 |
| [`templates/AGENTS.example.md`](./templates/AGENTS.example.md) | **工作区规则模板** | 复制重命名为 `AGENTS.md` 放进视频目录，约束 1080p/60s/封面 16 字 3 色与交付文案 |
| [`templates/architecture-blueprints.md`](./templates/architecture-blueprints.md) | **AI 技术契约蓝图** | 给 AI 抄作业用的数据结构 Schema、混音链路参数与 NVENC 并发参数表 |
| [`docs/images/`](./docs/images) | **视觉标杆与延时预览** | `3` 张成品视觉标杆图 + `1` 张动态延时预览 GIF，供多模态 AI 直接看图对齐构图、配色与字体比例 |

---

## 前置环境与 Skill 配置

### 1. 本机软件环境需要做什么（开跑前准备）

在让 AI 动手之前，只需确认工作电脑已准备好以下 **4 项基础环境**（不需要手动配置复杂的 Python 深度学习或剪辑插件）：

| 必备项 | 你需要做什么 | 快速自检命令（Windows PowerShell 5.1） |
|---|---|---|
| **Node.js (v22+)** | 安装 Node.js（高版本自带原生 `WebSocket` 与 `fetch`，AI **无需安装** 笨重的 Puppeteer / Playwright）；AI 新建工程时只需安装唯一依赖 `msedge-tts` | `node -v`<br>`npm.cmd -v` |
| **FFmpeg 完整版** | 下载并把 **Full Build** 版加入系统 `PATH`（精简版缺 `h264_nvenc`、`loudnorm` 与 `sidechaincompress` 会报错） | `ffmpeg -hide_banner -encoders \| Select-String "h264_nvenc"` |
| **Microsoft Edge / Chrome** | Windows 自带 Edge 即可，AI 会通过 `--headless=new` 与 CDP 协议控制逐帧截图并开启 D3D11 硬件路径 | `Test-Path "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` |
| **本地游戏与音乐路径** | 备好你的 Steam CK3 本体目录、Workshop Mod 目录（若有）、`.ck3` 存档路径与纯音乐 BGM 文件夹 | 让 AI 在第 1 步自动探测路径是否存在 |

> **Windows 终端两个实用提醒**：
> 1. Windows PowerShell 5.1 不支持 `&&` / `||`，运行多条命令请用 `;` 衔接；
> 2. 若默认策略拦截 `npm.ps1`，在命令行改用 `npm.cmd` 或执行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。

---

### 2. 需要安装哪些 AI Skill 与规则？（重点标注）

**明确说明：无需安装任何外部 Marketplace 收费插件或额外 MCP Server。**
只要你的 AI Agent 具备基本的**本地文件读写 + 终端命令执行 + 看图（Multimodal）**能力即可。建议按以下方式挂载本仓库自带的 **Skill 与规则**：

1. **挂载核心工作流 Skill（强烈推荐）**：
   - **Antigravity 用户**：将本仓库的 [`.agents/skills/ck3-chronicle-video/SKILL.md`](./.agents/skills/ck3-chronicle-video/SKILL.md) 复制到你的项目工作区 `.agents/skills/ck3-chronicle-video/SKILL.md`（仅对当前项目生效），或放到本机全局目录 `~/.gemini/config/skills/ck3-chronicle-video/SKILL.md`（全机器通用）。
   - **Antigravity 内置辅助（无需额外安装）**：如后续想修改 Skill 结构或打包团队插件，可让 AI 参考内置 `agy-customizations` 与 `plugin` 说明；制作流程本身无需调用。
   - **其他 AI 工具用户**（Cursor / Claude Code / Codex 等）：直接把该 `SKILL.md` 与 `docs/` 目录作为上下文文件喂给对话即可。
2. **挂载投稿与封面红线规则**：
   - 将 [`templates/AGENTS.example.md`](./templates/AGENTS.example.md) 复制到你的视频项目根目录并改名为 `AGENTS.md`，防止 AI 生成超字数、撞色或带箭头的违规封面。

---

## 快速上手（投喂 AI Agent）

1. 点击 GitHub 页面右上角绿色 **`<> Code` → `Download ZIP`** 下载并解压到本地（或直接把本仓库链接发给你的 AI 助手）。
2. 打开你常用的 AI Agent，按下面 **3 轮提示词**依次投喂即可：

#### 第 1 轮：让 AI 先体检存档并出策划方案（不动手写渲染代码）
```text
请先阅读我下载的 CK3 编年史蓝图包里的以下文件：
- .agents/skills/ck3-chronicle-video/SKILL.md
- docs/CK3存档编年史视频全流程制作教程_人机通用版.md
- templates/AGENTS.example.md

然后请检查我的电脑环境（Node、FFmpeg h264_nvenc、Edge），并分析我的存档与本地素材：
- 存档路径：<填入你的 .ck3 路径>
- CK3 本体目录：<填入 Steam game 目录>
- Workshop Mod 目录：<填入 1158310 目录，无则写无>
- 背景音乐目录：<填入你的音乐文件夹>

要求【本轮先只输出编年史分析方案，不要开始生成代码和渲染】：
1. 梳理起止年份、核心君主更替与关键历史节点；
2. 区分亲征、开边工程与封臣自主扩张，规划口播归因与外部天朝/世界列强联动；
3. 提取可作为地图右侧档案卡展示的非军事事件（教义、文化、科举、疫病、宝物等）；
4. 推荐 1～2 首契合情绪的 BGM 及切换时间点。
```

#### 第 2 轮：方案确认后自动搭建工程并跑 14 秒关键帧视觉自查
```text
分析方案确认。请严格参考 templates/architecture-blueprints.md 和 docs/images/ 里的 3 张成品风格参考图，搭建完整独立工程目录并运行：
1. 屏幕字幕与 HUD 年号全部用阿拉伯数字且不加括号，口播轨道自动转中文读法（{ sub, tts }）；
2. 严格先合成配音测出毫秒时长并自动回写 scenes.js，BGM 启用侧链闪避护住人声；
3. 先运行 export-video.js --keyframes，并用看图工具亲自逐张检查 12 张关键帧与封面，确认无标签重叠、连续标点避头或封面超字超色后再汇报给我。
```

#### 第 3 轮：关键帧过审后启动 GPU 并发导出与验收交付
```text
关键帧视觉检查通过，请按教程第 5～6 阶段启用 Edge D3D11 + h264_nvenc + 6 路并发分段导出全片 1080p 60fps MP4。
完成后请实测 ffprobe 流信息、volumedetect 音量，在分段交界处抽帧目检，并生成 README.md 与 发布文案.md（含 3 条 ≤30 字标题、简介与 #话题 标签）。
```

---

## 制作流程总览

```mermaid
flowchart TD
    S0["准备：.ck3 存档 + 本体/Mod + BGM + AGENTS.md + SKILL.md"] --> S1["阶段 1：体检存档并输出分析方案（不写死地图碎片）"]
    S1 --> S2["阶段 2：build-data.js 提取拓扑弧、地形浮雕与编年快照"]
    S2 --> S3["阶段 3：build-narration.js 双轨文案配音 + BGM 混音回写时长"]
    S3 --> S4["阶段 4：engine.js 渲染 + 14秒 --keyframes 快速视觉体检"]
    S4 --> Q{"多模态看图自查通过？"}
    Q -- "微调镜头/避头排版" --> S4
    Q -- "通过" --> S5["阶段 5：RTX h264_nvenc + 6 路并发分段导出与无损合流"]
    S5 --> S6["阶段 6：ffprobe 校验 + 接缝抽帧复检 + 发布文案交付"]
```

更详细的参数说明、FFmpeg 混音滤镜链、数据结构 Schema 与 **10 条 AI 执行防踩坑铁律**，请直接查阅：
- [完整图文制作教程（人机通用实战版）](./docs/CK3存档编年史视频全流程制作教程_人机通用版.md)
- [AI 技术契约与架构蓝图](./templates/architecture-blueprints.md)

---

## 开源协议

本项目基于 **MIT License** 开源，详见 [`LICENSE`](./LICENSE)。

> **版权与内容说明**：本仓库仅包含制作流程文档、AI Skill、通用规则模板与架构蓝图，**不包含**任何《十字军之王3》游戏本体文件、创意工坊 Mod 资源、玩家个人存档或有版权的背景音乐文件；使用者需从个人合法拥有的游戏目录与授权音乐库中读取对应素材。
