# RendrPixel IE-2 — Deep Research
# Nexabrick Lumina-E2 — Deep Research

## 1. Scope

Produk target adalah controller LED addressable yang mengambil fungsi utama GLEDOPTO GL-C-616WL, tetapi Ethernet diganti dengan modul W5500 ProtoSupplies.

Tujuan V1 bukan menyalin PCB GLEDOPTO. Tujuan V1 adalah membuat carrier/controller sendiri dengan interface yang dapat diuji, didokumentasikan, dan diproduksi ulang.

## 2. Temuan utama

### 2.1 Hardware Ethernet lebih mudah

Modul ProtoSupplies sudah membawa:

- WIZnet W5500;
- RJ45 MagJack dengan magnetics;
- 10/100 Ethernet PHY;
- link/activity LEDs;
- crystal dan rangkaian module;
- SPI header.

Main PCB tidak lagi perlu merancang RMII, LAN8720A, 50 MHz REF_CLK, MDC/MDIO, dan routing MDI analog dari nol.

### 2.2 Firmware menjadi lebih sulit

Issue WLED #5478 menyatakan WLED upstream normal belum mendukung W5500. WLED-MM PR #320 menambahkan dukungan W5500 melalui `ETHClass2`, tetapi PR masih menjadi dependency non-upstream.

Kesimpulan: W5500 adalah pilihan hardware yang lebih mudah, bukan pilihan software yang lebih mudah. Produk harus mengunci fork/commit WLED-MM atau custom WLED build sebelum schematic dibekukan.

## 3. ProtoSupplies W5500 module

Sumber retailer menyatakan:

- WIZnet W5500;
- kompatibel WIZ850io;
- SPI maximum 80 MHz, tetapi operation guaranteed sampai 33 MHz menurut listing;
- 3.3 V operation;
- I/O 3.3/5 V tolerant;
- current draw sekitar 150 mA typical;
- 10BaseT/100BaseTX;
- 8 simultaneous sockets;
- 32 KB internal TX/RX buffer;
- TCP, UDP, ICMP, IPv4, ARP, IGMP, PPPoE;
- tidak mendukung IP fragmentation;
- tidak mendukung auto MDI-X;
- ukuran PCB sekitar 25 × 23 mm, row spacing 20.32 mm.

**Peringatan variant:** halaman ProtoSupplies tidak memberi pin-by-pin header drawing yang cukup untuk mengunci footprint. Jangan membuat footprint final hanya dari foto atau halaman reseller. Ukur module yang benar-benar dibeli dan cocokkan label/silkscreen.

## 4. W5500 electrical requirements

WIZnet datasheet menyatakan:

- VDD operating range 2.97–3.63 V;
- 3.3 V typical;
- SPI mode 0 atau 3;
- SPI design speed sampai 80 MHz;
- 8 hardware sockets;
- 32 KB internal memory;
- 100 Mbps link sekitar 128 mA typical;
- transmit 100 Mbps sekitar 132 mA typical;
- reset aktif-low minimal 500 µs;
- SCSn dan RSTn memiliki internal pull-up.

**DESIGN decision:** carrier menyediakan rail 3.3 V dedicated minimal 1 A untuk ESP32 + W5500 + microphone + level shifter. Jangan mengandalkan 3V3 pin board yang hanya mampu puluhan mA.

Untuk V1 gunakan SPI clock 20–33 MHz. Naikkan hanya setelah signal-integrity dan long-run test berhasil. Angka 80 MHz adalah kemampuan interface chip, bukan jaminan layout carrier/module.

Tambahkan dekat header W5500:

- 100 nF ceramic;
- 1–10 µF ceramic;
- 47–100 µF low-ESR bulk;
- ferrite bead atau 0 Ω link yang dapat dipilih;
- test point 3V3/GND.

## 5. W5500 module interface

Pinout umum module WIZ550io-style yang harus diverifikasi terhadap module ProtoSupplies:

```text
3V3 / optional module supply
GND
MISO
MOSI
SCLK
SCS/CS
RST
INT
NC
```

Beberapa module clone menyediakan pin 5 V melalui regulator onboard; halaman ProtoSupplies hanya memastikan operasi 3.3 V dan 5 V tolerant I/O, bukan bahwa semua variant aman diberi 5 V.

