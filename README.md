# RP2040 Smart PCB Business Card V2 (96-RGB Matrix + Dual NFC/RFID)

An ultra-slim, lightweight smart electronic business card in the standard ISO/IEC 7810 ID-1 credit card form factor ($85.6 \times 54.0\text{ mm}$), powered by a **Raspberry Pi RP2040** microcontroller with **no full copper pours** for minimal weight, clean trace aesthetics, and optimal RF antenna performance.

Featuring an ultra-dense **96-LED addressable RGB micro-matrix (WS2812B-2020)** on the front, and a **Dual-Frequency 13.56 MHz NFC + 125 kHz RFID Contactless Engine** on the back with an integrated 4-turn planar spiral antenna etched directly in PCB copper.

Tap against any modern smartphone (iPhone / Android) to instantly deliver your digital portfolio and vCard, or tap against office turnstiles and RFID access readers to unlock doors — with native **USB-C drag-and-drop programming (UF2 / MicroPython / C++ / Arduino)**, a **rear SMD CR2032 coin cell battery holder**, a **4-pin vertical JST-XH expansion header**, and zero-drain hardware deep sleep.

---

## 📸 3D Renders

| Isometric Perspective View | Top View (96-LED Field + RP2040 + JST-XH) | Bottom View (NFC Spiral & CR2032 Holder) |
| :---: | :---: | :---: |
| ![Isometric View](card_v2_iso.png) | ![Top View](card_v2_top.png) | ![Bottom View](card_v2_bottom.png) |

---

## ⚡ Key Specifications & Features

- **Form Factor:** $85.6\text{ mm} \times 54.0\text{ mm} \times 1.6\text{ mm}$ (Standard ID-1 Credit Card Size with $3.18\text{ mm}$ corner radii). Fits standard wallets and card holders.
- **No Full Copperplate:** Routed exclusively with explicit signal and power/GND traces (zero full-board copper pours on `F.Cu` or `B.Cu`), keeping the board ultra-lightweight while eliminating eddy-current damping on the 13.56 MHz NFC and 125 kHz RFID coils.
- **Microcontroller:** **Raspberry Pi RP2040** (QFN-56, $7 \times 7\text{ mm}$)
  - Dual-core ARM Cortex-M0+ (up to 133 MHz) with 264 KB SRAM and 8 programmable I/O (PIO) state machines for jitter-free LED matrix driving
  - External **W25Q16JVSSIQ** (2 MB QSPI Flash, SOIC-8) + **12 MHz SMD Crystal** (`Y1`)
  - Native **USB 1.1 drag-and-drop UF2 bootloader** via USB-C (hold `BOOT` + press `RUN` to mount as a USB drive—programmable in C/C++, MicroPython, CircuitPython, or Arduino)
- **Display Matrix:** **96 Addressable RGB Micro-LEDs (WS2812B-2020)**
  - Arranged in a $12 \times 8$ serpentine grid ($3.8\text{ mm} \times 3.6\text{ mm}$ pitch) across the front
  - Compact $2.0\text{ mm} \times 2.0\text{ mm}$ package with integrated constant-current drivers
  - Driven over `GPIO0` using an RP2040 PIO state machine
- **Dual-Frequency Contactless Subsystem (NFC + RFID):**
  1. **13.56 MHz High-Frequency NFC (ISO 14443A / NFC Forum Type 2):**
     - Powered by **NXP NTAG I2C Plus (`NT3H2111W0FHK`)** in a TSSOP-8 package
     - Connected to a **4-turn rectangular planar spiral loop antenna** etched directly into the bottom copper layer (`B_Cu`)
     - Operates 100% passively without battery from a smartphone's RF field, and updates dynamically over I2C (`GPIO2` / `GPIO3`) from the RP2040
     - **Field Detect Interrupt (`GPIO4`):** Wakes the RP2040 or triggers LED animations when a smartphone is tapped
  2. **125 kHz Low-Frequency RFID (Building & Door Access):**
     - Powered by **Atmel/Microchip T5577 (`ATA5577C`)** transponder IC in SOIC-8
     - Emulates 125 kHz proximity cards (EM4100 / EM4200, HID ProxCard II, Indala)
     - Dual antenna interface: SMD 1812 transponder coil (`L1`, $2.38\text{ mH}$) + dedicated wire coil pads (`J3`) + $680\text{ pF}$ tuning cap (`C12`)
     - **Active Modulation:** Onboard **BSS138 N-channel MOSFET (`Q2`)** driven by `GPIO5` (`RFID_MOD`) for active Manchester load modulation
- **Hardware Deep-Sleep Power Gate (Zero LED Standby Drain):**
  - Onboard **DMG2305UX P-Channel MOSFET** (`Q1`) driven by `GPIO1` (`LED_EN`)
  - Physically disconnects the $V_{LED}$ rail during sleep, cutting the 96 WS2812B LEDs' static quiescent draw to $0\,\mu\text{A}$
