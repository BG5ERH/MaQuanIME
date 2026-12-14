# 码圈输入法 MaQuanIME

码圈输入法是一款免费的中文输入法，支持 Windows、Android、Linux 与 HarmonyOS，提供拼音、双拼、形码、个人词库，以及按需开启的 AI 功能。

[官方网站](https://maquan.app/) · [下载页面](https://maquan.app/download) · [GitHub Release 0.2.3](https://github.com/BG5ERH/MaQuanIME/releases/tag/v0.2.3) · [使用说明](https://maquan.app/guide) · [更新记录](https://maquan.app/changelog) · [隐私声明](https://maquan.app/privacy/)

当前公开稳定版：

- Windows / Android / Linux：`0.2.3`；HarmonyOS 通过华为应用市场更新，以实际上架版本为准。
- MaQuanTableTool 码表工具：独立版本 `0.1.0`，Windows x64 便携程序。

## 本次更新

**码圈输入法 v0.2.3**。全平台体验与智能升级：新增融合前后文与剪贴板语义的上下文智能联想、形码全匹配模式（23全码匹配）、拼音独立检字范围与双拼辅助码精准筛词，统一桌面端双向反查并带来 Windows/Android 端到端加密文件与图片接力。

- **上下文智能联想**：结合光标前文、后文及近期剪贴板语义，自动识别人名、专有名词与会话热词，长句录入与句中改词均更贴合语境。
- **形码全匹配模式（23全码匹配）**：为形码智能整句新增严格按完整码长匹配候选的全匹配模式，降低重码干扰，并支持与全识别模式及两码模式随时切换。
- **拼音独立检字范围**：支持针对拼音场景独立设定常用简体字或全量字符集过滤范围，并可通过快捷开关一键协同控制。
- **双拼辅助码精准筛词**：充分尊重输入的直接与引导辅助码条件，精准锁定目标单字与词组，在整句联想与候选排序中依然稳定生效。
- **桌面端双向反查统一**：Windows 与 Linux 的拼音与形码模式统一支持默认「拼→形」反查并按 Tab 键切换「形→拼」，自动沿用当前双拼方案与键位。
- **跨设备文件与图片接力**：支持在 Windows 与 Android 在线版之间端到端加密互传文件与图片，一键接收并直接打开查看。
- **十分钟级动态热词词库**：云端持续感知最新时政、财经、科技与热点用语并滚动下发，常用新词抬手可得。
- **移动端边角触控优化**：提升 Android 与鸿蒙键盘边缘按键（如 Shift 与删除键）的防误触判定与状态保护，高频盲打更稳妥。
- **Linux 全桌面能力对齐**：Fcitx5、Fcitx4 与 IBus 三框架全面同步最新整句与语境能力，并保持广泛的主流及国产 Linux 发行版兼容。

详见[本版说明](release-notes/RELEASE_NOTES_0.2.3.md)与[0.2.3 使用指南](https://maquan.app/guide/whats-new-0-2-3)。

## 主要功能

- 形码、全拼、双拼，以及形码＋拼音组合输入
- 五笔、郑码、仓颉、宇浩等常见形码，也可以导入自己的码表
- 全部、GB18030、通用规范汉字三档形码检字范围
- 个人词库、自造词、调频、固定排序与词频排序
- 本机整句候选；另有按需开启、使用自己服务的 AI 润色与预测
- 形码智能整句（实验）：全识别支持 2 / 3 / 4 码混合连打；两码模式保留每字前两码连打，编码按识别边界分组显示
- 拼音附加词源、Emoji、颜文字和英文 / IT 词库
- Windows 皮肤编辑、Rime 风格配色、圆角与多字体回退
- Android / HarmonyOS 全键盘、T9、剪贴板、常用语、光标编辑和多套皮肤
- 26 键与 30 键布局都支持；另有一套带独立 `; , . /` 键的皮肤，双拼与 30 键形码可直接使用
- 按码表识别合法标点码元；多字整句中的标点码元仍有已知限制
- 官方三码郑码整套键位：字顶字、一/二/三级简码与标点顶字，装上官方码表即生效，无需开关
- Linux 提供 Fcitx4 DEB、Fcitx5/IBus DEB 与 RPM，支持 APT / DNF 软件源升级
- 个人词库同步；输入法核心不上传用户的输入内容

## 下载

| 平台 | 获取方式 |
|---|---|
| Windows | [MaQuanIME 0.2.3 安装程序](https://maquan.app/download) |
| Android | [官网 APK 0.2.3](https://maquan.app/download) |
| Linux | [DEB / RPM 与软件源](https://maquan.app/download) |
| HarmonyOS | 通过华为应用市场安装；官网与本页不再提供 HAP 下载 —— 鸿蒙生产设备只接受应用市场那条分发链，别处拿到的包会提示来源不可信 |
| macOS / iOS | 开发中 |
| 码表工具 | [MaQuanTableTool 0.1.0 Windows x64](https://maquan.app/download#table-tool) |

GitHub Releases 提供 Windows 安装程序、Android APK 与 Linux 软件包（含 GPG 签名与校验文件）。HarmonyOS 走华为应用市场，不在此处提供安装包；应用市场专用的 AAB、App Pack 和签名材料同样不会公开上传。

## Linux 安装与卸载

Linux 有三个互斥前端：按当前正在运行的 Fcitx4、Fcitx5 或 IBus 选择，不能只按系统名称或桌面名称猜。Fcitx4 目前只有 DEB。当前包仅支持 x86_64/amd64，最低 glibc 2.28、Fcitx4 4.2.9.6 或 Fcitx5 5.0.21，仍须满足各包依赖。

统一安装入口（先检测，安装时会再次确认；识别不清时停止）：

```bash
curl -fsSLo install-maquan-linux.sh https://maquan.app/install-maquan-linux.sh
bash install-maquan-linux.sh --dry-run
bash install-maquan-linux.sh
# 或明确指定 --framework fcitx4 / fcitx5 / ibus
```

### Debian / Ubuntu

Fcitx4：

```bash
sudo apt install ./MaQuanIME-Linux-Fcitx4-0.2.3-amd64.deb
sudo reboot
```

IBus：

```bash
sudo apt install ./MaQuanIME-Linux-IBus-0.2.3-amd64.deb
sudo reboot
```

Fcitx5：

```bash
sudo apt install ./MaQuanIME-Linux-Fcitx5-0.2.3-amd64.deb
sudo reboot
```

卸载：

```bash
sudo apt remove maquan-ime-ibus
# 或
sudo apt remove maquan-ime-fcitx5
# 或
sudo apt remove maquan-ime-fcitx4
sudo reboot
```

### Fedora / RHEL 系

IBus：

```bash
sudo dnf install ./MaQuanIME-Linux-IBus-0.2.3-1.x86_64.rpm
sudo reboot
```

Fcitx5：

```bash
sudo dnf install ./MaQuanIME-Linux-Fcitx5-0.2.3-1.x86_64.rpm
sudo reboot
```

卸载：

```bash
sudo dnf remove maquan-ime-ibus
# 或
sudo dnf remove maquan-ime-fcitx5
sudo reboot
```

安装或覆盖更新后必须重启系统；仅卸载再安装但不重启，桌面输入法框架可能继续加载旧进程。

## 隐私

码圈输入法的输入服务本身不联网，不上传用户输入内容。官网直装版可按用户主动操作访问在线码表、最新词源与个人词库同步；应用市场离线版不包含网络权限。完整条款见 [隐私声明](https://maquan.app/privacy/)。

## 反馈

- 官网社区：[maquan.app/community](https://maquan.app/community)
- QQ 交流群：`304771624`
- 邮箱：`admin@maquan.app`

Copyright © 码圈输入法。
