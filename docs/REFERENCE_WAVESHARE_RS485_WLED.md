# Reference Research — Waveshare ESP32-S3-RS485-WLED

Research captured: 2026-12-08.

## 1. Executive conclusion

Waveshare ESP32-S3-RS485-WLED adalah **reference product untuk hardware industrial LED**, bukan pengganti Ethernet W5500 pada Nexabrick Lumina-E2.

Nilai referensi utamanya:

- DIN-rail protective enclosure;
- input 5–24 V;
- dual LED outputs dengan 5 V level-shifted data;
- blade fuse pada LED output;
- isolated RS485 dengan automatic direction control;
- 120 Ω termination jumper;
- ESP32-S3-WROOM-1-N16R8, 16 MB Flash dan 8 MB PSRAM;
- audio capture/playback yang lebih lengkap.

**Keputusan V1:** Nexabrick tetap memakai W5500 SPI untuk Ethernet. RS485 isolated, DIN-rail enclosure, dan protection strategy dicatat sebagai candidate V2/features, bukan perubahan scope diam-diam.

## 2. Verified product facts

Sumber resmi Waveshare menyatakan:

| Item | Waveshare ESP32-S3-RS485-WLED |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R8 |
| Flash / PSRAM | 16 MB / 8 MB |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth 5 LE |
| LED data outputs | GPIO2 dan GPIO16, dilevel-shift ke 5 V |
| LED power input | 5–24 V |
| LED output power | VOUT mengikuti VIN |
| LED current | dokumentasi menyebut maksimum 8 A; thermal/terminal conditions tetap membatasi |
| RS485 | isolated, hardware automatic TX/RX direction |
| RS485 pins | TX GPIO17, RX GPIO18 |
| Termination | 120 Ω jumper |
| GPIO expansion | GPIO3, GPIO4, 3V3, GND |
| USB | USB-C native USB, GPIO19/GPIO20 |
| Audio | ES8389, ES7210, dual microphone array, amplifier NS4150B |
| Mechanical | 81.9 × 54 × 32 mm, DIN-rail protective enclosure |

Waveshare juga mencantumkan fuse blade untuk LED output dan isolated power/digital isolation untuk RS485.

## 3. Relevance to Nexabrick

### 3.1 What it validates

Waveshare validates several design directions already relevant to Nexabrick:

1. **5 V LED data level shifting** is appropriate for 5/12/24 V addressable strip installations.
2. **Dual output** is practical for a compact controller.
3. **Input 5–24 V with LED VOUT passthrough** is a usable architecture when PSU voltage exactly matches strip voltage.
4. **Fuse at the LED output** is more useful than a single controller-only fuse.
5. **DIN-rail enclosure** makes an LED controller easier to install in control cabinets.
6. **RS485 isolation and termination control** are appropriate for PLC, Modbus, sensor, and industrial-bus integration.

### 3.2 What it does not provide

The Waveshare board does not document an onboard W5500 or wired Ethernet interface. Its primary network interfaces are Wi-Fi and Bluetooth through the ESP32-S3.

Therefore it does not remove Nexabrick's W5500 requirement. It is a hardware reference for industrial packaging and field interfaces, not an Ethernet substitute.

## 4. Comparison with Nexabrick Lumina-E2

| Area | Waveshare reference | Nexabrick V1 decision |
|---|---|---|
| MCU | ESP32-S3, 16 MB + 8 MB PSRAM | ESP32-WROOM-32E class for simpler WLED baseline |
| Ethernet | not documented; Wi-Fi/BLE | W5500 SPI module |
| LED outputs | GPIO2/GPIO16, 5 V shifted | GPIO4/GPIO16, 5 V shifted |
| LED current | 8 A stated maximum | 15 A design target only after validation; prototype limit should start lower |
| Fuse | blade fuse on LED output | input fuse + per-output fuses |
| RS485 | isolated, automatic direction | V2 candidate; not current V1 scope |
| Audio | ES8389/ES7210/dual mic/speaker | simpler PDM microphone candidate |
| Enclosure | DIN-rail protective enclosure | candidate for mechanical V2 |
| USB | native USB on GPIO19/20 | USB-C UART/recovery plan |
| Documentation | no schematic available | do not copy unverified schematic; use evidence-based design |

## 5. GPIO lessons

Waveshare documents:

```text
GPIO0  BOOT
GPIO2  LED1 -> 5 V shifted output
GPIO3  expansion
GPIO4  expansion
GPIO16 LED2 -> 5 V shifted output
GPIO17 RS485 TX
GPIO18 RS485 RX
GPIO19 USB D-
GPIO20 USB D+
```

