# 机械革命 蛟龙 16 Pro

[简体中文](README.md) | [English](README_EN.md)

## 系列信息

| 平台 / 配置 | 当前已知 BIOS | EC |
|---|---|---|
| 2023 款 / `MRID6-23`（Ryzen 9 7945HX + RTX 4060） | `MRID6_23_V40` | `0.40` |
| 2023 款 / `MRID6-23`（Ryzen 7 7745HX + RTX 4050） | `MRID6_23_C_V02`（出厂版本记录） | `MRID6ECV01` |
| `X6DR5xxK`（2025，已知推送配置：Ryzen 9 8945HX + RTX 5070 Ti） | `N.1.49MRO58` | `unknown` |
| 2025 款 / `X6FR55xx`（Ryzen 9 9955HX + RTX 5070 Ti） | `N.1.40MRO57` | `unknown` |

### 2023 款 V33 与 V40 的 EC 版本

[@Infinifar](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20916335) 提供了 V33 的官方下载链接和两版 EC 记录。该用户在 `MRID6-23`（Ryzen 9 7945HX + RTX 4060 Laptop）上从 V33 升级至 V40 后，成功启动了 Linux。

| BIOS | 系统 DMI 显示的 EC 版本 | 更新包内 `BIOS.bin` 的 `ECVer` |
|---|---|---|
| `MRID6_23_V40` | `0.40` | `00.28.00.00` |
| `MRID6_23_V33` | `0.33` | `00.21.00.00` |

### 2023 款 C 线 BIOS（社区芯片备份）

@mqwer76 在 [Discussion #2](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20557465) 中分享了 Ryzen 7 7745HX + RTX 4050 Laptop 机型的 BIOS 页面。出厂 BIOS 为 `MRID6_23_C_V02`，页面日期为 2025-03-20，EC 为 `MRID6ECV01`，AGESA 为 `DragonRangePI-FL1 1.0.0.3d`，CPU 微码为 `0x0A601206`。

2026-12-20，@mqwer76 补充了 32 MiB 的 SPI 芯片备份。其中的 `$BVDT$` 记录包含 `MRID6_23_C_V02` 和 `VORTEX-DRAGONRANGE`。备份含原机 BIOS 设置和设备启动数据，仓库只保留版本记录。

客服另向投稿者提供了 `MRID6_23_P_V39`。下表的 `MRID6_23_V40` 对应 Ryzen 9 7945HX + RTX 4060 的更新记录。

## BIOS

| 平台 | 版本 | 文件 | 来源 |
|---|---|---|---|
| `MRID6-23`（2023） | `MRID6_23_V40` | [`MRID6_23_V40.exe`](firmware/MRID6_23_V40.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V40.exe) |
| `MRID6-23`（2023） | `MRID6_23_V33` | [`MRID6_23_V33.exe`](firmware/MRID6_23_V33.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V33.exe) |
| `X6DR5xxK` | `N.1.49MRO58` | [`X6DR5xxKN149MRO58_CAP.EXE`](firmware/X6DR5xxKN149MRO58_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/GX_AMDDragon/X6DR5xxKN149MRO58_CAP.EXE) |
| `X6DR5xxK` | `N.1.40MRO56` | [`X6DR5xxKN140MRO56_CAP.EXE`](firmware/X6DR5xxKN140MRO56_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6DR5xxKN140MRO56_CAP.EXE) |
| `X6DR5xxK` | `N.1.16MRO14` | [`X6DR5xxKN116MRO14_CAP.zip`](firmware/X6DR5xxKN116MRO14_CAP.zip) | [社区 ZIP](https://github.com/user-attachments/files/36099525/X6DR5xxKN116MRO14_CAP.zip) |
| `X6FR55xx` | `N.1.40MRO57` | [`X6FR55xxN140MRO57_CAP.EXE`](firmware/X6FR55xxN140MRO57_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6FR55xxN140MRO57_CAP.EXE) |
| `X6FR55xx` | `N.1.39MRO55` | [`X6FR55xxN139MRO55_CAP.EXE`](firmware/X6FR55xxN139MRO55_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2025/TBIOS/X6FR55xxN139MRO55_CAP.EXE) |

## 实测与反馈

- `MRID6_23_V40` 用户反馈更新后首次重启较慢，后续重启正常。
- `N.1.49MRO58`：@Blackstone234 提供控制中心推送记录（[Issue #1](https://github.com/YYplus/Mechrevo-BIOS/issues/1#issuecomment-6741848173)）。
- [@Jyanheron](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20175145) 提供了 `X6FR55xx` 平台（2025，Ryzen 9 9955HX + RTX 5070 Ti）的 `N.1.40MRO57` 下载链接。
- [@Blackstone234](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20263154) 提供了 `X6DR5xxK` 平台（2025，Ryzen 9 8945HX + RTX 5070 Ti）的出厂 BIOS 压缩包。ZIP 文件名标注版本为 `N.1.16MRO14`。

## 海外参考

- **海外相近平台参考（2025 / `X6FR55xx`）：** XMG NEO 16 (A25 / `XNE16A25`)，同有 Ryzen 9 9955HX + RTX 5070 Ti 配置，服务手册为 `X6xx5xxY` 系列：[XMG 官方驱动下载](https://download.schenker-tech.de/package/xmg-neo-16-a25-xne16a25/)。
