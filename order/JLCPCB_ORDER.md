# JLCPCB order details (2026-01-25)

Order taken from the JLCPCB order history on 2026-12-22.

- Order date: 2026-01-25 16:33:56
- Order number: W2026012515333740 (PCB/PCBA)
- Merchandise total: $135.75 / Shipping: $15.90 / Order total: $151.65
- Shipping: UPS Worldwide Express Saver, status: Shipped

Note: an earlier practice order also exists (2026-01-09, W2026010910236715, PCB 5 pcs + PCBA 2 pcs). Its board specifications and assembled parts (same 10 parts and designators per board) are identical to the 2026-01-25 order below, so the 2026-01-25 order appears to be a reorder of the same design; only the PCBA quantity (2 -> 5) and build time differ. The design/manufacturing files in this repository are dated 2026-01-08/09, matching the first order.

## PCB (PCB Prototype, order Y5-11380226A, 5 pcs, $2.00)

Gerber file: practice-Gerber_Y5

| Item | Value | Item | Value |
|---|---|---|---|
| Base Material | FR-4 | Layers | 2 |
| Dimension | 100 mm * 100 mm | PCB Qty | 5 |
| Product Type | Industrial/Consumer electronics | Different Design | 1 |
| Delivery Format | Single PCB | PCB Thickness | 1.6mm |
| Specify Stackup | no | PCB Color | Green |
| Silkscreen | White | Material Type | TG135 |
| Via Covering | Tented | Surface Finish | HASL (with lead) |
| Deburring/Edge rounding | No | Outer Copper Weight | 1 oz |
| Gold Fingers | No | Electrical Test | Flying Probe Fully Test |
| Castellated Holes | no | Edge Plating | No |
| Mark on PCB | Remove Mark | Blind Slot | No |
| Min via hole size/diameter | 0.3mm/(0.4/0.45mm) | Via Plating Method | Not Specified |
| 4-Wire Kelvin Test | No | Paper between PCBs | No |
| Appearance Quality | IPC Class 2 Standard | Confirm Production file | No |
| Silkscreen Technology | Ink-jet Printing Silkscreen | Package Box | With JLCPCB logo |
| Inspection Report | No | Board Outline Tolerance | ±0.2mm (Regular) |
| UL Marking | No | Countersink Hole | No |
| Shortage Preference | Require Full Quantity | Build Time | 24 hours (PCBA Only) |
| Weight | 0.59kg | | |

## PCBA (Economic PCBA, order SMT026012362377-11380226A, 5 pcs, $133.75)

Files: practice-BOM.csv, practice-top_CPL.csv

| Item | Value |
|---|---|
| PCBA Type | Economic |
| Assembly Side | Top Side |
| PCBA Qty | 5 |
| Tooling holes | Added by JLCPCB |
| Confirm Parts Placement | No |
| Bake Components | No |
| Photo Confirmation | No |
| Board Cleaning | No |
| Conformal Coating | No |
| Special stencil | No |
| Packaging | Antistatic bubble film |
| Depanel boards & edge rail before delivery | No |
| Solder Paste | High temp. |
| Flying Probe Test | No |
| Nitrogen reflow soldering | Yes (for Economic) |
| Function test | No |
| PCBA remark | No |
| File provided as | Complete File, just proceed with my own files |
| Panel Format | 1 * 1 |
| Build Time | 1 - 2 days |
| Stencil Storage | No |
| Fixture Storage | No |
| Weight | 0.14kg |

## Assembled parts (selected parts, 10 items)

All parts were selected by the JLCPCB system from the BOM; there were no unselected parts.

| Part | LCSC | Type | Designators (per board) | Qty (5 boards) |
|---|---|---|---|---|
| CC0603KRX7R9BB104 | C14663 | Basic | C1-C8, CA1-CA8, C_V2 (17) | 85 |
| ADS1115IDGSR | C37593 | Extended | UI1-UI4 (4) | 20 |
| CL21A106KAYNNNE | C15850 | Basic | CH1-CH8, C_V1 (9) | 45 |
| 0603WAF1200T5E | C22787 | Basic | R1-R8 (8) | 40 |
| 0603WAF4701T5E | C23162 | Basic | R_SCL1, R_SDA1 (2) | 10 |
| LM358DR2G | C7950 | Basic | U1-U4 (4) | 20 |
| 0603WAF3303T5E | C23137 | Basic | RH_1-RH_8 (8) | 40 |
| 0603WAF4300T5E | C23170 | Extended | RL_1-RL_8 (8) | 50 |
| 0603WAF1003T5E | C25803 | Basic | R10K/R100K network (32) | 160 |
| AD623ARZ-R7 | C9676 | Extended | UA1-UA8 (8) | 40 |

Unselected parts: none.

## Screenshots

- `jlcpcb-pcb-details-2026-01-25.png` — PCB product details
- `jlcpcb-pcba-details-2026-01-25.png` — PCBA parameters
- `jlcpcb-bom-details-2026-01-25.png` — assembled parts list

Screenshots are rendered captures of the order-history detail tables (macOS screen capture was unavailable over SSH).
