# mainboard — PFS-350 mini FCU

Single PCB carrying the whole PFS-350 mini FCU: two 16×2 character LCDs, six rotary encoders, seven push buttons with LEDs, two Arduino Nano boards and the 5 V power supply.

Designed by Luigi Parravicini.

**EasyEDA project on OSHWLab:** <https://oshwlab.com/daniele.salpietro/project_khchzypd>

![Top side](img/mainboard_v0.5_top.png)

![Bottom side](img/mainboard_v0.5_bottom.png)

| Field | Value |
|---|---|
| Revision | v0.5 (EasyEDA project MiniFCU-v0.5); silkscreen "PFS-350, (C) 2025" |
| Process | PCB, 2 copper layers (from the Gerber files) |
| Board size | about 287 × 90 mm (from the EasyEDA 2D view) |
| Mounting | 6 holes (4 corners, 2 along the edges) |
| Components | through-hole only |
| Material | FR-4, thickness _TBD_ |
| Quantity per panel | 1 |

## Controls (top side)

| Function | Part | Silkscreen notes |
|---|---|---|
| HDG, SPD, ALT, VS | EC11N1525405 rotary encoder with push (Alps Alpine) | HDG: "PUSH HDG SYNC" |
| COM, NAV | rotary encoder with push — _not in the BOM_ | COM1 / NAV1, "PUSH 1-2" |
| AP1, AP2, HDG_1, LOC, APPR, ATHR, EXPED | K6-6140D-03 push button | |
| L1, L2 | 3PGT green LED, 3 mm (Bivar) | |
| LCD1 | HS1602A 16×2 character LCD | 16-pin parallel header |
| LCD2 | 16×2 character LCD — _not in the BOM_ | |

## Bill of materials

From [`pcb/export/hcp-sim-minifcu-luigi_mainboard_v0.5_bom.csv`](pcb/export/hcp-sim-minifcu-luigi_mainboard_v0.5_bom.csv) (EasyEDA export, UTF-16, tab-separated; supplier codes are LCSC).

| Designator | Qty | Part | LCSC |
|---|---|---|---|
| ALT, HDG, SPD, VS | 4 | EC11N1525405 rotary encoder (Alps Alpine) | C470749 |
| AP1, AP2, APPR, ATHR, EXPED, HDG_1, LOC | 7 | K6-6140D-03 push button | C124869 |
| LCD1 | 1 | HS1602A 16×2 LCD | C5329588 |
| L1, L2 | 2 | 3PGT green LED (Bivar) | C19560613 |
| U1 | 1 | CD74HC4067E 16-channel multiplexer, PDIP-24 | C9900169136 |
| SK2 | 1 | DIP-24 socket (XKB X5621FV-2x12) | C2684756 |
| U4, U5 | 2 | PCF8574N I²C I/O expander (TI), PDIP-16 | C2879047 |
| U3, U6, U7 | 3 | 10 kΩ trimmer, 3266W (TT Electronics 64WR10KLF) | C6825823 |
| LM7805 | 1 | 5 V regulator — _part number and footprint to check_ | — |
| D1, D2 | 2 | 2CLG20KV-30mA diode | C601277 |
| DC2 | 1 | DC005 power jack, 2.0 mm | C111567 |
| P1 (+5V) | 1 | 2-pin terminal, 5.00 mm | — |
| SW13 | 1 | SK-12D02-VG5 slide switch | C136722 |
| SW1 | 1 | DS-04RP 4-way DIP switch (XKB) | C319060 |
| RN1, RN2, RN3 | 3 | 10 kΩ resistor network, 10-pin (Bourns 4610X) | C1357941 |
| R6–R9, R14–R17 | 8 | 10 kΩ resistor | see note |
| R10 | 1 | 10 kΩ resistor | see note |
| R3, R5 | 2 | 300 Ω resistor | see note |
| R35 | 1 | 470 Ω resistor | see note |
| U16 | 1 | 470 kΩ resistor | see note |
| C1–C8, C10 | 9 | 100 nF capacitor (Vishay K104K10X7RF5UH5) | C2979769 |
| C9 | 1 | 10 µF capacitor | see note |
| C20 | 1 | 0.33 µF capacitor | see note |
| C21 | 1 | 0.1 µF capacitor | C2979769 |
| CN1–CN9 | 9 | 10-pin box header, 2.54 mm (MAX MX128) | C5188450 |
| LCD1602, U2 | 2 | 8-pin header, 2.54 mm (TE 827261-8) | C3346129 |
| H1, H2 | 2 | 6-pin header (HC-PZ254) | C27985191 |
| H3, H4 | 2 | 2×3 header (XUNDA XDZ254C) | C19184354 |
| VIN, VIN2 | 2 | 1-pin header | C81276 |

Not in the BOM: NANO1 and NANO2 (Arduino Nano), LCD2, the COM and NAV encoders.

**BOM to check before ordering:**

- All resistors share the part number of a 680 Ω resistor (CR1/4W-680Ω), whatever their value.
- C9 (10 µF) and C20 (0.33 µF) share the part number of the 100 nF capacitor.
- LM7805 has no part number and uses the AZ1117-3.3 footprint.

## Files

| File | Content |
|---|---|
| [`pcb/source/…_easyeda-std-schematic.json`](pcb/source/) | EasyEDA Standard schematic (MiniFCU) |
| [`pcb/source/…_easyeda-std-pcb.json`](pcb/source/) | EasyEDA Standard PCB (editor 6.5.46) |
| [`pcb/export/…_gerber.zip`](pcb/export/) | Gerber and drill files |
| [`pcb/export/…_bom.csv`](pcb/export/) | Bill of materials |
| [`pcb/export/…_pick-and-place.csv`](pcb/export/) | Component positions |
| [`pcb/export/…_pcb.dxf`, `…_pcb.svg`](pcb/export/) | PCB drawing for mechanical work |
| [`pcb/export/…_3d-obj.zip`](pcb/export/) | 3D model of the assembled board (OBJ + MTL) |
| [`pcb/export/…_2d-top.svg`, `…_2d-bottom.svg`](pcb/export/) | 2D views of both sides |
| [`img/`](img/) | PNG renders of both sides |

Exported files follow `hcp-sim-minifcu-luigi_mainboard_<revision>_<type>.<ext>`.

In EasyEDA the PCB document is named `PCB_KAP140` and the schematic `MiniFCU-v0.5`.

## Open points

- Fix the BOM entries listed above.
- Part numbers for LCD2, the COM and NAV encoders and the Arduino Nano boards.
- Board thickness and finish.
- Firmware for the two Arduino Nano boards.
