# douyin-transcribe-lz

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10-3.12](https://img.shields.io/badge/python-3.10%20|%203.11%20|%203.12-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)]()

> 从抖音链接或本地媒体文件提取语音，使用 OpenAI Whisper 本地转录为中文文本，并整理成可读的 Markdown。
> 全程本地化运行，隐私不外传，不花一分钱。

---

## 目录

- [功能特性](#功能特性)
- [适用平台](#适用平台)
- [快速开始](#快速开始)
- [环境要求](#环境要求)
- [安装](#安装)
- [使用说明](#使用说明)
  - [抖音链接转文字](#抖音链接转文字)
  - [本地音视频转文字](#本地音视频转文字)
- [输出产物](#输出产物)
- [目录结构](#目录结构)
- [技术要点](#技术要点)
- [常见问题](#常见问题)
- [安全与隐私](#安全与隐私)
- [开源协议](#开源协议)
- [相关链接](#相关链接)

---

## 功能特性

- **双模式输入**：支持抖音短链接 / 分享口令，以及本地视频 / 音频文件。
- **本地 Whisper 转录**：使用 `medium` 模型，中文场景下准确率与 `large` 接近，速度快一倍。
- **自动整理输出**：生成带时间轴的 TXT / JSON，以及可读性更强的 Markdown。
- **环境自动配置**：一条命令完成 Python 版本检测、venv 创建、依赖安装、浏览器下载、环境验证。
- **异常自动恢复**：抖音链接捕获失败自动切换备用方案，Whisper 模型损坏自动重新下载。
- **GPU 自动加速**：检测到 CUDA 时自动使用 GPU，无显卡则回退 CPU。
- **隐私优先**：所有数据本地处理，不依赖第三方语音接口，不上传文件。

---

## 适用平台

本 Skill 已在国内主流 Agent 平台测试可用，优化支持中文环境与国内网络：

- [WorkBuddy](https://www.codebuddy.cn/)
- [Qclaw](https://qclaw.ai/)
- [OpenClaw](https://openclaw.ai/)
- [OpenCode](https://opencode.ai/)

同时也已发布到以下市场：

- [SkillHub](https://www.skillhub.cn/skills/douyin-transcribe-lz)
- [ClawHub](https://clawhub.ai/liuzheng60/douyin-transcribe-lz)

---

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/yourusername/douyin-transcribe-lz.git
cd douyin-transcribe-lz

# 2. 首次配置（仅需一次）
python scripts/setup_env.py

# 3a. 抖音链接转文字
python scripts/fetch_douyin_video.py https://v.douyin.com/xxxxx

# 3b. 本地文件转文字
python scripts/transcribe_local.py /path/to/audio.mp3
```

---

## 环境要求

| 项目 | 说明 |
|---|---|
| 操作系统 | Windows / macOS / Linux |
| Python | **3.10 – 3.12**（3.13 暂不兼容） |
| 磁盘空间 | 约 4GB（torch + Whisper medium 模型 + Chromium） |
| 网络 | 首次安装依赖和下载模型需要 |
| 可选 | NVIDIA GPU + CUDA，可显著加速转录 |

> **Windows 注意**：torch 需要 VC++ Redist，若提示 `DLL load failed: c10.dll`，请安装 [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)。

---

## 安装

### 方式一：作为 Agent Skill 安装（推荐）

在 WorkBuddy、Qclaw、OpenClaw、OpenCode 等 Agent 平台的市场中搜索 `douyin-transcribe-lz`，一键安装后由 Agent 自动调用。

skill市场
- SkillHub 市场：https://www.skillhub.cn/skills/douyin-transcribe-lz
- ClawHub 市场：https://clawhub.ai/liuzheng60/douyin-transcribe-lz



一行命令安装skill
```bash
npx skills add LiuZheng60/douyin-transcribe-lz/douyin-transcribe-lz
```



### 方式二：手动安装

```bash
python scripts/setup_env.py
```

可选参数：

```bash
python scripts/setup_env.py --force           # 强制重建环境
python scripts/setup_env.py --mirror=aliyun   # 使用阿里云镜像
python scripts/setup_env.py --mirror=pypi     # 使用官方 PyPI
python scripts/setup_env.py --mirror=tsinghua # 使用清华镜像
```

验证环境：

```bash
python scripts/verify_env.py        # 检查依赖
python scripts/verify_env.py --fix  # 检查并自动修复
python scripts/verify_env.py --json # JSON 输出（供程序调用）
```

---

## 使用说明

### 抖音链接转文字

支持以下形式的输入：

- 抖音短链接：`https://v.douyin.com/xxxxx`
- 完整分享口令：`0.23 复制打开抖音，看看【某账号】的作品 https://v.douyin.com/xxxxx`

```bash
python scripts/fetch_douyin_video.py <抖音短链接>

# 指定输出目录
python scripts/fetch_douyin_video.py https://v.douyin.com/xxxxx --output ./result
```

执行流程：

1. Playwright 打开短链接，捕获真实视频 URL；
2. 若被登录框拦截或 JS 未加载，自动回退 Douyin API 方案；
3. 下载视频到本地，文件名带时间戳；
4. Whisper 本地转录；
5. 整理文本并输出 Markdown。

### 本地音视频转文字

```bash
python scripts/transcribe_local.py /path/to/video.mp4

# 指定输出目录
python scripts/transcribe_local.py /path/to/audio.mp3 --output ./result
```

### 支持的媒体格式

**视频**：`.mp4` `.m4v` `.avi` `.mkv` `.mov` `.wmv` `.flv` `.webm` `.ts`

**音频**：`.mp3` `.wav` `.flac` `.m4a` `.ogg` `.aac` `.wma` `.opus`

---

## 输出产物

每次运行生成一组带时间戳的文件，例如 `transcript_20260618_170000.*`：

| 文件 | 说明 | 适用模式 |
|---|---|---|
| `douyin_video_{ts}.mp4` | 下载的原始视频 | 抖音链接 |
| `transcript_{ts}.txt` | Whisper 原始转录，含时间轴 | 两者 |
| `transcript_{ts}.json` | Whisper 完整结构化输出 | 两者 |
| `transcript_{ts}.md` | 整理后可读 Markdown | 两者 |

---

## 目录结构

```
douyin-transcribe-lz/
├── SKILL.md                          # Skill 元信息（Agent 使用）
├── README.md                         # 本文件
├── LICENSE                           # 开源协议
├── .env_config.json                  # 机器特定配置（setup_env.py 自动生成，勿手动编辑）
├── scripts/
│   ├── setup_env.py                  # 环境自动配置
│   ├── verify_env.py                 # 环境检测与修复
│   ├── fetch_douyin_video.py         # 抖音链接模式入口
│   ├── transcribe_local.py           # 本地文件模式入口
│   └── transcribe.py                 # 共享核心：转录 + Markdown 写入
├── references/
│   └── whisper_usage.md              # Whisper 参数详解
└── venv/                             # 隔离 Python 环境（自动生成，不提交）
```

---

## 技术要点

1. **登录墙绕过**：抖音视频 URL 在登录弹窗前已由 JS 写入 DOM，直接查询 `video.src` 即可捕获。
2. **API 备用方案**：Playwright 失败时自动回退 Douyin web aweme detail API。
3. **多格式 URL 支持**：覆盖 `/video/`、`/note/`、`/modal/`、`/share/video/`、`?modal_id=` 等。
4. **模型缓存自动修复**：检测到 `medium.pt` 不完整或加载崩溃时自动删除并重下。
5. **中文识别优化**：默认设置中文 `initial_prompt`，提升中英混合识别准确率。
6. **GPU 自动检测**：有 CUDA 时自动使用 GPU，无则 CPU 运行。
7. **零拷贝本地模式**：本地文件直接读取，不复制原文件。
8. **编码修复**：自动检测并修正 Douyin API 返回的 latin1 编码乱码。
9. **环境隔离**：所有依赖安装在项目内部 `venv/`，不污染系统 Python。
10. **进度预估**：根据媒体时长和硬件情况估算转录时间，结束后输出实际耗时与速度倍率。

---

## 常见问题

| 症状 | 原因 | 解决 |
|---|---|---|
| `DLL load failed: c10.dll` | Windows 缺少 VC++ Redist | 安装 [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| Python 3.13 报错 `ImportError: greenlet` | greenlet 与 3.13 不兼容 | 使用 Python 3.10–3.12 |
| `cannot load module more than once` | numpy >= 2 冲突 | `pip install "numpy<2" --force-reinstall` |
| Whisper SIGABRT 崩溃 | 模型缓存损坏 | 删除 `~/.cache/whisper/medium.pt` 后重试 |
| 抖音视频 URL 为空 | 需要登录或 JS 未加载 | 脚本会自动走 API 备用方案，仍失败请确认链接有效 |
| pip 安装 SSL 失败 | 镜像源偶发故障 | 切换 `--mirror=aliyun` 或 `--mirror=pypi` |
| 转录速度太慢 | 使用 CPU 运行 | 安装 CUDA 版 torch 或换用 GPU 环境 |
| 中英混合识别差 | Whisper 对混合语言较弱 | 在 `initial_prompt` 中加入领域关键词 |
| 首次配置时间长 | 需下载 torch、Whisper 模型、Chromium | 正常现象，约数分钟到十几分钟，取决于网速 |
| 磁盘空间不足 | 需要约 4GB | 清理空间后重新运行 `setup_env.py` |

---

## 安全与隐私

- 所有转录在本地完成，不调用第三方语音 API。
- 抖音视频下载后本地保存，不上传至任何服务器。
- 已通过双实验室交叉安全验证，无 P0/P1 级安全风险。
- 虚拟环境隔离，不影响系统 Python 和其他项目。

---

## 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 相关链接

- SkillHub 市场：https://www.skillhub.cn/skills/douyin-transcribe-lz
- ClawHub 市场：https://clawhub.ai/liuzheng60/douyin-transcribe-lz
- OpenAI Whisper：https://github.com/openai/whisper

---

如果你在使用过程中遇到问题，欢迎提交 Issue 或 PR。
