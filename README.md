# LarpCity Manager

面向 Windows 10/11 x64 的 LarpCity 一站式部署、硬件检测与签名更新管理器。

## 下载

- [完整分享包 `LarpCityManager-1.0.8-share.zip`](LarpCityManager-1.0.8-share.zip)
- [管理器更新包 `LarpCityManager-1.0.8.zip`](LarpCityManager-1.0.8.zip)
- [签名更新清单 `latest.json`](latest.json)
- [使用说明](使用说明.txt)

完整分享包只包含管理器、签名清单、校验清单和使用说明，不包含游戏、LarpCity、Kerosene、Streamline 或其他组件。首次部署和后续更新由管理器从国内可访问的 GitHub 镜像查询发布记录，再核对大小和 SHA-256 下载。

## 当前版本

- 管理器：`1.0.8`
- LarpCity：`v1.3.0`
- Kerosene：`v0.10.0-alpha`（可选）
- Streamline：`v2.14.16`（可选，NVIDIA RTX 40/50）

## 国内镜像

`https://gh-proxy.com/https://raw.githubusercontent.com/prisonninja/LarpCityManager/main/latest.json`

管理器自身更新使用内置 RSA 公钥验证签名清单，并核对 ZIP、EXE 和归档大小。管理器拒绝篡改包、同版本和降级包。

## 校验值

```text
LarpCityManager.exe
BF7E046CFF98F05ACA2CBDDB67C98A59116FCFFD15271CF4BE620B302D343550

LarpCityManager-1.0.8.zip
EBB1F9F324F10E8EA62384BECEE61CBF18A20A7AC9538B388146EEC591028FF3

LarpCityManager-1.0.8-share.zip
0E7CACCE4458511B8B91410BA911C5D9A43F51EA6A4FF1503289C6231379882F
```

## Windows 提示

当前版本没有 Microsoft Authenticode 代码签名证书，Windows 可能显示“未知发布者”。自更新完整性仍由 RSA 签名清单与 SHA-256 校验保护。
