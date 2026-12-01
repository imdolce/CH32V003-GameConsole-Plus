# CH32V003 Game Console Plus

![MCU](https://img.shields.io/badge/MCU-CH32V003J4M6-blue.svg)
![Charger](https://img.shields.io/badge/Charger-IP2312_500mA-orange.svg)
![Protection](https://img.shields.io/badge/Protection-DW01A_+_8205A-green.svg)
![License](https://img.shields.io/badge/License-CC_BY--SA_3.0_%2F_GPL_v3-purple.svg)

**CH32V003 Game Console Plus** is an open-source, pocket-sized handheld game console powered by the ultra-low-cost **WCH CH32V003J4M6** 32-bit RISC-V microcontroller and a **0.96" 128×64 I2C OLED** display.

Revised from **[wagiminator/CH32V003-GameConsole](https://github.com/wagiminator/CH32V003-GameConsole)**, this "Plus" hardware revision replaces the original coin cell holder with a **rechargeable single-cell Li-ion / LiPo battery** system featuring a **USB Type-C IP2312 synchronous buck charger** (configured for **500 mA** charging, suitable for 500–800 mAh reused cells), **DW01A + 8205A** battery protection, an **AP2112K-3.3V** LDO regulator, configurable **OLED power pinout jumpers (`S1` / `S2`)**, and a **3D-printed shell**.

> [!IMPORTANT]
> If you are building or flashing firmware for this console, read the **[Software Fix: 500 ms OLED Startup Delay](#software-fix-500-ms-oled-startup-delay-ssd1306--ssd1315)** section below. The CH32V003 boots faster than many SSD1306 / SSD1315 OLED modules finish their internal Power-On Reset (POR), which causes a blank screen on cold boot unless a startup delay is included.

---

## Hardware & CAD Showcase

### 3D PCB View

| Front View | Back View |
|:-:|:-:|
| ![Front 3D Render](media/front-3d.png) | ![Back 3D Render](media/back-3d.png) |

### Fully Assembled Board

| Assembled Board — Front | Assembled Board — Back *(v1.0 Prototype)* |
|:-:|:-:|
| ![Assembled Front](media/front-assembled.jpg) | ![Assembled Back](media/back-assembled.jpg) <br> *(v1.0 without HM1160, added a charge current program resistor to limit charge current for 3.7V 1000mAh cell used; resolved in v1.1)* |

### 3D Printable Enclosure & Media

![CAD Shell Isometric View](media/cad-isometric-view.png)

The custom 3D-printed enclosure is available in both [`cad/shell.step`](cad/shell.step) and [`cad/shell.stl`](cad/shell.stl).

Use 2x M3x5mm SHCS screws to mount the board to the 3D printed shell.

### Video Showcase

| Assembly & Install Guide | Working Console Showcase |
|:-:|:-:|
| [![Assembly & Install Guide Preview](media/install-guide-preview.gif)](media/install-guide.mp4) | [![Console Showcase Preview](media/showcase-preview.gif)](media/showcase.mp4) |

---

## Key Features & Improvements

- **Rechargeable Li-ion / LiPo Battery Support**: Replaces the original CR2032/LIR2032 coin cell with a  single-cell 3.7V 800-1000mAh lithium batteries (such as 500–800 mAh pouch or reused vape cells).
- **USB Type-C Synchronous Buck Charging**: **Injoinic IP2312U** charging at **500mA**, supports both USB Type-A-to-C and Type-C-to-C cables.
- **Integrated Battery Protection**: **DW01A** + **8205A** dual N-MOSFET protection circuit provides overcharge, over-discharge, overcurrent, and short-circuit protection.
- **Regulated 3.3V System Rail**: **AP2112K-3.3TRG1** LDO provides 3.3V to the MCU, OLED, and buzzer, controlled by a power switch (`OFF / ON`).
- **Universal OLED Power Pinout Jumpers**: Solder jumpers let you match both `GND-VCC-SCL-SDA` and `VCC-GND-SCL-SDA` 0.96" I2C OLED modules.
- **3D-Printable Shell**: Custom-fitted enclosure available in [`cad/shell.step`](cad/shell.step) and [`cad/shell.stl`](cad/shell.stl).

### Hardware Revision History

| Revision | Date | Changelog |
|:--------:|:----:|:----------|
| **v1.0** | 2026-01-17 | Initial production release with rechargeable Li-ion support, DW01A + 8205A protection, IP2312 charger, and HM1160 battery indicator footprint. |
| **v1.1** | 2026-11-30 | Removed unused HM1160 battery indicator section; added `R19` (`270 kΩ`) to set IP2312 charge current to **500 mA** (suitable for 500–800 mAh reused cells). |

---

## Technical Specifications

| Parameter                  | Specification                                                          |
|:-------------------------- |:---------------------------------------------------------------------- |
| **Microcontroller**        | WCH CH32V003J4M6 (SOP-8, 32-bit RISC-V QingKe V2A, 16 KB Flash, 2 KB SRAM) |
| **Firmware Clock (`F_CPU`)** | 12 MHz (games) / 48 MHz (`tiny_conway`) via internal HSI               |
| **Display**                | 0.96" 128×64 monochrome I2C OLED (`SSD1306` / `SSD1315`, addr `0x3C` / `0x78`) |
| **PCB Dimensions**         | 36 × 54 mm, 1.6mm board thickness                                      |
| **Charging Input**         | USB Type-C 6P (`5V` DC)                                                |
| **Charger IC**             | Injoinic IP2312U_VSET                                                  |
| **Battery Protection IC**  | DW01A  + 8205A dual N-MOSFET                               |
| **3.3V Regulator**         | AP2112K-3.3TRG1                                                  |
| **Battery Connector**      | `CN1` (`BX-XH2.54-2PZZ`, 2-pin 2.54 mm JST-XH)                         |
| **Programming Interface**  | (`PRG`) 3-pin header (`3V3`, `DIO` / `PD1`, `GND`) for WCH-LinkE  |
| **Audio**                  | `2.7 kHz` cylindrical buzzer (to reduce cost)                                           |

---

## Pinout & Hardware Configuration

### 1. MCU & Header Pinout

| Header / Pin | Function | CH32V003J4M6 Pin | Notes |
|:------------ |:-------- |:---------------- |:----- |
| **`PRG` (`H7`) Pin 1** | `3V3` | Pin 4 (`VDD`) | 3.3V power rail |
| **`PRG` (`H7`) Pin 2** | `DIO` | Pin 8 (`PD1/SWIO`) | Single-wire debug & programming |
| **`PRG` (`H7`) Pin 3** | `GND` | Pin 2 (`VSS`) | System ground |
| **Buzzer (`Q2` Gate)** | `BEEP` | Pin 1 (`PD6`) / `PA1` in `driver.h` | Note: SOP-8 package bonds `PD6`/`PA1` on Pin 1 |
| **Action Button (`SW5`)** | `ACT` | Pin 3 (`PA2`) | Active-low, internal pull-up |
| **OLED I2C Data** | `SDA` | Pin 5 (`PC1`) | 400 kHz I2C |
| **OLED I2C Clock** | `SCL` | Pin 6 (`PC2`) | 400 kHz I2C |
| **D-Pad Ladder** | `PAD` | Pin 7 (`PC4`) | Analog ADC input (`UP`, `DOWN`, `LEFT`, `RIGHT`) |


---

### 2. OLED Power Pinout Selection (`S1` / `S2`)

![OLED Jumper Shorting Guide](media/short-guide.png)

0.96" I2C OLED modules are manufactured with two incompatible power pin orders (`GND-VCC-SCL-SDA` vs. `VCC-GND-SCL-SDA`). Configure solder jumpers **`S1`** and **`S2`** on the back of the PCB **before** powering the board.

For most OLED modules on the market, shorting the pins as the image above, denoted in red rectangles, would power the OLED.

| OLED Module Pinout *(Left → Right on Front)* | `S1` Jumper (`OLED+`) | `S2` Jumper (`OLED-`) | Notes |
|:-------------------------------------------- |:---------------------:|:---------------------:|:------|
| **`GND` — `VCC` — `SCL` — `SDA`** *(Standard, shown above)* | Bridge **Middle + Bottom** (`3V3`) | Bridge **Top + Middle** (`GND`) | Matches `media/short-guide.png` and `media/front-assembled.jpg`. |
| **`VCC` — `GND` — `SCL` — `SDA`** *(Reversed Power)* | Bridge **Top + Middle** (`GND`) | Bridge **Middle + Bottom** (`3V3`) | Swaps power polarity on pins 1 & 2 of `U8`. |

> [!WARNING]
> DO NOT BRIDGE ALL OF THE 3 PADS.

---

### 3. Gamepad Analog Resistor Ladder

The four directional buttons (`SW1`–`SW4`) share a single ADC pin (`PC4`) via `R9` (`2 kΩ` pulldown to `GND`):

| Button | Designator | Series Resistor | Expected ADC Value *(10-bit)* |
|:------ |:----------:|:---------------:|:-----------------------------:|
| **RIGHT** | `SW4` | `R8` (`20 kΩ`) | ~90 |
| **UP** | `SW1` | `R5` (`8.2 kΩ`) | ~197 |
| **DOWN** | `SW2` | `R6` (`3.9 kΩ`) | ~346 |
| **LEFT** | `SW3` | `R7` (`2 kΩ`) | ~511 |
| **ACT** | `SW5` | Digital (`PA2`) | Active-Low (`0`) |

---

### 4. Charging Status LEDs (`IP2312`)

| `LED6` (Red) | `LED7` (Blue) | Charger State |
|:------------:|:-------------:|:--------------|
| **ON** | **OFF** | **Charging** (`500 mA`) |
| **OFF** | **ON** | **Charge Complete** |

---

## Software & Flashing

The [`software/`](software/) directory includes six games plus a joypad calibration utility:

| Folder | Description | Clock (`F_CPU`) | Cold-Boot Delay (`DLY_ms(500)`) |
|:------ |:----------- |:---------------:|:-------------------------------:|
| [`software/tiny_arkanoid`](software/tiny_arkanoid) | Brick breaker arcade game | 12 MHz | Included |
| [`software/tiny_conway`](software/tiny_conway) | Conway's Game of Life (DMA I2C) | 48 MHz | Included |
| [`software/tiny_invaders`](software/tiny_invaders) | Space Invaders clone | 12 MHz | Included |
| [`software/tiny_lander`](software/tiny_lander) | Lunar Lander game | 12 MHz | Included |
| [`software/tiny_pacman`](software/tiny_pacman) | Pac-Man clone | 12 MHz | Included |
| [`software/tiny_tris`](software/tiny_tris) | Tetris clone | 12 MHz | Included |
| [`software/calibrator`](software/calibrator) | Joypad ADC value diagnostic utility | 12 MHz | Excluded *(not a game)* |

### Building & Flashing

Connect a **WCH-LinkE** programmer to the 3-pin **`PRG` (`H7`)** header (`3V3`, `DIO`, `GND`) with `SW6` switched `OFF`:

- **Using PlatformIO** (recommended on Windows/macOS/Linux):
  ```bash
  cd software/tiny_pacman
  pio run --target upload
  ```
- **Using Makefile + `rvprog`** (Linux):
  ```bash
  cd software/tiny_pacman
  make flash
  ```
- **Pre-compiled Binaries**: Ready-to-flash `.bin` and `.hex` files are located inside each project's `bin/` folder (e.g., [`software/tiny_pacman/bin/`](software/tiny_pacman/bin/)).

---

## Software Fix: 500 ms OLED Startup Delay (`SSD1306` / `SSD1315`)

### The Problem

When flashing the **original upstream firmware** from `wagiminator/CH32V003-GameConsole`, powering on the console via `SW6` from a cold state often leaves the **OLED screen completely blank**—the display appears unrecognized by the microcontroller. However, **quickly power cycling** the slide switch (`OFF` → `ON`) makes the console boot and render normally.

### Root Cause

This is a classic **fast-boot race condition** between the CH32V003 and the OLED controller's Power-On Reset (POR) sequence:

1. **The CH32V003 Boots Almost Instantly**: Once `SW6` enables the `AP2112K-3.3` LDO, the CH32V003J4M6 exits reset and enters `main()` within a few milliseconds, immediately calling `JOY_init()` → `OLED_init()` → `I2C_start(0x78)`.
2. **Blocking I2C Polling Hangs on NACK**: Both [`i2c_tx.c`](software/tiny_arkanoid/src/i2c_tx.c#L58-L64) and [`i2c_dma.c`](software/tiny_conway/src/i2c_dma.c#L59-L68) poll indefinitely for the slave `ADDR` ACK bit (`while(!I2C_checkEvent(I2C_ADDR_TRANSMITTED));` / `while(!(I2C1->STAR1 & I2C_STAR1_ADDR));`). If the OLED does not acknowledge address `0x78` (`0x3C << 1`), the MCU hangs forever in that loop.
3. **SSD1306 vs. SSD1315 Power-On Reset Timing**:
   - Many modern 0.96" I2C OLED modules sold as "SSD1306" actually ship with an **SSD1315** controller (a drop-in replacement with a higher ~688 kHz internal oscillator vs. ~370 kHz on SSD1306 and updated `VDD`/`VBAT` power-sequencing circuitry) or rely on an onboard RC network / voltage supervisor on the `RES#` pin.
   - Both **SSD1306** and **SSD1315** require time after `VDD` rises for their internal POR circuit, oscillator, and internal DC-DC charge pump to stabilize (typically **100–200+ ms** depending on the module's `RES#` RC time constant and LDO ramp). Any I2C transaction sent during this window is ignored or **NACKed**, locking the CH32V003 in `I2C_start()`.
4. **Why Quick Power Cycling Worked**: Flipping `SW6` `OFF` and back `ON` rapidly prevents the OLED module's decoupling and charge-pump capacitors from fully discharging (or keeps `RES#` above threshold while the MCU restarts cleanly), so the display finishes POR before the MCU sends `0x78` on the second boot.

### The Fix

Every game in `software/` (excluding [`calibrator`](software/calibrator/src/main.c), which is a diagnostic tool rather than a game) adds a **`500 ms` startup delay** (`DLY_ms(500);`) in `main.c` before initializing the OLED over I2C:

```c
// Example: software/tiny_pacman/src/main.c (also applied to tiny_arkanoid,
// tiny_invaders, tiny_lander, and tiny_tris)
int main(void) {
  // Wait for SSD1306/SSD1315 OLED Power-On Reset (POR) to complete
  DLY_ms(500);

  // Setup
  JOY_init();
  ...
```

For [`tiny_conway`](software/tiny_conway/src/main.c), which initializes I2C directly with DMA instead of `JOY_init()`, the delay is placed right before `I2C_init()`:

```c
  // Init OLED
  DLY_ms(500);                            // wait for OLED power-on reset
  I2C_init();                             // initialize I2C first
```

This `500 ms` margin comfortably covers both SSD1306 and SSD1315 modules across varying RC reset networks and battery voltages, guaranteeing reliable cold-boot initialization on the first power-on.

---

## Schematic, Gerber & BOM Files

- **Schematic PNG**: [`schematic/SCH_game-console_1-P1_2026-12-01.png`](schematic/SCH_game-console_1-P1_2026-12-01.png)
- **Schematic PDF**: [`schematic/SCH_game-console_2026-12-01.pdf`](schematic/SCH_game-console_2026-12-01.pdf)
- **Gerber Files**: [`gerber/Gerber_game-console_2026-12-01.zip`](gerber/Gerber_game-console_2026-12-01.zip)
- **Interactive BOM**: [`bom/InteractiveBOM_game-console_2026-12-1.html`](bom/InteractiveBOM_game-console_2026-12-1.html)

![CH32V003 Game Console Plus Schematic](schematic/SCH_game-console_1-P1_2026-12-01.png)

---

## Bill of Materials (BOM)

| Designator | Description / Value | Package / Footprint | Qty |
|:---------- |:------------------- |:------------------- |:---:|
| **U1** | CH32V003J4M6 (RISC-V MCU) | SOP-8 | 1 |
| **U2** | DW01A (Battery Protection IC) | SOT-23-6 | 1 |
| **U4** | AP2112K-3.3TRG1 (3.3V LDO Regulator) | SOT-23-5 | 1 |
| **U5** | IP2312U_VSET (Li-ion Charger IC) | SOP-8-EP | 1 |
| **U8** | 0.96" 128×64 I2C OLED (`SSD1306` / `SSD1315`) | 4-pin 2.54mm Module | 1 |
| **Q1** | 8205A (Dual N-Channel MOSFET) | SOT-23-6 | 1 |
| **Q2** | AO3400 (N-Channel MOSFET) | SOT-23-3 | 1 |
| **USB1** | USB Type-C 6P Receptacle (`TYPE-C 6P(073)`) | SMD Type-C 6P | 1 |
| **CN1** | 2-Pin Battery Connector (`BX-XH2.54-2PZZ`) | TH 2P 2.54mm | 1 |
| **H7** | 3-Pin Programming Header (`PRG`) | TH 3P 2.54mm | 1 |
| **BUZZER1** | 2.7 kHz Buzzer | TH BD9.0 P4.00 | 1 |
| **SW1–SW5** | Tactile Push Buttons (`UP`, `DOWN`, `LEFT`, `RIGHT`, `ACT`) | SMD 6×6 mm (`SH-6X6X8H-TP`) | 5 |
| **SW6** | Slide Switch (`OFF / ON`) | SMD `MK-12C02-G020` | 1 |
| **L1** | 1 µH Power Inductor | SMD 4.4×4.2 mm | 1 |
| **LED6** | Red SMD LED (`CHG`) | 0603 | 1 |
| **LED7** | Blue SMD LED (`FULL`) | 0603 | 1 |
| **R1, R2** | 5.1 kΩ | 0603 | 2 |
| **R3, R11, R12, R13** | 100 Ω | 0603 | 4 |
| **R4, R16** | 1 kΩ | 0603 | 2 |
| **R5** | 8.2 kΩ | 0603 | 1 |
| **R6** | 3.9 kΩ | 0603 | 1 |
| **R7, R9** | 2 kΩ | 0603 | 2 |
| **R8** | 20 kΩ | 0603 | 1 |
| **R10** | 10 kΩ | 0603 | 1 |
| **R14** | 51 kΩ | 0603 | 1 |
| **R15** | 0.50 Ω (`0R50`) | 0603 | 1 |
| **R17** | 2 Ω (`2R`) | 0603 | 1 |
| **R19** | 270 kΩ (`ICHG = 500 mA`) | 0603 | 1 |
| **C1, C2, C3** | 100 nF | 0603 | 3 |
| **C11, C12** | 2.2 µF | 0603 | 2 |
| **C5, C6, C7, C8, C9** | 10 µF | 1206 | 5 |

---

## License & Credits

- **Hardware Revision & Documentation**: Revised by **[dolce_st](https://github.com/imdolce)**, base document generated by **Google Gemini**.
- **Original Project**: Based on **[CH32V003-GameConsole](https://github.com/wagiminator/CH32V003-GameConsole)** by **Stefan Wagner ([wagiminator](https://github.com/wagiminator))**.
- **TinyJoypad Game Ports**: Original ATtiny85 games by **Daniel Champagne ([TinyJoypad](https://sites.google.com/view/arduino-collection))**, ported to CH32V003 by Stefan Wagner.
- **Licenses**:
  - Hardware design, CAD files, documentation, `calibrator`, and `tiny_conway`: **[Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/)**.
  - TinyJoypad game ports (`tiny_arkanoid`, `tiny_invaders`, `tiny_lander`, `tiny_pacman`, `tiny_tris`): **[GNU General Public License v3.0 (GPL-3.0)](software/tiny_pacman/COPYING.txt)**.
