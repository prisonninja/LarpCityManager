# LarpCity Manager

面向 Windows 10/11 x64 的 LarpCity 一站式部署、硬件检测与签名更新管理器。

## 下载

- [完整分享包 `LarpCityManager-1.0.10-share.zip`](LarpCityManager-1.0.10-share.zip)
- [管理器更新包 `LarpCityManager-1.0.10.zip`](LarpCityManager-1.0.10.zip)
- [签名更新清单 `latest.json`](latest.json)
- [使用说明](使用说明.txt)

完整分享包只包含管理器、签名清单、校验清单和使用说明，不包含游戏、LarpCity、Kerosene、Streamline 或其他组件。首次部署和后续更新由管理器从国内可访问的 GitHub 镜像查询发布记录，再核对大小和 SHA-256 下载。

管理器启动时和每小时自动检查组件与管理器更新。

## 当前版本

- 管理器：`1.0.10`
- LarpCity：`v1.3.0`
- Kerosene：`v0.10.0-alpha`（可选）
- Streamline：`v2.14.16`（可选，NVIDIA RTX 40/50）

## 国内镜像

`https://gh-proxy.org/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/latest.json`

管理器自身更新使用内置 RSA 公钥验证签名清单，并核对 ZIP、EXE 和归档大小。管理器拒绝篡改包、同版本和降级包，并在新版立即启动失败时恢复上一版本。

## 校验值

```text
LarpCityManager.exe
8A8BAB11347F60F0769FEAA2C98AB5017EAAB2B1DA824B8EB75B13CB4A2198C4

LarpCityManager-1.0.10.zip
C015D3058BEF9DA4DD5967A94A1A06999EB7039B114F2115B26E9A329CDD87B0

LarpCityManager-1.0.10-share.zip
1267AC6D5A6AE85A820B9520A29D70A4FC8C4249F286853C0DF98FF81924CDD6
```

## Windows 提示

当前版本没有 Microsoft Authenticode 代码签名证书，Windows 可能显示“未知发布者”。自更新完整性仍由 RSA 签名清单与 SHA-256 校验保护。
