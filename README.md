<div align="center">

<img src="docs/images/01_cover.jpg" width="880" alt="CK3 编年史成品封面预览" />

<h1>CK3 Chronicle Agent Playbook</h1>

<p>
  面向 <b>AI Agent</b> 的《十字军之王3》存档编年史视频全自动生产蓝图<br />
  <sub>无需手写代码、无需剪映拉轴 · 下载后直接投喂给你的 AI，自动识别游戏资产并复刻 1080p 60fps 史诗成片</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Architecture-V3_史书双朝体-gold.svg" alt="V3 Architecture" />
  <img src="https://img.shields.io/badge/Output-1080p_60fps_MP4-success.svg" alt="1080p 60fps" />
  <img src="https://img.shields.io/badge/AI_Skill-即插即用-orange.svg" alt="AI Skill" />
</p>

<p>
  <a href="#序言">序言</a> ·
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

> [!WARNING]
> **用量提醒：本项目全流程 Token 消耗不算低，请谨慎使用（按量计费用户尤其注意控制预算）**
>
> 完整跑通一次等于让 AI 从零编写约 250 KB 代码、执行数十轮工具排查并用多模态看图复核关键帧，累计对话上下文会随轮次滚雪球放大（不同平台上下文缓存命中率与返工次数差异极大，以下为未扣缓存的经验数量级预估）：
> - **轻量纯画面极简版**（3～5 幕、无配音/无复杂 Mod 解析、少返工）：累计输入约 **80 万 ～ 250 万 Tokens**，累计输出约 **8 万 ～ 20 万 Tokens**。
> - **完整史诗投稿版**（多 Mod 汉化与年号解析 + 双轨配音混音 + 多轮关键帧精修 + GPU 并发导出排错）：累计输入约 **300 万 ～ 1,000 万+ Tokens**，累计输出约 **20 万 ～ 60 万+ Tokens**。
>
> **省额度实用建议**：① 先用 3～5 幕小工程试跑；② 阶段之间新开或压缩会话（`/compact`），别把超长历史一直拖下去；③ 严禁让 AI 直接读 `.ck3` 原文进上下文，必须由 Node 脚本提取摘要；④ 每次只让 AI 看 4～6 张核心关键帧图。

## 序言

- 这些内容，主要丢给AI即可，同时这份文件，仅仅是基于我个人的理解完成，事实上我对于这份内容也不是很满意，所以大家可以在这个基础上进一步改进，不必直接沿用该风格。群策群力，好的idea，总是诞生于人民群众，所以发挥你的想象力！

---

## 核心特性

- **AI 云盘蓝图定位，拿来即用**：本仓库不捆绑写死的个人存档或脆弱脚本，而是提供经过完整实战验证的 **Skill 工作流 + 技术架构蓝图 + 规则红线 + 视觉对标图**，下载后直接交由任意 AI Agent 按你的新存档动态生成整套工程。
- **自动探盘 + 明确回执**：AI 读完文档后会优先自动查找本机 CK3 游戏本体、Mod 与 `.ck3` 存档（教程以 Steam 为例，同时兼容非 Steam 版本），并**先输出“是否找到对应游戏文件”的清晰核对结果**，找不到再请用户补充，不靠猜。
- **主干独立推进 + 附加项默认留空按需询问**：只要游戏文件与存档对上，AI 即可直接展开存档分析与地图画面策划；**配音与背景音乐等附加设置默认留空**，单独询问用户需求——哪怕没有装任何本地语音引擎或额外 Skill，也能轻松生成简洁版地图演变视频。
- **全旧大陆数据直驱 + 档案侧卡**：直接提取游戏地形浮雕与郡县拓扑弧，支持欧亚非列强态势、东方天朝更迭、战时敌国名牌与不离开地图的右侧史书档案卡。
- **14 秒关键帧目检 + RTX 独显并发导出**：支持 `--keyframes` 14 秒快检防文字遮挡，以及 Chromium D3D11 + `h264_nvenc` 多路分段硬编码，相比单路 CPU 提速 **2 倍以上**。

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
| [`README.md`](./README.md) | 项目入口指南 | 了解整体能力、前置环境要求、自动查盘机制与 3 步快速启动词 |
| [`docs/CK3存档编年史视频全流程制作教程_人机通用版.md`](./docs/CK3存档编年史视频全流程制作教程_人机通用版.md) | **完整主教程（核心）** | 人类理解全链路原理 + AI 获取自动查盘脚本、首轮回执模板、FFmpeg 参数与防踩坑清单 |
| [`.agents/skills/ck3-chronicle-video/SKILL.md`](./.agents/skills/ck3-chronicle-video/SKILL.md) | **标准化 AI Skill** | 放进 `.agents/skills/` 或全局 `~/.gemini/config/skills/` 后自动教 AI 探测游戏资产并按 6 步工作流开工 |
| [`templates/AGENTS.example.md`](./templates/AGENTS.example.md) | **工作区规则模板** | 复制重命名为 `AGENTS.md` 放进视频目录，约束 1080p/60s/封面 16 字 3 色与交付文案 |
| [`templates/architecture-blueprints.md`](./templates/architecture-blueprints.md) | **AI 技术契约蓝图** | 给 AI 抄作业用的数据结构 Schema、轻量无声兼容契约、混音链路参数与 NVENC 并发参数表 |
| [`docs/images/`](./docs/images) | **视觉标杆与延时预览** | `3` 张成品视觉标杆图 + `1` 张动态延时预览 GIF，供多模态 AI 直接看图对齐构图、配色与字体比例 |

