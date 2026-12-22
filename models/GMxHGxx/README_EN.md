# MECHREVO GMxHGxx Platform (Yilong 15 Pro / Jiaolong 16S)

[简体中文](README.md) | [English](README_EN.md)

## Platform information

| Item | Value |
|---|---|
| Applicable models | Yilong 15 Pro (2024), Jiaolong 16S |
| BIOS platform | `GMxHGxx` |
| EC | `1.15` (from the `N.1.09MRO19` ZIP filename) |

## BIOS

| Version | File | Source |
|---|---|---|
| `N.1.10MRO28` | [`GMxHGxxN110MRO28_CAP.EXE`](firmware/GMxHGxxN110MRO28_CAP.EXE) / [`GMxHGxxN110MRO28_CAP.zip`](firmware/GMxHGxxN110MRO28_CAP.zip) (community ZIP) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxHGxxN110MRO28_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846982/GMxHGxxN110MRO28_CAP.zip) |
| `N.1.09MRO19` | [`GMxHGxxN109MRO19_CAP.EXE`](firmware/GMxHGxxN109MRO19_CAP.EXE) | Community contribution |
| `N.1.09MRO19` | [`BIOS_N.1.09MRO19_EC_1.15.zip`](firmware/BIOS_N.1.09MRO19_EC_1.15.zip) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/BIOS_N.1.09MRO19_EC_1.15.zip) / [community ZIP](https://github.com/user-attachments/files/35846979/BIOS_N.1.09MRO19_EC_1.15.zip) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.EXE`](firmware/GMxHGxxN108MRO50_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.zip`](firmware/GMxHGxxN108MRO50_CAP.zip) (community ZIP) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846947/GMxHGxxN108MRO50_CAP.zip) |
| `N.1.08MRO16` | [`GMxHGxxN108MRO16_CAP.EXE`](firmware/GMxHGxxN108MRO16_CAP.EXE) | Community contribution |
| `N.1.08MRO15` | [`GMxHGxxN108MRO15_CAP.EXE`](firmware/GMxHGxxN108MRO15_CAP.EXE) | Community contribution |
| `N.1.08MRO14` | [`GMxHGxxN108MRO14_CAP.EXE`](firmware/GMxHGxxN108MRO14_CAP.EXE) | Community contribution |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.exe`](firmware/GMxHGxxN107MRO12_CAP.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.zip`](firmware/GMxHGxxN107MRO12_CAP.zip) (community ZIP) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846994/GMxHGxxN107MRO12_CAP.zip) |
| `N.1.06MRO11` | [`GMxHGxxN106MRO11_CAP.exe`](firmware/GMxHGxxN106MRO11_CAP.exe) | Community contribution |

- [@ajszsj](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20126173) contributed three earlier releases and four ZIPs for the 2024 Yilong 15 Pro. The archive includes both the official MECHREVO EXE and the community ZIP for `N.1.10MRO28`.
- In [PR #13](https://github.com/YYplus/Mechrevo-BIOS/pull/13), @xmsjx contributed seven original MECHREVO MRO executables and reported successfully flashing all seven on a 2024 Yilong 15 Pro with an AMD 8745H and RTX 4060 Laptop GPU.

## Overseas references

- **Overseas model sharing the platform:** TUXEDO Stellaris Slim 15 Gen6 (AMD), motherboard identifier `GMxHGxx`: [official TUXEDO product page](https://www.tuxedocomputers.com/en/TUXEDO-Stellaris-Slim-15-Gen6-AMD.tuxedo) / [official TUXEDO Windows driver portal](https://mytuxedo.de/index.php/s/ZeB8FTf8CrpEtJr) (select the corresponding model).
- **XMG CORE 15** (M24 / `XCO15M24`) uses the identifier `GM5HGxA` in its service manual filename, matching `GMxHGxx`. XMG announced BIOS `N.1.09A10` and EC `1.16.00` on 2026-05-11. Thanks to [@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20421606) for the link to [official XMG driver and firmware downloads](https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/).
- **Slimbook Creative** (Ryzen 8845HS). @xmsjx shared the [Slimbook driver directory](https://cloud.slimbook.com/s/download?dir=/Laptops/Creative/Ryzen-8845HS/) and [flash results for XMG and Slimbook firmware](https://github.com/YYplus/Mechrevo-BIOS/pull/13#issuecomment-7736146500) on a 2024 Yilong 15 Pro with an AMD 8745H and RTX 4060 Laptop GPU.
