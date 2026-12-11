# LarpCity Manager

LarpCity Manager 是 Windows x64 上的 LARP 部署和更新工具。1.2.0 使用原生 WinUI 3 界面。下载包仅包含管理器，组件在用户确认安装后按需下载。

## 下载 1.2.0

- [国内镜像下载](https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/LarpCityManager-1.2.0.zip)
- [GitHub 下载](https://github.com/prisonninja/LarpCityManager/raw/refs/heads/main/LarpCityManager-1.2.0.zip)
- [使用说明](使用说明.txt) · [SHA-256 校验值](SHA256SUMS.txt)

解压后打开 `LarpCityManager.exe`。已有管理器可以使用内置更新。1.2.0 的入口在「维护 → 检查管理器更新」。

## 1.2.0

- 分开设置游戏目录和 LARP 安装目录。安装前展示目标位置和所选组件。
- 根据显卡识别 NVIDIA、AMD 或 Intel Arc 内核通道。Arc 使用官方测试通道。概览分别显示硬件 DXR 能力，以及 Agility SDK 和 LARP 着色器文件状态。
- Kerosene 和兼容显卡上的 NVIDIA Streamline 可选。组件页可查看安装位置、版本和完整性，管理安装、更新和修复。
- 画质页按显示器和显卡给出画质、输出分辨率、基础帧率上限、显示模式及帧生成推荐。
- 维护页提供日志、着色器预载、存档快照和管理器签名更新。管理器已是最新版本时，不会重复下载 ZIP。

组件从各自官方发布源及镜像按需获取。管理器自身使用 RSA 签名清单，并校验 ZIP 与 EXE 的 SHA-256。当前 EXE 无 Authenticode 发布者签名，Windows 下载后可能显示未知发布者。
