# MECHREVO Jiguang X

[简体中文](README.md) | [English](README_EN.md)

## Model information

| Item | Value |
|---|---|
| Model | Jiguang X (2024) |
| Known BIOS platform / filename prefix | `GMxIR7x` / `GMxxQxC` |
| Motherboard model | `unknown` |
| Known BIOS versions | `GMxIR7x`: `N.1.05MRO09` (Test directory source) / `N.1.06MRO14` / `N.2.02MRO23`; `GMxxQxC`: `N.1.04MRO13` / `N.1.04MRO11` |
| EC | `1.19` (reported pairing for `GMxxQxC` / `N.1.04MRO11`); other versions `unknown` |

## BIOS

| Platform / filename prefix | Version | File | Official source |
|---|---|---|---|
| `GMxIR7x` | `N.1.05MRO09` | [`GMxIR7xN105MRO09_CAP.EXE`](firmware/GMxIR7xN105MRO09_CAP.EXE) | [MECHREVO (reported link)](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/Test/GMxIR7xN105MRO09_CAP.EXE) |
| `GMxIR7x` | `N.1.06MRO14` | [`GMxIR7xN106MRO14_CAP.exe`](firmware/GMxIR7xN106MRO14_CAP.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_H55_8L/GMxIR7xN106MRO14_CAP.EXE) |
| `GMxIR7x` | `N.2.02MRO23` | [`GMxIR7xN202MRO23_CAP.EXE`](firmware/GMxIR7xN202MRO23_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_H55_8L/GMxIR7xN202MRO23_CAP.EXE) |
| `GMxxQxC` | `N.1.04MRO13` | [`GMxxQxCN104MRO13_CAP.EXE`](firmware/GMxxQxCN104MRO13_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/RPL_Refresh_10L_8LJK16PRO/GMxxQxCN104MRO13_CAP.EXE) |
| `GMxxQxC` | `N.1.04MRO11` | [`N.1.04MRO11_EC_1.19.zip`](firmware/N.1.04MRO11_EC_1.19.zip) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/N.1.04MRO11_EC_1.19.zip) |

Contributors: @pmyy-wt ([#12](https://github.com/YYplus/Mechrevo-BIOS/issues/12)), @baby170303 ([#6](https://github.com/YYplus/Mechrevo-BIOS/issues/6) / [#10](https://github.com/YYplus/Mechrevo-BIOS/issues/10) / [#11](https://github.com/YYplus/Mechrevo-BIOS/issues/11)).

[@baby170303](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-19914257) reported `N.1.06MRO14` for the Core i7-12800HX + RTX 4070 极速版 configuration. Flash compatibility remains unverified.

- `N.1.05MRO09`: The MECHREVO-domain URL is reported in a [Tieba thread](https://tieba.baidu.com/p/9552813086) and a [Microsoft Q&A thread](https://learn.microsoft.com/zh-cn/answers/questions/5681124/windows11-tpm-wmi-1801). The original named file has been uploaded by the maintainer and archived. The source path contains `Test`; equivalence to the vendor download, internal version and exact hardware compatibility have not been independently verified. A [separate forum thread](https://bbs.azurekiln.cn/forum.php?mod=viewthread&tid=56) reports the same version for Jiguang X PR and includes a comment claiming withdrawal; this does not establish the current status of the listed URL.

- `N.1.04MRO11`: @pmyy-wt reports this historical firmware for Jiguang X (2024), `GMxxQxC`, in [Issue #12](https://github.com/YYplus/Mechrevo-BIOS/issues/12), with paired EC `1.19` and reported BIOS filename `GMxxQxCN104MRO11_CAP.EXE`. The vendor URL points to the complete ZIP package, indexed under its supplied ZIP filename. The original named ZIP has been uploaded by the maintainer and archived; equivalence to the vendor download, BIOS/EC contents, release date and flashing compatibility have not been independently verified. Thanks to the contributor for the firmware lead.
