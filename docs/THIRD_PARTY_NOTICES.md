# 第三方组件说明

应用自有部分目前闭源，不代表第三方组件闭源。下面的项目继续适用原许可证；项目名称不意味着原作者为本软件背书。

## 已核对的主要组件

| 组件 | 使用位置 | 授权 / 说明 |
| --- | --- | --- |
| 7-Zip 26.06 | Windows 独立命令行引擎 | LGPL 2.1+ 为主，含 BSD 和 unRAR 附加限制；随包保留原始许可 |
| 7-Zip 25.01 | Android 自行编译的独立命令行引擎 | 同类许可证；提供对应源码与构建材料附件，不包含应用自有源码 |
| S.S.E. / Paranoia Works 解密组件 | Windows / Android | 以实际分发版本的 MIT 与第三方许可为准；Android 包含适配过的 Java 核心 |
| Zip4j 2.11.5 | Android AES ZIP | Apache-2.0 |
| Apache Commons Compress / IO / Codec | Android LZ4 与解密依赖 | Apache-2.0；保留各组件 LICENSE / NOTICE |
| AndroidX / Compose / Kotlin / Coroutines | Android 界面与任务 | Apache-2.0 等；具体组件以应用构建依赖和原始授权为准 |
| Python 运行时 | Windows | PSF 许可及所附第三方说明 |
| pywebview / pythonnet / clr_loader | Windows 界面桥接 | 以分发版本许可证为准；材料随第三方说明包提供 |
| python-lz4 / pyzipper / PyCryptodome | Windows 压缩与加密处理 | BSD / MIT / 公有领域等，以各组件许可为准 |
| PyInstaller | Windows 打包 | GPL 与应用分发例外；不能据此将打包后的应用整体称为 GPL 项目 |
| Eclipse Temurin OpenJDK | Windows ENC 运行环境 | GPLv2 与 Classpath exception 及第三方说明；法律材料保留在组件包中 |
| Microsoft Edge WebView2 | Windows 外部界面运行时 | 微软许可，不作为本项目自有组件授权 |

Windows 随附的精简 Java 运行时报告为 Eclipse Adoptium Temurin 21.0.13.1+2-LTS。对应上游发行页面为 https://github.com/adoptium/temurin21-binaries/releases/tag/jdk-21.0.13.1%2B2 ，其源码附件名为 OpenJDK21U-jdk-sources_21.0.13.1_2.tar.gz 。发行方核对版本并保留所需材料，不把本应用的闭源说明当成对该运行时的授权。

## 发布材料

电脑与安卓在同一个 Release 的 Assets 提供安装包、SHA256SUMS.txt、ThirdPartyNotices.zip 和 ThirdPartySources.zip。正常使用只需对应的 EXE 或 APK，其余为许可、源码和校验材料。

ThirdPartySources.zip 包含 Windows 7-Zip 26.06 对应源码、Android 7-Zip 25.01 对应源码与引擎构建材料，以及随附 Temurin OpenJDK 运行时的对应版本源码。运行时模块清单及复建说明见附件内 BUILD_AND_SOURCES.md，原始上游元数据见许可包。该附件不包含本应用自有源码或签名材料。

如某个第三方许可证要求额外提供对应源码、修改说明或可替换组件等，应履行相应要求；本应用闭源使用说明不能覆盖这些要求。第三方有权根据原许可证使用、修改和再发行相应组件。

## 上游来源

- 7-Zip：https://www.7-zip.org/ ，https://github.com/ip7z/7zip
- S.S.E.：https://gitlab.com/paranoia-works/paranoia-encryption-tools-for-pc
- Zip4j：https://github.com/srikanth-lingala/zip4j
- Apache Commons：https://commons.apache.org/
- AndroidX：https://developer.android.com/jetpack/androidx
- Kotlin：https://github.com/JetBrains/kotlin
- pywebview：https://github.com/r0x0r/pywebview
- PyInstaller：https://pyinstaller.org/
- Eclipse Temurin：https://adoptium.net/

发现遗漏或版本对应有误，请提交不含私人信息的 Issue，作者会核对并修正。
