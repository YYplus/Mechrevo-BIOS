# 机械革命 GMxHGxx 平台（翼龙 15 Pro / 蛟龙 16S）

[简体中文](README.md) | [English](README_EN.md)

## 平台信息

| 项目 | 信息 |
|---|---|
| 适用机型 | 翼龙 15 Pro（2024）、蛟龙 16S |
| BIOS 平台 | `GMxHGxx` |
| EC | `1.15`（N.1.09MRO19 压缩包文件名标注）；其他 `unknown` |

## BIOS

| 版本 | 文件 | 官方来源 |
|---|---|---|
| `N.1.10MRO28` | [`GMxHGxxN110MRO28_CAP.EXE`](firmware/GMxHGxxN110MRO28_CAP.EXE) / [`GMxHGxxN110MRO28_CAP.zip`](firmware/GMxHGxxN110MRO28_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxHGxxN110MRO28_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846982/GMxHGxxN110MRO28_CAP.zip) |
| `N.1.09MRO19` | [`GMxHGxxN109MRO19_CAP.EXE`](firmware/GMxHGxxN109MRO19_CAP.EXE) | 未找到官方链接 |
| `N.1.09MRO19` | [`BIOS_N.1.09MRO19_EC_1.15.zip`](firmware/BIOS_N.1.09MRO19_EC_1.15.zip) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/BIOS_N.1.09MRO19_EC_1.15.zip) / [社区 ZIP](https://github.com/user-attachments/files/35846979/BIOS_N.1.09MRO19_EC_1.15.zip) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.EXE`](firmware/GMxHGxxN108MRO50_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.zip`](firmware/GMxHGxxN108MRO50_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846947/GMxHGxxN108MRO50_CAP.zip) |
| `N.1.08MRO16` | [`GMxHGxxN108MRO16_CAP.EXE`](firmware/GMxHGxxN108MRO16_CAP.EXE) | 未找到官方链接 |
| `N.1.08MRO15` | [`GMxHGxxN108MRO15_CAP.EXE`](firmware/GMxHGxxN108MRO15_CAP.EXE) | 未找到官方链接 |
| `N.1.08MRO14` | [`GMxHGxxN108MRO14_CAP.EXE`](firmware/GMxHGxxN108MRO14_CAP.EXE) | 未找到官方链接 |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.exe`](firmware/GMxHGxxN107MRO12_CAP.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.zip`](firmware/GMxHGxxN107MRO12_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846994/GMxHGxxN107MRO12_CAP.zip) |
| `N.1.06MRO11` | [`GMxHGxxN106MRO11_CAP.exe`](firmware/GMxHGxxN106MRO11_CAP.exe) | 未找到官方链接 |

- [@ajszsj](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20126173) 提供了 2024 款翼龙 15 Pro 的三个早期版本和四个 ZIP 附件，尚未独立确认其对蛟龙 16S 的兼容性。EC 1.15 来自 N.1.09MRO19 压缩包文件名标注，包内内容及配套关系尚未独立验证。已上传的社区 ZIP 按原文件保留，尚未与官方包内容进行比较。N.1.10MRO28 官方 EXE 仍为主归档，另存投稿 ZIP，暂不认定二者内容一致。
- `N.1.06MRO11`、`N.1.08MRO14`、`N.1.08MRO15`、`N.1.08MRO16`、`N.1.09MRO19` 的 EXE 来自社区收集，未找到有效官方下载地址，内容与 EC 配对尚未核对。
- @xmsjx [PR #13](https://github.com/YYplus/Mechrevo-BIOS/pull/13) 提供 7 个机械革命 MRO 原始 EXE。投稿的 Compatibility 章节称这 7 个版本均在翼龙 15 Pro（2024，AMD 8745H + RTX 4060 Laptop GPU）上成功刷写，但 Validation 章节仍写未做刷写测试。此处保留投稿者反馈，不作为独立验证；其他配置的兼容性及与已有 ZIP 的内容一致性尚未确认。

## 海外参考

- **海外同平台机型：** TUXEDO Stellaris Slim 15 Gen6（AMD），主板标识同为 `GMxHGxx`：[TUXEDO 官方产品页](https://www.tuxedocomputers.com/en/TUXEDO-Stellaris-Slim-15-Gen6-AMD.tuxedo) / [TUXEDO 官方 Windows 驱动下载入口](https://mytuxedo.de/index.php/s/ZeB8FTf8CrpEtJr)（进入后选择对应机型）。
- **翼龙 15 Pro（2024）海外参考机型：** XMG CORE 15 (M24 / `XCO15M24`)，官方服务手册文件名标识 `GM5HGxA`，符合 `GMxHGxx` 平台通配范围；XMG 于 2026-05-11 公布 BIOS `N.1.09A10` / EC `1.16.00`：[XMG 官方驱动及固件下载](https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/)。仅供平台及版本参考，不代表跨品牌固件可直接刷写。感谢 [@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20421606) 提供链接。
- **@xmsjx 补充的海外参考机型：** Slimbook Creative（Ryzen 8845HS），[Slimbook 驱动下载目录](https://cloud.slimbook.com/s/download?dir=/Laptops/Creative/Ryzen-8845HS/)。投稿者还提供了翼龙 15 Pro（2024，AMD 8745H + RTX 4060 Laptop GPU）[单机跨品牌刷写反馈](https://github.com/YYplus/Mechrevo-BIOS/pull/13#issuecomment-7736146500)，仅作社区资料，不代表推荐刷写海外固件；本仓库不归档其他品牌固件文件。
