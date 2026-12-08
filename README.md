# dsPIC30F2010 Proteus Library v1.0

Simulate the Microchip **dsPIC30F2010** (28-pin motor control DSC) in Proteus. Load your `.HEX` file and run your firmware in simulation before you touch hardware.

Model by **Adam Ubaid — Daniyal Electronics Workshop**
YouTube: https://youtube.com/@daniyalelectronicsworkshop

## Download

Get the latest release from the [Releases](../../releases) page, or download `dsPIC30F2010_Proteus_Library_v1.0_DaniyalEW.zip` from this repository.

## What is inside

| File | Purpose |
|---|---|
| `INSTALL.bat` | Automatic installer (asks for Admin) |
| `LIBRARY/DANIYAL_EW.LIB` | Proteus device library |
| `MODELS/DSPIC30F2010.DLL` | Simulation model, 32-bit (Proteus 7.x / 8.x) |
| `MODELS_x64_Proteus9/DSPIC30F2010.DLL` | Simulation model, 64-bit (Proteus 9.x) |
| `Example/dsPIC30F2010_LCD_Demo.pdsprj` | Demo project: dsPIC + 16x2 LCD + potentiometer |

## Installation

1. Close Proteus.
2. Double-click `INSTALL.bat` and click **Yes** on the Admin prompt.
3. Open Proteus, press **P** (Pick Devices), search **DSPIC30F2010**.
   Category: *Microprocessor ICs* → Sub-category: *Daniyal Electronics Workshop*.

Manual installation (if the installer cannot find your Proteus folder):

- `DANIYAL_EW.LIB` → `<Proteus data folder>\LIBRARY\`
- `DSPIC30F2010.DLL` → `<Proteus data folder>\MODELS\`
- Proteus 8 data folder is usually `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\`
- Proteus 7 is usually `C:\Program Files (x86)\Labcenter Electronics\Proteus 7 Professional\`
- For Proteus 9, copy the DLL from `MODELS_x64_Proteus9` instead.

## Usage

- Double-click the chip and set **Program File** to your `.HEX` file.
- Set **Processor Clock Frequency** to your crystal value (default 7.3728 MHz). The PLL x4/x8/x16 from the FOSC configuration word is applied automatically — enter only the crystal frequency.
- Power pins (VDD/VSS) are not on the symbol and are not needed for simulation. If AVDD/AVSS are left open, the ADC uses 5V / 0V as reference.
- RB0..RB5 (AN0..AN5) are analog pins: connect a pot, divider or sensor directly. They also work as digital I/O.
- If MCLR is left unconnected the chip runs; it is not held in reset.
- The warning *"SPICE failed to connect pin V+"* may appear. It can be ignored.

## Simulated features

CPU (full dsPIC30F instruction set, DSP, REPEAT/DO, DIV), interrupts and traps, ports B–F, Timer1/2/3, Motor Control PWM (dead-time, override, fault input), 10-bit ADC, EEPROM/NVM, WDT, oscillator/PLL, INT0–2, change notification.

Not yet simulated: UART, SPI, I2C, Input Capture, Output Compare, QEI.

## Version support

| Proteus version | Status |
|---|---|
| Proteus 8.0 (32-bit) | Tested — working |
| Proteus 7.x / 8.x | Same 32-bit DLL, expected to work (not tested) |
| Proteus 9.x (64-bit) | x64 DLL included, not tested yet |

## Learn dsPIC programming

Free step-by-step lessons and paid project source code:
https://daniyalelectronicsworkshop.blogspot.com/

© 2026 Adam Ubaid — Daniyal Electronics Workshop. dsPIC30F2010 is a product of Microchip Technology Inc. This is an independent simulation model, not affiliated with Microchip or Labcenter Electronics.
