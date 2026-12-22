# 机械革命 耀世 16 Super

[简体中文](README.md) | [English](README_EN.md)

## 机型信息

| 项目 | 信息 |
|---|---|
| 机型 | 耀世 16 Super（2024） |
| 已知配置 | Intel Core i9-14900HX + GeForce RTX 4080 Laptop GPU（12 GB） |
| 主板型号 | `GM6IX8B` |
| BIOS 平台 / 固件前缀 | `GMxIX9x`（实测 System ROM ID：`GMxIX9xN`） |
| 原机 BIOS 版本 | `N.1.10MRO09` |
| 已归档 BIOS 版本 | `N.1.11MRO10`（文件名） |
| `N.1.10MRO09` BIOS 日期 | 2025-01-07（用户报告） |
| EC | `unknown` |

## BIOS

| 版本 | 文件 | 官方来源 |
|---|---|---|
| `N.1.11MRO10` | [`GMxIX9xN111MRO10_CAP.exe`](firmware/GMxIX9xN111MRO10_CAP.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxIX9xN111MRO10_CAP.EXE) |

## 实测与反馈

- @Icather 的[实测记录](https://github.com/YYplus/Mechrevo-BIOS/issues/3#issuecomment-7189742406)显示，`GM6IX8B` 主板的 System ROM ID 为 `GMxIX9xN`。
- 毁灭者（i9-14900HX + RTX 4080）用户反馈，客服提供的固件解决了狂暴模式下的蓝屏重启。原帖写的是 `N.1.10MRO10`，下载文件名标注 `N.1.11MRO10`。
- 2026-12-15，[@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20422165) 反馈更新至 `N.1.11MRO10` 后实测 CPU 微码为 `0x136`，并称 IX8（RTX 4080）和 IX9（RTX 4090）共用该版 BIOS。

## 海外参考

- **海外参考机型：** XMG NEO 16 (E24 / `XNE16E24`)，服务手册主板系列 `GM6IXxB`；RTX 4080 / 4090 固件分支已知版本为 `N1.10A13` / EC `1.15.00`：[XMG 官方驱动下载](https://download.schenker-tech.de/package/xmg-neo-16-17-e24-xne16e24-xne17e24/)。
