# Nexabrick Lumina-E2 — PCB Design Brief

## 1. Scope and assumption

**Interpretation:** “3 channel RGB” berarti **tiga output data independen untuk tiga addressable LED strips**. Bukan tiga output analog PWM `R/G/B` untuk satu strip analog.

Jika yang dimaksud adalah satu strip analog RGB, seluruh output stage berubah menjadi MOSFET PWM dan WLED digital-chip support tidak relevan.

## 2. Target product specification

| Item | Target V1 |
|---|---|
| MCU | ESP32-WROOM-32E class, dual-core, Wi-Fi 2.4 GHz + BLE |
| Ethernet | WIZnet W5500 module, SPI, 10/100 Mbps |
| RS485 | Isolated half-duplex 2-wire, A/B terminal, selectable 120 Ω termination |
| LED outputs | 3 independent addressable data outputs |
| LED input voltage | 5–12 V DC, same VIN as strip power |
| LED current target | 5 A/output, 15 A total after validation |
| Prototype qualification limit | 8 A total until thermal/connector evidence passes |
| Data logic | 5 V level-shifted through 74AHCT-class buffer |
| Protection | input fuse, reverse-polarity, TVS, three output fuses, ESD on external buses |
| Firmware | WLED-MM/custom WLED build with W5500; custom RS485 task/protocol |
| PCB | 4-layer preferred; 2 oz outer copper for high-current paths |
| Mechanical direction | DIN-rail enclosure candidate; final dimensions TBD |

The current target is an engineering target, not a production rating. PSU, copper, terminal, fuse, relay/high-side switch, enclosure, and ambient temperature must be qualified together.

With one shared 5–12 V input, board supports only 5 V and 12 V strip variants. A 24 V strip cannot be powered from this design. Protocol compatibility is not same as voltage compatibility.

## 3. Supported LED protocols

The hardware exposes 5 V, single-data-line outputs. Firmware must provide the correct chipset profile, color order, grouping, timing, and RGB/RGBW mode.

Requested compatibility list:

- WS2805
- WS2811
- WS2811F
- WS2812B
- WS2814A
- WS2815
- SK6812
- SM16703
- SM16703SP3
- FL19038
- FW1935
- UCS2903B

Important limitations:

- Hardware support does not prove WLED firmware support.
- WS2815 backup-data behavior is not a second board output; only primary DATA is driven.
- WS2805/WS2814A/RGBCCT variants require exact WLED color-order and grouping tests.
- `FL19038`, `FW1935`, `UCS2903B`, and `SM16703*` require firmware validation on real strips.
- If a strip requires a separate clock line, this 3-output data-only layout is insufficient unless one output is deliberately consumed as clock.

## 4. Proposed block architecture

```text
VIN 5–12 V
  -> input fuse
  -> reverse-polarity MOSFET
  -> TVS + bulk capacitor
  -> LED_VBUS ---------------------> output fuse 1 -> LED OUT1 V+
                                  -> output fuse 2 -> LED OUT2 V+
                                  -> output fuse 3 -> LED OUT3 V+
  -> TPS63070 buck-boost -> +5V_LOGIC
      -> 74AHCT LED level shifter
      -> USB/UART support
      -> isolated RS485 logic supply
  -> AP63203 buck -> +3V3_LOGIC
      -> ESP32
      -> W5500 module
      -> RS485 logic

ESP32
  <-> W5500 via SPI + CS/INT/RST
  -> DATA1/DATA2/DATA3 -> 74AHCT -> 5 V LED connectors
  <-> isolated RS485 UART
  <-> USB-C UART/recovery
```

## 5. Proposed GPIO map

| GPIO | Function | Notes |
|---:|---|---|
| 4 | LED_DATA1 | 5 V shifted output after AHCT buffer |
| 16 | LED_DATA2 | 5 V shifted output after AHCT buffer |
| 17 | LED_DATA3 | 5 V shifted output after AHCT buffer |
| 18 | W5500 SCLK | VSPI clock |
| 19 | W5500 MISO | VSPI input |
| 21 | W5500 CS | active-low chip select; avoid GPIO5 strap |
| 23 | W5500 MOSI | VSPI output |
| 25 | RS485 DE/RE | combined driver-enable/receiver-enable control |
| 27 | W5500 RST | active-low reset |
| 32 | RS485 TX | UART transmit |
| 33 | RS485 RX | UART receive |
| 34 | W5500 INT | input-only GPIO; active-low interrupt |
| 1/3 | USB-UART TX/RX | UART0 recovery/logging |
| 0 | BOOT | reserve for boot button; do not use for LED data |
| 2 | Reserved | strapping pin; do not use in V1 output map |