---

## 前置环境与 Skill 配置

### 1. 本机软件环境需要做什么（区分“必选”与“按需”）

在让 AI 动手之前，只需了解以下基础环境要求——**如果你只想先出一个简洁的地图演变视频，只需前 3 项核心环境即可**：

| 组件 | 级别 | 你需要做什么 | 快速自检命令（Windows PowerShell 5.1） |
|---|---|---|---|
| **Node.js (v22+)** | **必选** | 安装 Node.js（原生内置 `WebSocket` 与 `fetch`，**无需安装** Puppeteer / Playwright） | `node -v`<br>`npm.cmd -v` |
| **FFmpeg 完整版** | **必选** | 下载 **Full Build** 版加入系统 `PATH`（精简版缺 `h264_nvenc` 及音频滤镜） | `ffmpeg -hide_banner -encoders \| Select-String "h264_nvenc"` |
| **Microsoft Edge / Chrome** | **必选** | Windows 自带 Edge 即可，AI 通过 `--headless=new` 与 CDP 逐帧渲染 | `Test-Path "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` |
| **CK3 游戏文件与存档** | **必选** | **教程以 Steam 版目录为例**，非 Steam 版（Xbox/GOG/本地免安装版）同样可用；**AI 会先自动搜盘并汇报是否找到** | AI 自动扫描后输出报告 |
| **配音工具 / 本地 BGM** | **可选（默认留空）** | 不需要预先装本地语音克隆引擎！仅当你明确需要配音或背景音乐时，AI 才会单独询问并按需配置 `msedge-tts` 或读取你的音乐目录 | 首轮对话中单独确认 |

> **Windows 终端两个实用提醒**：
> 1. Windows PowerShell 5.1 不支持 `&&` / `||`，运行多条命令请用 `;` 衔接；
> 2. 若默认策略拦截 `npm.ps1`，在命令行改用 `npm.cmd` 或执行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。

---

### 2. 需要安装哪些 AI Skill 与规则？（重点标注）

**明确说明：无需安装任何外部 Marketplace 收费插件或额外 MCP Server；也不要求用户预先部署任何本地配音引擎或语音 Skill。**
只要你的 AI Agent 具备基本的**本地文件读写 + 终端命令执行 + 看图（Multimodal）**能力即可。建议按以下方式挂载本仓库自带的 **Skill 与规则**：

1. **挂载核心工作流 Skill（推荐）**：
   - **Antigravity 用户**：将本仓库的 [`.agents/skills/ck3-chronicle-video/SKILL.md`](./.agents/skills/ck3-chronicle-video/SKILL.md) 复制到你的项目工作区 `.agents/skills/ck3-chronicle-video/SKILL.md`（仅对当前项目生效），或放到本机全局目录 `~/.gemini/config/skills/ck3-chronicle-video/SKILL.md`（全机器通用）。
   - **Antigravity 内置辅助（无需额外安装）**：如后续想修改 Skill 结构或打包插件，可让 AI 参考内置 `agy-customizations` 与 `plugin` 说明；制作流程本身无需调用。
   - **其他 AI 工具用户**（Cursor / Claude Code / Codex 等）：直接把本仓库下载后让 AI 读取 `SKILL.md` 与 `docs/` 即可。
2. **挂载投稿与封面红线规则（如要公开投稿再配）**：
   - 若打算做完整投稿成片，可将 [`templates/AGENTS.example.md`](./templates/AGENTS.example.md) 复制到视频项目根目录并改名为 `AGENTS.md`；若只是个人快速生成一段历史演变动画，按需裁剪即可。

