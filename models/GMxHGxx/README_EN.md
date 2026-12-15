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
| `N.1.09MRO19` | [`GMxHGxxN109MRO19_CAP.EXE`](firmware/GMxHGxxN109MRO19_CAP.EXE) | no official URL found |
| `N.1.09MRO19` | [`BIOS_N.1.09MRO19_EC_1.15.zip`](firmware/BIOS_N.1.09MRO19_EC_1.15.zip) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/BIOS/BIOS_N.1.09MRO19_EC_1.15.zip) / [community ZIP](https://github.com/user-attachments/files/35846979/BIOS_N.1.09MRO19_EC_1.15.zip) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.EXE`](firmware/GMxHGxxN108MRO50_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) |
| `N.1.08MRO50` | [`GMxHGxxN108MRO50_CAP.zip`](firmware/GMxHGxxN108MRO50_CAP.zip) (community ZIP; official EXE not archived) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN108MRO50_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846947/GMxHGxxN108MRO50_CAP.zip) |
| `N.1.08MRO16` | [`GMxHGxxN108MRO16_CAP.EXE`](firmware/GMxHGxxN108MRO16_CAP.EXE) | no official URL found |
| `N.1.08MRO15` | [`GMxHGxxN108MRO15_CAP.EXE`](firmware/GMxHGxxN108MRO15_CAP.EXE) | no official URL found |
| `N.1.08MRO14` | [`GMxHGxxN108MRO14_CAP.EXE`](firmware/GMxHGxxN108MRO14_CAP.EXE) | no official URL found |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.EXE`](firmware/GMxHGxxN107MRO12_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) |
| `N.1.07MRO12` | [`GMxHGxxN107MRO12_CAP.zip`](firmware/GMxHGxxN107MRO12_CAP.zip) (community ZIP; official EXE not archived) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2024/YL15P/GMxHGxxN107MRO12_CAP.EXE) / [community ZIP](https://github.com/user-attachments/files/35846994/GMxHGxxN107MRO12_CAP.zip) |
| `N.1.06MRO11` | [`GMxHGxxN106MRO11_CAP.exe`](firmware/GMxHGxxN106MRO11_CAP.exe) | no official URL found |

- [Discussion #2](https://github.com/YYplus/Mechrevo-BIOS/discussions/2): the three earlier releases were submitted for the 2024 Yilong 15 Pro. Compatibility of those releases with Jiaolong 16S has not been independently confirmed. EC 1.15 is stated in the N.1.09MRO19 package filename; its contents and pairing have not been independently verified. Uploaded community ZIPs are preserved as supplied; their contents have not been compared with the official packages. The N.1.10MRO28 official EXE remains the canonical archive; the separately supplied ZIP is retained without assuming identical contents.
- The `N.1.06MRO11`, `N.1.08MRO14`, `N.1.08MRO15`, `N.1.08MRO16` and `N.1.09MRO19` EXEs were collected by the community; no valid official download URL was found, and their contents and EC pairing have not been checked.

## Same-platform reference firmware (XMG / Slimbook)

Same-chassis, same `GMxHGxx` platform firmware from overseas models. Community reference only; compatibility with Yilong 15 Pro has not been independently verified.

| Source | Version (BIOS + EC) | File |
|---|---|---|
| XMG CORE 15 (M24) `XCO15M24` | `N1.07A04` + EC 1.12.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.07A04_EC-1.12.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.07A04_EC-1.12.00.zip) |
| XMG CORE 15 (M24) `XCO15M24` | `N1.08A06` + EC 1.15.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.08A06_EC-1.15.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.08A06_EC-1.15.00.zip) |
| XMG CORE 15 (M24) `XCO15M24` | `N1.09A07` + EC 1.16.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A07_EC-1.16.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A07_EC-1.16.00.zip) |
| XMG CORE 15 (M24) `XCO15M24` | `N1.09A08` + EC 1.16.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A08_EC-1.16.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A08_EC-1.16.00.zip) |
| XMG CORE 15 (M24) `XCO15M24` | `N1.09A09` + EC 1.16.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A09_EC-1.16.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A09_EC-1.16.00.zip) |
| XMG CORE 15 (M24) `XCO15M24` | `N1.09A10` + EC 1.16.00 | [`Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A10_EC-1.16.00.zip`](firmware/Firmware_XMG-CORE_M24_XCO15M24_BIOS-N1.09A10_EC-1.16.00.zip) |
| Slimbook Creative | `N.1.09GOS02` + EC 1.17.00 | [`Creative_AMD8845HS_BIOS_N.1.09GOS02_EC_1.17.00.zip`](firmware/Creative_AMD8845HS_BIOS_N.1.09GOS02_EC_1.17.00.zip) |

- XMG CORE 15 (M24) download page: https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/
- Slimbook Creative (Ryzen 8845HS) download directory: https://cloud.slimbook.com/s/download?dir=/Laptops/Creative/Ryzen-8845HS/

## Overseas references

- **Overseas model sharing the platform:** TUXEDO Stellaris Slim 15 Gen6 (AMD), motherboard identifier `GMxHGxx`: [official TUXEDO product page](https://www.tuxedocomputers.com/en/TUXEDO-Stellaris-Slim-15-Gen6-AMD.tuxedo) / [official TUXEDO Windows driver portal](https://mytuxedo.de/index.php/s/ZeB8FTf8CrpEtJr) (select the corresponding model).
- **Overseas reference model for Yilong 15 Pro (2024):** XMG CORE 15 (M24 / `XCO15M24`); the official service manual filename identifies `GM5HGxA`, which matches the `GMxHGxx` platform wildcard pattern. XMG announced BIOS `N.1.09A10` / EC `1.16.00` on 2026-05-11: [official XMG driver and firmware downloads](https://download.schenker-tech.de/package/xmg-core-15-m24-xco15m24/). For platform and version reference only; cross-brand flashing compatibility is not established.
