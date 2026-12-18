# AI 技术契约与架构蓝图（供复刻实现参考）

> 本文档提炼了经过实战验证的核心文件组织、数据结构与关键音视频参数。AI Agent 在面对全新 `.ck3` 存档时，无需死板照搬业务文案，只需对齐以下工程契约即可稳定跑通整条流水线。

---

## 1. 极简工程依赖（`package.json`）

- 若用户选择**轻量无声极简版**（仅导出地图演变 MP4）：甚至**零第三方 npm 依赖**，纯靠 Node v22+ 原生内置能力即可运行。
- 若用户选择启用免费 TTS 旁白：只需添加 **`msedge-tts`** 这 1 个外部 npm 包（无需安装 Puppeteer / Playwright）：

```json
{
  "name": "ck3-chronicle-video-project",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": {
    "build-data": "node --max-old-space-size=4096 scripts/build-data.js",
    "build-audio": "node scripts/build-narration.js",
    "serve": "node scripts/serve.js",
    "keyframes": "node scripts/export-video.js --keyframes",
    "cover": "node scripts/export-video.js --cover",
    "export": "node scripts/export-video.js --workers=6"
  },
  "dependencies": {
    "msedge-tts": "^2.1.1"
  }
}
```

---

## 2. 轻量模式（无配音 / 无 BGM）兼容契约

由于不是所有用户都部署了配音工具或音乐库，代码架构必须原生支持“先出简洁纯画面视频”：
1. **阶段 1 默认留空**：`build-narration.js` 仅在用户明确需要配音或 BGM 时生成/执行；用户选无声模式时完全跳过，不阻塞任何构建步骤。
2. **场景时长自足**：`public/scenes.js` 创建时先填入合理的纯视觉展示时长（如每幕 `6~10s`），只有运行 `build-narration.js` 时才会用语音精确秒数覆写更新。
3. **无声导出安全兼容**：`scripts/export-video.js` 在拼接音画前先判断 `const hasAudio = fs.existsSync(AUDIO_IN)`；若 `hasAudio === false`，仅保留 `-map 0:v:0 -c:v copy -movflags +faststart`，干净输出无声 60fps MP4 而不报错退出。

---

## 3. 四大核心脚本职责与数据契约

### A. `scripts/build-data.js`（解析与地理提取）
- **输入配置**：`CK3_GAME_DIR`（读取 `map_data/provinces.png`、`definition.csv`、`common/landed_titles/`、`localization/simp_chinese/`）、`MOD_DIRS`（兼容 Steam `workshop/content/1158310` 或非 Steam 本地 `mod/`）、`SAVE_PATH`。
- **关键网格换算**：原图 `9216 × 4608` 按整数缩放 `SCALE = 3` → `3072 × 1536`（避免非整数采样带来的锯齿和坐标漂移）。
- **核心处理技巧**：
  1. 支持 `zlib` / ZIP 解压 `.ck3` 存档后流式扫描 `gamestate`，避免一次性 `JSON` 化爆内存；
  2. 对 YML 本地化执行 3 轮 `$KEY$` 变量嵌套展开 + 清理 `\x15ONCLICK:...TOOLTIP:...` 富文本标记；
  3. 区分地图实土伯爵领与非地图庄园虚拟头衔（如 `c_nf_*`）；
  4. 提取共享边界拓扑弧（arcs）+ 陆地轮廓环（land rings），并离线烘焙暗色立体浮雕 PNG (`public/data/terrain-relief.png`)。
- **输出产物**：`public/data/map-geo.json`、`public/data/terrain-relief.png`、`public/data/chronicle.json`。

### B. `scripts/build-narration.js`（按需模块：双轨配音 + 混音 + 自动对齐）
- **双轨脚本结构**：每幕（Scene）由多个 `clauses` 组成，屏幕显示与 TTS 发音严格拆开：
  ```js
  {
    id: 's01_example',
    padTail: 0.50,
    minDur: 9.0,
    clauses: [
      {
        sub: '公元867年，唐咸通8年，顺祖立足东非2郡。',
        tts: '公元八六七年，唐咸通八年，顺祖立足东非两郡。'
      }
    ]
  }
  ```
