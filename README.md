# DaniyalEW Proteus Library v1.3

Free Proteus simulation models by **Adam Ubaid — Daniyal Electronics Workshop**.
YouTube: https://youtube.com/@daniyalelectronicsworkshop

Simulate the Microchip **dsPIC30F2010** (28-pin motor control DSC) in Proteus, load your `.HEX` file and run your firmware in simulation before you touch hardware — and now drive a real solar-inverter style segment LCD with the new HT1621 models in the same library.

## Devices in v1.3

| Device | What it is |
|---|---|
| `DSPIC30F2010` | dsPIC30F2010 motor-control DSC simulation model |
| `HT1621_LCD_A` | HT1621 segment LCD, Glass A (green) — new in v1.3 |
| `HT1621_LCD_B` | HT1621 segment LCD, Glass B (blue) — new in v1.3 |

The HT1621 LCDs are driven over just 3 pins — **CS / WR / DATA** — exactly like the real glass in solar inverters. The display stays blank until your firmware sends the SYS EN and LCD ON commands, just like the real chip.

## Download

Download **`DaniyalEW_Proteus_Library_v1.3.zip`** from the [v1.3 release](../../releases/tag/v1.3), or see all versions on the [Releases](../../releases) page.

## Installation

1. Download and extract `DaniyalEW_Proteus_Library_v1.3.zip`.
2. Close Proteus.
3. Right-click **`INSTALL.bat`** and choose **Run as administrator**, then click **Yes** on the Admin prompt.
4. Open Proteus, press **P** (Pick Devices) and search `DSPIC30F2010`, `HT1621_LCD_A` or `HT1621_LCD_B`.

Manual installation (if the installer cannot find your Proteus folder): copy the `.LIB` file into `<Proteus data folder>\LIBRARY\` and the model `.DLL` files into `<Proteus data folder>\MODELS\`. The Proteus 8 data folder is usually `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\`.

## Tested / version support

| Proteus version | Status |
|---|---|
| Proteus 8 | **Tested — working** |
| Proteus 9 (x64) | **Untested** — not verified yet; please report back if you try it there |

## dsPIC30F2010 usage

- Double-click the chip and set **Program File** to your `.HEX` file.
- Set **Processor Clock Frequency** to your crystal value (default 7.3728 MHz). The PLL x4/x8/x16 from the FOSC configuration word is applied automatically — enter only the crystal frequency.
- Power pins (VDD/VSS) are not on the symbol and are not needed for simulation. If AVDD/AVSS are left open, the ADC uses 5V / 0V as reference.
- RB0..RB5 (AN0..AN5) are analog pins: connect a pot, divider or sensor directly. They also work as digital I/O.
- If MCLR is left unconnected the chip runs; it is not held in reset.
- The warning *"SPICE failed to connect pin V+"* may appear. It can be ignored.

Simulated: CPU (full dsPIC30F instruction set, DSP, REPEAT/DO, DIV), interrupts and traps, ports B–F, Timer1/2/3, Motor Control PWM (dead-time, override, fault input), 10-bit ADC, EEPROM/NVM, WDT, oscillator/PLL, INT0–2, change notification.

Not yet simulated: UART, SPI, I2C, Input Capture, Output Compare, QEI.

## HT1621 LCD usage

- Place `HT1621_LCD_A` (green glass) or `HT1621_LCD_B` (blue glass) and wire **CS**, **WR** and **DATA** to three MCU pins.
- Example wiring used in our test project: CS = RC14 (pin 12), WR = RD1 (pin 14), DATA = RF3 (pin 17) on the dsPIC30F2010.
- Send the HT1621 commands from firmware (SYS EN, then LCD ON) — the glass stays blank until then, like real hardware.

## Learn dsPIC programming

Free step-by-step lessons and project guides:
https://daniyalelectronicsworkshop.blogspot.com/

© 2026 Adam Ubaid — Daniyal Electronics Workshop. dsPIC30F2010 is a product of Microchip Technology Inc. HT1621 is a product of Holtek. These are independent simulation models, not affiliated with Microchip, Holtek or Labcenter Electronics.
