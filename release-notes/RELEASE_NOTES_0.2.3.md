# MaQuanIME (码圈输入法) v0.2.3

码圈输入法 `0.2.3` 覆盖 Windows、Android、HarmonyOS 与 Linux 全平台，带来全端统一的语境联想体验、更精准的形码与辅助码约束能力以及跨端文件传输升级。

## 主要功能与用户价值

- **上下文智能联想**：联动光标前文、后文语义及剪贴板热词，长句输入与句中插改均可精准匹配人名、专有术语与当前对话语境。
- **形码全匹配模式（23全码匹配）**：按码长精确约束形码整句候选，降低重码干扰；支持在全识别、全匹配与两码模式之间随时切换。
- **拼音独立检字范围**：支持单独设定拼音输入的字符集筛选范围，并配合快捷开关一键控制常用简体或全量字集呈现。
- **双拼辅助码精准筛词**：辅助码过滤优先约束候选字词集合，帮助双拼用户在整句输入中准确打出目标人名与低频字。
- **桌面端双向反查统一**：Windows 与 Linux 的拼音与形码模式统一支持默认「拼→形」反查并按 Tab 键切换「形→拼」，自动沿用当前双拼方案与键位。
- **跨设备文件与图片接力**：支持桌面端与 Android 在线版之间的加密文件/图片传输与快速查看。
- **动态热词词库**：云端滚动更新主流新词热词，无需手动维护即可直接打出热门词组。
- **移动端触控防误触优化**：优化 Android 与 HarmonyOS 键盘边缘按键热区与连续输入切换保护，提升盲打稳定性。
- **Linux 全框架能力统一与宽兼容打包**：Fcitx5、Fcitx4、IBus 三框架同步内置离线整句模型与全量特性，兼容各类主流与国产 Linux 发行版桌面环境。

> 各平台安装步骤、快捷操作与文件校验信息请参阅[官网 0.2.3 使用指南](https://maquan.app/guide/whats-new-0-2-3)（[完整版本更新记录](https://maquan.app/changelog)）。
> 鸿蒙版通过华为应用市场分发，实际可更新版本以应用市场审核上架为准；官网与 GitHub Release 不提供 `.hap` / `.app` 直装包。

## 发行包与 SHA-256 校验

| 平台 | 文件名 | 大小 | SHA-256 |
| :--- | :--- | :--- | :--- |
| Windows | `MaQuanIME-Windows-0.2.3-Setup.exe` | 111.46 MiB | `7e3904600b9cf91f4cdab9e192f5c9aa03a5a094f55ef19d479163d07a93149f` |
| Android (Direct) | `MaQuanIME-Android-Direct-Release.apk` | 123.57 MiB | `dde14bf0cea738a97673f22bdd22ebd63058b084965e90c21ce1b1c681208674` |
| Linux Fcitx5 (DEB) | `MaQuanIME-Linux-Fcitx5-0.2.3-amd64.deb` | 78.61 MiB | `8c80cdbb498e226ef8ce2e62938e3d82ec86e05eb48d24bc289ac5eb0572a23a` |
| Linux Fcitx4 (DEB) | `MaQuanIME-Linux-Fcitx4-0.2.3-amd64.deb` | 78.62 MiB | `3ec9afa1e4109beec257aeb6f9bff190b8b29835c7e415ca559ac8e0424562ac` |
| Linux IBus (DEB) | `MaQuanIME-Linux-IBus-0.2.3-amd64.deb` | 78.63 MiB | `9b8e2326178c1dab4f6aa8d253fc04f87cc7a235018379d5ecd0c45ff132d1aa` |
| Linux Fcitx5 (RPM) | `MaQuanIME-Linux-Fcitx5-0.2.3-1.x86_64.rpm` | 104.29 MiB | `1f7174ac93fb5f492b3e96b1ecf38438c690ad90321868806adaebd50e04e92f` |
| Linux IBus (RPM) | `MaQuanIME-Linux-IBus-0.2.3-1.x86_64.rpm` | 104.19 MiB | `6cead0be2931a2ae732652ee77162e19a77a8a3918946f8181e1fd6ab54c3ae4` |
