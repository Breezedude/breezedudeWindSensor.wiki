The firmware of the Breezedude can be updated by drag&drop of uf2 files.

### Updating the firmware
* Connect the Breezedude to your computer via USB
* Press reset button twice. The blue LED should fade slowly and a USB mass storage device "BREEZEBOOT" should be detected on your computer
* get the latest .uf2 firmware file in release section and copy it on the root of the Breezedude flash drive
* the Breezedude will restart automatically and connect as a mass storage device containing the settings file



### Updating the bootloader
* Connect the Breezedude to your computer via USB
* Press reset button twice. The blue LED should fade slowly and a USB mass storage device "BREEZEBOOT" should be detected on your computer
* get the latest .uf2 bootloader update file and copy it on the root of the Breezedude flash drive
* the Breezedude will restart automatically.
* Check bootloader version in INFO_UF2.TXT

### WS80/90 firmware update
The WS80 firmware should be updated according to the dfu-software and manual provided by ecowitt. Check firmware compatibility notes in Breezedude release section