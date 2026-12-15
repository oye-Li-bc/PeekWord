<p align="center">
  <img src="images/logo.png" alt="PeekWord Logo" width="108" height="108" />
</p>

<h1 align="center">PeekWord（瞬词）</h1>

<p align="center">
  <strong>系统任意单词，不选中就能查 · 轻量、离线优先、不抢焦点的双端指词工具</strong>
</p>

<p align="center">
  <a href="https://github.com/oye-Li-bc/PeekWord/releases">
    <img src="https://img.shields.io/badge/Windows-v1.0.0--beta%20%E5%B7%B2%E5%8F%91%E5%B8%83-38BDF8?style=flat-square" alt="Windows Release" />
  </a>
  <a href="https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.1-beta">
    <img src="https://img.shields.io/badge/macOS%2014%2B-v1.0.1--beta%20%E5%B7%B2%E5%8F%91%E5%B8%83-10B981?style=flat-square" alt="macOS Release" />
  </a>
  <img src="https://img.shields.io/badge/Offline-770k%20Words%20%2B%20366k%20Phrases-10B981?style=flat-square" alt="Offline DB" />
</p>

---

玩英文游戏、看英文论文 PDF、用全英文系统或专业软件时——菜单、报错弹窗、图片文字、游戏界面根本**没法拖蓝选中**，老切翻译软件太打断，满屏双语对照又容易偷懒？

把鼠标停在屏幕**任意位置的英文词或短语**上，**不用拖蓝、不用选中**，**轻敲一下 `Alt`（Windows）/ `⌥ Option`（macOS）**，原地弹出不抢焦点的半透明释义卡；鼠标移开自动消失，整个过程保持纯英文阅读习惯，只在真正卡住时零打断兜底。

> **双端发布状态说明**：
> - **Windows 10/11（x64）**：`PeekWord-v1.0-win64-portable.zip`（`81.5 MB`）— 本机真机测试与便携打包已通过，解压即可试用。
> - **macOS 14+（Apple Silicon / Intel 通用版）**：`PeekWord-v1.0.1-macos-universal.dmg`（`40.27 MB`）— 基于原生 SwiftUI + `ScreenCaptureKit` + Apple Vision 构建，已在 Apple Silicon 真机完成 Universal（`arm64 + x86_64`）打包与实测优化：热态 OCR 平均 **33.8ms**，支持权限热生效、组合键防误触、设置窗 `⌘V` 粘贴等（见 [v1.0.1-beta 发布说明](RELEASE_NOTES_v1.0.1-beta.md)）。

## 界面实拍

| 日常网页与短语搭配还原 | AI / 具身 / RL 科研术语 | 英文游戏场景自动激活（《文明6》示例） |
| :---: | :---: | :---: |
| ![日常短语](images/preview_daily_phrase.png) | ![科研论文](images/preview_ai_paper.png) | ![文明6示例](images/preview_civ6.png) |

---

## Windows 3 步开始使用（绿色免安装）

