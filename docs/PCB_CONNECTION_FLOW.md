# Nexabrick Lumina-E2 — Connection Flow and Selected Components

## Design assumption

Three channels mean **three independent addressable LED DATA outputs**. This is not an analog RGB `R/G/B` PWM controller.

Target electrical envelope:

- `VIN`: 5–24 V DC
- `LED_OUT1/2/3`: 5 A target each
- `LED total`: 15 A target after qualification
- initial thermal qualification: 8 A total
- LED data: 5 V logic
- RS485: isolated half-duplex, 2-wire
- Ethernet: ProtoSupplies/WIZ550io-style W5500 module over SPI

## Rendered connection flow

```mermaid
flowchart TB
    VIN[VIN 5-24V DC] --> F1[F1 input fuse 15A target]
    F1 --> Q1[Q1 LM74610-Q1 + 60V N-MOS reverse polarity]
    Q1 --> TVS[D1 SMBJ33A TVS + bulk capacitor]
    TVS --> LEDBUS[LED_VBUS protected rail]

    LEDBUS --> F2[F2 output fuse 5A]
    LEDBUS --> F3[F3 output fuse 5A]
    LEDBUS --> F4[F4 output fuse 5A]
    F2 --> J1[LED OUT1 V+]
    F3 --> J2[LED OUT2 V+]
    F4 --> J3[LED OUT3 V+]

    LEDBUS --> U4[U4 TPS55288 buck-boost]
    U4 --> V5[5V_LOGIC]
    V5 --> U3[U3 SN74AHCT125]
    V5 --> USB[USB-C + CP2102N]
    V5 --> U5[U5 TPS62162 3V3 buck]
    U5 --> V33[3V3_LOGIC]

    V33 --> U1[U1 ESP32-WROOM-32E-N8]
    V33 --> U2[U2 W5500 SPI module]
    V33 --> U6[U6 ADM2587E isolated RS485]

    U1 -->|GPIO4 DATA1| U3
    U1 -->|GPIO16 DATA2| U3
    U1 -->|GPIO17 DATA3| U3
    U3 -->|5V DATA| J1
    U3 -->|5V DATA| J2
    U3 -->|5V DATA| J3

    U1 <-->|SPI GPIO18/19/23 + CS21 INT34 RST27| U2
    U2 --> RJ45[RJ45 on W5500 module]

    U1 <-->|UART GPIO32/33 + DE_RE GPIO25| U6
    U6 --> D2[SM712 RS485 TVS]
    D2 --> J5[RS485 A / B / ISO_COM]
    J5 --> TERM[120R termination jumper]

    USB -->|UART0 GPIO1/3| U1

    LEDBUS --> GND1[Power GND]
    V33 --> GND2[Logic GND]
    U6 -. isolation barrier .- ISO[RS485 isolated side]
```

## Connection table

| Block | From | To | Net/connection | Implementation |
|---|---|---|---|---|
| Input | J4 VIN+ | F1 | `VIN_RAW` | 2-pin high-current terminal |
| Input protection | F1 | Q1 | `VIN_FUSED` | LM74610-Q1 + external N-MOS ideal-diode stage |
| Surge | Q1 | D1/Cbulk | `VIN_PROTECTED` | SMBJ33A candidate + bulk capacitor |
| LED power | `VIN_PROTECTED` | F2/F3/F4 | `LED_VBUS` | three independently fused branches |
| LED1 | GPIO4 | U3 A | `LED_DATA1_3V3` | ESP32 to AHCT input |
| LED2 | GPIO16 | U3 B | `LED_DATA2_3V3` | ESP32 to AHCT input |
| LED3 | GPIO17 | U3 C | `LED_DATA3_3V3` | ESP32 to AHCT input |
| LED data | U3 A/B/C | J1/J2/J3 | `LED_DATA1/2/3_5V` | 33–100 Ω series resistor per output |
| W5500 SPI | U1 | U2 | SCLK18, MISO19, MOSI23, CS21 | start 20–33 MHz |
| W5500 control | U1 | U2 | INT34, RST27 | active-low INT/RST |
| W5500 power | U5 | U2 | `+3V3_ETH` | dedicated decoupling and test point |
| RS485 UART | U1 | U6 | TX32, RX33, DE/RE25 | isolated transceiver control |
| RS485 bus | U6 | J5 | A/B/ISO_COM | SM712 TVS at connector |
| RS485 termination | J5 | RTERM | 120 Ω | jumper-selectable, end node only |
| USB recovery | J6 | U7 | USB D+/D− to CP2102N | UART0 TX/RX GPIO1/3 |
| Logic power | U4 | U5 | `5V_LOGIC` | TPS55288 output, decoupled |
| MCU power | U5 | U1/U6 | `+3V3_LOGIC` | TPS62162 output |

## Selected component list

### Core components

