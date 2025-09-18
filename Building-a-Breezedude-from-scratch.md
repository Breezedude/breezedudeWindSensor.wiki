If you want to build it from scratch yourself, here is a short guide. This is not meant to be a easy step-by-step manual and may require some basic knowledge in embedded development, SMD soldering skills and programming.

## Getting the PCB
The KiCAD files are included in the repo. Generate gerber files (+BOM/CPL) using a fabrication plugin of your choice. You can choose ordering a naked PCB and source & solder the components yourself or order a SMD pre-assembled PCB. LoRa modules may be out of stock and need to be purchased before. Battery holder, connectors and SMA connector can be soldered by hand and need to be sourced seperatly.

For private use (within your club and the friends of the other club...) this can be done free of charge. If you plan to sell the boards (commercially) a small licensing fee will help support my work (see LICENSE for details).

## Sourcing required parts
These are the parts recommended for using as they are tested in my builds. You can choose any other as well. I try to keep the links up to date. The prices are just material and sometimes broken down to 1 pcs. Not including shipping cost.

- [Sensor Ecowitt WS85](https://de.aliexpress.com/item/1005006903955376.html) 90€
- 1m cable 4 core 1€
- [Case](https://www.reichelt.de/de/de/shop/produkt/industriegehaeuse_88_x_64_x_42_mm_ip65_lichtgrau-324303?nbc=1) 3€
- [868Mhz antenna](https://de.aliexpress.com/item/32971572938.html) 2€
- [5V solar cell 60x60mm](https://de.aliexpress.com/item/4000528815047.html) 1-2€
- Li-Ion rechargeable battery 16340 3-5€
- cable glands and nuts(2x PG7, 1x [M20 for 13mm](https://www.reichelt.de/de/de/shop/produkt/kabelverschraubung_syntec_m20_x_1_5_mm_7_0_-_13_0_mm-299755?nbc=1)) 2€

- [Waterproof vent plug M6](https://www.reichelt.de/de/de/shop/produkt/druckausgleichselement_m6_grau_2_stueck-371153?nbc=1) 0.90€
- 2x [mounting clamp 48mm](https://www.ebay.de/itm/263444814415) 1€
- 50cm [aluminium square-round tube](https://alu-spezi.de/epages/39916185-3f40-410c-8304-8e98310e5b8d.sf/de_DE/?ObjectPath=/Shops/39916185-3f40-410c-8304-8e98310e5b8d/Products/%22E1Vier%2013%2C5x13%2C5x1%2C25%22) 1.50€
- Some screws & aluminum plates for build a mounting adapter

**For the pole**
- [PVC cap for tube 48mm](https://www.amazon.de/dp/B0972WNKT6) 0,60€
- Steel pole 6m 48.3mm (ask your local metalworker or scaffolder) 45€

- [ground-screw](https://www.strefa.de/erdungsschraube-vzm-rund-68x1000mm-3-x-m8-packung-1-st-p61190) (if soft ground) 20€

## Flashing the bootloader
A factory new SAMD21 IC ships without any firmware. For programming, it requires a compatible SWD programmer. The [adafruit bootloader](https://github.com/adafruit/uf2-samdx1) is used. A binary of a custom breezedude version is included in this repo (only changed the USB PIDs & descriptor and names of the bootloader flash drive)

Connect SDWIO, SWDCLK, GND and apply battery voltage for flashing. The blue LED should start fading after flashing.

After flashing the bootloader once, the firmware and bootloader can be updated by drag&drop UF2 updates.

Bootloader flashing using a DAPLink as programmer
<br><img src="https://github.com/user-attachments/assets/1d8ee55a-b6d8-4626-85be-335001998a83" width="350"><br>
1.27mm Pinheader as kind of pressfit the SWD socket
<br><img src="https://github.com/user-attachments/assets/0fcbfb51-9205-4122-8c3c-1c01a1064b79" width="350"><br>

**ST-Link does not work with SAMD21**

For just flashing the bootloader binary an open-ocd compatible CMSIS-DAP is the easiest choice. Install open -ocd according to its documentation (+add to PATH) and run

`openocd -f interface/cmsis-dap.cfg -f target/at91samdXX.cfg -c "program bootloader-breezedude-v3.16.0-19-atmel.bin verify reset exit 0x00000000"`
within the bootloader directory.

output should look like this:

```
openocd -f interface/cmsis-dap.cfg -f target/at91samdXX.cfg -c "program bootloader-breezedude-v3.16.0-19-atmel.bin verify reset exit 0x00000000"
Open On-Chip Debugger 0.12.0 (2025-07-10) [https://github.com/sysprogs/openocd]
Licensed under GNU GPL v2
libusb1 d52e355daa09f17ce64819122cb067b8a2ee0d4b
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Warn : DEPRECATED: auto-selecting transport "swd". Use 'transport select swd' to suppress this message.
Info : Using CMSIS-DAPv2 interface with VID:PID=0x0d28:0x0204, serial=00000080003400454e00000e4e574c50a5a5a5a597969908
Info : CMSIS-DAP: SWD supported
Info : CMSIS-DAP: SWO-UART supported
Info : CMSIS-DAP: Atomic commands supported
Info : CMSIS-DAP: Test domain timer supported
Info : CMSIS-DAP: FW Version = 2.1.0
Info : CMSIS-DAP: Serial# = 00000080003400454e00000e4e574c50a5a5a5a597969908
Info : CMSIS-DAP: Interface Initialised (SWD)
Info : SWCLK/TCK = 1 SWDIO/TMS = 1 TDI = 0 TDO = 0 nTRST = 0 nRESET = 1
Info : CMSIS-DAP: Interface ready
Info : clock speed 400 kHz
Info : SWD DPIDR 0x0bc11477
Info : [at91samd.cpu] Cortex-M0+ r0p1 processor detected
Info : [at91samd.cpu] target has 4 breakpoints, 2 watchpoints
Info : [at91samd.cpu] Examination succeed
Info : [at91samd.cpu] starting gdb server on 3333
Info : Listening on port 3333 for gdb connections
[at91samd.cpu] halted due to debug-request, current mode: Thread
xPSR: 0x21000000 pc: 0x00000268 msp: 0x20002de0
** Programming Started **
Info : SAMD MCU: SAMD21G18A (256KB Flash, 32KB RAM)
** Programming Finished **
** Verify Started **
** Verified OK **
** Resetting Target **
shutdown command invoked
```

## Debugging the Code
For Debugging CMSIS-DAP is currently not supported out of the box for SAMD21. ToDo: Custom script for using open-ocd

The following should work (see [PIO docs](https://docs.platformio.org/en/stable/plus/debugging.html#tools-debug-probes))
* [blackmagic](https://docs.platformio.org/en/stable/plus/debug-tools/blackmagic.html)
* [Atmel ICE](https://docs.platformio.org/en/stable/plus/debug-tools/atmel-ice.html)
* [Segger Jlink](https://docs.platformio.org/en/stable/plus/debug-tools/jlink.html)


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


