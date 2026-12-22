# practice-pcb

KiCad practice PCB and its JLCPCB manufacturing / assembly data.

## Contents

- `manufacturing/` — files submitted to JLCPCB
  - `practice-Gerber.zip` — Gerber + drill data (ZIP as submitted)
  - `gerber/` — the same Gerber/drill files, extracted
  - `practice-BOM.csv` — bill of materials with LCSC part numbers
  - `practice-top_CPL.csv` — component placement (position / rotation)
  - `practice-top.csv`, `practice-top.pos` — raw KiCad position output
- `order/` — JLCPCB order settings and screenshots (2026-01-25 order)
- `design/` — original design data
  - `practice.kicad_pcb` — PCB layout (KiCad, version as ordered)
  - `practice.kicad_sch` — schematic (8-channel version, as ordered)
  - `practice-1ch.kicad_sch` — earlier 1-channel schematic, kept for reference
  - `practice.kicad_pro`, `practice.kicad_prl` — KiCad project files
  - `libraries/kusakabe_original.kicad_sym` — custom symbol library (the custom footprint library folder was empty)
  - `kicad_pos_to_csv.ipynb` — notebook used to convert KiCad position output to CPL CSV

## Notes

- Design software: KiCad
- JLCPCB order settings for the 2026-01-25 order are in `order/JLCPCB_ORDER.md`, with screenshots of the detail tables.
