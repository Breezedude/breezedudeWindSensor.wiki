If you want to build it from scratch yourself, here is a short guide. This is not meant to be a easy step-by-step manual and may require some basic knowledge in embedded development, SMD soldering skills and programming. Fells free to share your build in the [discussion](https://github.com/Breezedude/breezedudeWindSensor/discussions).

## 🚧 Getting the PCB
The KiCAD files are included in the repo. Generate gerber files (+BOM/CPL) using a [fabrication plugin](https://github.com/Bouni/kicad-jlcpcb-tools) of your choice. You can choose ordering a naked PCB and source & solder the components yourself or order a SMD pre-assembled PCB. I recommend [JLC-PCB](https://jlcpcb.com/). The LoRa modules may be out of stock and need to be purchased before. Battery holder, connectors and SMA connector can be soldered by hand and need to be sourced seperatly. If you want colored connectors, you can order them from LCSC (see below), otherwise just get a [JST-PH crimping kit off amazon](https://www.amazon.de/PEBA-Crimpzange-Steckverbinder-Pin-Header-IC-Stecker/dp/B0C5D4ZWSZ) including some plugs & sockets.

>❗ For private use (within your club and the friends of the other club...) this can be done free of charge. If you plan to sell the boards (commercially) a small licensing fee will help support my work (see LICENSE for details).     
If you get some boards fabricated and sell the leftovers on tindie or kleinanzeigen for more than just the hardware cost, make sure to hit the "🍺 buy me a Landebier" button. It takes a lot of time to document everything in a way that everyone can get it working, I don't do this part for myself ;)

## 🛍 Sourcing required parts
These are the parts recommended as they are tested in my builds. You can choose any other as well. I try to keep the links up to date. 
>❕The prices are just material and sometimes broken down to 1pcs. Best supplier for Germany. Not including shipping cost.

- Sensor Ecowitt WS85 [90€](https://de.aliexpress.com/item/1005006903955376.html) / [120€](https://www.amazon.de/Ecowitt-Funk-wetterstationen-mit-Au%C3%9Fensensor/dp/B0D1Y8B4F1)
- 1m cable 4 core (e.g. old USB cable) 1€
- Case [3€](https://www.reichelt.de/de/de/shop/produkt/industriegehaeuse_88_x_64_x_42_mm_ip65_lichtgrau-324303?nbc=1)
- 868Mhz antenna [2€](https://de.aliexpress.com/item/32971572938.html)
- SMA Edge connector [0.25€](https://de.aliexpress.com/item/10000000835065.html)
- 5V solar cell 60x60mm [1-2€](https://de.aliexpress.com/item/4000528815047.html)
- Li-Ion rechargeable battery 16340 3.7V ~700mAh (Aliexpress EU, ebay, any online battery shop) 3-5€
- cable glands and nuts (2x [PG7](https://www.reichelt.de/de/de/shop/produkt/kabelverschraubung_pg7_grau_10er-pack-281164), 1x [M20 for 13mm](https://www.reichelt.de/de/de/shop/produkt/kabelverschraubung_syntec_m20_x_1_5_mm_7_0_-_13_0_mm-299755?nbc=1)) 2€
- Battery holder [2€](https://www.mouser.de/ProductDetail/Eagle-Plastic-Devices/12BH23P-GR?qs=AQlKX63v8RtoPEbnxYQ6dg%3D%3D)
- Waterproof vent plug M6 [0.90€](https://www.reichelt.de/de/de/shop/produkt/druckausgleichselement_m6_grau_2_stueck-371153?nbc=1)/[0.40€](https://de.aliexpress.com/item/1005007364150372.html)
- 2x mounting clamp 48mm [1€](https://www.ebay.de/itm/263444814415)
- 50cm aluminium square-round tube [1.50€](https://alu-spezi.de/epages/39916185-3f40-410c-8304-8e98310e5b8d.sf/de_DE/?ObjectPath=/Shops/39916185-3f40-410c-8304-8e98310e5b8d/Products/%22E1Vier%2013%2C5x13%2C5x1%2C25%22)
- Some Nuts, screws, meltnuts & aluminum plates for build a mounting adapter

LSCS parts:
* C2848400: LoRa Module Vollgo CC68 868Mhz
* C19184081: CR123A battery holder
* C20417850: 2p PH2.0 housing black
* C18077982: 2p PH2.0 housing white
* C5175230: 2p PH2.0 socket white
* C7473092: 2p PH2.0 socket black
* C20417849: 4p PH2.0 housing red
* C20417855: 4p PH2.0 housing blue
* C20417852: 4p PH2.0 housing black
* C22388586: 4p PH2.0 socket red
* C20617121: 4p PH2.0 socket blue
* C7473093: 4p PH2.0 socket black
* C5301850: SMA edge connector


**For the pole**
- [PVC cap for tube 48mm](https://www.amazon.de/dp/B0972WNKT6) 0.60€
- Steel pole 6m 48.3mm (ask your local metalworker or scaffolder) 45€

- [ground-screw](https://www.strefa.de/erdungsschraube-vzm-rund-68x1000mm-3-x-m8-packung-1-st-p61190) (if soft ground) 20€


## 🏠 Prepare the housing
Insert the sealing in the cover, drill holes for antenna (M20), sensor cable (M12), pressure valve (M6) and solar cell (12mm).    
I use a lasercutter for this and rework the drills with a drill afterwards.     
>⚠️ The space layout of the holes is really tight on the housing used. Make sure to work precisely and check your layout before drilling.

You can use the screws provided or replace them with M3x12 and melt nuts
<br><img src="https://github.com/user-attachments/assets/6e0fad47-8731-49a1-9f33-cec5beaa0d57" width="350"><br>
For mounting on the pole add some M5 melting nuts in the back
<br><img src="https://github.com/user-attachments/assets/46efa170-e485-4353-be4d-9e36da7011cd" width="350"><br>
Make a mounting plate according to your needs. I use 5mm PE lasercut plates.
<br><img src="https://github.com/user-attachments/assets/19a23e9f-ca65-42dd-b42e-9addcf40931c" width="350"><br>

Glue the solar cell using some neutral silicon. Mark the polarity as you can not see the labels afterwards.
<br><img src="https://github.com/user-attachments/assets/7d83eb57-503e-47b9-a73d-868ee449a1f3" width="350"><br>
When cured, solder the wires
<br><img src="https://github.com/user-attachments/assets/70332dc7-e73c-4932-8053-13e5752d5a88" width="350"><br>
The finished setup could look like this
<br><img src="https://github.com/user-attachments/assets/ce0e3003-85dc-4b86-8939-130368c0f292" width="350"><br>

## 🌡 Mounting the sensor
For mounting the WS85 to the pole I recommend some distance, as we do not want it on the top of the pole. The mount it comes with is not usable for that.

A replacement mount for a square-round aluminum tube printed from UV-resistent ASA filament
<br><img src="https://github.com/user-attachments/assets/667594f7-3d68-4bfc-b637-09516a8df909" width="350"><br>

<br><img src="https://github.com/user-attachments/assets/716475be-15c5-4302-ba76-bfbed2e33723" width="350"><br>

* Drill a hole for the cable in the aluminium tube and a cross hole for fixing the tube.
* On the other end drill two holes for mounting the tube clamp with an adapter plate.