- **Dual Power (USB-C + Rear CR2032 Coin Cell):**
  - GCT USB4105 16-pin USB Type-C receptacle with $5.1\text{ k}\Omega$ CC pull-down resistors and $27\,\Omega$ USB series resistors
  - **AP2112K-3.3** LDO regulator ($600\text{ mA}$ peak) powers the board at full brightness when plugged into USB-C
  - **Keystone 1060 SMD CR2032 Coin Cell Holder (`BT1`)** mounted on the back for ultra-slim portable operation
  - Dual **1N5819WS Schottky OR-ing diodes (`D2`, `D3`)** automatically switch between USB-C and the CR2032 coin cell with zero back-feeding
- **4-Pin Vertical JST-XH Expansion Port (`J2`):**
  - Shrouded **JST-XH 2.5mm 4-pin vertical connector (`B4B-XH-A`)** exposing `3V3`, `GND`, `GPIO7`, and `GPIO8` — zero exposed bare male GPIO pins
- **Interactive Tactile Controls:**
  - `RUN` (Reset) tactile switch (`SW1`)
  - `BOOT` (BOOTSEL / QSPI_SS) tactile switch (`SW2`) for USB drag-and-drop programming
  - `USER` (`GPIO6`) tactile switch (`SW3`) for mode cycling / animations

---

## 📌 RP2040 Pinout & Signal Mapping

| Signal | RP2040 Pin | GPIO / Function | Electrical Type | Description |
| :--- | :---: | :---: | :---: | :--- |
| **LED_DIN** | Pin 2 | GPIO0 (PIO0) | Digital Output | Matrix Serial Data Input (800 kHz WS2812B stream) |
| **LED_EN** | Pin 3 | GPIO1 | Digital Output | LED Power Gate (Active-LOW: `LOW` = ON, `HIGH` = OFF) |
| **I2C_SDA** | Pin 4 | GPIO2 (I2C1) | I2C Open-Drain | NTAG I2C Plus Serial Data Line (4.7k pull-up to 3.3V) |
| **I2C_SCL** | Pin 5 | GPIO3 (I2C1) | I2C Open-Drain | NTAG I2C Plus Serial Clock Line (4.7k pull-up to 3.3V) |
| **NFC_FD** | Pin 6 | GPIO4 | Digital Input | NTAG Field Detect Interrupt (Active-LOW, 10k pull-up) |
| **RFID_MOD** | Pin 7 | GPIO5 | Digital Output | 125 kHz Active Load Modulation Gate via Q2 BSS138 |
| **USER_SW** | Pin 8 | GPIO6 | Digital Input | Tactile Pushbutton `SW3` (Active-LOW) |
| **EXT_GPIO1 / 2** | Pin 9 / 11 | GPIO7 / GPIO8 | GPIO / I2C | 4-Pin Vertical JST-XH Expansion (`J2` Pins 3 & 4) |
| **RUN_SW** | Pin 26 | RUN | Reset | Active-LOW Hardware Reset `SW1` (10k pull-up + 100nF) |
| **BOOTSEL** | Pin 56 | QSPI_SS | Boot Mode | Hold `SW2` while resetting to enter USB UF2 bootloader |
| **USB D- / D+** | Pin 46 / 47 | USB_DM / USB_DP | Differential USB | Native USB 1.1 via 27 Ω series resistors (`R14`, `R15`) |
| **XTAL** | Pin 20 / 21 | XIN / XOUT | Clock | 12 MHz Crystal (`Y1`) + 15 pF load caps + 1 kΩ series R |
| **QSPI Flash** | Pin 51–56 | QSPI_SD0..3/CLK/SS | QSPI | W25Q16JVSSIQ 2 MB External Flash (`U6`) |

---

## 📦 Hardware & Manufacturing Files

The board is 100% routed (**1,503 track segments, 42 vias, 0 copper pours**) and verified with KiCad 10 DRC (**0 errors, 0 warnings, 0 unconnected pads**), ready for turnkey assembly at JLCPCB / PCBWay:

- **KiCad PCB:** [`card_v2.kicad_pcb`](card_v2.kicad_pcb)
- **KiCad Project:** [`card_v2.kicad_pro`](card_v2.kicad_pro)
- **Order-Ready Gerbers Archive:** [`pcb_business_card_v2_gerbers.zip`](pcb_business_card_v2_gerbers.zip)
- **Bill of Materials (BOM):** [`fab_v2/BOM.csv`](fab_v2/BOM.csv)
- **Pick-and-Place Centroids (CPL):** [`fab_v2/CPL.csv`](fab_v2/CPL.csv)
- **DRC Report:** [`drc_report.txt`](drc_report.txt)
- **Custom Footprints:** [`custom.pretty/`](custom.pretty/)

### Recommended Fabrication Settings:
| Parameter | Recommended Value |
| :--- | :--- |
| **Layers** | 2 Layers (no full copper pours) |
| **PCB Thickness** | 1.0 mm (ultra-slim wallet profile) or 1.6 mm (standard) |
| **Solder Mask** | Matte Black or Dark Green |
| **Silkscreen** | White |
| **Surface Finish** | ENIG (Electroless Nickel Immersion Gold) |
| **Copper Weight** | 1 oz Cu |

---

## 📜 License & Author

Designed and engineered by **Shmcandi**. Released under the **MIT License**.