The board demonstrates a working GPIO2 LED output, but GPIO2 is an ESP32-S3 strapping pin. Nexabrick currently avoids GPIO2 and uses GPIO4/GPIO16 for LED data to reduce boot-state coupling.

Do not blindly copy Waveshare's pin map. The W5500 SPI pins, USB pins, RS485 pins, LED outputs, microphone, and expansion GPIOs must be allocated as one complete conflict-free map.

## 6. Industrial hardware lessons adopted

### 6.1 DIN-rail mechanical direction

The 81.9 × 54 × 32 mm enclosure is a useful size reference. A future Nexabrick enclosure should define:

- DIN-rail mounting;
- removable terminal access;
- cable strain relief;
- airflow around buck regulator and fuse;
- Ethernet RJ45 access without stressing the W5500 module;
- visible status LEDs;
- service access to USB recovery.

This is a mechanical requirement candidate, not a current enclosure commitment.

### 6.2 Fuse and current qualification

Waveshare's 8 A limit is a useful conservative reference. Nexabrick's 15 A target should not be treated as a default operating point.

**Design recommendation:**

- Prototype qualification limit: 8 A total.
- Increase only after connector, fuse, trace, relay/high-side switch, regulator, and enclosure thermal tests.
- Keep output fuse per branch.
- Document continuous versus peak current separately.

### 6.3 RS485 as a future interface

Isolated RS485 would allow:

- Modbus RTU;
- PLC or building automation integration;
- long cable sensor/button inputs;
- differential control of remote nodes.

For V2, reserve an isolated RS485 option with:

- isolated DC/DC power;
- isolated transceiver;
- A/B terminal;
- selectable 120 Ω termination;
- TVS protection;
- fail-safe bias strategy;
- direction control selected by firmware/hardware.

Do not connect an unisolated RS485 transceiver to the V1 GPIO header and call it industrial RS485.

## 7. ESP32-S3 consideration

ESP32-S3 provides more Flash/PSRAM and native USB than the current ESP32-WROOM-32E target. It is attractive for:

- audio processing;
- larger WLED builds;
- richer UI/usermods;
- RS485 and Ethernet coexistence;
- USB recovery and diagnostics.

Trade-offs:

- WLED upstream hardware compatibility differs from original ESP32;
- W5500 support still depends on WLED-MM/custom firmware;
- pin allocation and PSRAM reservations must be verified;
- S3 USB and audio peripherals increase firmware complexity;
- no Waveshare schematic is available for direct reuse.

The WLED-MM W5500 PR includes ESP32-S3 board examples, so S3 remains a viable future MCU option, but it should be a deliberate V2 change rather than an untracked V1 substitution.

## 8. Audio architecture comparison

Waveshare uses ES8389 codec, ES7210 multi-channel ADC, microphone array, amplifier, speaker connector, and audio jack. This is much richer than the PDM microphone planned for Nexabrick.

Adopt Waveshare audio architecture only if the product needs:

- voice interaction;
- speaker playback;
- line-in/line-out;
- multi-microphone beamforming.

For WLED AudioReactive effects only, a digital PDM microphone remains smaller, cheaper, and lower risk.

## 9. Firmware/documentation risk

Waveshare's product page says its WLED tutorial and program are being updated. The official example repository is available, but the FAQ explicitly says a schematic is not available.

Implications:

- use product documentation and GPIO tables as reference only;
- do not assume Waveshare's firmware pin map is transferable;
- do not treat the board as proof that upstream WLED supports every feature;
- test WLED, RS485, audio, USB, and output power independently.

## 10. Recommended Nexabrick roadmap

### V1 — Ethernet pixel controller

- W5500 SPI module;
- ESP32-WROOM-32E class;
- two 5 V level-shifted LED outputs;
- input + per-output fuse;
- USB recovery;
- PDM mic candidate;
- no RS485 unless a concrete requirement appears.

### V2 — Industrial field controller

- ESP32-S3-WROOM-1-N16R8 candidate;
- isolated RS485 with 120 Ω selection;
- DIN-rail enclosure;
- stronger TVS/EMC protection;
- optional audio codec/speaker;
- W5500 SPI retained;
- current/thermal qualification based on measured derating.

## 11. Evidence limits

- Waveshare does not publish a schematic for this model.
- Documentation does not establish that the 8 A LED rating is a universal continuous rating under every voltage, enclosure, or ambient condition.
- The WLED tutorial/program is explicitly being updated.
- This reference does not prove RS485, audio, or WLED behavior on Nexabrick.
