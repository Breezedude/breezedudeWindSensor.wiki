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
- Some Nuts, screws & aluminum plates for build a mounting adapter

**For the pole**
- [PVC cap for tube 48mm](https://www.amazon.de/dp/B0972WNKT6) 0,60€
- Steel pole 6m 48.3mm (ask your local metalworker or scaffolder) 45€

- [ground-screw](https://www.strefa.de/erdungsschraube-vzm-rund-68x1000mm-3-x-m8-packung-1-st-p61190) (if soft ground) 20€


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


