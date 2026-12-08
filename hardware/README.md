# Hardware Status

Belum ada KiCad schematic atau PCB layout di repository ini.

## Why not yet

Exact ProtoSupplies W5500 module footprint and power topology belum cukup dibuktikan dari listing. Membuat footprint sebelum mengukur sample berisiko salah pin, salah supply, atau salah tinggi mechanical.

## Planned hardware deliverables

1. `hardware/schematic/` — KiCad schematic setelah module sample diverifikasi.
2. `hardware/pcb/` — maintained `.kicad_pcb` setelah schematic review.
3. `hardware/fabrication/` — Gerber/BOM/PnP hanya setelah human fabrication approval.

## Rule

Tidak ada Gerber, ordering, atau fabrication approval otomatis. Semua high-current, thermal, EMC, RF, relay, dan safety decision memerlukan human engineering review.
