# BatteryHub 单托盘 · 梦源黑体 W24 版

基于 BatteryHub Taskbar 2.9 的 Windows x64 定制版。

[下载安装包](https://github.com/07B8A90A/BatteryHub-SingleTray-W24/releases/latest/download/BatteryHub-Taskbar-Setup-v2.9-SingleTray-W24.exe) · [全部版本与源码](https://github.com/07B8A90A/BatteryHub-SingleTray-W24/releases)

## 功能

- 只使用一个系统托盘图标；左键打开全部已连接、受原程序支持的无线设备电量列表。
- 列表显示设备名称、电量及充电状态，支持刷新；右键保留原设置菜单。
- 程序内置原始 `DreamHanSans-W24.ttc`，应用文字使用 Dream Han Sans SC W24（梦源黑体 SC W24），无需另装字体。
- 保留专用符号字体用于图标。Windows 自身绘制的标题栏、系统通知及 Shell 提示使用系统字体。

## 安装与下载

1. 在 [Releases](https://github.com/07B8A90A/BatteryHub-SingleTray-W24/releases/latest) 下载 **BatteryHub-Taskbar-Setup-v2.9-SingleTray-W24.exe**。
2. 双击打开安装向导；安装到当前用户目录，不需要管理员权限。
3. 安装器会启用单托盘模式，关闭上游静默覆盖更新，保留设备设置和历史记录。

Release 同时提供主程序 `batteryhub-taskbar.exe`、完整对应源码压缩包和 `SHA256SUMS.txt`。

设备识别与电量读取能力沿用上游驱动；设备需要已连接，并且硬件及传输方式受支持。

## 来源与许可证

- 原程序：[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)，基线 tag `v2.9`，commit `e59c846989314d32b8e09a71fcb04bbd7fea5adf`。
- 程序源码沿用 GNU GPL v3 或后续版本；每个 Release 提供完整对应源码及构建说明。
- 字体：[Pal3love/dream-han-cjk](https://github.com/Pal3love/dream-han-cjk)，作者元数据为 Pal3love / 梦回琼华，原字体设计 Adobe；原始字体按 SIL Open Font License 1.1 单独分发。
- 原字体 SHA-256：`dc88eff7917dc47ea8aa495c1b11b4d765628fba90b0b6995966f5aac70e4265`。

这是单托盘与 W24 字体定制发行版。安装目录和源码包均附带程序与字体许可证。
