# 机械革命 极光 X

[简体中文](README.md) | [English](README_EN.md)

## 机型信息

| 项目 | 信息 |
|---|---|
| 机型 | 极光 X（2024） |
| 已知 BIOS 平台 / 固件前缀 | `GMxIR7x` / `GMxxQxC` |
| 主板型号 | `unknown` |
| 已知 BIOS 版本 | `GMxIR7x`：`N.1.05MRO09`（测试目录来源） / `N.1.06MRO14` / `N.2.02MRO23`；`GMxxQxC`：`N.1.04MRO13` / `N.1.04MRO11` |
| EC | `1.19`（`GMxxQxC` / `N.1.04MRO11` 配套版本，投稿者报告）；其他版本 `unknown` |

## BIOS

| 平台 / 固件前缀 | 版本 | 文件 | 官方来源 |
|---|---|---|---|
| `GMxIR7x` | `N.1.05MRO09` | [`GMxIR7xN105MRO09_CAP.EXE`](firmware/GMxIR7xN105MRO09_CAP.EXE) | [机械革命（社区提供链接）](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/Test/GMxIR7xN105MRO09_CAP.EXE) |
| `GMxIR7x` | `N.1.06MRO14` | [`GMxIR7xN106MRO14_CAP.exe`](firmware/GMxIR7xN106MRO14_CAP.exe) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_H55_8L/GMxIR7xN106MRO14_CAP.EXE) |
| `GMxIR7x` | `N.2.02MRO23` | [`GMxIR7xN202MRO23_CAP.EXE`](firmware/GMxIR7xN202MRO23_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_H55_8L/GMxIR7xN202MRO23_CAP.EXE) |
| `GMxxQxC` | `N.1.04MRO13` | [`GMxxQxCN104MRO13_CAP.EXE`](firmware/GMxxQxCN104MRO13_CAP.EXE) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_Refresh_10L_8LJK16PRO/GMxxQxCN104MRO13_CAP.EXE) |
| `GMxxQxC` | `N.1.04MRO11` | [`N.1.04MRO11_EC_1.19.zip`](firmware/N.1.04MRO11_EC_1.19.zip) | [机械革命官方](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/N.1.04MRO11_EC_1.19.zip) |

贡献者：@pmyy-wt（[#12](https://github.com/YYplus/Mechrevo-BIOS/issues/12)）、@baby170303（[#6](https://github.com/YYplus/Mechrevo-BIOS/issues/6) / [#10](https://github.com/YYplus/Mechrevo-BIOS/issues/10) / [#11](https://github.com/YYplus/Mechrevo-BIOS/issues/11)）

[@baby170303](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-19914257) 提供了 Core i7-12800HX + RTX 4070 极速版对应的 `N.1.06MRO14` 下载链接，刷写兼容性尚未独立验证。

- `N.1.05MRO09`：机械革命域名链接来自[贴吧帖子](https://tieba.baidu.com/p/9552813086)及 [Microsoft Q&A](https://learn.microsoft.com/zh-cn/answers/questions/5681124/windows11-tpm-wmi-1801)。原文件已由维护者上传归档，来源路径含 `Test`；尚未独立比对官方下载文件、验证内部版本及具体硬件兼容性。[另一论坛帖子](https://bbs.azurekiln.cn/forum.php?mod=viewthread&tid=56)提及极光 X PR 版的同版本固件，并有评论称已撤包；不能据此确认本链接当前状态。

- `N.1.04MRO11`：@pmyy-wt 在 [Issue #12](https://github.com/YYplus/Mechrevo-BIOS/issues/12) 提供 2024 款极光 X（`GMxxQxC`）历史版本，报告配套 EC 为 `1.19`，所述 BIOS 文件名为 `GMxxQxCN104MRO11_CAP.EXE`。官方下载链接对应整个 ZIP 包，按该 ZIP 原始名称记录；原始 ZIP 已由维护者上传归档，未独立比对官方下载文件、核实包内 BIOS/EC 文件、发布日期及实际刷写兼容性。感谢投稿者提供固件线索。