- **Audio-First 回写机制**：逐句合成 WAV → `ffprobe` 测精确时长 → 累加句间停顿与 `padTail` → 自动正则更新 `public/scenes.js` 内对应幕的 `duration` → 生成 `public/audio/manifest.json`（含字幕时间戳数组）。
- **FFmpeg 四重混音关键参数（若启用配音 + BGM，实测达成 `mean_volume ≈ -16.8 dB`, `max_volume ≈ -1.2 dB`）**：
  - BGM 响度归一化：`loudnorm=I=-17.2:TP=-2.0:LRA=10`
  - 多段 BGM 平滑过渡：`acrossfade=d=3.5:c1=tri:c2=tri`
  - 人声清晰度避让槽：`equalizer=f=2600:t=q:w=1.3:g=-2.2`
  - 温和侧链闪避：`sidechaincompress=threshold=0.045:ratio=2.2:attack=35:release=380:makeup=1`
  - 末端限幅护耳：`alimiter=limit=0.92`，输出 `48000 Hz` / 立体声 / `224k` AAC (`chronicle-master.m4a`)。

### C. `public/engine.js`（无状态 Canvas 渲染引擎）
- **核心接口**：必须向全局暴露两个**严格无状态（Stateless / Pure）**入口：
  - `window.renderAtTime(tSec)`：仅由输入秒数 `tSec` 计算插值相机、年份、版图快照、箭标进度、KPI 爬坡与侧卡淡入，**严禁跨帧累加状态**（否则并发分段导出接缝会错位）。
  - `window.renderCoverFrame()`：专用于输出 `1920 × 1080` 合规封面图（遵循左上/边角空白区排版、≤ 16 字、≤ 3 色、无禁止装饰元素）。
- **三大必做排版细节**：
  1. **统一屏幕空间碰撞表 (`obsList`)**：将右侧档案卡矩形、敌国名牌、地图标签纳入 `findFreeBox()`，避免文字重叠；
  2. **中文连续标点避头 (`NO_LINE_START`)**：遇到闭合标点（如 `。”`、`》`、`」`）不换行、继续追加至当前行末，杜绝最后一行只剩一个孤立引号 `”`；
  3. **KPI 数值爬坡提速**：建议在 `clamp(prog * 2.2, 0, 1)` 区间内完成数字递增，让观众在镜头中后段能稳稳看清完整指标。

### D. `scripts/export-video.js`（Edge CDP + RTX 并发导出）
- **快速目检入口**：`--cover`（仅出封面）、`--keyframes`（约 14 秒产出核心关键帧 + 封面用于 AI 看图审校）。
- **Edge 启动参数（唤醒 D3D11 硬件光栅化 + 隔离并发环境）**：
  ```js
  [
    '--headless=new',
    '--ignore-gpu-blocklist',
    '--use-gl=angle',
    '--use-angle=d3d11',
    '--disable-gpu-sandbox',
    '--no-sandbox',
    '--remote-debugging-port=0',
    '--window-size=1920,1080',
    '--force-device-scale-factor=1',
    `--user-data-dir=${uniqueTempProfile}`,
    url
  ]
  ```
- **分段并发 GPU 编码参数**（推荐 `--workers=6`，稳居 GeForce 8 路 NVENC 会话上限之内；无独显时支持 `--cpu` 回退）：
  - 分段编码（每路单独写 `chunk_00.mp4`…）：
    ```text
    -f image2pipe -vcodec mjpeg -framerate 60 -i -
    -c:v h264_nvenc -preset p5 -tune hq -rc vbr -cq 19 -b:v 0
    -g 120 -bf 2 -pix_fmt yuv420p -video_track_timescale 60000
    ```
  - 无损合流音画（`hasAudio` 为假时自动省略音频输入）：
    ```text
    -f concat -safe 0 -i concat.txt [-i chronicle-master.m4a]
    -map 0:v:0 [-map 1:a:0 -c:a aac -b:a 224k -shortest] -c:v copy -movflags +faststart
    ```
  - **要点**：分段编码务必统一 `-g 120` 与 **`-video_track_timescale 60000`**，否则最后 `-c:v copy` 无损拼片可能出现时间戳漂移。导出完成后必须在分段交界点前后 ±0.1 秒抽帧实图检查。
