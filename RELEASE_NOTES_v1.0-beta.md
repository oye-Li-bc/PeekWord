# PeekWord（瞬词）v1.0.0-beta（Windows & macOS 双端公测版）

首个同时覆盖 **Windows 10/11 (x64)** 与 **macOS 14+ (Apple Silicon / Intel Universal)** 的离线指词公测版发布！  
核心体验：**屏幕任意单词（系统菜单、报错弹窗、图片、PDF、英文游戏），不用选中就能直接查。**

---

## 下载文件与 SHA-256 校验

### 1. Windows 10 / 11（64 位绿色便携版）
- **文件名**：`PeekWord-v1.0-win64-portable.zip`
- **文件大小**：`81.5 MB`（`85,472,003` 字节，解压后约 `193.4 MB`）
- **SHA-256 校验值**：
  ```text
  194e8ca6137af9a1f60429766b3d1677d7d5508a60aa7102b57e639b64988311
  ```

### 2. macOS 14+（Apple Silicon & Intel 通用 `.dmg`）
- **文件名**：`PeekWord-v1.0-macos-universal.dmg`
- **文件大小**：`39.92 MB`（`41,855,080` 字节）
- **SHA-256 校验值**：
  ```text
  df01c4081067c0ae6c46dc27908a58cb63e941035f98eb13a4920578508e9237
  ```

---

## 快速上手

- **Windows**：下载解压 `PeekWord-v1.0-win64-portable.zip`，双击 `PeekWord.exe` 静默驻留托盘；鼠标指在任意英文词上，**轻敲 `Alt`** 原地查看释义（鼠标移开自动消失，不抢窗口焦点）。
- **macOS**：打开 `PeekWord-v1.0-macos-universal.dmg` 将 `PeekWord.app` 拖入 `Applications`；首次启动按提示授予 **屏幕录制** 与 **辅助功能** 权限后，指着任意英文词 **轻敲 `⌥ Option`** 即查。

---

## 本版亮点
- **系统任意单词，不选中就能查**：不依赖剪贴板/拖蓝选字，穿透菜单、弹窗、PDF 公式旁与无边框游戏。
- **自适应小字 OCR + 长词完整显示**：Windows 端新增 12px 边缘留白与 3x 自适应重识 + 常见截断前缀恢复；双端悬浮窗均改为双行头部布局，避免长学术词/短语被挤压截断。
- **77 万+ 离线词典 + 36.6 万+ 多词短语**：内置完整 ECDICT 与词形还原，配合四大专业/日常场景包（日常短语、AI 与机器人科研、编程与软件界面、《文明6》自动激活场景包）。
- **自定义词表与历史导出**：支持导入 `.json` / `.csv` 词表，本地记录查词频次并支持导出 CSV。
- **按需语境精解（默认关闭，0 显存占用）**：支持连接本机 Ollama 或自带 OpenAI 兼容 API（仅主动点击按钮时请求）。

---

## 验证范围与已知说明
- **验证状态说明**：Windows 绿色版已在真机通过完整自检与游戏/论文场景实测；macOS 通用版已在云端 `macos-15` 完成 `arm64 + x86_64` 编译打包与离线词库 + Apple Vision OCR `--self-test` 校验，真实 Mac 上的首次权限弹窗与交互反馈欢迎测试后提 Issue。
- **未商业签名提示处理**：
  - **Windows SmartScreen**：核对上方 SHA-256 后点击「更多信息 → 仍要运行」。
  - **macOS Gatekeeper**（ad-hoc 签名）：打开 `.app` 如提示无法验证开发者，请在 **系统设置 → 隐私与安全性** 点击「仍要打开」，或在终端执行 `xattr -cr /Applications/PeekWord.app`。
- **Windows 全屏游戏建议**：游玩《文明6》等游戏时建议设为 **「无边框窗口（Borderless Windowed）」**。
