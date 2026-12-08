# Firmware Strategy — RendrPixel IE-2
# Firmware Strategy — Nexabrick Lumina-E2

## Decision

Use a pinned WLED-MM/custom WLED build. Do not depend on stock upstream WLED until W5500 support is merged and released upstream.

## Evidence

- WLED issue #5478: normal WLED does not support W5500.
- WLED-MM PR #320: adds W5500 support through `ETHClass2`, configurable SPI pins, CS, INT, and reset.
- WIZnet official libraries provide low-level W5500/Ethernet functionality but do not provide WLED integration.

## Board profile contract

```text
Board name: RendrPixel_W5500_D2E
Board name: Nexabrick_Lumina_E2
MCU: ESP32-WROOM-32E class
Ethernet: W5500 over SPI
SCLK: GPIO18
MISO: GPIO19
MOSI: GPIO23
CS: GPIO21
INT: GPIO34
RST: GPIO27
LED data 1: GPIO4
LED data 2: GPIO16
LED data 3: GPIO17
RS485 TX: GPIO32
RS485 RX: GPIO33
RS485 DE/RE: GPIO25
```

## Bring-up order

1. Build a minimal ESP32 + W5500 test firmware.
2. Detect W5500 and read version/registers.
3. Establish link and DHCP.
4. Run HTTP/TCP/UDP socket test.
5. Run WLED-MM with Wi-Fi disabled.
6. Test WLED JSON API/WebSocket over Ethernet.
7. Test Home Assistant discovery and control.
8. Test LED output while Ethernet traffic is active.
9. Test Wi-Fi/Ethernet simultaneous mode only after Ethernet-only stability.
10. Test UDP sync and AudioReactive separately.

## Version control

Every firmware image must record:

- WLED-MM/custom source commit;
- Arduino-ESP32/framework version;
- ETHClass2 commit;
- board profile commit;
- build timestamp;
- SHA-256 of binary;
- partition scheme;
- recovery method.

Do not use an unpinned nightly binary for production prototype comparison.

## Runtime requirements

Keep these WLED interfaces intact:

- JSON API;
- WebSocket server;
- WLED web UI;
- presets, playlists, segments;
- UDP/real-time sync if tested;
- Home Assistant discovery/integration.

A successful Ethernet link alone is not sufficient. Product acceptance requires LED control and state updates over the same network path.

## Recovery

USB-C UART must support:

- bootloader entry;
- full erase/reflash;
- factory firmware;
- serial logs;
- recovery after failed OTA.

Firmware updater must never overwrite the only known-good recovery image.