1. 前往 **[Releases 页面](https://github.com/oye-Li-bc/PeekWord/releases)** 下载最新版 **`PeekWord-v1.0-win64-portable.zip`**（约 `81.5 MB`）。
2. 解压到任意文件夹（建议路径不含特殊字符，支持只读目录；个人配置与查词记录独立存放在 `%LOCALAPPDATA%\PeekWord\`）。
3. 双击运行 **`PeekWord.exe`**，程序会静默驻留在屏幕右下角系统托盘：
   - **默认热键**：鼠标停在英文词上，**轻敲一下 `Alt`**（长按 `Alt + Tab` 切窗、或游戏里 `Alt + 拖拽` 旋转视角均不会误触发）。
   - **托盘右键菜单**：可随时切换热键（`轻敲 Alt` / `` ` `` / `Alt+Q` / `鼠标中键轻点` / `鼠标侧键`）、开启「非游戏窗口双击取词」、开关「开机自启」、查看「最近查过的词」或创建桌面快捷方式。

## macOS 3 步开始使用（Apple Silicon / Intel Universal `.dmg`）

1. 前往 **[Releases 页面](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.1-beta)** 下载 **`PeekWord-v1.0.1-macos-universal.dmg`**（`40.27 MB`），双击打开后将 **`PeekWord.app`** 拖入 `Applications`（应用程序）。
2. **首次打开授权说明**：因未购买 Apple 付费开发者证书（为 ad-hoc 本地签名），首次打开若提示“无法验证开发者”，请到 **系统设置 → 隐私与安全性** 底部点击 **「仍要打开」**（或在终端执行一次 `xattr -cr /Applications/PeekWord.app`）。
3. 按菜单栏引导授予 **「屏幕录制（Screen Recording）」** 与 **「辅助功能（Accessibility）」** 权限后即可静默驻留顶部菜单栏：鼠标指着任意英文词，**不用选中**，**轻敲 `⌥ Option`** 原地出词。

---

## 核心特性

- **系统任意单词，不用选中就能查**：不依赖系统剪贴板或“拖蓝划词”，无论是**系统设置菜单、应用报错弹窗、不可复制的 PDF、图片文字还是无边框英文游戏**，指过去轻敲 `Alt`（macOS 为 `⌥ Option`）即查即走，且悬浮窗绝不抢前台窗口焦点。
- **77 万+ 离线词典 + 36.6 万多词短语**：内置完整 ECDICT 离线库，支持词形变化与动宾/短语还原（如指着 `figured` 自动匹配 `figure out`，指着 `granted` 自动匹配 `take for granted`）。
- **自适应小字 OCR + 长词不截断**：针对高分屏与论文极小字号优化边缘留白与自适应超分重识，配合离线词典校对，减少尾字母漏切；浮窗采用双行头部布局，长学术词与多词短语完整显示。
- **四大内置场景词包 + 自定义词库**：
  - `日常短语与习语`（口语、职场、高频地道表达）
  - `AI 与机器人科研`（RL / VLA / 具身智能 / 仿真与论文常用术语）
  - `编程与软件界面`（Git、IDE、系统与网络词汇）
  - `《文明6》机制包`（仅在运行 `CivilizationVI*.exe` 时自动激活，日常不串台；支持在设置里 1 键自动扫描导入本机正版游戏官方双语文本）
  - 支持导入自定义 `.json` / `.csv` 词表（列格式：`term, zh, note, category, aliases`）。
- **轻量查词记录与导出**：本地记录最近查过的词与频次，支持搜索和 1 键导出 UTF-8 CSV（Excel 可直接打开）。
- **按需语境精解（默认关闭，0 显存占用）**：如需结合整句看解释，可在托盘「设置」中自行配置本机 Ollama 或任意 OpenAI 兼容轻量 API（仅在点击卡片「语境精解」按钮时触发）。

---

## 安全与透明说明

- **为什么 Windows SmartScreen / macOS Gatekeeper 可能会弹出提示？**
  本测试版尚未购买商业代码签名证书。Windows 初次运行若遇到“Windows 已保护你的电脑”，可核对 SHA-256 后点 **「更多信息」→「仍要运行」**；macOS 初次打开若提示无法验证，可在 **系统设置 → 隐私与安全性** 点击 **「仍要打开」**（或执行 `xattr -cr /Applications/PeekWord.app`）。
- **文件完整性校验**：
  下载安装包后可分别在 PowerShell / macOS 终端运行以下命令核对 SHA-256 是否与 Release 页公布一致：
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\PeekWord-v1.0-win64-portable.zip -Algorithm SHA256
  ```
  ```bash
  # macOS (Terminal)
  shasum -a 256 ~/Downloads/PeekWord-v1.0.1-macos-universal.dmg
  ```
- **隐私承诺**：默认 100% 本地离线运行，**不联网、无后台遥测、不上传任何屏幕截图或个人数据**；若你自行填写了第三方 AI API Key，密钥仅明文保存在你本机的 `%LOCALAPPDATA%\PeekWord\config.json` 中。

---

## 问题反馈与建议

欢迎测试并在 **[Issues](https://github.com/oye-Li-bc/PeekWord/issues)** 提交反馈：
- 遇到特定软件/游戏取词识别不准、高分屏缩放偏移或快捷键冲突，请使用 [Bug 反馈模板](.github/ISSUE_TEMPLATE/bug_report.md)。
- 希望新增哪类专业词包或交互功能，欢迎使用 [功能建议模板](.github/ISSUE_TEMPLATE/feature_request.md)。
