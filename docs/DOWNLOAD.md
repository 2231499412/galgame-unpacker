# 下载与安装

电脑与安卓安装包放在同一个版本页面，按设备选择 EXE 或 APK 即可。

## 去哪里下？

1. 点开 **[下载软件](https://github.com/2231499412/galgame-unpacker/releases)**。
2. 打开版本页面，展开 **Assets**。
3. 电脑下载 **EXE**，安卓手机下载 **APK**。

请选择对应的 EXE / APK；Source code 和 Code → Download ZIP 是仓库文档的打包文件。

## 电脑怎么用？

下载后双击 EXE 就能打开，不用自己搬运 _internal 文件夹。第一次打开会准备运行组件，可能稍慢，后面会复用缓存。

当前是 Windows 64 位版，需要 WebView2。如果提示缺少它，请从[微软官网](https://developer.microsoft.com/microsoft-edge/webview2/)安装 WebView2 Runtime，不用到处找“运行库合集”。

若系统提示安全问题，先核对下载来源和提示内容，不要直接关闭安全防护。

## 安卓怎么安装？

下载 APK 后，点开用系统安装器安装。安装器要求时，允许这次使用的浏览器或文件管理器“安装未知应用”。

当前支持 **Android 8.0 及以上的 ARM64 手机**。

想把结果放进手机公共 Download/game，请按软件提示允许存储访问。没有对应权限时，结果可能放在应用专属目录，以软件显示为准。

## 想确认下载完整？

每个版本会附带 SHA256SUMS.txt 校验文件；需要时可以核对。只想正常使用的话，找到对应的 EXE / APK 即可，其他附件是组件说明，不用安装。