**DESIGN default:** supply module melalui 3.3 V saja. Jangan pasang 5 V ke pin module sebelum variant fisik dan regulator onboard diverifikasi.

## 6. ESP32 + SPI assignment

Usulan V1:

| Fungsi | GPIO |
|---|---:|
| SPI SCLK | 18 |
| SPI MISO | 19 |
| SPI MOSI | 23 |
| W5500 CS/SCS | 21 |
| W5500 INT | 34 |
| W5500 RST | 27 |
| LED DATA1 | 4 |
| LED DATA2 | 16 |
| LED DATA3 | 17 |
| RS485 TX | 32 |
| RS485 RX | 33 |
| RS485 DE/RE | 25 |

Alasan:

- VSPI pins 18/19/23 adalah mapping ESP32 yang umum dan mudah diuji.
- CS GPIO21 menghindari GPIO5 boot strap.
- INT GPIO34 adalah input-only dan cocok untuk interrupt.
- RST GPIO27 dapat menjadi output.
- LED data tidak memakai SPI pins.
- GPIO4/16/17 dipilih untuk tiga LED data agar tidak memakai GPIO2 boot strap.

WLED-MM mendukung configurable W5500 pins pada PR #320. Nilai final harus sama persis antara schematic dan firmware board definition.

## 7. LED controller power path

Produk acuan memiliki input 5/12/24 V, 15 A total, 10 A/channel. RendrPixel tidak boleh langsung mengklaim angka itu tanpa derating.
Produk acuan memiliki input 5/12/24 V. Nexabrick Lumina-E2 memakai input bersama 5/12 V; qualification awal dibatasi 8 A total.

| LED rail | 5 A/output | 15 A total |
|---:|---:|---:|
| 5 V | 25 W | 75 W |
| 12 V | 60 W | 180 W |

Varian strip 24 V tidak dapat diberi daya dari input ini. WS2805/WS2814A yang dipilih harus varian 12 V; FW1935 24 V memerlukan revisi input atau suplai LED terpisah.

Architecture:

VIN -> input fuse -> reverse polarity/TVS -> LED bus
                                        -> output fuse 1 -> LED1 V+
                                        -> output fuse 2 -> LED2 V+
                                        -> output fuse 3 -> LED3 V+
VIN -> TPS63070 buck-boost -> 5V logic rail
VIN -> AP63203 buck -> 3V3 logic rail

Tambahkan level shifter 74AHCT125/245 karena ESP32 output 3.3 V tidak selalu cukup untuk data LED yang jauh atau strip 5/12 V.

Satu fuse input tidak cukup untuk melindungi kabel cabang. V1 memakai fuse per output. Fuse, connector, relay, PCB copper, dan PSU harus diderating bersama.

## 8. W5500 versus LAN8720

| Aspek | LAN8720 RMII | W5500 module |
|---|---|---|
| Main PCB routing | sulit; RMII + MDI/magnetics | lebih mudah; SPI header |
| Ethernet PHY | harus dirancang | sudah di module |
| ESP32 pin use | banyak fixed pins | 6 SPI/control pins |
| WLED upstream | Ethernet support ada untuk board tertentu | belum normal upstream |
| Firmware | lebih mudah | WLED-MM/custom required |
| SPI bandwidth | lebih tinggi | lebih rendah |
| Rework/replace | sulit | module bisa diganti |
| EMC risk | besar pada main PCB | lebih terlokalisasi di module |

W5500 cocok untuk V1 apabila tujuan utama adalah menurunkan risiko layout Ethernet dan memungkinkan module replacement. Jika prioritas utama adalah WLED stable upstream tanpa fork, LAN8720/RMII lebih aman secara software.

## 9. Network behavior

W5500 mengimplementasikan TCP/IP di hardware dan menyediakan 8 socket. Itu cukup untuk WLED web/API/Home Assistant use case.

Batas yang perlu dicatat:

- tidak ada IP fragmentation;
- tidak ada auto MDI-X pada module ProtoSupplies;
- SPI service latency lebih tinggi dibanding RMII;
- UDP/real-time sync dan banyak LED update harus diuji, bukan diasumsikan;
- Wi-Fi + W5500 simultaneous use bergantung WLED-MM build dan scheduler.

