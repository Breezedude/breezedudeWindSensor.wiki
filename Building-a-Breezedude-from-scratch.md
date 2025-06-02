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

## Prepare the housing
Insert the sealing in the cover, drill holes for antenna (M20), sensor cable (M12), pressure valve (M6) and solar cell (12mm)
You can use the screws provided or replace them with M3x12 and melt nuts
<br><img src="https://github.com/user-attachments/assets/6e0fad47-8731-49a1-9f33-cec5beaa0d57" width="350"><br>
For mounting on the pole add some M5 melting nuts in the back
<br><img src="https://github.com/user-attachments/assets/46efa170-e485-4353-be4d-9e36da7011cd" width="350"><br>
Make a mounting plate according to your needs
<br><img src="https://github.com/user-attachments/assets/19a23e9f-ca65-42dd-b42e-9addcf40931c" width="350"><br>

Glue the solar cell using some neutral silicon. Mark the polarity as you can not see the labels afterwards.
<br><img src="https://github.com/user-attachments/assets/7d83eb57-503e-47b9-a73d-868ee449a1f3" width="350"><br>
When cured, solder the wires
<br><img src="https://github.com/user-attachments/assets/70332dc7-e73c-4932-8053-13e5752d5a88" width="350"><br>
The finished setup could look like this
<br><img src="https://github.com/user-attachments/assets/ce0e3003-85dc-4b86-8939-130368c0f292" width="350"><br>


