# MECHREVO Yaoshi 16 Super

[简体中文](README.md) | [English](README_EN.md)

## Model information

| Item | Value |
|---|---|
| Model | Yaoshi 16 Super (2024) |
| Known configuration | Intel Core i9-14900HX + GeForce RTX 4080 Laptop GPU (12 GB) |
| Motherboard model | `GM6IX8B` |
| BIOS platform / firmware prefix | `GMxIX9x` (reported System ROM ID: `GMxIX9xN`) |
| Original installed BIOS version | `N.1.10MRO09` (version information only; no standalone package available) |
| Archived BIOS version | `N.1.11MRO10` (filename) |
| `N.1.10MRO09` BIOS date | 2025-01-07 (user report) |
| EC | `unknown` |

## BIOS

| Version | File | Official source |
|---|---|---|
| `N.1.11MRO10` | [`GMxIX9xN111MRO10_CAP.exe`](firmware/GMxIX9xN111MRO10_CAP.exe) | [MECHREVO](https://driver.mechrevo.com/d.mechrevo.com/driver/MECHREVO2026/BIOS/GMxIX9xN111MRO10_CAP.EXE) |

## User reports

- @Icather [test report](https://github.com/YYplus/Mechrevo-BIOS/issues/3#issuecomment-7189742406): the `GM6IX8B` motherboard has System ROM ID `GMxIX9xN`; `N.1.11MRO10` has not been tested on that unit. The maintainer identifies `N.1.10MRO09` as the original installed BIOS version, with no standalone package or download URL available for archiving.
- Destroyer variant (i9-14900HX + RTX 4080): a customer-support update reportedly resolved blue-screen restarts in performance mode; reported version differs from the filename.

- On 2026-12-15, [@xmsjx](https://github.com/YYplus/Mechrevo-BIOS/discussions/2#discussioncomment-20422165) reported CPU microcode `0x136` after updating to `N.1.11MRO10` and said the same BIOS works on both the IX8 (RTX 4080) and IX9 (RTX 4090) variants. The archive has not independently verified the microcode or compatibility.

## Overseas references

- **Overseas reference model:** XMG NEO 16 (E24 / `XNE16E24`), service-manual motherboard family `GM6IXxB`; known RTX 4080 / 4090 firmware branch version `N1.10A13` / EC `1.15.00`: [official XMG driver downloads](https://download.schenker-tech.de/package/xmg-neo-16-17-e24-xne16e24-xne17e24/).
