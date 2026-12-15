# MECHREVO GMxHGxx Platform (Yilong 15 Pro / Jiaolong 16S)

[简体中文](README.md) | [English](README_EN.md)

## Platform information

| Item | Value |
|---|---|
| Applicable models | Yilong 15 Pro (2024), Jiaolong 16S |
| BIOS platform | `GMxHGxx` |
| EC | `1.15` (N.1.09MRO19 ZIP filename); otherwise `unknown` |

## BIOS

| Version | File | Official source |
|---|---|---|
| `N.1.10MRO28` | [`GMxHGxxN110MRO28_CAP.EXE`](firmware/GMxHGxxN110MRO28_CAP.EXE) / [`GMxHGxxN110MRO28_CAP.zip`](firmware/GMxHGxxN110MRO28_CAP.zip) (community ZIP) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxHGxxN110MRO28_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846982/GMxHGxxN110MRO28_CAP.zip) |
| `N.1.09MRO19` | [`BIOS_N.1.09MRO19_EC_1.15.zip`](firmware/BIOS_N.1.09MRO19_EC_1.15.zip) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/BIOS_N.1.09MRO19_EC_1.15.zip) / [community ZIP](https://github.com/user-attachments/files/35846979/BIOS_N.1.09MRO19_EC_1.15.zip) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.zip`](firmware/GMxHGxxN108MRO50_CAP.zip) (community ZIP; official EXE not archived) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846947/GMxHGxxN108MRO50_CAP.zip) |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.zip`](firmware/GMxHGxxN107MRO12_CAP.zip) (community ZIP; official EXE not archived) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846994/GMxHGxxN107MRO12_CAP.zip) |

- [Discussion #2](https://github.com/YYplus/Mechrevo-BIOS/discussions/2): the three earlier releases were submitted for the 2024 Yilong 15 Pro. Compatibility of those releases with Jiaolong 16S has not been independently confirmed. EC 1.15 is stated in the N.1.09MRO19 package filename; its contents and pairing have not been independently verified. Uploaded community ZIPs are preserved as supplied; their contents have not been compared with the official packages. The N.1.10MRO28 official EXE remains the canonical archive; the separately supplied ZIP is retained without assuming identical contents.

## Overseas references

- **Overseas model sharing the platform:** TUXEDO Stellaris Slim 15 Gen6 (AMD), motherboard identifier `GMxHGxx`: [official TUXEDO product page](https://www.tuxedocomputers.com/en/TUXEDO-Stellaris-Slim-15-Gen6-AMD.tuxedo) / [official TUXEDO Windows driver portal](https://mytuxedo.de/index.php/s/ZeB8FTf8CrpEtJr) (select the corresponding model).
- **Overseas reference model for Yilong 15 Pro (2024):** XMG CORE 15 (M24 / `XCO15M24`); the official service manual filename identifies `GM5HGxA`, which matches the `GMxHGxx` platform wildcard pattern. XMG announced BIOS `N.1.09A10` / EC `1.16.00` on 2026-05-11: [official XMG driver and firmware downloads](https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/). For platform and version reference only; cross-brand flashing compatibility is not established.
