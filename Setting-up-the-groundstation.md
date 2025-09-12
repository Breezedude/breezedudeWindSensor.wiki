If your location is not already within the OGN/FANET coverage, you need to setup your own ground station. 

## Using BreezedudeGS
A simple FANET groundstation. Easy to setup. Simple, but works.   
Made for Heltec Wireless Stick V3 (Lite)  

<img src="https://github.com/user-attachments/assets/9f3e1ab0-d766-4efe-a425-20a570c94e8f" width="350">   

For instructions see [BreezedudeGS repo](https://github.com/Breezedude/breezedudeGS)

## Using GxAirCom 

A popular solution for a selfmade groundstation is to use the [GxAirCom project](https://github.com/gereic/GXAirCom) in groundstation mode.

I recommend the Heltec Wireless Stick V3 (Lite) (Lite = without OLED display) starting at 15$.
If you start with a factory new hardware, you need to flash the firmware first.

### Connecting to the GS Module
If your WiFi-AP is not set up, the GxAirCom will provide a WiFi Network. Connect to it (default password: 12345678) and open [192.168.4.1](192.168.4.1) in your browser. On some smartphones you need to disable mobile network to access websites within a WiFi network without internet connection.

### Ground station settings
Set up the station like this:

<img src="https://github.com/user-attachments/assets/1d0dc279-f511-42df-b8d1-b595f7dd1175" width="350">

To keep wifi connected you need to disable the "wifi off" setting, wich is hidden when selecting "stay connected". Select "try connect once" and "always on", save and reboot and then change to "stay connected".
<br>
<img src="https://github.com/user-attachments/assets/f46908f0-9431-449c-9b50-3294f26b4405" width="350">

With this settings your ground station should show up on [gliderradar](https://www.gliderradar.com/?center=48.2003,10.8847&zoom=9) and be able to see aircrafts and weather stations within the GxAirCom listings
