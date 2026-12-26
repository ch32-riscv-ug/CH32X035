# CH32X035

<!-- This file is generated from ch32-riscv-ug/ch32-device-data (index/ + evidence/ + pipeline/build/build_readme.py). Edit there, not here. -->

[Choose a part](#product-comparison) &middot; [Documents](#documents) &middot; [Pin maps](#pin-maps--alternate-functions) &middot; [Pin viewer](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033) &middot; [Errata](#errata) &middot; [Examples](#evt-examples) &middot; [Address map](#address-map)

## Quick start

Programming and debug: **2-wire SDI** (WCH-Link, `Serial Debug Interface`).

### Debug / serial defaults

Where these land **without writing a remap register**. SWD is live at reset; the UART pads are not -- the pin must still be put into alternate-function mode. See `route` in evidence/README.ja.md.

| Series | SWDIO | SWCLK | UART TX | UART RX |
|---|---|---|---|---|
| CH32X033 | PC18 | PC19 | PA2 (USART2); PB0 (USART4) | PA3 (USART2); PB1 (USART4) |
| CH32X035 | PC18 | PC19 | PB10 (USART1); PA2 (USART2) | PB11 (USART1); PA3 (USART2) |

### Datasheets and reference manual

- CH32X035DS0.PDF (datasheet): [English](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF) · [中文](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF)
- CH32X035RM.PDF (reference manual): [English](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035RM.PDF) · [中文](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035RM.PDF)

## Series

| Series | Core | ISA | Flash | SRAM | Main clock | VDD | Packages | Products | Official |
|---|---|---|---|---|---|---|---|---|---|
| **CH32X033** | QingKe V4C | RV32IMAC | 62K | 20K | 48 MHz\* | 2.0-5.5V | TSSOP20 | 1 | [en](https://www.wch-ic.com/products/CH32X033.html) / [zh](https://www.wch.cn/products/CH32X033.html) |
| **CH32X035** | QingKe V4C | RV32IMAC | 62K | 20K | 48 MHz\* | 2.0-5.5V | LQFP48,LQFP64M,QFN12,QFN20,QFN28,QSOP28,TSSOP20 | 7 | [en](https://www.wch-ic.com/products/CH32X035.html) / [zh](https://www.wch.cn/products/CH32X035.html) |

\* the datasheet states no nominal system main frequency for this series, so the figure is the electrical maximum (HCLK) from the characteristics table -- a limit, not a rating.

## Product comparison

### CH32X035 product comparison

Only the 7 rows that differ between these 7 products; the other 10 are the same for all of them.

| | [CH32X035&#8203;C8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035C8T6)&#8203;(LQFP48) | [CH32X035&#8203;D8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035D8U6)&#8203;(QFN12) | [CH32X035&#8203;F7P6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F7P6)&#8203;(TSSOP20) | [CH32X035&#8203;F8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F8U6)&#8203;(QFN20) | [CH32X035&#8203;G8R6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8R6)&#8203;(QSOP28) | [CH32X035&#8203;G8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8U6)&#8203;(QFN28) | [CH32X035&#8203;R8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035R8T6)&#8203;(LQFP64M) |
|---|---|---|---|---|---|---|---|
| **GPIO** | 46 | 11 | 18 | 19 | 26 | 27 | 60 |
| Serial port | 4 | 3 | 3 | 3 | 4 | 4 | 4 |
| PDUSB USB Host | √ | - | - | - | √ | √ | √ |
| ADC | 10+1 | 5+1 | 11+1 | 10+1 | 11+1 | 12+1 | 14+1 |
| OPA | 2 | 1 | 1 | 2 | 2 | 2 | 2 |
| CMP | 3 | - | 1 | - | 3 | 1 | 3 |
| Capacitive Touchkey | 10 | 5 | 11 | 10 | 11 | 12 | 14 |

<details><summary>All 17 rows</summary>

| | [CH32X035&#8203;C8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035C8T6)&#8203;(LQFP48) | [CH32X035&#8203;D8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035D8U6)&#8203;(QFN12) | [CH32X035&#8203;F7P6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F7P6)&#8203;(TSSOP20) | [CH32X035&#8203;F8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F8U6)&#8203;(QFN20) | [CH32X035&#8203;G8R6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8R6)&#8203;(QSOP28) | [CH32X035&#8203;G8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8U6)&#8203;(QFN28) | [CH32X035&#8203;R8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035R8T6)&#8203;(LQFP64M) |
|---|---|---|---|---|---|---|---|
| **Flash** | 62K | 62K | 62K | 62K | 62K | 62K | 62K |
| **SRAM** | 20K | 20K | 20K | 20K | 20K | 20K | 20K |
| **GPIO** | 46 | 11 | 18 | 19 | 26 | 27 | 60 |
| **Temperature** | -40..85C | -40..85C | -40..85C | -40..85C | -40..85C | -40..85C | -40..85C |
| Advanced-control timer | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| General-purpose timer | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| Serial port | 4 | 3 | 3 | 3 | 4 | 4 | 4 |
| Watchdog | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| PDUSB USB Host | √ | - | - | - | √ | √ | √ |
| USB Device | √ | √ | √ | √ | √ | √ | √ |
| Type-C Source Sink DRP | √ | √ | √ | √ | √ | √ | √ |
| ADC | 10+1 | 5+1 | 11+1 | 10+1 | 11+1 | 12+1 | 14+1 |
| OPA | 2 | 1 | 1 | 2 | 2 | 2 | 2 |
| CMP | 3 | - | 1 | - | 3 | 1 | 3 |
| Capacitive Touchkey | 10 | 5 | 11 | 10 | 11 | 12 | 14 |
| SPI | √ | √ | √ | √ | √ | √ | √ |
| PIOC 1-wire interface | √ | √ | √ | √ | √ | √ | √ |

</details>

## Block diagrams

### CH32X033

<details><summary>Internal block diagram (datasheet)</summary>

<img src="image/architecture_CH32X033.png" alt="CH32X033 internal block diagram" />

</details>

### CH32X035

<img src="image/system_CH32X035.jpg" alt="CH32X035 system block diagram" />

System block diagram from the [WCH product page](https://www.wch-ic.com/products/CH32X035.html).

<details><summary>Internal block diagram (datasheet)</summary>

<img src="image/architecture_CH32X035.png" alt="CH32X035 internal block diagram" />

</details>

## Documents

| Document | Kind | English | 中文 |
|---|---|---|---|
| CH32X035DS0.PDF | datasheet | [page](https://www.wch-ic.com/downloads/CH32X035DS0_PDF.html) [mirror](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF) v2.3 | [page](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) [mirror](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF) v2.3 |
| CH32X035RM.PDF | reference-manual | [page](https://www.wch-ic.com/downloads/CH32X035RM_PDF.html) [mirror](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035RM.PDF) v2.0 | [page](https://www.wch.cn/downloads/CH32X035RM_PDF.html) [mirror](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035RM.PDF) v2.0 |
| CH32X035EVT.ZIP | evt | - | [page](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) [mirror](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT) v2.32 |
| CHRISC8B.PDF | core-manual | [mirror](https://ch32-riscv-ug.github.io/CH32X035/EVT/EXAM/PIOC/Tool_Manual/Manual/CHRISC8B-EN.pdf) v2B | [mirror](https://ch32-riscv-ug.github.io/CH32X035/EVT/EXAM/PIOC/Tool_Manual/Manual/CHRISC8B.PDF) v2B |
| PIOC.PDF | core-manual | [mirror](https://ch32-riscv-ug.github.io/CH32X035/EVT/EXAM/PIOC/Tool_Manual/Manual/PIOC-EN.pdf) v1.0 | [mirror](https://ch32-riscv-ug.github.io/CH32X035/EVT/EXAM/PIOC/Tool_Manual/Manual/PIOC.PDF) v1.1 |

### Evaluation boards

- board-manual:en: [CH32X035 Evaluation Board Reference-EN.pdf](https://ch32-riscv-ug.github.io/CH32X035/EVT/PUB/CH32X035%20Evaluation%20Board%20Reference-EN.pdf)
- board-manual:zh: [CH32X035评估板说明书.pdf](https://ch32-riscv-ug.github.io/CH32X035/EVT/PUB/CH32X035%E8%AF%84%E4%BC%B0%E6%9D%BF%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf)
- schematic-pdf: [CH32X035SCH.pdf](https://ch32-riscv-ug.github.io/CH32X035/EVT/PUB/CH32X035SCH.pdf)

7 board schematics under `EVT/PUB/SCHPCB/`: `CH32X033F8P-R0`, `CH32X035C8T-R0`, `CH32X035F7P-R0`, `CH32X035F8U-R0`, `CH32X035G8R-R0`, `CH32X035G8U-R0`, `CH32X035USBPD-CH211`

## Packages & pinout drawings

Pinout drawings are in the datasheet (chapter *Pinouts*); each link opens at the page that carries the drawing:

| Package | Products | Datasheet | Outline |
|---|---|---|---|
| TSSOP20 | CH32X033F8P6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=16) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=15) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_TSSOP20.png) |
| LQFP48 | CH32X035C8T6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=13) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=12) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_LQFP48.png) |
| QFN12 | CH32X035D8U6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=15) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=14) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_QFN12.png) |
| TSSOP20 | CH32X035F7P6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=13) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=12) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_TSSOP20.png) |
| QFN20 | CH32X035F8U6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=15) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=14) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_QFN20.png) |
| QSOP28 | CH32X035G8R6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=14) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=13) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_QSOP28.png) |
| QFN28 | CH32X035G8U6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=14) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=13) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_QFN28.png) |
| LQFP64M | CH32X035R8T6 | [en](https://ch32-riscv-ug.github.io/CH32X035/datasheet_en/CH32X035DS0.PDF#page=12) / [zh](https://ch32-riscv-ug.github.io/CH32X035/datasheet_zh/CH32X035DS0.PDF#page=11) | [drawing](https://raw.githubusercontent.com/ch32-riscv-ug/WCH-common/main/image/package_LQFP64M.png) |

## Pin maps & alternate functions

> [!NOTE]
> These are the **pin-table superset**: the datasheet prints one pad table for every product that shares a pinout, so a pad row does not mean this part has the peripheral. Use the product comparison table above for what a given part number contains.

### CH32X033 pin map

Pin functions (filterable): [ALL](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033) [ADC](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=ADC) [I2C](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=I2C) [SPI](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=SPI) [SYS](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=SYS) [TIM](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=TIM) [UART](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=UART) [USB](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033&features=USB)

<details><summary><b>CH32X033 pin map</b> (23 pads x 1 products)</summary>

| Pin name | Type | [CH32X033&#8203;F8P6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X033F8P6)&#8203;(TSSOP20) | Notes |
|---|---|---|---|
| PA0 | I/O/A | 14 |  |
| PA1 | I/O/A | 15 |  |
| PA2 | I/O/A | 16 | UART TX (USART2) |
| PA3 | I/O/A | 17 | UART RX (USART2) |
| PA4 | I/O/A | 19 |  |
| PA5 | I/O/A | 20 |  |
| PA6 | I/O/A | 1 |  |
| PA7 | I/O/A | 2 |  |
| PA9 | I/O | 10 |  |
| PA10 | I/O | 12 |  |
| PA11 | I/O/A | 11 |  |
| PB0 | I/O/A | 2 | UART TX (USART4) |
| PB1 | I/O/A | 3 | UART RX (USART4) |
| PB7 | I/O/A | 4 |  |
| PC3 | I/O/A | 13 |  |
| PC10 | I/O | 6 |  |
| PC11 | I/O | 5 |  |
| PC16 | I/O/A | 5 |  |
| PC17 | I/O/A | 6 |  |
| PC18 | I/O | 8 | SWDIO |
| PC19 | I/O/A | 18 | SWCLK |
| GND | P | 7 |  |
| VDD | P | 9 |  |

</details>

<details><summary><b>CH32X033 alternate functions</b></summary>

| Pad | default | remap-1 | remap-2 | remap-3 | remap-4 | remap-5 | remap-6 |
|---|---|---|---|---|---|---|---|
| PA0 | A0, C1P1, CTS2, T2C1 | - | T2C1 | - | - | - | - |
| PA1 | A1, C1O, O1N2, O2N2, RTS2, T2C2 | CTS2 | T2C2 | - | - | - | - |
| PA2 | A2, C3N0, O2O1, T2C3, TX2 | RTS2, T2C3 | - | - | - | T2ET | T2ET |
| PA3 | A3, O1O0, RX2, T2C4 | T2C4 | CTS3 | T3C1 | - | - | - |
| PA4 | A4, CK2, CS, O2O0 | - | RTS3 | T3C2 | - | - | - |
| PA5 | A5, O2N0, SCK | TX4 | - | - | CTS4 | - | - |
| PA6 | A6, MISO, O1N0, T3C1 | CK4, T1BK | - | - | RTS4 | - | - |
| PA7 | A7, MOSI, O2P0, T3C2 | CTS4, T1C1N | - | TX1 | - | - | - |
| PA9 | - | MOSI, RX4, T2BK | CTS1, MISO | T2BK | - | - | - |
| PA10 | SCL | TX1 | MOSI | RX4 | - | - | - |
| PA11 | C2P1, SDA | RX1 | SCK | - | - | - | - |
| PB0 | A8, O1P0, TX4 | T1C2N | - | - | - | - | - |
| PB1 | A9, O2N1, RX4 | T1C3N | - | - | - | - | - |
| PB7 | O2P2, RST, RTS3, T1C2N | RTS3 | T1C2N | - | - | - | - |
| PC3 | A13, C1N0, C2N1, C3N1 | - | T2C1N | RTS2, T1C4 | RTS2, T2C3N | - | - |
| PC16 | CTS1, T1C4, UDM | CTS1, T1C4 | SCL, TX4 | - | SDA | RX4 | - |
| PC17 | RTS1, T1ET, UDP | RTS1, T1ET | RX4, SDA | - | SCL | TX4 | - |
| PC18 | DIO, PIOC_IO0 | TX3 | T1ET, T3C2 | SDA, T1ET | - | SCL, T2C1N | - |
| PC19 | C1P0, DCK, PIOC_IO1 | RX3 | T3C1 | SCL | RX4 | SDA, T2C1 | T2C1 |

</details>

### CH32X035 pin map

Pin functions (filterable): [ALL](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035) [ADC](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=ADC) [I2C](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=I2C) [SPI](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=SPI) [SYS](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=SYS) [TIM](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=TIM) [UART](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=UART) [USB](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035&features=USB)

<details><summary><b>CH32X035 pin map</b> (64 pads x 7 products)</summary>

| Pin name | Type | [CH32X035&#8203;C8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035C8T6)&#8203;(LQFP48) | [CH32X035&#8203;D8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035D8U6)&#8203;(QFN12) | [CH32X035&#8203;F7P6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F7P6)&#8203;(TSSOP20) | [CH32X035&#8203;F8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035F8U6)&#8203;(QFN20) | [CH32X035&#8203;G8R6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8R6)&#8203;(QSOP28) | [CH32X035&#8203;G8U6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035G8U6)&#8203;(QFN28) | [CH32X035&#8203;R8T6](https://ch32-riscv-ug.github.io/ch32-device-data/pins.html?chip=CH32X035R8T6)&#8203;(LQFP64M) | Notes |
|---|---|---|---|---|---|---|---|---|---|
| PA0 | I/O/A | 10 | - | 6 | 2 | 9 | 5 | 14 |  |
| PA1 | I/O/A | 11 | - | 7 | 3 | 10 | 6 | 15 |  |
| PA2 | I/O/A | 12 | 2 | 8 | 4 | 11 | 7 | 16 | UART TX (USART2) |
| PA3 | I/O/A | 13 | 3 | 9 | 5 | 12 | 8 | 17 | UART RX (USART2) |
| PA4 | I/O/A | 14 | - | 10 | 6 | 15 | 9 | 20 |  |
| PA5 | I/O/A | 15 | 4 | 11 | 7 | 16 | 10 | 21 |  |
| PA6 | I/O/A | 16 | 5 | 12 | 8 | 13 | 11 | 22 |  |
| PA7 | I/O/A | 17 | 6 | 13 | 9 | 17 | 12 | 23 |  |
| PA8 | I/O | 40 | - | - | - | - | - | 56 |  |
| PA9 | I/O | 41 | - | - | - | - | - | 57 |  |
| PA10 | I/O | 42 | - | - | - | - | - | 58 |  |
| PA11 | I/O/A | 43 | - | - | - | - | - | 59 |  |
| PA12 | I/O/A | 44 | - | - | - | 4 | - | 60 |  |
| PA13 | I/O/A | 45 | - | - | - | 5 | - | 61 |  |
| PA14 | I/O/A | 46 | - | - | - | - | - | 62 |  |
| PA15 | I/O | 1 | - | - | - | - | - | 1 |  |
| PA16 | I/O | 2 | - | - | - | - | - | 2 |  |
| PA17 | I/O | 3 | - | - | - | - | - | 3 |  |
| PA18 | I/O | 4 | - | - | - | - | - | 4 |  |
| PA19 | I/O | 5 | - | - | - | - | - | 5 |  |
| PA20 | I/O | 6 | - | - | - | - | - | 6 |  |
| PA21 | I/O | 7 | - | - | - | - | - | 7 |  |
| PA22 | I/O/A | 8 | - | - | - | - | - | 12 |  |
| PA23 | I/O/A | 9 | - | - | - | - | - | 13 |  |
| PB0 | I/O/A | 20 | - | - | 10 | 14 | 13 | 26 | UART TX (USART4) |
| PB1 | I/O/A | 21 | - | 14 | 11 | 20 | 16 | 27 | UART RX (USART4) |
| PB2 | I/O/A | 22 | - | - | - | - | - | 28 |  |
| PB3 | I/O/A | 23 | - | - | 12 | 18 | 14 | 29 | UART TX (USART3) |
| PB4 | I/O/A | 24 | - | - | - | 19 | 15 | 30 | UART RX (USART3) |
| PB5 | I/O/A | 25 | - | - | - | 20 | 16 | 33 |  |
| PB6 | I/O/A | 26 | - | - | - | 21 | 17 | 34 |  |
| PB7 | I/O/A | 27 | - | - | - | 22 | 18 | 35 |  |
| PB8 | I/O/A | 28 | - | - | - | 23 | 19 | 36 |  |
| PB9 | I/O | 29 | - | - | - | 24 | 20 | 41 |  |
| PB10 | I/O | 30 | - | - | - | 25 | 21 | 42 | UART TX (USART1) |
| PB11 | I/O | 31 | - | - | 13 | 26 | 22 | 43 | UART RX (USART1) |
| PB12 | I/O | 35 | - | 1 | 15 | 27 | 23 | 47 |  |
| PB13 | I/O | 36 | - | - | - | - | - | 48 |  |
| PB14 | I/O | - | - | - | - | - | - | 50 |  |
| PB15 | I/O | - | - | - | - | - | - | 53 |  |
| PB16 | I/O | - | - | - | - | - | - | 37 |  |
| PB17 | I/O | - | - | - | - | - | - | 38 |  |
| PB18 | I/O | - | - | - | - | - | - | 39 |  |
| PB19 | I/O | - | - | - | - | - | - | 40 |  |
| PB20 | I/O | - | - | - | - | - | - | 51 |  |
| PB21 | I/O | - | - | - | - | - | - | 52 |  |
| PC0 | I/O/A | - | - | - | - | - | 3 | 8 |  |
| PC1 | I/O/A | - | - | 5 | - | - | - | 9 |  |
| PC2 | I/O/A | - | - | - | - | - | - | 10 |  |
| PC3 | I/O/A | - | - | 4 | - | 8 | 4 | 11 |  |
| PC4 | I/O | - | - | - | - | - | - | 18 |  |
| PC5 | I/O | - | - | - | - | - | - | 19 |  |
| PC6 | I/O | 18 | - | - | - | - | - | 24 |  |
| PC7 | I/O | 19 | 6 | - | - | - | - | 25 |  |
| PC10 | I/O | 33 | - | 18 | - | 3 | 27 | 45 |  |
| PC11 | I/O | 32 | - | 17 | - | 2 | 26 | 44 |  |
| PC14 | I/O/A | 38 | 11 | 2 | 19 | 4 | 28 | 54 |  |
| PC15 | I/O/A | 39 | 12 | 3 | 20 | 5 | 1 | 55 |  |
| PC16 | I/O/A | 32 | 7 | 17 | 17 | 2 | 26 | 44 |  |
| PC17 | I/O/A | 33 | 8 | 18 | 18 | 3 | 27 | 45 |  |
| PC18 | I/O | 34 | 9 | 19 | 14 | 28 | 25 | 46 | SWDIO |
| PC19 | I/O/A | 37 | 10 | 20 | 16 | 1 | 24 | 49 | SWCLK |
| GND | P | 47 | EP | 15 | EP | 7 | EP | 31/63 |  |
| VDD | P | 48 | 1 | 16 | 1 | 6 | 2 | 32/64 |  |

</details>

<details><summary><b>CH32X035 alternate functions</b></summary>

| Pad | default | remap-1 | remap-2 | remap-3 | remap-4 | remap-5 | remap-6 |
|---|---|---|---|---|---|---|---|
| PA0 | A0, C1P1, CTS2, T2C1 | - | T2C1 | - | - | - | - |
| PA1 | A1, C1O, O1N2, O2N2, RTS2, T2C2 | CTS2 | T2C2 | - | - | - | - |
| PA2 | A2, C3N0, O2O1, T2C3, TX2 | RTS2, T2C3 | - | - | - | T2ET | T2ET |
| PA3 | A3, O1O0, RX2, T2C4 | T2C4 | CTS3 | T3C1 | - | - | - |
| PA4 | A4, CK2, CS, O2O0 | - | RTS3 | T3C2 | - | - | - |
| PA5 | A5, O2N0, SCK | TX4 | - | - | CTS4 | - | - |
| PA6 | A6, MISO, O1N0, T3C1 | CK4, T1BK | - | - | RTS4 | - | - |
| PA7 | A7, MOSI, O2P0, T3C2 | CTS4, T1C1N | - | TX1 | - | - | - |
| PA8 | RTS4 | MISO | RTS1, RTS4 | - | CK4 | RTS4 | - |
| PA9 | - | MOSI, RX4, T2BK | CTS1, MISO | T2BK | - | - | - |
| PA10 | SCL | TX1 | MOSI | RX4 | - | - | - |
| PA11 | C2P1, SDA | RX1 | SCK | - | - | - | - |
| PA12 | C2P0 | T2C1N | CS | T2C1N | - | T2C2 | - |
| PA13 | C3P0 | SCL, T2C2N | - | CTS1, RTS4, T2C2N | - | T2C3 | - |
| PA14 | C3P1 | SDA, T2C3N | - | CTS4, RTS1, T2C3N | - | - | - |
| PA15 | - | - | TX2 | - | TX2 | - | - |
| PA16 | - | - | RX2 | - | RX2 | - | - |
| PA17 | - | - | CTS2 | - | CTS2 | - | - |
| PA18 | - | T2ET | TX3 | T2ET | - | - | - |
| PA19 | T2ET | RX2 | T2ET | - | - | - | - |
| PA20 | T2BK | TX2 | T2BK | - | - | - | - |
| PA21 | RST, T2C1N | - | RTS2 | - | - | - | - |
| PA22 | C2N0, T2C2N | - | CK2, T2C2N | - | CK2 | - | - |
| PA23 | C1N1, T2C3N | CK2 | T2C3N | - | - | - | - |
| PB0 | A8, O1P0, TX4 | T1C2N | - | - | - | - | - |
| PB1 | A9, O2N1, RX4 | T1C3N | - | - | - | - | - |
| PB2 | C2O, CK4 | - | CK4 | RX1 | - | CK4 | - |
| PB3 | C3O, O2P1, TX3 | - | T2C3 | T2C3 | - | T2C3N | T2C3N |
| PB4 | O1P2, RX3 | T3C1 | T2C4 | T2C4 | - | T2BK | T2BK |
| PB5 | CK3, O1O1, T1BK | CK3, T3C2 | CK1, T1BK | - | - | - | - |
| PB6 | CTS3, O1N1, T1C1N | CTS3 | T1C1N | - | - | - | - |
| PB7 | O2P2, RTS3, T1C2N | RTS3 | T1C2N | - | - | - | - |
| PB8 | O1P1, T1C3N | - | CK3, T1C3N | CK4 | - | - | - |
| PB9 | CK1, MCO, T1C1 | CK1, T1C1 | T1C1 | TX4 | - | - | - |
| PB10 | T1C2, TX1 | T1C2 | T1C2, TX1 | - | - | - | - |
| PB11 | RX1, T1C3 | T1C3 | RX1, T1C3 | - | - | - | T2C1N |
| PB12 | - | - | T1C4 | CK1 | - | T2C2N | T2C2N |
| PB13 | - | - | - | - | TX4 | - | - |
| PB14 | - | - | RX3 | - | - | - | - |
| PB15 | CTS4 | SCK, T2C2 | CTS4 | T2C2 | - | CTS4 | - |
| PB16 | - | - | - | TX3 | T2C1 | - | - |
| PB17 | - | - | - | RX3 | T2C2 | - | - |
| PB18 | - | - | - | CTS3 | T2C3 | - | - |
| PB19 | - | - | - | RTS3 | T2C4 | - | - |
| PB20 | - | - | - | CK2 | - | - | - |
| PB21 | - | CS, RTS4, T2C1 | - | T2C1 | - | - | - |
| PC0 | A10 | - | - | T1C1, TX2 | T2BK | T2C4 | T2C4 |
| PC1 | A11 | - | - | RX2, T1C2 | T2C1N | - | - |
| PC2 | A12 | - | - | CTS2, T1C3 | T2C2N | - | - |
| PC3 | A13, C1N0, C2N1, C3N1, RST | - | T2C1N | RTS2, T1C4 | RTS2, T2C3N | - | - |
| PC4 | - | - | - | CS, T1BK | T2ET | - | - |
| PC5 | - | - | - | SCK, T1C1N | - | - | - |
| PC6 | - | - | - | MISO, T1C2N | - | - | - |
| PC7 | - | PIOC_IO0 | - | MOSI, T1C3N | - | - | - |
| PC14 | CC1 | - | - | - | T1C3 | - | T2C2 |
| PC15 | CC2 | - | - | - | T1ET | - | T2C3 |
| PC16 | CTS1, T1C4, UDM | CTS1, T1C4 | SCL, TX4 | - | SDA | RX4 | - |
| PC17 | RTS1, T1ET, UDP | RTS1, T1ET | RX4, SDA | - | SCL | TX4 | - |
| PC18 | DIO, PIOC_IO0 | TX3 | T1ET, T3C2 | SDA, T1ET | - | SCL, T2C1N | - |
| PC19 | C1P0, DCK, PIOC_IO1 | RX3 | T3C1 | SCL | RX4 | SDA, T2C1 | T2C1 |

</details>

<details><summary><b>Remap selectors (AFIO)</b></summary>

| Series | Field | Register | Bits | Values | Reset |
|---|---|---|---|---|---|
| CH32X033 | I2C1_REMAP | PCFR1 | PCFR1:2;PCFR1:3;PCFR1:4 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X033 | PIOC_REMAP | PCFR1 | PCFR1:23 | 0;1 | 0 |
| CH32X033 | SPI1_REMAP | PCFR1 | PCFR1:0;PCFR1:1 | 0;1;2;3 | 0 |
| CH32X033 | TIM1_REMAP | PCFR1 | PCFR1:15;PCFR1:16;PCFR1:17 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X033 | TIM2_REMAP | PCFR1 | PCFR1:18;PCFR1:19;PCFR1:20 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X033 | TIM3_REMAP | PCFR1 | PCFR1:21;PCFR1:22 | 0;1;2;3 | 0 |
| CH32X033 | USART1_REMAP | PCFR1 | PCFR1:5;PCFR1:6 | 0;1;2;3 | 0 |
| CH32X033 | USART2_REMAP | PCFR1 | PCFR1:7;PCFR1:8;PCFR1:9 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X033 | USART3_REMAP | PCFR1 | PCFR1:10;PCFR1:11 | 0;1;2;3 | 0 |
| CH32X033 | USART4_REMAP | PCFR1 | PCFR1:12;PCFR1:13;PCFR1:14 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X035 | I2C1_REMAP | PCFR1 | PCFR1:2;PCFR1:3;PCFR1:4 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X035 | PIOC_REMAP | PCFR1 | PCFR1:23 | 0;1 | 0 |
| CH32X035 | SPI1_REMAP | PCFR1 | PCFR1:0;PCFR1:1 | 0;1;2;3 | 0 |
| CH32X035 | TIM1_REMAP | PCFR1 | PCFR1:15;PCFR1:16;PCFR1:17 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X035 | TIM2_REMAP | PCFR1 | PCFR1:18;PCFR1:19;PCFR1:20 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X035 | TIM3_REMAP | PCFR1 | PCFR1:21;PCFR1:22 | 0;1;2;3 | 0 |
| CH32X035 | USART1_REMAP | PCFR1 | PCFR1:5;PCFR1:6 | 0;1;2;3 | 0 |
| CH32X035 | USART2_REMAP | PCFR1 | PCFR1:7;PCFR1:8;PCFR1:9 | 0;1;2;3;4;5;6;7 | 0 |
| CH32X035 | USART3_REMAP | PCFR1 | PCFR1:10;PCFR1:11 | 0;1;2;3 | 0 |
| CH32X035 | USART4_REMAP | PCFR1 | PCFR1:12;PCFR1:13;PCFR1:14 | 0;1;2;3;4;5;6;7 | 0 |

</details>

## Errata

- Only UNIID1 and UNIID2 (the low 64 bits) of the unique ID differ between chips; UNIID3 is not unique although the reference manual describes a 96-bit unique identifier. UNIID3 reads 0xFFFFFFFF on the measured V003, V006, X035 and L103 chips, and the same 0xE339E339 on a V203 and a V307. Use UNIID1|UNIID2 as the chip's unique value. *(applies: CH32L103, CH32V003, CH32V006, CH32V203, CH32V307, CH32X035)*
- ADC channels 3, 7, 11 and 15, and the I2C function, are not available. *(applies: CH32X033, CH32X035; 5th-to-last digit of lot number = 0)*
- On these lots an unavailable ADC channel does not read zero or fail: IN3 and IN7 return the value of the channel before them (IN2, IN6), so a wrong reading looks plausible. IN15 (VREFINT) also reads wrong. Do not sample these channels. *(applies: CH32X033, CH32X035; 5th-to-last digit of lot number = 0)*
- The X0 GPIO block has no general-purpose open-drain output: CNF=01 in output mode drives the pad high like push-pull (ch32-data gpio_x0 describes CNF=01 as "Floating input, no Open Drain output"). Only the AF open-drain mode (CNF=11) releases the pad, and then the peripheral owns it. Open-drain GPIO must be emulated as floating input / push-pull low. *(applies: CH32X033, CH32X035)*
- The PC10/PC17 and PC11/PC16 pin pairs are internally bonded together; both IOs of a pair must not be configured as outputs at the same time. *(applies: CH32X033, CH32X035; except CH32X035F8U6 and CH32X035D8U6)*
- PC16 (UDM) and PC17 (UDP) belong to the USB PHY. While AFIO_CTLR.USB_PHY_V33 (bit 6, part of the reset value 0x45) is set, a GPIO or AF open-drain output on either pad drives high instead of releasing, so another device cannot pull the line low (an I2C target can never ACK). Clear the bit before using the pads as open-drain outputs. *(applies: CH32X033, CH32X035)*
- The USBFSH HOST_RX_CTRL bit that makes the host receiver give no ACK to IN data (RB_UH_R_RES, for isochronous IN; register offset 0x02A) is bit 2 (0x04), as the reference manual says (CH32X035RM zh p.220 / en p.233, bits 1:0 reserved). The EVT header ch32x035_usb.h (V1.0.1) defines USBFS_UH_R_RES as 0x01 (bit 0), and setting that bit does not stop the ACK. Measured by setting the bit for one IN data packet and then asking for that packet again: with bit 2 the device sent the same DATA PID and data again in 614 of 614 tries (0 to 64 bytes, DATA0 and DATA1), so it had received no ACK; with bit 0 it did so in 0 of 9 and only NAKed, so it had been ACKed. Use 0x04, not the EVT macro. CH32X033 has the same manual and header but was not measured. The transmit-side bit RB_UH_T_RES is bit 0 in both documents and was not measured. *(applies: CH32X033, CH32X035)*

## EVT examples

96 routines in [EVT/EXAM](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM):

[ADC](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/ADC) 5 · [APPLICATION](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/APPLICATION) 1 · [DMA](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/DMA) 1 · [EXTI](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/EXTI) 1 · [FLASH](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/FLASH) 2 · [FreeRTOS](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/FreeRTOS) 1 · [GPIO](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/GPIO) 1 · [GUI](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/GUI) 5 · [HarmonyOS](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/HarmonyOS) 1 · [I2C](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/I2C) 6 · [IAP](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/IAP) 1 · [INT](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/INT) 1 · [IWDG](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/IWDG) 1 · [OPA](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/OPA) 8 · [PIOC](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/PIOC) 5 · [PMP](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/PMP) 1 · [PWR](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/PWR) 5 · [RCC](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/RCC) 2 · [RT-Thread](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/RT-Thread) 1 · [RunInRam](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/RunInRam) 1 · [SDI_Printf](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/SDI_Printf) 1 · [SPI](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/SPI) 6 · [SYSTICK](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/SYSTICK) 1 · [TIM](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/TIM) 12 · [TOUCHKEY](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/TOUCHKEY) 1 · [TencentOS](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/TencentOS) 1 · [USART](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/USART) 10 · [USB](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/USB) 10 · [USBPD](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/USBPD) 3 · [WWDG](https://github.com/ch32-riscv-ug/CH32X035/tree/main/EVT/EXAM/WWDG) 1

## Reference

### Address map

| Region | Base | Kind |
|---|---|---|
| APB1PERIPH | `0x40000000` | bus |
| PERIPH | `0x40000000` | bus |
| APB2PERIPH | `0x40010000` | bus |
| AHBPERIPH | `0x40020000` | bus |
| FLASH | `0x00000000` | link-origin |
| RAM | `0x20000000` | link-origin |
| FLASH | `0x08000000` | memory |
| OB | `0x1ffff800` | memory |
| SRAM | `0x20000000` | memory |
| PIOC_SRAM | `0x20004000` | memory |

`link-origin` is what the EVT linker scripts use; the `memory` row for FLASH is the address the device header states. Both windows are real -- CH32V307 answers at `0x08000000` and at `0x00000000`.

Peripheral base addresses are in [memory_map.csv](https://github.com/ch32-riscv-ug/ch32-device-data/blob/main/index/memory_map.csv); interrupt numbers in [interrupts.csv](https://github.com/ch32-riscv-ug/ch32-device-data/blob/main/index/interrupts.csv).

---
Data: [ch32-device-data](https://github.com/ch32-riscv-ug/ch32-device-data) (evidence/ and index/ -- each value carries its evidence and confidence there).
