<div align="center">

<img src="images/logo.png" alt="PeekWord Logo" width="96" height="96" />

# PeekWord（瞬词）

**系统任意单词，不用选中就能查 · 轻量、100% 离线、不抢焦点的双端指词工具**

*Hover over any English word on your screen — PDFs, menus, images, or games — tap `Alt` / `⌥ Option`, and get an instant, non-activating offline card.*

<p>
  <a href="https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.1-beta">
    <img src="https://img.shields.io/badge/macOS%2014%2B-v1.0.1--beta%20Universal-10B981?style=flat-square&logo=apple&logoColor=white" alt="macOS Release" />
  </a>
  <a href="https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.0-beta">
    <img src="https://img.shields.io/badge/Windows%2010%2F11-v1.0.0--beta%20x64-38BDF8?style=flat-square&logo=windows&logoColor=white" alt="Windows Release" />
  </a>
  <img src="https://img.shields.io/badge/Offline%20DB-770k%2B%20Words%20%2B%20366k%2B%20Phrases-0EA5E9?style=flat-square" alt="Offline DB" />
  <img src="https://img.shields.io/badge/Hot%20OCR-~33.8%20ms-8B5CF6?style=flat-square" alt="OCR Speed" />
  <a href="https://github.com/oye-Li-bc/PeekWord/releases">
    <img src="https://img.shields.io/github/downloads/oye-Li-bc/PeekWord/total?style=flat-square&color=06B6D4&label=Downloads" alt="Downloads" />
  </a>
  <a href="https://github.com/oye-Li-bc/PeekWord/stargazers">
    <img src="https://img.shields.io/github/stars/oye-Li-bc/PeekWord?style=flat-square&color=F59E0B&label=Stars" alt="Stars" />
  </a>
</p>

