# BatteryHub 单托盘 · 黑白满电池 · 梦源黑体 W24

基于 BatteryHub Taskbar 2.9 的 Windows x64 定制版。

[下载安装包](https://github.com/07B8A90A/BatteryHub-SingleTray-W24/releases/latest/download/BatteryHub-Taskbar-Setup-v2.9-SingleTray-W24.exe) · [全部版本与源码](https://github.com/07B8A90A/BatteryHub-SingleTray-W24/releases)

- 系统托盘使用一个 iOS 风格的圆角满电池图标；深色任务栏显示白色，浅色任务栏显示黑色。
- 左键单击直接列出所有已连接、受原程序支持的无线设备及真实电量。打开时自动刷新，刷新结果会更新已打开的列表。
- 左键列表已移除“刷新电量”和“设置”，右键保留完整设置菜单。
- 托盘满电池是固定入口图案。设备真实电量、充电状态仍显示在设备列表及悬停提示里。
- 保留单托盘设计、设备详情、低电量通知、设置及历史记录。
- 内置原始 `DreamHanSans-W24.ttc`，应用文字使用 Dream Han Sans SC W24，无需另装字体。专用图标字体及 Windows 自身绘制的系统文字沿用原有机制。

双击 `BatteryHub-Taskbar-Setup-v2.9-SingleTray-W24.exe`，按安装向导完成安装。安装到当前用户目录，不需要管理员权限；安装器启用单托盘模式，并关闭上游静默覆盖更新。

Release 同时提供独立主程序、完整对应源码和 SHA-256 校验文件。设备识别及电量读取能力沿用上游实现，设备硬件及传输方式需要受支持。

原程序来源：[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)，基线 tag `v2.9`，commit `e59c846989314d32b8e09a71fcb04bbd7fea5adf`。程序按 GNU GPL v3 或后续版本分发，每个版本均提供完整对应源码与构建说明。

字体来源：[Pal3love/dream-han-cjk](https://github.com/Pal3love/dream-han-cjk)，按 SIL Open Font License 1.1 单独分发。原字体 SHA-256：`dc88eff7917dc47ea8aa495c1b11b4d765628fba90b0b6995966f5aac70e4265`。安装目录和源码包均附带程序与字体许可证。
