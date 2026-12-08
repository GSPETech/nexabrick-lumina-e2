# Sources — RendrPixel IE-2
# Sources — Nexabrick Lumina-E2

Research captured: 2026-12-08.

## Product module

1. **ProtoSupplies Ethernet Module W5500** — exact module reference supplied by user; retailer description, dimensions, supply claims, interface, feature list, limitations, and evaluation notes.
   - https://protosupplies.com/product/ethernet-module-w5500/
   - Evidence class: exact retailer listing; physical variant must still be measured.

## WIZnet primary sources

2. **W5500 overview** — TCP/IP offload, 8 sockets, 32 KB memory, 10/100 PHY, SPI, protocols, reference schematics, official drivers.
   - https://docs.wiznet.io/Product/Chip/Ethernet/W5500
   - Evidence class: manufacturer documentation.

3. **W5500 datasheet v1.1.0** — electrical limits, SPI timing, reset timing, pins, power, PHY and protocol behavior.
   - https://docs.wiznet.io/assets/files/W5500_ds_v110e-226ffec190c588b69f88d629789585e1.pdf
   - Evidence class: manufacturer datasheet.

4. **WIZnet hardware design guide** — placement, MDI routing, chassis/system ground, power filtering, 3.3 V regulator, ESD/EMI guidance.
   - https://docs.wiznet.io/Design-Guide/hardware_design_guide
   - Evidence class: manufacturer design guide.

5. **WIZnet WIZ_Ethernet_Library** — official Arduino Ethernet library with W5500 support.
   - https://github.com/Wiznet/WIZ_Ethernet_Library
   - Evidence class: manufacturer GitHub repository.

6. **WIZnet ioLibrary_Driver** — MCU-independent driver for W5500 family.
   - https://github.com/Wiznet/ioLibrary_Driver
   - Evidence class: manufacturer GitHub repository.

7. **W5500-io pin information** — official module-level SPI, reset, interrupt, power, and link pins; used as a reference, not assumed identical to ProtoSupplies clone.
   - https://docs.wiznet.io/Product/ioModule/W5500-io
   - Evidence class: manufacturer module documentation.

## WLED / firmware

8. **WLED issue #5478** — upstream WLED normal build does not support W5500; WLED-MM branch suggested.
   - https://github.com/wled/WLED/issues/5478
   - Evidence class: upstream project issue.

9. **WLED-MM PR #320** — W5500 support for boards through ETHClass2, configurable SPI/CS/INT/RST pins, and bring-up examples.
   - https://github.com/MoonModules/WLED-MM/pull/320
   - Evidence class: open pull request; not upstream stable release.

10. **WLED Home Assistant integration** — JSON API, WebSocket, segments, effects, presets, and custom-build limitations.
    - https://www.home-assistant.io/integrations/wled/
    - Evidence class: official Home Assistant documentation.

11. **WLED compatible LED strips** — digital/analog distinction, supported chipsets, voltage/grouping behavior.
    - https://kno.wled.ge/basics/compatible-led-strips/
    - Evidence class: WLED project documentation.

## Secondary pinout reference

12. **Generic W5500 module pinout and ESP32 SPI example** — useful for identifying common 2×5 module conventions; not authoritative for the ProtoSupplies sample.
    - https://www.tinkered.ai/components/w5500-ethernet
    - Evidence class: secondary technical reference; verify against physical board.

## Waveshare reference

13. **Waveshare ESP32-S3-RS485-WLED product documentation** — ESP32-S3-WROOM-1-N16R8, dual LED outputs, 5 V level shifting, 5–24 V input, 8 A documented LED limit, isolated RS485, audio, USB, GPIO allocation, DIN-rail dimensions.
    - https://docs.waveshare.com/ESP32-S3-RS485-WLED
    - Evidence class: manufacturer documentation.

14. **Waveshare ESP32-S3-RS485-WLED FAQ** — confirms no schematic is available for this model.
    - https://docs.waveshare.com/ESP32-S3-RS485-WLED/FAQ
    - Evidence class: manufacturer documentation.

15. **Waveshare ESP32-S3-RS485-WLED resources** — official example repository and development resources.
    - https://docs.waveshare.com/ESP32-S3-RS485-WLED/Resources-And-Documents
    - https://github.com/waveshareteam/ESP32-S3-RS485-WLED
    - Evidence class: manufacturer documentation and source repository.

## Selected component references

16. **ESP32-WROOM-32E/32UE datasheet** — module ordering, flash variants, GPIO and RF requirements.
    - https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf
    - Evidence class: silicon-vendor datasheet.

17. **TI SN74AHCT125** — 4-channel 4.5–5.5 V TTL-compatible buffer for 3.3 V to 5 V LED data.
    - https://www.ti.com/product/SN74AHCT125
    - Evidence class: component manufacturer documentation.

18. **Analog Devices ADM2587E** — 2.5 kV signal/power isolated RS485, ±15 kV ESD, 500 kbps class.
    - https://www.analog.com/en/products/adm2587e.html
    - Evidence class: component manufacturer documentation.

19. **TI TPS63070** — 2–16 V buck-boost candidate for regulated 5 V logic across 5–12 V input.
    - https://www.ti.com/product/TPS63070
    - Evidence class: component manufacturer documentation.

20. **Diodes AP63203** — 3.8–32 V, 2 A fixed 3.3 V buck candidate for the MCU/W5500/RS485 logic rail.
    - https://www.diodes.com/datasheet/download/AP63200-AP63201-AP63203-AP63205.pdf
    - Evidence class: component manufacturer datasheet.
21. **TI LM2596** — 4.5–40 V, 3 A buck; 5 V fixed version is only suitable when input remains above its dropout requirement, not for universal 5 V input.
    - https://www.ti.com/product/LM2596
    - Evidence class: component manufacturer documentation.

22. **TI LM74610-Q1** — ideal-diode/reverse-polarity controller candidate up to 42 V.
    - https://www.ti.com/product/LM74610-Q1
    - Evidence class: component manufacturer documentation.

23. **Silicon Labs CP2102N** — USB-to-UART recovery bridge candidate.
    - https://www.silabs.com/documents/public/data-sheets/cp2102n-datasheet.pdf
    - Evidence class: component manufacturer documentation.

24. **SM712 RS485 TVS** — asymmetrical TVS protection candidate for A/B bus.
    - https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/138/Datasheet_5F00_SM712_2D00_02HTG_5F00_Littelfuse.pdf
    - Evidence class: component datasheet mirror; validate approved source before procurement.

## Evidence limits

- ProtoSupplies exact module pin order and 5 V regulator topology are not sufficiently documented on the listing.
- WLED-MM W5500 support is not upstream stable WLED.
- No independent thermal, EMC, or long-duration W5500/WLED test was performed here.
- No fabrication or regulatory approval is implied.
