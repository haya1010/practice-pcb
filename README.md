# practice-pcb

KiCad practice PCB and its JLCPCB manufacturing / assembly data.

## Contents

- `manufacturing/` — files submitted to JLCPCB
  - `practice-Gerber.zip` — Gerber + drill data (ZIP as submitted)
  - `gerber/` — the same Gerber/drill files, extracted
  - `practice-BOM.csv` — bill of materials with LCSC part numbers
  - `practice-top_CPL.csv` — component placement (position / rotation)
  - `practice-top.csv`, `practice-top.pos` — raw KiCad position output
- `design/` — original design data
  - `practice.kicad_pcb` — PCB layout (KiCad)
  - `kicad_pos_to_csv.ipynb` — notebook used to convert KiCad position output to CPL CSV

## Notes

- Design software: KiCad
- The schematic (`.kicad_sch`) and project file were not found in the source folder, so they are not included yet.
- JLCPCB order settings (board thickness, copper weight, surface finish, assembly options) are not included yet; they need to be taken from the JLCPCB order history.
