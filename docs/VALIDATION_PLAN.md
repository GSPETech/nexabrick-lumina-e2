# Validation Plan — RendrPixel IE-2
# Validation Plan — Nexabrick Lumina-E2

Status: planning only. Passing a test does not grant fabrication approval.

## Gate 0 — Module identity

- [ ] Receive at least three ProtoSupplies W5500 samples.
- [ ] Photograph top/bottom silkscreen.
- [ ] Measure PCB size, thickness, header pitch, row spacing, pin numbering, and component height.
- [ ] Continuity-map 3V3, GND, SPI, CS, INT, RST, NC.
- [ ] Determine whether 5 V input has an onboard regulator.
- [ ] Verify crystal, MagJack, ESD, and LED connections.
- [ ] Save evidence before creating final footprint.

**Hard stop:** do not fabricate a carrier if module pin order or supply topology is uncertain.

## Gate 1 — ESP32/W5500 bench bring-up

Use a current-limited 3.3 V supply.

- [ ] ESP32 boots with W5500 disconnected.
- [ ] W5500 supply stays within 3.3 V operating range.
- [ ] W5500 reset low for >=500 us.
- [ ] W5500 version/register read succeeds.
- [ ] CS deselected during ESP32 boot.
- [ ] SPI mode 0 and starting clock 20 MHz succeed.
- [ ] 33 MHz SPI succeeds after signal review.
- [ ] INT transition is visible and serviced.
- [ ] Link LED and activity LED behave as expected.

Record rail voltage, ripple, current, SPI clock, and reset timing.

## Gate 2 — Network

- [ ] DHCP obtains a unique address.
- [ ] Static IP works.
- [ ] 10 Mbps and 100 Mbps link tested.
- [ ] Link recovery after cable reconnect.
- [ ] Switch/router compatibility.
- [ ] Direct laptop connection behavior documented; no auto MDI-X assumed.
- [ ] TCP socket test.
- [ ] UDP packet test.
- [ ] Multiple sockets tested.
- [ ] Long Ethernet soak test.

## Gate 3 — WLED-MM/custom firmware

- [ ] Exact source commit recorded.
- [ ] Exact framework/ETHClass2 versions recorded.
- [ ] Board profile pins match `docs/PINOUT.md`.
- [ ] Ethernet-only WLED web UI works.
- [ ] JSON API works.
- [ ] WebSocket state updates work.
- [ ] Home Assistant discovery/control works.
- [ ] WLED presets/segments/effects work.
- [ ] LED output remains stable under Ethernet traffic.
- [ ] Wi-Fi + W5500 simultaneous mode tested, if enabled.
- [ ] UDP sync tested separately.
- [ ] Recovery via USB-C works.

## Gate 4 — RS485

- [ ] Isolated transceiver supply and barrier verified.
- [ ] A/B polarity verified.
- [ ] 120 Ω termination selectable and measured.
- [ ] TVS protection and common-mode limits reviewed.
- [ ] UART TX/RX/DE-RE pin map matches firmware.
- [ ] Loopback passes with termination enabled/disabled as appropriate.
- [ ] Selected protocol passes with a real peer.
- [ ] Bus recovery after cable reconnect and node power cycle.

## Gate 5 — LED output

Test independently:

- [ ] WS2812B at 5 V.
- [ ] SK6812 at selected voltage.
- [ ] WS2811/WS2815 at 12 V if required.
- [ ] DATA1, DATA2, and DATA3 independently.
- [ ] Requested WS2805/WS2811F/WS2814A/SM16703/SM16703SP3/FL19038/FW1935/UCS2903B profiles on real strips.
- [ ] Level-shifted output amplitude and edge quality.
- [ ] Reset with strip connected/disconnected.
- [ ] Long data cable and power injection.
- [ ] Current limiter under full white.
- [ ] No flicker during Ethernet bursts.

## Gate 6 — Power and thermal

Use electronic loads or controlled LED loads.

- [ ] 5 V LED input and shared LED bus target.
- [ ] 12 V LED input and shared LED bus target.
- [ ] 5 V logic rail stays regulated at both VIN values.
- [ ] 3.3 V rail target.
- [ ] Three outputs at combined target current.
- [ ] Input fuse behavior.
- [ ] Each output fuse behavior.
- [ ] Terminal temperature.
- [ ] PCB copper temperature.
- [ ] Buck regulator temperature.
- [ ] W5500 module temperature.
- [ ] Voltage drop at connector and strip end.
- [ ] Relay/high-side switch temperature and contact drop.

Define numeric pass limits before test execution.

## Gate 7 — EMC and fault behavior

- [ ] SPI ringing checked with scope.
- [ ] W5500 link stability near buck inductor and LED wiring.
- [ ] Ethernet ESD path reviewed.
- [ ] Reverse polarity behavior.
- [ ] VIN transient behavior.
- [ ] USB-C power insertion with LED PSU active.
- [ ] USB-C power cannot backfeed VIN.
- [ ] GPIO expansion cannot inject VIN/mains.
- [ ] Relay default state safe after ESP32 reset.

## Gate 8 — DFM and human approval

- [ ] Exact module footprint locked from physical sample.
- [ ] Schematic ERC clean or exceptions approved.
- [ ] PCB DRC clean.
- [ ] Connector and fuse derating documented.
- [ ] Assembly drawing complete.
- [ ] Test points reachable.
- [ ] Three prototype boards reviewed.
- [ ] Firmware recovery image archived.
- [ ] Human engineer approves thermal, EMC, safety, and fabrication package.

Automation may report PASS for deterministic checks, but it must not mark this product production-ready automatically.
