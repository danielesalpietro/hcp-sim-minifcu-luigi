# hcp-sim-minifcu-luigi

Open hardware mini FCU (Flight Control Unit) panel for flight simulator home cockpits — **PFS-350**.

Two character LCDs, six rotary encoders (HDG, SPD, ALT, VS, COM, NAV) and seven push buttons with LEDs (AP1, AP2, HDG_1, LOC, ATHR, EXPED, APPR), driven by two Arduino Nano boards.

![PFS-350 mainboard, top side](parts/mainboard/img/mainboard_v0.5_top.png)

Designed by **Luigi Parravicini**. Published by Daniele Salpietro.

EasyEDA project on OSHWLab: <https://oshwlab.com/daniele.salpietro/project_khchzypd>

> **Status:** work in progress — no released version yet.

## Contents

| Part | Folder | Technologies | Revision | Qty |
|---|---|---|---|---|
| PFS-350 mini FCU PCB | [parts/mainboard](parts/mainboard) | PCB | v0.5 | 1 |

New parts: copy `parts/_template/`.

## Repository layout

```
cad/        complete Fusion 360 assembly (.f3d + STEP)
docs/       assembly guide, wiring, overall BOM
img/        photos of the finished panel
firmware/   panel firmware
parts/      one folder per component
  <part>/
    README.md   revision, material, process, quantity
    pcb/        source/ (EasyEDA)   export/ (Gerber, BOM, pick&place, PDF schematic)
    lasercut/   source/ (LightBurn) export/ (SVG, DXF)
    print3d/    source/ (Fusion)    export/ (STL, 3MF, STEP)
    docs/
    img/
```

Rules:

- `source/` holds the native editor files; `export/` holds only files generated from them.
- Only the folders a part actually needs are created.
- Parts shared with other panels live in their own `hcp-common-*` repository and are referenced here with their version.

## Versioning

- Project releases use tags `vMAJOR.MINOR.PATCH`; each release lists the PCB revisions it contains.
- PCBs use letter revisions (`rev A`, `rev B`, ...) printed on the silkscreen.
- Pushing a `v*` tag builds a release with one zip per part from the `export/` folders.

## Licenses

| Content | License | File |
|---|---|---|
| Hardware: `parts/*/pcb`, `parts/*/lasercut`, `parts/*/print3d`, `cad/` | CERN-OHL-S-2.0 | [LICENSE-HW](LICENSE-HW) |
| Firmware: `firmware/` | MIT | [LICENSE-SW](LICENSE-SW) |
| Documentation and images: `docs/`, `img/`, `parts/*/docs`, `parts/*/img` | CC BY-SA 4.0 | [LICENSE-DOCS](LICENSE-DOCS) |

The licenses above do not cover the trademarks listed below.

## Trademarks

The name **I-SALP Piloti Virtuali**, its logo and the **salpietro.it** name and address are trademarks of Daniele Salpietro and are **not** licensed under CERN-OHL-S, MIT or CC BY-SA, even where they appear in licensed files (for example on the PCB silkscreen or in images).

- You may build and use the boards exactly as published, logo included, for personal use.
- If you modify the design, or manufacture boards for others, remove the logo and the salpietro.it name from the silkscreen and from your documentation, and do not present your version as an I-SALP or salpietro.it product.
- Stating that your work is "based on hcp-sim-minifcu-luigi by Daniele Salpietro" is allowed and expected by the licenses.

Aircraft type names are used only to describe compatibility. This project is not affiliated with any aircraft manufacturer or simulator vendor.
