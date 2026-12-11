# LarpCity Manager

面向 Windows 10/11 x64 的 LARP 部署和更新管理器。程序本体只包含管理器，不内置游戏、LARP、Kerosene 或 Streamline。

## 下载 1.2.3

- 国内镜像：[LarpCityManager-1.2.3.zip](https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/LarpCityManager-1.2.3.zip)
- GitHub：[LarpCityManager-1.2.3.zip](https://github.com/prisonninja/LarpCityManager/raw/refs/heads/main/LarpCityManager-1.2.3.zip)
- [签名更新清单](https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/latest.json)
- [使用说明](使用说明.txt) · [SHA-256](SHA256SUMS.txt)

解压后启动 **LarpCityManager.exe**。新版在「维护 → 检查管理器更新」升级，1.0.13 在「组件与更新 → 管理器本体」检查更新。

## 1.2.3

- 并发检查会合并到同一次签名清单请求；管理器及更新源状态采用安全替换。
- 修复同版本的 LARP 文件缺失时可能误判启动脚本未找到的问题。文件已一致时保留原文件。
- 升级 LARP 时同步官方启动脚本，并迁移可识别的分辨率、显示模式、超分、帧生成和基础帧率设置。
- 保留游戏目录、画质配置、用户脚本、存档、缓存和其他修改器文件。
- Kerosene 更新时同步更新它随包提供的 SDL3 运行库，并保留用户自定义设置、快捷键和主题。
- 检查 LARP、Agility SDK、着色器和可选插件时安全处理路径链接。
- 使用 RSA 签名清单、ZIP 和 EXE 的 SHA-256 校验管理器更新，拒绝损坏、同版本和降级包。

管理器支持检测 NVIDIA、AMD 和 Intel Arc，按对应发行通道获取 LARP。Streamline 仅对受支持的 NVIDIA 显卡提供，Kerosene 可选安装。组件在部署时按需从相应官方发布源或镜像获取。

## 当前组件

- LarpCity v1.3.0
- Kerosene v0.10.2-alpha，可选
- NVIDIA Streamline v2.14.16，可选

## Windows 提示

当前 EXE 没有 Microsoft Authenticode 发布者证书，Windows 可能显示“未知发布者”。更新完整性由内置 RSA 公钥验证签名清单，并通过 SHA-256 校验归档及程序。
