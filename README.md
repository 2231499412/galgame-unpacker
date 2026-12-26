<div align="center">

# galgame万能解压器（电脑/安卓）

## 🎮 [GALGAME 资源站 · acg.177800.xyz](https://acg.177800.xyz/)

**选择文件，自动识别并处理多层压缩包。**

支持常见压缩包、分卷、部分伪装文件，以及兼容的 ENC / LZ4 资源。

免费使用 · 本地处理 · 内置常用密码 · 保留最外层原包

[电脑下载](https://github.com/2231499412/galgame-unpacker/releases/download/v2.5.2-v1.4.18/galgame-unpacker_Windows_x64_v2.5.2.exe) · [安卓下载](https://github.com/2231499412/galgame-unpacker/releases/download/v2.5.2-v1.4.18/galgame-unpacker_Android_arm64_v1.4.18.apk) · [使用说明](docs/QUICK_START.md) · [问题反馈](https://github.com/2231499412/galgame-unpacker/issues)

</div>

## 下载

| 设备 | 安装包 | 使用方式 |
| --- | --- | --- |
| Windows 64 位电脑 | **[下载 EXE · v2.5.2](https://github.com/2231499412/galgame-unpacker/releases/download/v2.5.2-v1.4.18/galgame-unpacker_Windows_x64_v2.5.2.exe)** | 单文件，双击打开 |
| Android 8.0 及以上 ARM64 手机 | **[下载 APK · v1.4.18](https://github.com/2231499412/galgame-unpacker/releases/download/v2.5.2-v1.4.18/galgame-unpacker_Android_arm64_v1.4.18.apk)** | 下载后安装 |

两个安装包都在[发布页的 Assets](https://github.com/2231499412/galgame-unpacker/releases) 中，按设备选择即可。Code → Download ZIP 和 Source code 下载的是仓库文档。

## 能处理什么

- **常见压缩包**：ZIP、RAR、7z，以及常见分卷压缩包。
- **多层包装**：自动继续处理可识别的内层压缩包，尽量保留最终游戏目录结构。
- **部分伪装文件**：可识别部分改成 MP4、FLV、图片等后缀的压缩内容，无需先手动改名。
- **ENC / LZ4**：支持兼容的 S.S.E. ENC、LZ4、TAR.LZ4 内容。
- **密码匹配**：自动尝试内置常用密码，也可以添加发布者提供的密码。

软件按实际内容识别格式，普通视频和图片不能解压；也不会破解未知密码。ENC、PACK 和伪装分卷存在不同做法，两端的支持细节见[兼容说明](docs/COMPATIBILITY.md)。

## 怎么用

1. **下载完整文件**。分卷要全部下载，放在同一个文件夹，保留原文件名。
2. **选择文件**。电脑可以直接拖入窗口；手机可选择文件，分卷选不全时使用“选择文件夹”。
3. **查看结果**。完成后打开解压结果，默认保存到 **game** 文件夹，也可以自行设置位置。

需要额外密码时，在设置中输入后点“添加”或按回车/完成键。密码会显示为标签，点 × 可删除。首页可直接查看保存位置和密码状态。

最外层原包和分卷会保留；成功核验后会按规则清理中间包。处理过程中请勿手动删除工作文件。

## 界面预览

**电脑端**

![电脑端解压界面](assets/windows-home.png)

**安卓端**

<div align="center">
<img src="assets/android-home.png" alt="安卓端解压界面" width="360">
</div>

## 帮助与交流

解压失败时，先检查文件是否完整、分卷是否齐全、密码是否正确。[常见问题](docs/FAQ.md) · [提交问题反馈](https://github.com/2231499412/galgame-unpacker/issues/new/choose)

**galgame 交流群：1134723556**。两端顶部均有“galgame交流群”入口，也可以在 QQ 中搜索群号。反馈时请附上错误内容或截图，并遮住个人信息。

## 支持作者

觉得好用的话，帮忙点个 **Star** 吧！作者跪谢！

也可以在软件内打开“赞赏作者”，随心给予一点鼓励。所有现有功能均可免费使用。

---

Android 源码与构建文件见[源码与构建仓库](https://github.com/acg177800xyz/galgame-unpacker)；本仓库用于产品介绍、版本下载和问题反馈。电脑软件显示为“一键解压工具”，安卓软件显示为“解压工坊”。随附第三方组件继续适用各自许可证。

[下载与安装](docs/DOWNLOAD.md) · [更新记录](CHANGELOG.md) · [隐私说明](docs/PRIVACY.md) · [使用约定](LICENSE.txt) · [第三方组件](docs/THIRD_PARTY_NOTICES.md) · [安全问题反馈](SECURITY.md)
