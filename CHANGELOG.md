# Changelog

## 2026-12-08

- Added the current Nexabrick Lumina-E2 KiCad project, schematic, PCB, local symbols, footprints, and 3D models under `hardware/PCB/KICAD_NEXABRICK_LUMINA_E2/`.
- Captured the current 5–12 V shared LED-power architecture and ESP32/W5500/RS485/three-output documentation revisions.
- Added repository ignore rules for KiCad history, lock, backup, and project-local view files.
- Evidence: repository working tree audit completed before commit; electrical and fabrication validation remain pending.
- Impact: PCB source files are versioned; project is not fabrication-ready until the validation gates in `docs/VALIDATION_PLAN.md` pass.
- Rollback: revert this commit and remove the added PCB source files.