### Pin decisions

- GPIO18/19/23 reserved for W5500 SPI.
- GPIO34 is input-only and suitable for W5500 interrupt.
- GPIO4/16/17 avoid GPIO2 boot-strapping on LED data.
- GPIO25/32/33 provide a dedicated RS485 UART path.
- Exact WLED-MM board definition must match this table.

## 6. Ethernet W5500 design

Use the previously selected ProtoSupplies/WIZ550io-style module as a replaceable daughterboard:

- supply module from a verified 3.3 V rail;
- do not assume the module's 5 V regulator topology until the physical module is measured;
- use a keyed header/socket if possible;
- place module near enclosure RJ45 edge;
- keep SPI traces short over a solid ground reference;
- add 0 Ω/series-resistor footprints on SCLK, MOSI, CS, and optionally INT;
- provide 3.3 V, GND, CS, INT, RST, MOSI, MISO, SCLK test points;
- keep high-current LED copper and buck inductors away from the module/RF area.

Start W5500 SPI at 20–33 MHz. Increase only after packet-loss and signal-integrity tests pass.

## 7. RS485 design

### Electrical interface

- isolated 2-wire half-duplex RS485;
- terminal: `A`, `B`, optional isolated `GND/COM`;
- TVS protection at connector;
- selectable 120 Ω termination;
- fail-safe bias only at the bus-designated node;
- common-mode and surge rating selected for installation environment;
- DE and `/RE` controlled together from GPIO25, unless selected transceiver provides automatic direction.

### Component strategy

Preferred industrial path:

- isolated RS485 transceiver class such as ADM2587E/ISO14xx class;
- or non-isolated transceiver plus isolated DC/DC, only if isolation is not required;
- do not call a non-isolated MAX3485-class circuit “isolated RS485”.

### Protocol decision blocker

RS485 is an electrical layer, not an application protocol. Firmware must choose one before implementation:

- Modbus RTU for PLC/sensors;
- DMX-512 for lighting control;
- custom framed UART for controller-to-controller links.

Recommended default for industrial integration: **Modbus RTU**, unless DMX is a firm requirement.

## 8. LED output stage

Each output:

```text
LED_VBUS -> per-output fuse -> VOUT+
ESP32 DATA -> 74AHCT buffer at 5 V -> 33–100 Ω series resistor -> DATA
GND_POWER ------------------------------------------------------------> GND
```

Use 3-pin high-current terminals per output: `V+ / DATA / GND`.

Design requirements:

- AHCT input must recognize 3.3 V ESP32 high level;
- buffer output powered from 5 V;
- output-enable defaults disabled during reset;
- series resistor footprint close to buffer/connector after SI test;
- no raw ESP32 3.3 V data exposed as the primary LED connector signal;
- power injection terminals may be required for long strips;
- per-output fuse protects branch wiring, not just the controller PCB.

## 9. Power tree

```text
VIN_RAW 5–12 V
  -> F_IN
  -> reverse-polarity protection
  -> TVS
  -> LED_VBUS
  -> TPS63070 buck-boost -> +5V_LOGIC
  -> AP63203 buck -> +3V3_LOGIC -> ESP32/W5500/RS485 logic
```

The 5 V logic rail must remain 5 V when VIN moves from 5 V to 12 V. A buck-only LM2596 cannot satisfy that range: it is suitable only when VIN stays above its dropout requirement. Use TPS63070 buck-boost for the universal 5–12 V input, or add an explicit 5 V/12 V hardware mode selector.

Recommended initial protection:

- input fuse sized for the actual PSU and 15 A LED target;
- per-output 5 A fuse target;
- reverse-polarity MOSFET;
- TVS selected for a regulated 12 V maximum and the TPS63070 input limit;
- bulk capacitance near input and LED outputs;
- local 0.1 µF/1 µF/10 µF decoupling;
- dedicated 3.3 V current margin for ESP32 Wi-Fi peaks and W5500 Ethernet activity.

