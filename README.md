# 情感课程 AI 第二大脑（Emotion Second Brain v2）

把 80+ 节情感导师视频课程（含画面微信聊天截图 + 导师口播拆解）与个人实战复盘，升级为可溯源、防错图污染、兼容 Obsidian 的 **AI 第二大脑与 5 步实战回复教练**。

## 核心架构升级亮点

1. **Gemini 原生视频+音频直读入库**（`brain/video_ingestor.py`）
   - FFmpeg 自动按 3~4 分钟（带 15 秒重叠防截断）做 `1fps` 高清轻量切片，直接通过 `google-genai` Files API 上传给 `gemini-3.5-flash` 同步“看截图+听讲解”。
   - 无需本地折腾 EasyOCR + Whisper 时间轴对齐，彻底解决左右气泡区分与文字乱码问题。
   - 支持断点续传（`data/ingest_logs/`）与自动时间戳绝对偏移换算。

2. **音画对齐质检闸门（解决“导师放错截图/错位”）**
   - 每条案例强制输出 `alignment_verdict`：
     - `aligned`：音画一致的实战案例
     - `critiquing`：导师刻意展示反面教材并纠偏（黄金负例）
     - `mismatched`：放错图或剪辑错位 → **自动拦截进入 Web 质检台，绝不污染正式检索**
     - `audio_only`：纯口播心法
   - 支持在 Web「✅ 音画对齐质检台」10 秒快审通过、标为反面教材或丢弃。

3. **Obsidian 兼容的双轨知识库**（`vault/` + `data/brain.db`）
   - 三类结构化卡片同时存为人类可读 Markdown（带 YAML frontmatter 与 `[[双向链接]]`）+ JSON + SQLite（中文 n-gram FTS5 全文 + `gemini-embedding-2` 768 维语义向量混合检索）：
     - `vault/cases/`：实战案例卡（升级自你的 `case001.json`）
     - `vault/principles/`：心法原则卡（框架/心态/朋友圈/人际原理）
     - `vault/memories/`：个人对象档案与实战复盘卡

4. **5 步实战回复教练工作台**（`app/server.py` + `app/static/index.html`）
   - 支持粘贴文字或直接 **Ctrl+V / 拖拽微信聊天截图**。
   - 严格输出：`1. 诊断潜台词 → 2. 避坑 3 种错回 → 3. 3 风格自然回复 → 4. 基于第二大脑的逻辑拆解与时间戳溯源 → 5. 心态与框架成长指导`。

---

## 快速开始

### 1. 配置 Gemini API Key

复制 `.env.example` 为 `.env` 并填入你的 `GEMINI_API_KEY`：

```powershell
Copy-Item .env.example .env
# 编辑 .env，填入 GEMINI_API_KEY=...
```

> 即使暂时不填 Key，系统也能以**离线知识库检索模式**运行并体验已导入的案例和全部界面。

### 2. 导入历史项目已有案例（已完成首次导入）

```powershell
.\.venv\Scripts\python.exe scripts\import_legacy.py
```

### 3. 启动 Web 工作台

```powershell
.\.venv\Scripts\python.exe -m app.server
```

浏览器打开：`http://127.0.0.1:8765`

### 4. 解析一节或整目录课程视频

```powershell
# 先只测 FFmpeg 切片（不消耗 API）
.\.venv\Scripts\python.exe scripts\ingest_video.py "C:\EmotionAI\videos\lesson01.mp4" --dry-run

# 正式用 Gemini 原生音画解析第 1 节课
.\.venv\Scripts\python.exe scripts\ingest_video.py "C:\EmotionAI\videos\lesson01.mp4"

# 批量解析整个课程目录（自动断点续传）
.\.venv\Scripts\python.exe scripts\ingest_video.py "D:\666\火种情感《全渠道资源收集课》"
```

### 5. 命令行快速体验教练

```powershell
.\.venv\Scripts\python.exe scripts\coach_cli.py -m "你的问题都好直接 笑死了 有没有觉得你好像是背景调查" -s "初识探索"
```