| Ref | Selected component | Qty | Why |
|---|---|---:|---|
| U1 | **ESP32-WROOM-32E-N8** | 1 | Original ESP32, Wi-Fi/BLE, known WLED baseline, no PSRAM pin conflict |
| U2 | **ProtoSupplies Ethernet Module W5500** | 1 | User-selected module; replaceable RJ45/W5500 assembly |
| U3 | **TI SN74AHCT125PWR** | 1 | Four 5 V buffers with TTL-compatible 3.3 V inputs; 3 channels used |
| U6 | **Analog Devices ADM2587EBRWZ** | 1 | 2.5 kV signal/power isolated RS485, ±15 kV ESD, 500 kbps class |
| U7 | **Silicon Labs CP2102N-A02-GQFN28** | 1 | USB-to-UART recovery and serial logs |

### Power and protection

| Ref | Selected component/class | Qty | Notes |
|---|---|---:|---|
| U4 | **TI TPS55288RTE** | 1 | 5 V buck-boost; accepts 5–24 V design range with margin; follow TI layout/reference design |
| U5 | **TI TPS62162DSGT** | 1 | 3.3 V, 1 A buck from 5 V logic rail |
| Q1 | **TI LM74610-Q1** | 1 | Ideal reverse-polarity controller |
| Q2 | **60 V low-RDS(on) N-MOSFET**, e.g. CSD18540Q5B class | 1 | External ideal-diode FET; verify thermal/availability |
| F1 | **15 A mini-blade fuse + holder** | 1 | Input protection target; final value follows PSU and wiring |
| F2/F3/F4 | **5 A mini-blade fuse + holders** | 3 | Protect each LED branch |
| D1 | **SMBJ33A** | 1 | 24 V input TVS candidate; validate standoff against PSU transients |
| C_IN | 220–470 µF, 35 V low-ESR electrolytic | 1 | Input transient/bulk energy |
| C_5V | 100–220 µF, 10 V low-ESR | 1 | 5 V buck output bulk |
| C_3V3 | 100 µF, 6.3 V low-ESR | 1 | ESP32/W5500 burst current support |
| C_DEC | 100 nF + 1 µF per IC/module | several | Place at each power entry |

### RS485 protection and termination

| Ref | Selected component/class | Qty | Notes |
|---|---|---:|---|
| D2 | **SM712-02HTG** RS485 TVS | 1 | Place directly at A/B connector |
| RTERM | 120 Ω, 1%, 0.25 W | 1 | Jumper-selectable; enable only at physical bus end |
| RBIAS | 680 Ω pull-up/pull-down pair, DNP initially | 2 | Populate only after bus topology/driver bias is defined |
| J5 | 3-pin pluggable terminal, 5.08 mm | 1 | A / B / isolated COM or shield strategy |

### LED output and connectors

| Ref | Selected component/class | Qty | Notes |
|---|---|---:|---|
| RDATA1–3 | 33–100 Ω series resistor | 3 | Tune after scope/SI test |
| J1–J3 | 3-pin high-current pluggable terminal, 5.08 mm | 3 | V+ / DATA / GND; rating above 5 A target |
| J4 | 2-pin high-current pluggable terminal, 5.08 mm | 1 | VIN+ / GND |
| J6 | USB-C receptacle with retention | 1 | Add CC1/CC2 5.1 kΩ pulldowns and USB ESD |
| D_USB | USB ESD array, e.g. TPD4EUSB30 class | 1 | Place at USB connector |

### Passive support components

| Function | Selection |
|---|---|
| W5500 CS pull-up | 10 kΩ to 3V3 |
| W5500 reset pull-up | 10 kΩ to 3V3, reset button/test pad optional |
| AHCT output enable | 10 kΩ default-disable network; no LED drive during reset |
| USB CC | 5.1 kΩ from CC1/CC2 to GND |
| Status LEDs | 0603 LED + 1 kΩ resistor; power, Ethernet, RS485 TX/RX |
| 3.3 V decoupling | 100 nF + 1 µF at ESP32/W5500/ADM2587E |
| 5 V buck inductor | shielded inductor sized from TPS55288 calculation, >=10 A target path |
| 3.3 V buck inductor | 2.2 µH class per TPS62162 reference design |

## Connection implementation order

1. Verify ProtoSupplies W5500 physical header order and supply topology.
2. Bring up U1 + U2 only at 3.3 V.
3. Verify W5500 register read, link, DHCP, HTTP, and UDP.
4. Bring up U4/U5 rails without LED load.
5. Test U3 outputs with a scope and one short LED strip.
6. Test each LED output independently.
7. Bring up ADM2587E with isolated loopback.
8. Add RS485 TVS, termination, and real peer.
9. Test combined Ethernet + RS485 + three LED outputs.
10. Run thermal qualification at 8 A total before attempting 15 A.

## Important non-final items

- TPS55288 passive values must come from TI reference design/Webench; do not copy arbitrary inductor/compensation values.
- Exact fuse holder and terminal MPNs depend on enclosure and wire gauge.
- ADM2587E bus bias and termination depend on RS485 topology.
- W5500 module footprint must be measured from the actual ProtoSupplies unit.
- Supported LED chipsets require firmware tests on real strips.
- RS485 protocol is still a product decision; recommended default is Modbus RTU.