## 10. PCB stackup and placement

Preferred 4-layer stack:

```text
L1: components + short signals
L2: continuous GND plane
L3: power planes / LED_VBUS / 5V / 3V3
L4: low-speed signals and control
```

Placement zones:

1. **Power entry:** VIN terminal, fuse, TVS, reverse-polarity MOSFET, bulk capacitors.
2. **LED power:** three fused output terminals and high-current copper at board edge.
3. **Logic:** ESP32 module, 3V3 regulator, USB recovery.
4. **Ethernet:** W5500 module at enclosure/network edge; away from buck inductor and LED bus.
5. **RS485:** isolated power/transceiver and A/B terminal at a separate field-bus edge.
6. **LED data:** AHCT buffer close to LED connectors, short data paths.

Keep high-current paths out from under ESP32 RF antenna, W5500 module, RS485 isolation barrier, and sensitive clock traces.

## 11. Mechanical and connector proposal

- 3 × 3-pin LED terminal, 5.08 mm pitch, current rating above target;
- 1 × 2-pin VIN terminal, 5.08 mm pitch;
- 1 × 3-pin RS485 terminal: A/B/COM or A/B/shield strategy;
- W5500 module socket/header;
- USB-C for firmware recovery;
- DIN-rail enclosure candidate;
- status LEDs: power, Ethernet link/activity, RS485 TX/RX, fault;
- mounting holes and cable strain relief.

Do not finalize enclosure dimensions until the W5500 module, terminal orientation, fuse access, and thermal airflow are physically confirmed.

## 12. Firmware architecture

WLED upstream does not provide normal W5500 support. Use pinned WLED-MM/custom WLED:

- three LED buses: GPIO4, GPIO16, GPIO17;
- W5500 SPI profile from `docs/FIRMWARE.md`;
- RS485 task isolated from WLED LED rendering;
- protocol driver selected explicitly (Modbus RTU/DMX/custom);
- JSON API, WebSocket, segments, presets, and Home Assistant behavior preserved;
- USB recovery image and source commit recorded.

RS485 hardware presence alone does not make RS485 usable from WLED. A firmware protocol and acceptance test are required.

## 13. Short BOM classes

| Block | Candidate class |
|---|---|
| MCU | ESP32-WROOM-32E-N8 class |
| Ethernet | ProtoSupplies W5500 module; exact footprint by physical sample |
| LED level shift | 74AHCT125/74AHCT245, 5 V supply |
| RS485 | isolated ADM2587E/ISO14xx class or approved equivalent |
| 3V3 regulator | AP63203 fixed 3.3 V buck, 2 A class |
| 5V logic regulator | TPS63070 buck-boost, 5 V output from 5–12 V input |
| Input protection | fuse, TVS, reverse-polarity MOSFET, bulk capacitor |
| LED branch protection | 3 × replaceable 5 A fuse |
| RS485 protection | RS485 TVS, selectable 120 Ω, isolated supply |
| Connectors | 5.08 mm pluggable terminals, USB-C, module socket |
| Test points | all rails, SPI, RS485, three LED data lines |

Exact MPNs remain unapproved until datasheets, availability, derating, and thermal data are reviewed.

## 14. Acceptance gates

1. ESP32 boots with all LED strips and W5500 disconnected/connected.
2. W5500 link, DHCP/static IP, HTTP, JSON API, and WebSocket pass.
3. Three LED outputs independently drive requested chipsets.
4. RS485 electrical loopback passes with termination enabled/disabled as appropriate.
5. Selected RS485 protocol passes a real peer test.
6. 5 V data level and edge quality pass scope inspection.
7. 8 A total thermal qualification passes before any 15 A test.
8. 15 A test passes only with defined temperature, voltage-drop, connector, fuse, and enclosure limits.
9. USB recovery works after failed firmware update.
10. ERC/DRC, DFM, EMC, thermal, and safety review complete.

## 15. Hard blockers

- Exact W5500 module pin order and power topology not physically verified.
- RS485 application protocol not selected.
- Continuous current rating not proven.
- WLED-MM/custom W5500 build not pinned.
- No schematic/layout/fabrication output is approved yet.
