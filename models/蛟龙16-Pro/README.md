# 机械革命 蛟龙 16 Pro

[简体中文](README.md) | [English](README_EN.md)

## 系列信息

| 平台 / 配置 | 当前已知 BIOS | EC |
|---|---|---|
| 2023 款 / `MRID6-23`（Ryzen 9 7945HX + RTX 4060） | `MRID6_23_V40` | `unknown` |
| 2023 款 / `MRID6-23`（Ryzen 7 7745HX + RTX 4050） | `MRID6_23_C_V02`（暂无升级包） | `MRID6ECV01` |
| `X6DR5xxK`（2025，已知推送配置：Ryzen 9 8945HX + RTX 5070 Ti） | `N.1.49MRO58` | `unknown` |
| 2025 款 / `X6FR55xx`（Ryzen 9 9955HX + RTX 5070 Ti，社区提供配置） | `N.1.40MRO57`（新版本线索） | `unknown` |

### 2023 款 C 线 BIOS（社区芯片备份）

感谢 @mqwer76 在 [Discussion #2](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20557465) 中提供 R7 7745HX + RTX 4050 Laptop 机型的 BIOS 页面读数。出厂 BIOS 为 `MRID6_23_C_V02`，EC 为 `MRID6ECV01`，AGESA 为 `DragonRangePI-FL1 1.0.0.3d`，CPU 微码为 `0x0A601206`。页面显示的 BIOS 日期为 2025-03-20，发布日期未知。

2026-12-20，@mqwer76 补充了 32 MiB 的 SPI 芯片备份。备份的 `$BVDT$` 记录中可见 `MRID6_23_C_V02` 和 `VORTEX-DRAGONRANGE`。备份仍包含自定义 BIOS 设置和设备相关的启动数据，仓库仅记录版本信息，不分发该镜像。

> [!WARNING]
> **请勿将这份芯片备份直接刷入其他机器。** 该文件并非官方升级包。
>
> 投稿者表示，客服仅提供了 `MRID6_23_P_V39`，本人未刷写。该版本及仓库中的 V40 与 C 线的兼容性均未确认，请勿仅凭平台名称相同就替代刷写。

## BIOS

| 平台 | 版本 | 文件 | 官方来源 |
|---|---|---|---|
| `MRID6-23`（2023） | `MRID6_23_V40` | [`MRID6_23_V40.exe`](firmware/MRID6_23_V40.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V40.exe) |
| `X6DR5xxK` | `N.1.49MRO58` | [`X6DR5xxKN149MRO58_CAP.EXE`](firmware/X6DR5xxKN149MRO58_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/GX_AMDDragon/X6DR5xxKN149MRO58_CAP.EXE) |
| `X6DR5xxK` | `N.1.40MRO56` | [`X6DR5xxKN140MRO56_CAP.EXE`](firmware/X6DR5xxKN140MRO56_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6DR5xxKN140MRO56_CAP.EXE) |
| `X6DR5xxK` | `N.1.16MRO14` | [`X6DR5xxKN116MRO14_CAP.zip`](firmware/X6DR5xxKN116MRO14_CAP.zip) | `unknown`；[社区 ZIP](https://github.com/user-attachments/files/36099525/X6DR5xxKN116MRO14_CAP.zip) |
| `X6FR55xx` | `N.1.40MRO57` | [`X6FR55xxN140MRO57_CAP.EXE`](firmware/X6FR55xxN140MRO57_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6FR55xxN140MRO57_CAP.EXE) |
| `X6FR55xx` | `N.1.39MRO55` | [`X6FR55xxN139MRO55_CAP.EXE`](firmware/X6FR55xxN139MRO55_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2025/TBIOS/X6FR55xxN139MRO55_CAP.EXE) |

## 实测与反馈

- `MRID6_23_V40`：更新后首次重启可能较慢（用户反馈）。
- `N.1.49MRO58`：@Blackstone234 提供控制中心推送记录（[Issue #1](https://github.com/YYplus/Mechrevo-BIOS/issues/1#issuecomment-6741848173)）。

- `N.1.40MRO57`：[@Jyanheron](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20175145) 提供的 2025 款蛟龙 16 Pro（Ryzen 9 9955HX + RTX 5070 Ti，`X6FR55xx`）较新版本线索，是否为官方最新版本及实际兼容性尚未验证。

- `N.1.16MRO14`：[@Blackstone234](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20263154) 提供了此前保存的 2025 款蛟龙 16 Pro（Ryzen 9 8945HX + RTX 5070 Ti，`X6DR5xxK`）出厂 BIOS 固件，官方原始下载地址已无法提供。版本号来自 ZIP 文件名，发布日期、包内信息、EC 配套及实际刷写兼容性尚未独立验证。社区 ZIP 已按原文件名归档，并保留原附件地址。

## 海外参考

- **海外相近平台参考（2025 / `X6FR55xx`）：** XMG NEO 16 (A25 / `XNE16A25`)，同有 Ryzen 9 9955HX + RTX 5070 Ti 配置，服务手册为 `X6xx5xxY` 系列：[XMG 官方驱动下载](https://download.schenker-tech.de/package/xmg-neo-16-a25-xne16a25/)。
