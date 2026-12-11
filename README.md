# LarpCity Manager

面向 Windows 10/11 x64 的 LarpCity 一站式部署、硬件检测与签名更新管理器。软件本体不内置游戏或运行组件，只负责检测、引导式部署、配置和更新。

## 下载

- [完整分享包 `LarpCityManager-1.0.13-share.zip`](https://gh.3w.pm/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/LarpCityManager-1.0.13-share.zip)
- [管理器更新包 `LarpCityManager-1.0.13.zip`](https://gh.3w.pm/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/LarpCityManager-1.0.13.zip)
- [签名更新清单 `latest.json`](https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/latest.json)
- [使用说明](https://gh.3w.pm/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.txt)

The share package contains only the manager, signed update manifest, checksums, and usage guide. It does not include the game, LarpCity, Kerosene, Streamline, or other components.

## 1.0.13 更新

- “组件与更新”页会同时比较本地与镜像版本。
- 已是最新或本地版本更高时，更新按钮会禁用并显示清晰状态，不会重复下载或写入。
- 管理器执行更新前会再次做单调版本检查，只在确有更高版本时下载并重启。
- 默认使用国内可访问镜像清单，首次运行后可持续检查管理器自身更新。
- 大型组件下载新增 `gh.3w.pm` 快速线路；实测 276 MB Streamline SDK 下载约 8.7 秒，并自动回退到 `gh-proxy.org`、`gh-proxy.com`。
- 新增原创 Win11 风格图标，并改进标题、正文、控件和中文回退字体渲染。

完整分享包只包含管理器、签名清单、校验清单和使用说明，不包含游戏、LarpCity、Kerosene、Streamline 或其他组件。首次部署和后续更新由管理器从国内可访问的 GitHub 镜像查询发布记录，再核对大小和 SHA-256 下载。

管理器启动时和每小时自动检查组件与管理器更新。

## 当前版本

- 管理器：`1.0.13`
- LarpCity：`v1.3.0`
- Kerosene：`v0.10.0-alpha`（可选）
- Streamline：`v2.14.16`（可选，NVIDIA RTX 40/50）

## 国内镜像

- 签名清单：`https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/latest.json`
- 大文件下载：`https://gh.3w.pm/`，失败后回退 `gh-proxy.org`、`gh-proxy.com`

管理器自身更新使用内置 RSA 公钥验证签名清单，并核对 ZIP、EXE 和归档大小。管理器拒绝篡改包、同版本和降级包，并在新版立即启动失败时恢复上一版本。镜像请求带动态防缓存参数，避免拿到旧清单。

## 校验值

```text
LarpCityManager.exe
8A36E68E928CD79628AA4B936232DE19A26FC50FC63B8FDEC4B61485C480A7C5

LarpCityManager-1.0.13.zip
29289AFFBC12BB377C7A2D54EE7E291826ED845E298A0852DE7C0F4930B49642

LarpCityManager-1.0.13-share.zip
C3ED63DAA92BEF56FA1A5595749ABD0F989276310D38B52F8CEBAA6510A27AD8

latest.json
B7CCC62F1E336591E36A5BB48D488F3C1EDC11011D533333D512A04A4B88DD60
```

## Windows 提示

当前版本没有 Microsoft Authenticode 代码签名证书，Windows 可能显示“未知发布者”。自更新完整性仍由 RSA 签名清单与 SHA-256 校验保护。