---

## 快速上手（投喂 AI Agent）

1. 点击 GitHub 页面右上角绿色 **`<> Code` → `Download ZIP`** 下载并解压到本地（或直接把本仓库链接发给你的 AI 助手）。
2. 打开你常用的 AI Agent，**甚至不用自己先翻文件夹找路径**，按下面 **3 轮提示词**依次投喂即可：

#### 第 1 轮：让 AI 读取文档 → 自动找齐游戏文件并汇报 → 只分析存档并单独询问附加项
```text
请先完整阅读我下载的 CK3 编年史蓝图包里的以下文档：
- .agents/skills/ck3-chronicle-video/SKILL.md
- docs/CK3存档编年史视频全流程制作教程_人机通用版.md
- templates/AGENTS.example.md
- templates/architecture-blueprints.md

读完后【请先只执行以下检查与分析，暂不要开始搭建工程或渲染】：
1. 自动探测本机电脑的制作环境（Node、FFmpeg、NVENC 独显、Edge）以及对应的游戏资产（游戏本体 game/、Mod 目录、.ck3 存档目录）；注：教程以 Steam 版为例，如果你没在默认 Steam 位置找到，请如实列出并问我是否为非 Steam 版或其他路径；
2. 明确输出一份「是否找到相关游戏文件的匹配结果表」；只要游戏本体与目标存档能对应上，请直接分析存档起止年份、核心历程与可选世界/非军事素材；
3. 对于配音、背景音乐（BGM）、是否输出封面与平台文案等附加设置，请默认留空，并在这里单独列出选项询问我的意见。
```

#### 第 2 轮：确认配置后构建工程并跑 14 秒关键帧视觉自查
```text
以上方案与我的配音/BGM 选择已确认。请严格对照 templates/architecture-blueprints.md 和 docs/images/ 里的成品风格图，搭建完整独立工程目录并运行：
1. 若我选择了无配音无 BGM 的轻量模式，则跳过配音混音直接用纯视觉时间轴；若启用配音，则严格先测语音毫秒时长再回写 scenes.js 并做好侧链闪避；
2. 先运行 export-video.js --keyframes，并用看图工具亲自逐张检查关键帧（及封面），确认无标签重叠或中文避头异常后再汇报给我。
```

#### 第 3 轮：关键帧过审后启动 GPU 并发导出与验收交付
```text
关键帧检查全部通过，请按教程第 5～6 阶段启用 Edge D3D11 + h264_nvenc + 6 路并发分段导出全片 1080p 60fps MP4（无独显则切 --cpu）。
导出完成后请实测 ffprobe 流信息，并在分段交界处抽帧目检，最后交付成片（如需要，同步整理 README.md 与 发布文案.md）。
```

---

## 制作流程总览

```mermaid
flowchart TD
    S0["准备：加载本仓库文档 / Skill / 规则模板"] --> S1["阶段 1：自动探测游戏本体/Mod/存档并输出匹配回执"]
    S1 --> S1B{"主干匹配完成，单独询问附加项"}
    S1B --> S2["阶段 2：存档分析定调 & build-data.js 提取地图拓扑与快照"]
    S2 --> S3["阶段 3：配音与 BGM 默认留空（按需合成混音或走纯画面轻量轴）"]
    S3 --> S4["阶段 4：engine.js 渲染 + 14秒 --keyframes 快速视觉体检"]
    S4 --> Q{"多模态看图自查通过？"}
    Q -- "微调镜头/避头排版" --> S4
    Q -- "通过" --> S5["阶段 5：RTX h264_nvenc + 6 路并发分段导出与无损合流"]
    S5 --> S6["阶段 6：ffprobe 校验 + 接缝抽帧复检 + 按需交付文案"]
```

更详细的参数说明、自动搜盘 PowerShell 脚本、FFmpeg 混音滤镜链与 **10 条 AI 执行防踩坑铁律**，请直接查阅：
- [完整图文制作教程（人机通用实战版）](./docs/CK3存档编年史视频全流程制作教程_人机通用版.md)
- [AI 技术契约与架构蓝图](./templates/architecture-blueprints.md)

---

## 开源协议

本项目基于 **MIT License** 开源，详见 [`LICENSE`](./LICENSE)。

> **版权与内容说明**：本仓库仅包含制作流程文档、AI Skill、通用规则模板与架构蓝图，**不包含**任何《十字军之王3》游戏本体文件、创意工坊 Mod 资源、玩家个人存档或有版权的背景音乐文件；使用者需从个人合法拥有的游戏目录与授权音乐库中读取对应素材。
