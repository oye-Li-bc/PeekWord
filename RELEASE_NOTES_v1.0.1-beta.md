# PeekWord（瞬词）v1.0.1-beta（macOS 真机实测优化版）

本版本针对 **macOS 14+（Apple Silicon / Intel Universal）** 完成了首次真机实测调试、OCR 极速优化与交互 Bug 修复；**Windows 用户请继续在 [`v1.0.0-beta`](https://github.com/oye-Li-bc/PeekWord/releases/tag/v1.0.0-beta) 下载 `PeekWord-v1.0-win64-portable.zip`**。

---

## 下载文件与 SHA-256 校验

### macOS 14+（Apple Silicon & Intel 通用 `.dmg`）
- **文件名**：`PeekWord-v1.0.1-macos-universal.dmg`
- **文件大小**：`40.31 MB`（`42,265,617` 字节）
- **SHA-256 校验值**：
  ```text
  d44db59afe99cca6152bbe1f2eeebda135da06e54461b930f99b2cf0b46b9a6a
  ```

---

## 本版 macOS 重点更新
- **彻底修复浮窗上下裁切与尺寸跳动**：修复 SwiftUI `NSHostingView` 高度同步与布局约束问题，卡片初次弹出及展开「查看官方中文 / 语境精解」时自适应撑开完整高度且零抢焦点；支持首次单击直接触发发音和邻近词芯片；精确处理 Quartz/AppKit 多屏及负坐标边界夹紧；增加 0.16 秒移出防抖。
- **权限热生效（免重启）**：新增 1.5 秒「辅助功能 / 屏幕录制」状态轮询，在系统设置勾选授权后自动重建全局监听并生效，无需手动重启 App。
- **轻敲 `⌥ Option` 防误触升级**：修复 `⌘+⌥` / `⇧+⌥` / `⌃+⌥` 组合键先松开其他修饰键导致误触发的问题；新增滚轮与鼠标拖拽拦截（`⌥+滚轮` / `⌥+拖拽` 绝不误触）；键盘热键读取实时光标坐标；禁止在设置/历史窗口内误触双击取词。
- **端到端 OCR 极速提速 + 10pt 超小字优化**：缓存 `ScreenCaptureKit` 显示器与排除自身浮窗的采集滤镜；Vision 切换纯英文 `en-US` 并在启动时后台预热双引擎，真机热态平均识别耗时降至 **28.3ms**（10pt 超小字 **78.7ms**）；新增 16px 四周背景留白、三阶段自适应重识与 `self.configuration` / `(covariate/shift)` 标点粘连词独立热区细分。
- **设置窗与工具完善**：为 `.accessory` 菜单栏应用补充隐藏编辑菜单，彻底修复设置窗/历史窗无法 `⌘V` 粘贴 API Key 或路径的问题；优化运行/暂停状态栏图标区分；增强《文明6》Mac Steam / `.app` 目录自动识别并防止空目录误清数据；严格校验 `PeekWord.icns` 与 `arm64 + x86_64` Universal 签名打包。

---

## 升级与首次打开说明
1. 打开 `PeekWord-v1.0.1-macos-universal.dmg`，将 `PeekWord.app` 拖入 `Applications` 覆盖安装。
2. 因未购买 Apple 付费开发者证书（ad-hoc 本地签名），首次打开若提示无法验证开发者，请在 **系统设置 → 隐私与安全性** 点击 **「仍要打开」**，或在终端执行一次：
   ```bash
   xattr -cr /Applications/PeekWord.app
   ```
3. 从旧版覆盖升级后，若系统权限未立即响应，可在终端运行 `tccutil reset All com.peekword.macos` 或在 **系统设置 → 隐私与安全性** 删除旧条目后重新开启「辅助功能」和「屏幕录制」。
