If you want to build it from scratch yourself, here is a short guide. This is not meant to be a easy step-by-step manual and may require some basic knowledge in embedded development, SMD soldering skills and programming.

## Getting the PCB
The KiCAD files are included in the repo. Generate gerber files (+BOM/CPL) using a fabrication plugin of your choice. You can choose ordering a naked PCB and source & solder the components yourself or order a SMD pre-assembled PCB. Battery holder, connectors and SMA connector can be soldered by hand.

For private use (within your club and the friends of the other club...) this can be done free of charge. If you plan to sell the boards (commercially) a small licensing fee will help support my work (see LICENSE for details).

## Flashing the bootloader
A factory new SAMD21 IC ships without any firmware. For programming, it requires a compatible SWD programmer. 

**ST-Link does not work with SAMD21**

The following should work (see [PIO docs](https://docs.platformio.org/en/stable/plus/debugging.html#tools-debug-probes))
* [blackmagic](https://docs.platformio.org/en/stable/plus/debug-tools/blackmagic.html)
* [Atmel ICE](https://docs.platformio.org/en/stable/plus/debug-tools/atmel-ice.html)
* [Segger Jlink](https://docs.platformio.org/en/stable/plus/debug-tools/jlink.html)

The [adafruit bootloader](https://github.com/adafruit/uf2-samdx1) is used. A binary of a custom breezedude version is included in this repo.

Connect SDWIO, SWDCLK, GND and apply battery voltage for flashing. The blue LED should start fading after flashing.

After flashing the bootloader once, the firmware and bootloader can be updated by drag&drop UF2 updates.