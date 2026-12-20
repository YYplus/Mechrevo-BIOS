# 机械革命 耀世 16 Super

[简体中文](README.md) | [English](README_EN.md)

## 机型信息

| 项目 | 信息 |
|---|---|
| 机型 | 耀世 16 Super（2024） |
| 已知配置 | Intel Core i9-14900HX + GeForce RTX 4080 Laptop GPU（12 GB） |
| 主板型号 | `GM6IX8B` |
| BIOS 平台 / 固件前缀 | `GMxIX9x`（实测 System ROM ID：`GMxIX9xN`） |
| 原机 BIOS 版本 | `N.1.10MRO09`（仅版本信息，无独立固件包） |
| 已归档 BIOS 版本 | `N.1.11MRO10`（文件名） |
| `N.1.10MRO09` BIOS 日期 | 2025-01-07（用户报告） |
| EC | `unknown` |

## BIOS

| 版本 | 文件 | 官方来源 |
|---|---|---|
| `N.1.11MRO10` | [`GMxIX9xN111MRO10_CAP.exe`](firmware/GMxIX9xN111MRO10_CAP.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxIX9xN111MRO10_CAP.EXE) |

## 实测与反馈

- @Icather [实测反馈](https://github.com/YYplus/Mechrevo-BIOS/issues/3#issuecomment-7189742406)：主板 `GM6IX8B` 的 System ROM ID 为 `GMxIX9xN`，该设备尚未实测 `N.1.11MRO10`。维护者确认 `N.1.10MRO09` 为原机 BIOS 版本，无可供归档的独立文件或下载链接。
- 毁灭者（i9-14900HX + RTX 4080）：用户反馈客服固件解决狂暴模式蓝屏重启，原帖版本与文件名不一致。

- 2026-12-15，[@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20422165) 反馈更新至 `N.1.11MRO10` 后实测 CPU 微码为 `0x136`，并称 IX8（RTX 4080）和 IX9（RTX 4090）可使用同一版 BIOS。仓库尚未独立验证微码和两种配置的兼容性。

## 海外参考

- **海外参考机型：** XMG NEO 16 (E24 / `XNE16E24`)，服务手册主板系列 `GM6IXxB`；RTX 4080 / 4090 固件分支已知版本为 `N1.10A13` / EC `1.15.00`：[XMG 官方驱动下载](https://download.schenker-tech.de/package/xmg-neo-16-17-e24-xne16e24-xne17e24/)。