[下载 macOS (v1.0.1-beta)](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.1-beta) · [下载 Windows (v1.0.0-beta)](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.0-beta) · [为什么选 PeekWord](#-为什么选择-peekword) · [界面实拍](#-界面实拍) · [English](#-english-summary)

<br/>

<img src="images/social_preview.png" alt="PeekWord Banner" width="100%" />

</div>

---

## 核心指标一览

| 极速离线识别 | 海量本地词库 | 零打断沉浸体验 | 100% 本地隐私 |
| :---: | :---: | :---: | :---: |
| **`~33.8 ms`** | **`77万+` / `36.6万+`** | **`0` 剪贴板占用** | **`0` 后台上传** |
| macOS 原生 `ScreenCaptureKit` + Apple Vision / Windows WinRT OCR | 完整 ECDICT 词典 + 多词短语与动宾还原 | 无需拖蓝选字，浮窗永不抢前台焦点，移开自动收起 | 纯离线查词；按需可接本机 Ollama 或自带 API |

---

## ⚡ 为什么选择 PeekWord？

看全英文论文 PDF、玩英文游戏、操作英文专业软件时——**菜单、报错弹窗、图片、视频字幕、游戏 HUD 根本无法拖蓝复制**；用传统划词翻译经常失灵，开全屏双语又让人偷懒丧失英文语感。

| 对比维度 | 传统划词 / 剪贴板翻译 | 传统截图框选翻译 | **PeekWord（瞬词）** |
| :--- | :---: | :---: | :---: |
| 系统菜单 / 报错弹窗 / 图片文字 | ❌ 无法选中 | ⚠️ 需拉框切窗 | ✅ **指哪查哪，轻敲 `Alt` / `⌥` 秒出** |
| 英文游戏内（《文明6》等） | ❌ 会误触点击 | ❌ 切出画面卡顿 | ✅ **原地浮窗不抢焦点，游戏自动识别** |
| 短语与词形搭配（如 `figured out`） | ⚠️ 常只查单词 | ⚠️ 整段翻译太杂 | ✅ **优先匹配 36.6 万+ 多词短语与词形还原** |
| 极小字号（10pt 论文 / 菜单栏） | ✅（限可选文本） | ⚠️ 易漏尾字母 | ✅ **边缘留白 + 自适应放大重识 + 词典校对** |
| 沉浸式纯英文习惯 | ⚠️ 容易偷懒依赖 | ❌ 打断心流 | ✅ **官方长句/AI 精解默认折叠，移开即收** |

---

## 📸 界面实拍

| 日常网页与短语搭配还原 | AI / 具身 / RL 科研术语 | 英文游戏场景自动激活（《文明6》示例） |
| :---: | :---: | :---: |
| ![日常短语](images/preview_daily_phrase.png) | ![科研论文](images/preview_ai_paper.png) | ![文明6示例](images/preview_civ6.png) |

---

## 🚀 3 步快速开始

### macOS 14+（Apple Silicon & Intel Universal `.dmg`）
1. 前往 **[v1.0.1-beta Release 页面](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.1-beta)** 下载 **`PeekWord-v1.0.1-macos-universal.dmg`**（`40.27 MB`），双击后将 **`PeekWord.app`** 拖入 `Applications`（应用程序）。
2. **首次打开授权**：若 Gatekeeper 提示“无法验证开发者”（ad-hoc 本地签名），到 **系统设置 → 隐私与安全性** 点击 **「仍要打开」**，或终端执行 `xattr -cr /Applications/PeekWord.app`。
3. 开启 **「辅助功能」** 与 **「屏幕录制」** 权限后**1.5 秒自动热生效（免重启）**，鼠标停在任意英文词上**轻敲 `⌥ Option`** 即可查词。

> **macOS v1.0.1-beta 实机优化亮点**：真机热态 OCR 平均 **33.8 ms**（10pt 超小字 `104.3 ms`）、彻底修复 `⌘+⌥` 等组合键与 `⌥+滚轮/拖拽` 误触、支持设置窗 `⌘V` 粘贴、点击浮窗按钮零抢焦点、完美适配多屏负坐标。详见 [v1.0.1-beta 更新日志](RELEASE_NOTES_v1.0.1-beta.md)。

### Windows 10 / 11（64 位绿色免安装）
1. 前往 **[v1.0.0-beta Release 页面](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.0-beta)** 下载 **`PeekWord-v1.0-win64-portable.zip`**（`81.5 MB`）。
2. 解压到任意目录，双击 **`PeekWord.exe`** 静默驻留右下角系统托盘。
3. 鼠标悬停任意英文词，**轻敲一下 `Alt`** 原地看释义；游玩《文明6》等游戏建议开启 **「无边框窗口（Borderless Windowed）」**。

---

## 🧠 内置词包与进阶功能

- **四大内置专业/场景词包**（叠加在 77 万+ ECDICT 与 36.6 万+ 多词短语之上）：
  - **日常短语与习语**：高频口语、写作与职场搭配（如 `take for granted`、`figure out`）。
  - **AI 与机器人科研**：RL / VLA / 具身智能 / 仿真与顶会论文常见术语（如 `covariate shift`）。
  - **编程与软件界面**：Git、IDE、系统菜单与网络高频词。
  - **《文明6》专属机制包**：仅在运行游戏时自动激活，日常阅读不串台；支持在设置里 **1 键扫描导入本机正版游戏官方双语文本**。
- **多种快捷热键**：支持 `轻敲 Alt / ⌥`（默认）、`` ` `` 反引号、`Alt/⌥ + Q`、鼠标中键轻点、鼠标侧键 1/2，并可选「非游戏窗口双击取词」。
- **自定义词表与学习记录**：支持导入 `.json` / `.csv` 专业词表（`term, zh, note, category, aliases`）；本地统计查词频次，1 键导出 UTF-8 CSV 复习。
- **按需「语境精解」（默认关闭）**：可在设置中接入本机 **Ollama** 或任意 **OpenAI 兼容 API**，仅当你主动点击卡片按钮时结合当前整句给出地道中文解释。

---

## 🔒 常见问题与安全校验

<details>
<summary><b>点击展开：Gatekeeper / SmartScreen 提示说明、SHA-256 校验与隐私路径</b></summary>

1. **为什么初次打开可能会遇到系统安全提示？**
   本项目为个人开源公测工具，尚未购买商业代码签名证书（Windows 未签名，macOS 为本地 ad-hoc 签名）。
   - **macOS**：在 **系统设置 → 隐私与安全性** 点击「仍要打开」，或执行 `xattr -cr /Applications/PeekWord.app`。
   - **Windows**：核对下方 SHA-256 后，在 SmartScreen 弹窗点击「更多信息 → 仍要运行」。

2. **安装包 SHA-256 校验值**：
   - `PeekWord-v1.0.1-macos-universal.dmg`（`40.27 MB`）：
     ```text
     27d3ac1a6f70039ba108de3de670de2e20d491983a3bf6ac4efac1789228a016
     ```
     校验命令：`shasum -a 256 ~/Downloads/PeekWord-v1.0.1-macos-universal.dmg`
   - `PeekWord-v1.0-win64-portable.zip`（`81.5 MB`）：
     ```text
     194e8ca6137af9a1f60429766b3d1677d7d5508a60aa7102b57e639b64988311
     ```
     校验命令（PowerShell）：`Get-FileHash .\PeekWord-v1.0-win64-portable.zip -Algorithm SHA256`

3. **隐私与数据存储**：
   默认 100% 本地离线运行，**无遥测、不上传屏幕截图**；个人配置与查词记录分别保存在本机：
   - macOS：`~/Library/Application Support/PeekWord/`
   - Windows：`%LOCALAPPDATA%\PeekWord\`

</details>

---

## 🇬🇧 English Summary

**PeekWord** is a lightweight, **100% offline**, **non-activating** screen-word lookup tool for **macOS 14+ (Apple Silicon & Intel)** and **Windows 10/11**.

- **No text selection needed**: Hover your cursor over any English word—even inside system menus, error dialogs, scanned PDFs, images, or borderless games—and tap `⌥ Option` (macOS) or `Alt` (Windows).
- **Ultra-fast local OCR**: Powered by `ScreenCaptureKit` + Apple Vision on macOS (**~33.8 ms** warm average, 10pt tiny-font enhancement) and WinRT OCR on Windows.
- **Rich offline dictionary**: Built-in **770k+** ECDICT entries, **366k+** lemmatized multi-word phrases, domain packs (Daily Phrases, AI/Robotics/RL, Software Dev, Civilization VI auto-context), plus optional local **Ollama** contextual explanation.
- **Download**: Get the latest binaries from **[Releases](https://github.com/oye-Li-bc/PeekWord/releases)**.

---

## 💬 反馈与支持

如果 **PeekWord** 帮你省下了切屏查词的时间，欢迎点一个右上角的 **⭐ Star** 支持一下！
遇到任何字体识别偏差、缩放问题或希望新增专业词包，欢迎随时提 **[Issue](https://github.com/oye-Li-bc/PeekWord/issues)**（附带 [Bug 反馈模板](.github/ISSUE_TEMPLATE/bug_report.md) 与 [功能建议模板](.github/ISSUE_TEMPLATE/feature_request.md)）。