Untuk bring-up awal, matikan Wi-Fi dan gunakan Ethernet saja. Setelah stabil, baru uji simultaneous mode dan UDP sync.

## 10. Firmware risk

### Current status

- WLED upstream: issue #5478 menyatakan W5500 belum didukung secara normal.
- WLED-MM: PR #320 menambahkan W5500 support dengan `ETHClass2`, custom pin config, dan contoh ESP32/W5500.
- Official WIZnet Arduino libraries: tersedia, tetapi library tersebut bukan integrasi WLED.

### Required strategy

1. Fork/lock WLED-MM atau custom WLED fork.
2. Pin exact source commit dan framework version.
3. Add board profile `RendrPixel_W5500_D2E`.
3. Add board profile `Nexabrick_Lumina_E2`.
4. Define SPI pins and W5500 CS/INT/RST.
5. Keep WLED JSON API, WebSocket, UDP, presets, segments, and Home Assistant behavior.
6. Provide USB recovery and factory image.
7. Do not label the product as upstream-compatible until upstream support exists.

## 11. Mechanical/EMC guidance

Karena Ethernet analog tetap berada di W5500 module:

- letakkan module dekat edge enclosure;
- jangan menutup RJ45/MagJack dengan high-current copper;
- jangan routing LED power di bawah module bila dapat dihindari;
- pertahankan ground reference untuk SPI;
- jaga SPI traces pendek dan berdekatan dengan ground plane;
- tambahkan series resistor footprint pada SCLK/MOSI/CS bila ringing terlihat;
- sediakan mounting/standoff agar module tidak menerima stress dari cable insertion.

WIZnet hardware guide merekomendasikan shield RJ45 ke chassis ground dan pemisahan chassis/system ground sesuai desain enclosure. Pada module yang sudah memiliki MagJack, jangan menghubungkan shield secara acak ke LED ground; tentukan strategy setelah melihat schematic module.

## 12. Main risks

| Risiko | Dampak | Mitigasi |
|---|---|---|
| WLED upstream tidak mendukung W5500 | Ethernet tidak berfungsi pada firmware stock | Lock WLED-MM/custom fork |
| ProtoSupplies variant tidak sama dengan WIZ850io | footprint/power salah | beli sample, ukur, foto silkscreen, continuity map |
| Supply 3V3 drop saat W5500 transmit | link drop/brownout | dedicated regulator, bulk cap, scope test |
| SPI ringing | packet loss/link instability | short route, ground plane, series resistor footprint |
| CS/RST/INT conflict | W5500 tidak terdeteksi | pin allocation test dan runtime logging |
| no auto MDI-X | direct cable gagal | gunakan switch/router modern; document limitation |
| 15 A LED path overheat | damage/fire | per-output fuse, copper/connector derating, thermal test |
| custom WLED regression | API/HA/sync rusak | pin commit, CI build, Ethernet soak test |

## 13. Fabrication status

Belum fabrication-ready. Yang belum terkunci:

- exact W5500 module footprint/pinout;
- exact ESP32 module;
- exact 3V3 regulator;
- relay/high-side switch;
- fuse and terminal ratings;
- WLED-MM source commit;
- enclosure and thermal limits;
- EMC/RF and safety approval.

## 14. Waveshare ESP32-S3-RS485-WLED reference

Waveshare's ESP32-S3-RS485-WLED is a useful industrial hardware reference, not an Ethernet replacement. It combines ESP32-S3-WROOM-1-N16R8 (16 MB Flash, 8 MB PSRAM), dual 5 V level-shifted LED data outputs, 5–24 V LED power, an 8 A documented LED-output limit, blade fuse, isolated RS485, 120 Ω termination selection, audio hardware, USB, and a DIN-rail enclosure.

Nexabrick keeps W5500 for wired Ethernet. Adopted lessons: 5 V data shifting, per-output protection, DIN-rail mechanical direction, and isolated RS485 as a V2 candidate. Do not copy GPIO2/16 or an unverified schematic; Waveshare documents that no schematic is available and its WLED tutorial is still being updated.

Initial Nexabrick qualification should start at 8 A total, then increase only after connector, fuse, copper, regulator, relay/high-side switch, and enclosure thermal evidence. Full comparison and roadmap are in `docs/REFERENCE_WAVESHARE_RS485_WLED.md`.
