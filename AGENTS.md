# Repository Guidelines

## Project Overview

Nexabrick Lumina-E2 is a research-stage Ethernet WLED controller: ESP32-WROOM-32E class, external W5500, three independent addressable LED outputs, isolated RS485, and USB-C UART recovery. This is a hardware/design repository, not an application or a fabrication-ready product. “Industrial Ethernet” is positioning, not certification.

## Architecture & Data Flow

- **Power:** shared 5/12 V VIN → input fuse, reverse-polarity protection, TVS → LED bus → three branch fuses → LED outputs. Strip voltage must match VIN; no 24 V support.
- **Logic:** proposed TPS63070 supplies regulated 5 V for AHCT buffers; AP63203 supplies 3.3 V for ESP32/W5500 logic.
- **Control:** Ethernet → W5500 → SPI → ESP32/WLED → three AHCT-shifted 5 V data outputs. These are addressable data channels, not analog RGB PWM.
- **Field bus/recovery:** ESP32 UART connects to isolated RS485; USB-C UART provides programming, logs, and recovery.
- **Firmware:** external pinned WLED-MM/custom WLED with ETHClass2; do not assume stock upstream WLED supports W5500. RS485 protocol remains undecided; Modbus RTU is recommended. Keep its task separate from LED rendering.

Proposed GPIO contract: LED data `4/16/17`; W5500 SCLK/MISO/MOSI `18/19/23`, CS/INT/RST `21/34/27`; RS485 TX/RX/DE-RE `32/33/25`. Keep `docs/PINOUT.md`, `docs/FIRMWARE.md`, and the design brief synchronized. GPIO34 is input-only; verify GPIO16/17 availability on the exact ESP32 variant.

## Key Directories

- `docs/` — architecture decisions, pin/net contracts, firmware strategy, candidate BOM, sources, and validation gates.
- `hardware/PCB/KICAD_NEXABRICK_LUMINA_E2/` — current KiCad project and incomplete design sources.
- `hardware/PCB/KICAD_NEXABRICK_LUMINA_E2/JLC2KiCad_lib/` — project-local symbols, footprints, and STEP models.

No firmware source, conventional `src/`, test tree, or scripts directory is present. Planned directories in `hardware/README.md` are not the current KiCad source location.

## Development Commands

No repository-defined build, test, lint, or run commands exist. No package manifest, lockfile, CI workflow, Makefile, PlatformIO, or ESP-IDF project is configured. Do not invent `npm`, `bun`, `pio`, or `idf.py` commands.

- Open `hardware/PCB/KICAD_NEXABRICK_LUMINA_E2/KICAD_NEXABRICK_LUMINA_E2.kicad_pro` in KiCad.
- Complete/review schematic before layout; run KiCad ERC after schematic changes and DRC after PCB changes. An incomplete design cannot establish fabrication readiness.
- Build firmware in its external pinned WLED-MM/custom project using that project's commands; none are defined here.

## Code Conventions & Common Patterns

- No implemented formatting, error-handling, dependency-injection, async, or state-management convention exists yet. Do not fabricate application patterns.
- Use explicit uppercase nets: `VIN_RAW`, `VIN_PROTECTED`, `ETH_*`, `RS485_*`, `LED_DATA1/2/3`. Existing docs mix `LED_BUS` and `LED_VBUS`; resolve before changing net contracts.
- Preserve `${KIPRJMOD}/JLC2KiCad_lib/...` library-table paths. Keep KiCad-managed serialization and UUIDs intact; avoid unrelated regeneration.
- Keep candidate parts distinct from approved MPNs. Back changes with datasheets, physical measurements, and recorded validation evidence.
- Preserve WLED JSON API, WebSocket, UI, presets, playlists, segments, and Home Assistant behavior in firmware integration.
- Record firmware source/framework/ETHClass2/board-profile commits, timestamp, binary SHA-256, partition scheme, and recovery method. Never overwrite the only known-good recovery image.

## Important Files

- `docs/PCB_DESIGN_BRIEF.md` — proposed electrical architecture, power tree, placement, interfaces, acceptance gates.
- `docs/PINOUT.md` — proposed GPIO/net/software contract, not final module pin order.
- `docs/FIRMWARE.md` — firmware dependency, board profile, bring-up order, runtime interfaces, recovery.
- `docs/PCB_CONNECTION_FLOW.md` — component-level connection flow.
- `docs/BOM_DRAFT.csv` — provisional parts and verification status.
- `docs/VALIDATION_PLAN.md` — Gates 0–8 and human approval requirements.
- `docs/SOURCES.md` — references and evidence limits; `docs/RESEARCH.md` records design rationale.
- KiCad project directory: matching `KICAD_NEXABRICK_LUMINA_E2.kicad_pro`, `.kicad_sch`, `.kicad_pcb`; `sym-lib-table` and `fp-lib-table` configure local libraries.

## Runtime/Tooling Preferences

Use KiCad compatible with the files' recorded `10.99` generator version; compatibility with older stable versions is not established. No Node/Bun/Python runtime or package manager is required by this repository. Firmware tooling lives outside this repository; do not add a build system or dependency unless requested.

`.gitignore` excludes KiCad `.history/`, `*.bak`, `*.lck`, and `*.kicad_prl`; keep transient files out of commits.

## Testing & QA

No automated tests, fixtures, coverage target, or recorded hardware qualification exists. Follow `docs/VALIDATION_PLAN.md` and record evidence, not assumed PASS results:

1. Verify at least three physical W5500 samples: dimensions, header order, continuity, and 3.3 V/5 V topology before footprint freeze.
2. Bring up W5500 registers/reset/SPI/link/DHCP/TCP/UDP before Ethernet-only WLED; then verify API/WebSocket/Home Assistant and LED stability under traffic.
3. Test RS485 isolation, termination, loopback, real-peer protocol, and reconnect; test each LED output/chipset on real strips.
4. Define numeric limits before rail, fuse, voltage-drop, thermal, SI, EMC, USB-backfeed, and fault testing. Qualify at 8 A total before attempting the 15 A target; neither is an approved rating.
5. Require ERC/DRC, DFM, prototype review, archived recovery image, and human thermal/EMC/safety/fabrication approval. Never generate Gerbers, order boards, or grant fabrication approval automatically.

Documentation conflicts: README/hardware status text predates tracked KiCad work; inspect current files rather than assuming a completed or empty design. `docs/REFERENCE_WAVESHARE_RS485_WLED.md` has a two-output/deferred-RS485 comparison roadmap; primary product docs target three outputs plus isolated RS485. Flag conflicts rather than silently changing the product contract.
