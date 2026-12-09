# BaseBoard firmware

Basic blink program for the BaseBoard (STM32F103T8U6). It alternates the two
software-controlled LEDs, D3 (PA8) and D4 (PB5).

Status: untested on hardware (the board has not been built yet).

## Build and upload (PlatformIO)

1. Install VS Code and the PlatformIO extension.
2. Open this `firmware/` folder in VS Code.
3. Connect an ST-Link V2 to the SWD header J5:

   | J5 pin | Signal | ST-Link pin |
   |---|---|---|
   | 1 | 3V3 | leave unconnected if the board is powered over USB |
   | 2 | SWDIO | SWDIO |
   | 3 | SWCLK | SWCLK |
   | 4 | GND | GND |

4. Click Upload in PlatformIO (or run `pio run -t upload`).

## Pins

| LED | Pin | Notes |
|---|---|---|
| D1 | none | Power indicator, from VBUS |
| D2 | none | Power indicator, from 3V3 |
| D3 | PA8 | HIGH = on |
| D4 | PB5 | HIGH = on |

BTN1 and BTN2 are not connected to the MCU in this revision.
