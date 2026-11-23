# 下载与安装

**首次上架准备中：目前公开的是介绍与文档，安装包为维护者可见的 Release 草稿，尚未开放公开下载。** 正式开放后从 [Releases](https://github.com/2231499412/galgame-unpacker/releases) 下载。

进入本仓库的 **Releases**，选择对应平台的版本，在 **Assets** 展开安装包。

| 平台 | 版本标签 | 文件名 |
| --- | --- | --- |
| Windows x64 | windows-v2.4.11 | galgame-unpacker_Windows_x64_v2.4.11.exe |
| Android ARM64 | android-v1.4.10 | galgame-unpacker_Android_arm64_v1.4.10.apk |

GitHub 自动生成的“Source code (zip/tar.gz)”只是本公开资料仓库的快照，不是软件安装包。

## Windows

1. 下载 EXE 到方便保存的位置，双击运行。
2. 单文件分发不等于不产生运行文件：首次启动会在本机准备组件并建立缓存，以后复用。
3. 界面依赖 Microsoft Edge WebView2 Runtime。缺少时请从微软官方渠道安装，不必安装第三方“运行库合集”。
4. 默认输出到原包旁的 game，可在设置中修改。准备时间受磁盘、安全扫描和运行环境影响，不承诺秒启动。

不要为了运行软件而关闭系统防护。遇到安全提示，先核对来源、SHA-256 和具体提示内容，再反馈。

## Android

1. 支持 Android 8.0+ 的 ARM64 设备。下载 APK，用系统安装器安装。
2. 安装器要求时，仅对本次使用的浏览器或文件管理器允许“安装未知应用”。
3. 若要输出到公共 Download/game，按提示授予相应存储权限；权限受限时可能使用应用专属目录，以界面和日志为准。
4. 官方新版使用相同签名，可以覆盖安装。不用先卸载，避免丢失设置和应用专属文件。

网盘“其他应用打开”是否列出本软件，受网盘和系统的应用列表策略影响。没有显示时先完整下载到本地，再进入galgame万能解压器“选择文件”，或“选择文件夹”导入分卷，无需仅为识别而修改 MP4 后缀。

## 验证与卸载

每次发布随附 SHA256SUMS.txt。Windows PowerShell 可运行 Get-FileHash -Algorithm SHA256 -LiteralPath '文件名'，与同一版本的校验表对照。校验值检查文件一致性，不能替代确认下载来源。

Android 使用系统卸载。Windows 退出后删除 EXE；要清理运行缓存，再检查 LOCALAPPDATA 下的 RabbitUnzip。

**先检查结果保存位置，再卸载或删除应用目录。** Android 卸载可能一并移除应用专属文件；公共目录与自选位置需分别检查。
