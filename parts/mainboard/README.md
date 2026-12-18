# mainboard — PFS-350 mini FCU

Single PCB carrying the whole PFS-350 mini FCU: two character LCDs, six rotary encoders, seven push buttons with LEDs, two Arduino Nano boards and the power supply.

Designed by Luigi Parravicini.

![Top side](img/mainboard_pfs350_top.png)

![Bottom side](img/mainboard_pfs350_bottom.png)

| Field | Value |
|---|---|
| Revision | PFS-350, silkscreen (C) 2025 — revision letter _TBD_ |
| Process | PCB |
| Board size | about 287 × 90 mm (from the EasyEDA 2D view) |
| Mounting | 6 holes (4 corners, 2 along the edges) |
| Material | FR-4, thickness _TBD_ |
| Quantity per panel | 1 |

All part numbers are _TBD_ until the BOM is added: the tables below only list what is printed on the silkscreen.

## Controls (top side)

| Function | Type | Silkscreen notes |
|---|---|---|
| HDG | rotary encoder with push | "PUSH HDG SYNC" |
| SPD | rotary encoder with push | |
| ALT | rotary encoder with push | |
| VS | rotary encoder with push | |
| COM | rotary encoder with push | COM1, "PUSH 1-2" |
| NAV | rotary encoder with push | NAV1, "PUSH 1-2" |
| AP1, AP2 | push buttons with LED | |
| HDG_1, LOC, APPR | push buttons with LED | |
| ATHR, EXPED | push buttons with LED | |
| L1, L2 | indicator LEDs | |
| LCD1, LCD2 | character LCD modules | 16-pin parallel header (VSS, VDD, VO, RS, RW, E, D0–D7, A, K) |

## Electronics (bottom side)

| Designator | Description (from the silkscreen) |
|---|---|
| NANO1, NANO2 | Arduino Nano sockets |
| U1 | DIP-24 IC, pins labelled S0–S3 and with the button and encoder names |
| U2 | IC with LATCH, CLK, DATA, D-OUT, REXT pins and the LED names |
| U4, U5 | DIP-16 ICs |
| U3, U6, U7 | 3-pin parts |
| SW1 | 4-way DIP switch: LCD2, LCD1, DM134, 4067 |
| LM7805, D1, D2, C20, C21 | 5 V supply |
| DC2, P1 (+5V), SW13 | power jack, 5 V terminal, power switch |
| CN1–CN9, H1–H4, LCD1602 | connectors; signal names printed next to each pin |
| A0–A2 | address jumpers (two sets) |
| R3, R5–R17, R35, RN1–RN3, C1–C10 | resistors, resistor arrays and capacitors |

## Files

| Folder | Content |
|---|---|
| [`pcb/source/`](pcb/source/) | EasyEDA project — _to be added_ |
| [`pcb/export/`](pcb/export/) | 2D views (top and bottom SVG); Gerber, BOM, pick & place and PDF _to be added_ |
| [`img/`](img/) | Renders of both sides |

Exported files follow `hcp-sim-minifcu-luigi_mainboard_<revision>_<type>.<ext>`.

## Open points

- BOM with part numbers (U1–U7, encoders, buttons, LCD modules).
- EasyEDA project and schematic.
- Revision letter, board thickness and finish.
- Firmware for the two Arduino Nano boards.
