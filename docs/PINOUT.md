# RendrPixel IE-2 — Pin Map
# Nexabrick Lumina-E2 — Pin Map

Status: **proposed. Verify against physical ProtoSupplies module before footprint freeze.**

## 1. ESP32 controller map

| GPIO | Net | Connected to | Type | Notes |
|---:|---|---|---|---|
| 4 | LED_DATA1 | AHCT buffer 1 | output | addressable LED output 1 |
| 13 | AUX_GPIO | optional expansion | bidirectional | reserve; protect before external exposure |
| 16 | LED_DATA2 | AHCT buffer 2 | output | addressable LED output 2 |
| 17 | LED_DATA3 | AHCT buffer 3 | output | addressable LED output 3 |
| 18 | ETH_SCLK | W5500 SCLK | output | VSPI clock; start 20–33 MHz |
| 19 | ETH_MISO | W5500 MISO | input | VSPI MISO |
| 21 | ETH_CS | W5500 SCS/CS | output | add defined high state; no external boot conflict |
| 23 | ETH_MOSI | W5500 MOSI | output | VSPI MOSI |
| 25 | RS485_DE_RE | isolated RS485 driver | output | combined direction control |
| 27 | ETH_RST | W5500 RSTn | output | active low; hold low during reset |
| 32 | RS485_TX | isolated RS485 transceiver | output | UART transmit |
| 33 | RS485_RX | isolated RS485 transceiver | input | UART receive |
| 34 | ETH_INT | W5500 INTn | input | input-only GPIO; active low |

## 2. W5500 module interface

The ProtoSupplies page does not publish a reliable pin-by-pin drawing. The following is a **net-level interface**, not a final footprint order:

| Module signal | Carrier net |
|---|---|
| 3.3V | `+3V3_ETH` |
| GND | `GND` |
| MOSI | `ETH_MOSI` / GPIO23 |
| MISO | `ETH_MISO` / GPIO19 |
| SCLK | `ETH_SCLK` / GPIO18 |
| SCS/CS | `ETH_CS` / GPIO21 |
| RST | `ETH_RST` / GPIO27 |
| INT | `ETH_INT` / GPIO34 |
| NC | leave unconnected |

**Physical verification required:** module may expose 5 V, 3.3 V, or both power pins depending on variant. V1 carrier defaults to 3.3 V supply only. Never populate both 5 V and 3.3 V power paths without proof of the module's onboard regulator topology.

## 3. LED output connectors

```text
LED_OUT1: LED_OUT1_V+ / LED_DATA1_5V / GND
LED_OUT2: LED_OUT2_V+ / LED_DATA2_5V / GND
LED_OUT3: LED_OUT3_V+ / LED_DATA3_5V / GND
```

Place series resistor after AHCT buffer, before connector. Keep the connector silkscreen explicit: `V+`, `D`, `GND`.

## 4. Power nets

```text
VIN_RAW        external 5/12/24 V
VIN_PROTECTED  after input fuse and reverse-polarity protection
LED_BUS        protected LED rail
LED_OUT1_V+    output fuse 1
LED_OUT2_V+    output fuse 2
LED_OUT3_V+    output fuse 3
+3V3           logic and W5500 rail
USB_VBUS       USB-C 5 V
GND_POWER      high-current return
GND_LOGIC      common system ground unless EMC review requires otherwise
```

## 5. Pin hazards

- GPIO18/19/23 are reserved for W5500 SPI.
- GPIO21 is W5500 CS; do not reuse for LED output or I2C.
- GPIO34 is input-only; do not use it for reset or relay output.
- GPIO2 is intentionally not used for LED data in this revision to avoid boot-strapping risk.
- GPIO5 is intentionally not used for W5500 CS; it is an ESP32 strapping pin.
- Verify GPIO16/17 availability for the exact ESP32 module variant.
- Any expansion connector must not expose raw VIN to GPIO pins.

## 6. Software configuration contract

```text
spi_sck = 18
spi_miso = 19
spi_mosi = 23
spi_cs = 21
spi_int = 34
spi_rst = 27
led_data_1 = 4
led_data_2 = 16
led_data_3 = 17
```

These values must be stored in the WLED-MM/custom board profile and tested after every firmware update.
