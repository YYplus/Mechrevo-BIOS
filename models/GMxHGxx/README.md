# 机械革命 GMxHGxx 平台（翼龙 15 Pro / 蛟龙 16S）

[简体中文](README.md) | [English](README_EN.md)

## 平台信息

| 项目 | 信息 |
|---|---|
| 适用机型 | 翼龙 15 Pro（2024）、蛟龙 16S |
| BIOS 平台 | `GMxHGxx` |
| EC | `1.15`（见 `N.1.09MRO19` 的 ZIP 文件名） |

## BIOS

| 版本 | 文件 | 来源 |
|---|---|---|
| `N.1.10MRO28` | [`GMxHGxxN110MRO28_CAP.EXE`](firmware/GMxHGxxN110MRO28_CAP.EXE) / [`GMxHGxxN110MRO28_CAP.zip`](firmware/GMxHGxxN110MRO28_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxHGxxN110MRO28_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846982/GMxHGxxN110MRO28_CAP.zip) |
| `N.1.09MRO19` | [`GMxHGxxN109MRO19_CAP.EXE`](firmware/GMxHGxxN109MRO19_CAP.EXE) | 社区投稿 |
| `N.1.09MRO19` | [`BIOS_N.1.09MRO19_EC_1.15.zip`](firmware/BIOS_N.1.09MRO19_EC_1.15.zip) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/BIOS_N.1.09MRO19_EC_1.15.zip) / [社区 ZIP](https://github.com/user-attachments/files/35846979/BIOS_N.1.09MRO19_EC_1.15.zip) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.EXE`](firmware/GMxHGxxN108MRO50_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.zip`](firmware/GMxHGxxN108MRO50_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846947/GMxHGxxN108MRO50_CAP.zip) |
| `N.1.08MRO16` | [`GMxHGxxN108MRO16_CAP.EXE`](firmware/GMxHGxxN108MRO16_CAP.EXE) | 社区投稿 |
| `N.1.08MRO15` | [`GMxHGxxN108MRO15_CAP.EXE`](firmware/GMxHGxxN108MRO15_CAP.EXE) | 社区投稿 |
| `N.1.08MRO14` | [`GMxHGxxN108MRO14_CAP.EXE`](firmware/GMxHGxxN108MRO14_CAP.EXE) | 社区投稿 |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.exe`](firmware/GMxHGxxN107MRO12_CAP.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.zip`](firmware/GMxHGxxN107MRO12_CAP.zip)（社区 ZIP） | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) / [社区 ZIP](https://github.com/user-attachments/files/35846994/GMxHGxxN107MRO12_CAP.zip) |
| `N.1.06MRO11` | [`GMxHGxxN106MRO11_CAP.exe`](firmware/GMxHGxxN106MRO11_CAP.exe) | 社区投稿 |

- [@ajszsj](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20126173) 提供了翼龙 15 Pro（2024）的三个早期版本和四个 ZIP 包。`N.1.10MRO28` 同时收录机械革命官方 EXE 和社区 ZIP。
- @xmsjx 在 [PR #13](https://github.com/YYplus/Mechrevo-BIOS/pull/13) 中提供了 7 个机械革命 MRO 版本的原始 EXE，并反馈这 7 个版本均在翼龙 15 Pro（2024，AMD 8745H + RTX 4060 Laptop GPU）上刷写成功。

## 海外参考

- **海外同平台机型：** TUXEDO Stellaris Slim 15 Gen6（AMD），主板标识同为 `GMxHGxx`：[TUXEDO 官方产品页](https://www.tuxedocomputers.com/en/TUXEDO-Stellaris-Slim-15-Gen6-AMD.tuxedo) / [TUXEDO 官方 Windows 驱动下载入口](https://mytuxedo.de/index.php/s/ZeB8FTf8CrpEtJr)（进入后选择对应机型）。
- **XMG CORE 15**（M24 / `XCO15M24`）的服务手册文件名标注 `GM5HGxA`，对应 `GMxHGxx` 平台。XMG 于 2026-05-11 公布 BIOS `N.1.09A10` 和 EC `1.16.00`。感谢 [@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20421606) 提供[XMG 官方驱动及固件下载](https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/)链接。
- **Slimbook Creative**（Ryzen 8845HS）。@xmsjx 提供了 [Slimbook 驱动目录](https://cloud.slimbook.com/s/download?dir=/Laptops/Creative/Ryzen-8845HS/)，并分享了在翼龙 15 Pro（2024，AMD 8745H + RTX 4060 Laptop GPU）上的 [XMG 和 Slimbook 固件刷写记录](https://github.com/YYplus/Mechrevo-BIOS/pull/13#issuecomment-7736146500)。
