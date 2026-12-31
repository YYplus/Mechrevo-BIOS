# MECHREVO Jiaolong 16 Pro

[简体中文](README.md) | [English](README_EN.md)

## Series information

| Platform / configuration | Current known BIOS | EC |
|---|---|---|
| 2023 / `MRID6-23` (Ryzen 9 7945HX + RTX 4060) | `MRID6_23_V40` | `0.40` |
| 2023 / `MRID6-23` (Ryzen 7 7745HX + RTX 4050) | `MRID6_23_C_V02` (factory version record) | `MRID6ECV01` |
| `X6DR5xxK` (2025, known update configuration: Ryzen 9 8945HX + RTX 5070 Ti) | `N.1.49MRO58` | `unknown` |
| 2025 / `X6FR55xx` (Ryzen 9 9955HX + RTX 5070 Ti) | `N.1.40MRO57` | `unknown` |

### EC versions for the 2023 model (V33 and V40)

[@Infinifar](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20916335) shared the official V33 download link and the EC readings for both versions. They successfully booted Linux after upgrading from V33 to V40 on an `MRID6-23` system with a Ryzen 9 7945HX and RTX 4060 Laptop GPU.

| BIOS | EC version reported by DMI | `ECVer` in the updater's `BIOS.bin` |
|---|---|---|
| `MRID6_23_V40` | `0.40` | `00.28.00.00` |
| `MRID6_23_V33` | `0.33` | `00.21.00.00` |

### 2023 C-series BIOS (community SPI backup)

@mqwer76 shared the [BIOS screen readings](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20557465) for the Ryzen 7 7745HX + RTX 4050 Laptop variant. The screen showed factory BIOS `MRID6_23_C_V02` dated 2025-03-20, EC `MRID6ECV01`, AGESA `DragonRangePI-FL1 1.0.0.3d` and CPU microcode `0x0A601206`.

On 2026-12-20, @mqwer76 supplied a 32 MiB SPI backup. Its `$BVDT$` record contains `MRID6_23_C_V02` and `VORTEX-DRAGONRANGE`. The backup contains BIOS settings and boot data specific to the original device, so the archive retains only the version record.

Support separately supplied `MRID6_23_P_V39`. The update report for `MRID6_23_V40` below covers the Ryzen 9 7945HX + RTX 4060 configuration.

## BIOS

| Platform | Version | File | Source |
|---|---|---|---|
| `MRID6-23` (2023) | `MRID6_23_V40` | [`MRID6_23_V40.exe`](firmware/MRID6_23_V40.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V40.exe) |
| `MRID6-23` (2023) | `MRID6_23_V33` | [`MRID6_23_V33.exe`](firmware/MRID6_23_V33.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V33.exe) |
| `X6DR5xxK` | `N.1.49MRO58` | [`X6DR5xxKN149MRO58_CAP.EXE`](firmware/X6DR5xxKN149MRO58_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/GX_AMDDragon/X6DR5xxKN149MRO58_CAP.EXE) |
| `X6DR5xxK` | `N.1.40MRO56` | [`X6DR5xxKN140MRO56_CAP.EXE`](firmware/X6DR5xxKN140MRO56_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6DR5xxKN140MRO56_CAP.EXE) |
| `X6DR5xxK` | `N.1.16MRO14` | [`X6DR5xxKN116MRO14_CAP.zip`](firmware/X6DR5xxKN116MRO14_CAP.zip) | [community ZIP](https://github.com/user-attachments/files/36099525/X6DR5xxKN116MRO14_CAP.zip) |
| `X6FR55xx` | `N.1.40MRO57` | [`X6FR55xxN140MRO57_CAP.EXE`](firmware/X6FR55xxN140MRO57_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6FR55xxN140MRO57_CAP.EXE) |
| `X6FR55xx` | `N.1.39MRO55` | [`X6FR55xxN139MRO55_CAP.EXE`](firmware/X6FR55xxN139MRO55_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2025/TBIOS/X6FR55xxN139MRO55_CAP.EXE) |

## User reports

- A user reported a slower first restart after updating to `MRID6_23_V40`. Subsequent restarts were normal.
- `N.1.49MRO58`: Control Center update reported by @Blackstone234 ([Issue #1](https://github.com/YYplus/Mechrevo-BIOS/issues/1#issuecomment-6741848173)).
- [@Jyanheron](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20175145) shared the `N.1.40MRO57` download for the `X6FR55xx` platform (2025, Ryzen 9 9955HX + RTX 5070 Ti).
- [@Blackstone234](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20263154) shared a factory BIOS ZIP for the `X6DR5xxK` platform (2025, Ryzen 9 8945HX + RTX 5070 Ti). The ZIP filename indicates `N.1.16MRO14`.

## Overseas references

- **Related overseas platform reference (2025 / `X6FR55xx`):** XMG NEO 16 (A25 / `XNE16A25`), also offered with Ryzen 9 9955HX + RTX 5070 Ti; service-manual family `X6xx5xxY`: [official XMG driver downloads](https://download.schenker-tech.de/package/xmg-neo-16-a25-xne16a25/).
