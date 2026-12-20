# MECHREVO Jiaolong 16 Pro

[简体中文](README.md) | [English](README_EN.md)

## Series information

| Platform / configuration | Current known BIOS | EC |
|---|---|---|
| 2023 / `MRID6-23` (Ryzen 9 7945HX + RTX 4060) | `MRID6_23_V40` | `unknown` |
| 2023 / `MRID6-23` (Ryzen 7 7745HX + RTX 4050) | `MRID6_23_C_V02` (no update package) | `MRID6ECV01` |
| `X6DR5xxK` (2025, known update configuration: Ryzen 9 8945HX + RTX 5070 Ti) | `N.1.49MRO58` | `unknown` |
| 2025 / `X6FR55xx` (Ryzen 9 9955HX + RTX 5070 Ti, reported configuration) | `N.1.40MRO57` (reported newer version) | `unknown` |

### 2023 C-series BIOS (community SPI backup)

Thanks to @mqwer76 for the [BIOS screen readings](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20557465) from a Ryzen 7 7745HX + RTX 4050 Laptop system. The factory BIOS was `MRID6_23_C_V02` with EC `MRID6ECV01`, AGESA `DragonRangePI-FL1 1.0.0.3d` and CPU microcode `0x0A601206`. The BIOS screen showed 2025-03-20. The release date is unknown.

On 2026-12-20, @mqwer76 supplied a 32 MiB SPI chip backup. Its `$BVDT$` record contains `MRID6_23_C_V02` and `VORTEX-DRAGONRANGE`. The backup retains custom BIOS settings and device-specific boot data. The repository records only the version information and does not distribute this image.

> [!WARNING]
> **Do not flash this chip backup onto another machine.** It is not an official update package.
>
> The contributor received `MRID6_23_P_V39` from support but did not flash it. Compatibility with the C series is unconfirmed for both P_V39 and the archived V40. Do not use either as a substitute based on the platform name alone.

## BIOS

| Platform | Version | File | Official source |
|---|---|---|---|
| `MRID6-23` (2023) | `MRID6_23_V40` | [`MRID6_23_V40.exe`](firmware/MRID6_23_V40.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2023/JL16Pro/MRID6_23_V40.exe) |
| `X6DR5xxK` | `N.1.49MRO58` | [`X6DR5xxKN149MRO58_CAP.EXE`](firmware/X6DR5xxKN149MRO58_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/BIOS/GX_AMDDragon/X6DR5xxKN149MRO58_CAP.EXE) |
| `X6DR5xxK` | `N.1.40MRO56` | [`X6DR5xxKN140MRO56_CAP.EXE`](firmware/X6DR5xxKN140MRO56_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6DR5xxKN140MRO56_CAP.EXE) |
| `X6DR5xxK` | `N.1.16MRO14` | [`X6DR5xxKN116MRO14_CAP.zip`](firmware/X6DR5xxKN116MRO14_CAP.zip) | `unknown`; [community ZIP](https://github.com/user-attachments/files/36099525/X6DR5xxKN116MRO14_CAP.zip) |
| `X6FR55xx` | `N.1.40MRO57` | [`X6FR55xxN140MRO57_CAP.EXE`](firmware/X6FR55xxN140MRO57_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/X6FR55xxN140MRO57_CAP.EXE) |
| `X6FR55xx` | `N.1.39MRO55` | [`X6FR55xxN139MRO55_CAP.EXE`](firmware/X6FR55xxN139MRO55_CAP.EXE) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2025/TBIOS/X6FR55xxN139MRO55_CAP.EXE) |

## User reports

- `MRID6_23_V40`: first restart after updating may be slow (user report).
- `N.1.49MRO58`: Control Center update reported by @Blackstone234 ([Issue #1](https://github.com/YYplus/Mechrevo-BIOS/issues/1#issuecomment-6741848173)).

- `N.1.40MRO57`: [@Jyanheron](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20175145) reports this newer BIOS lead for the 2025 Jiaolong 16 Pro (Ryzen 9 9955HX + RTX 5070 Ti, `X6FR55xx`). Whether this is the latest release and actual compatibility remain unverified.

- `N.1.16MRO14`: reported by [@Blackstone234](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20263154) as a previously saved factory BIOS for the 2025 Jiaolong 16 Pro (Ryzen 9 8945HX + RTX 5070 Ti, `X6DR5xxK`). The original official download URL is no longer available to the contributor. Version is indicated by the ZIP filename; release date, package contents, EC pairing and actual flashing compatibility have not been independently verified. The submitted ZIP is archived under its original filename, with the community attachment URL retained.

## Overseas references

- **Related overseas platform reference (2025 / `X6FR55xx`):** XMG NEO 16 (A25 / `XNE16A25`), also offered with Ryzen 9 9955HX + RTX 5070 Ti; service-manual family `X6xx5xxY`: [official XMG driver downloads](https://download.schenker-tech.de/package/xmg-neo-16-a25-xne16a25/).
