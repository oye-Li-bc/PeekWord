<p align="center">
  <img src="images/logo.png" alt="PeekWord Logo" width="108" height="108" />
</p>

<h1 align="center">PeekWord（瞬词）</h1>

<p align="center">
  <strong>轻量、离线优先、不抢焦点的 Windows 全场景指词即译工具</strong>
</p>

<p align="center">
  <a href="https://github.com/oye-Li-bc/PeekWord/releases">
    <img src="https://img.shields.io/badge/Release-v1.0.0--beta-38BDF8?style=flat-square" alt="Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-1E293B?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Offline-770k%20Words%20%2B%20366k%20Phrases-10B981?style=flat-square" alt="Offline DB" />
</p>

---

玩英文游戏、看英文论文 PDF、刷网页或用英文软件时，不想为了一两个生词频繁切屏、也不想满屏中文让人偷懒？

把鼠标停在任意英文词或短语上，**轻敲一下 `Alt`**，原地弹出不会抢焦点的半透明释义卡；鼠标移开自动消失，整个过程保持纯英文阅读习惯，只在真正卡住时零打断兜底。

## 界面实拍

| 日常网页与短语搭配还原 | AI / 具身 / RL 科研术语 | 英文游戏场景自动激活（《文明6》示例） |
| :---: | :---: | :---: |
| ![日常短语](images/preview_daily_phrase.png) | ![科研论文](images/preview_ai_paper.png) | ![文明6示例](images/preview_civ6.png) |

---

## 3 步开始使用（绿色免安装）

1. 前往 **[Releases 页面](https://github.com/oye-Li-bc/PeekWord/releases)** 下载最新版 **`PeekWord-v1.0-win64-portable.zip`**（约 81.5 MB）。
2. 解压到任意文件夹（建议路径不含特殊字符，支持只读目录；个人配置与查词记录独立存放在 `%LOCALAPPDATA%\PeekWord\`）。
3. 双击运行 **`PeekWord.exe`**，程序会静默驻留在屏幕右下角系统托盘：
   - **默认热键**：鼠标停在英文词上，**轻敲一下 `Alt`**（长按 `Alt + Tab` 切窗、或游戏里 `Alt + 拖拽` 旋转视角均不会误触发）。
   - **托盘右键菜单**：可随时切换热键（`轻敲 Alt` / `` ` `` / `Alt+Q` / `鼠标中键轻点` / `鼠标侧键`）、开启「非游戏窗口双击取词」、开关「开机自启」、查看「最近查过的词」或创建桌面快捷方式。

---

## 核心特性

- **全场景通吃、不抢焦点**：基于 Windows 原生离线 OCR（即使未安装英文语言包也可自动通过中文 OCR 识别英文）与 `WS_EX_NOACTIVATE` 置顶悬浮窗，网页、PDF、视频字幕、软件菜单、无边框游戏内都能原地指词即译。
- **77 万+ 离线词典 + 36.6 万多词短语**：内置完整 ECDICT 离线库，支持词形变化与动宾/短语还原（如指着 `figured` 自动匹配 `figure out`，指着 `granted` 自动匹配 `take for granted`）。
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

- **为什么 Windows Defender / SmartScreen 可能会弹出提示？**
  本测试版 `.exe` 为个人开发者打包，尚未购买商业代码签名证书。初次运行若遇到蓝色“Windows 已保护你的电脑”拦截，可点击 **「更多信息」→「仍要运行」**。
- **文件完整性校验（PowerShell）**：
  下载压缩包后可在 PowerShell 运行以下命令核对 SHA-256 哈希值是否与 Release 页公布一致：
  ```powershell
  Get-FileHash .\PeekWord-v1.0-win64-portable.zip -Algorithm SHA256
  ```
- **隐私承诺**：默认 100% 本地离线运行，**不联网、无后台遥测、不上传任何屏幕截图或个人数据**；若你自行填写了第三方 AI API Key，密钥仅明文保存在你本机的 `%LOCALAPPDATA%\PeekWord\config.json` 中。

---

## 问题反馈与建议

欢迎测试并在 **[Issues](https://github.com/oye-Li-bc/PeekWord/issues)** 提交反馈：
- 遇到特定软件/游戏取词识别不准、高分屏缩放偏移或快捷键冲突，请使用 [Bug 反馈模板](.github/ISSUE_TEMPLATE/bug_report.md)。
- 希望新增哪类专业词包或交互功能，欢迎使用 [功能建议模板](.github/ISSUE_TEMPLATE/feature_request.md)。
