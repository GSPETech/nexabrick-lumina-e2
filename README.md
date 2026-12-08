# RendrPixel IE-2
# Nexabrick Lumina-E2

Industrial Ethernet three-output WLED pixel controller.

## Status

**Research dan carrier-board design brief. Belum schematic/layout/Gerber dan belum fabrication-ready.**

Nama `Industrial Ethernet` adalah positioning produk, bukan klaim sertifikasi, IP rating, EMC compliance, atau industrial qualification.

Repo ini dibuat khusus untuk satu produk. Ethernet memakai modul W5500 eksternal dari ProtoSupplies:

<https://protosupplies.com/product/ethernet-module-w5500/>

## Nama produk

**RendrPixel IE-2**
**Nexabrick Lumina-E2**

- `Lumina` = lighting product family.
- `E2` = Ethernet controller generation.
- `3` = tiga output LED digital independen.

## Mengapa W5500

W5500 membuat hardware Ethernet lebih sederhana karena PHY, TCP/IP offload, crystal, magnetics, dan RJ45 berada di module. Main PCB hanya perlu menyediakan SPI, CS, interrupt, reset, 3.3 V, dan ground.

Trade-off penting: **WLED stable upstream belum mendukung W5500 secara langsung.** Dibutuhkan WLED-MM/custom build. Hardware lebih mudah; firmware menjadi dependency utama.

## Target V1

- ESP32-WROOM-32E class module
- 3 output addressable LED
- LED rail 5/12 V DC; strip voltage must match VIN
- Target 15 A total, 5 A/output after thermal/connector validation
- 74AHCT-class 5 V data level shifter
- ProtoSupplies/WIZ550io-style W5500 module
- SPI Ethernet 10/100 Mbps
- Wi-Fi 2.4 GHz
- USB-C UART/programming
- Isolated RS485 half-duplex
- Function button/DIY GPIO only if pin budget remains after RS485
- Input fuse dan three per-output fuses

## Struktur

- `docs/RESEARCH.md` — riset produk dan keputusan arsitektur.
- `docs/PINOUT.md` — SPI W5500 dan GPIO map yang diusulkan.
- `docs/BOM_DRAFT.csv` — BOM awal dengan status candidate.
- `docs/FIRMWARE.md` — strategi WLED-MM/custom build.
- `docs/VALIDATION_PLAN.md` — gate prototype dan acceptance tests.
- `docs/SOURCES.md` — sumber primer dan batas evidence.
- `docs/REFERENCE_WAVESHARE_RS485_WLED.md` — research comparison against Waveshare ESP32-S3-RS485-WLED.
- `docs/PCB_DESIGN_BRIEF.md` — proposed ESP32/W5500/RS485/three-output PCB architecture.
- `docs/PCB_CONNECTION_FLOW.md` — rendered Mermaid connection flow and selected component set.
- `hardware/README.md` — status schematic/layout dan aturan hardware.

## Block diagram

```mermaid
flowchart LR
    PSU[5/12 V DC] --> PROT[Input protection + fuse]
    PROT --> LEDBUS[LED power bus]
    LEDBUS --> F1[Output fuse 1]
    LEDBUS --> F2[Output fuse 2]
    LEDBUS --> F3[Output fuse 3]
    F1 --> LED1[Addressable strip 1]
    F2 --> LED2[Addressable strip 2]
    F3 --> LED3[Addressable strip 3]
    PROT --> REG[3V3 regulator]
    REG --> ESP[ESP32 + WLED-MM]
    REG --> W5500[W5500 SPI module]
    ESP --> LS[74AHCT level shifter]
    LS --> LED1
    LS --> LED2
    LS --> LED3
    ESP <-->|SPI + CS/INT/RST| W5500
```

## Hard blockers sebelum layout

1. Foto/silkscreen dan pin spacing module ProtoSupplies harus diverifikasi secara fisik.
2. WLED-MM W5500 support masih branch/PR-level, bukan upstream stable WLED.
3. Exact ESP32 module variant, regulator MPN, relay/high-side switch, dan connector harus dikunci dari datasheet.
4. USB-C power dan LED power wajib memiliki isolation/ORing agar tidak backfeed.
5. 15 A continuous hanya boleh diklaim setelah thermal, connector, fuse, and voltage-drop testing.

## Next step

1. Beli dan ukur module ProtoSupplies.
2. Buat carrier schematic dengan test points.
3. Bring-up W5500 memakai ESP32 test firmware sebelum menggabungkan WLED-MM.
4. Freeze pin map dan exact module footprint.
5. Baru buat KiCad schematic/layout.
