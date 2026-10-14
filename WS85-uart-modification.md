The WS85 can be modified to output the measurement data via UART as compact binary data with CRC. This mode was added on request by Ecowitt (big thanks).
1. Open the top cover by turning it counter-clockwise
<br><img src="" height="335"> <img src="" height="335">
2. Remove the 4 screws to take off the upper plastic frame. This allows us to have more space and don't burn the plastic when soldering. If you are careful you can keep the FPC cable connected.
<br><img src="" width="350">
3. remove resistors R2 and R3 to disconnect the power of the internal RF unit
<br><img src="https://github.com/user-attachments/assets/2973a587-2460-4151-8637-ebae8b14f4a7" width="350">
4. Close solderjumper J2 and J3, keep J4 open. This enables UART mode.
<br><img src="https://github.com/user-attachments/assets/7bd29a5f-21e3-48f5-afd1-f33dbffb9515" width="350">
5. Add a wire from pad1 to pad 7 of U2. Add a wire from pad 4 to pad 6 of U2. 
<br><img src="https://github.com/user-attachments/assets/115bb77a-0964-4fe0-8a3e-fb20cd94f2df" width="350">
>❗ On PCB 'WHP0283A1V09 2025-11-13' IC U2 is rotated by 180° and two solderjumpers are present. Just close these solder jumpers, no additional wires required.
><br><img width="350" alt="image" src="https://github.com/user-attachments/assets/1f6dd46e-089d-4445-851f-dd39af2ebfd8" />


6. Open the lower part of the sensor by removing the 4 screws from the bottom. 
<br><img src="" width="350">
7. Connect the UART TX (TX of sensor, white wire) to the second pin of J8. Connect the UART RX (RX of sensor, yellow wire) to the third pin of J8. To supply the sensor with external 3.3V connect to positive (green wire) and negative (brown wire) of the battery holder.
<br><img src="https://github.com/user-attachments/assets/bf1a752f-fcc5-48e9-adbb-a1eb5ed413a3" width="350">
8. Crimp JST-PH terminal like shown in the picture
<br><img src="https://github.com/user-attachments/assets/867e3d49-48b5-41ff-b159-b34239d14409" width="180">
9. Flash Firmware 1.1.6 or newer to the WS85. See [Ecowitt manual & tools](https://www.ecowitt.com/api/quickstart/product?id=308)    
10. Test the UART output of the sensor. You may use this [WS85 Tester](https://install.breezedude.de/ws85_test.html) and a USB UART adapter providing 3.3V
<br><img width="350" src="https://github.com/user-attachments/assets/1f11acce-67a7-45ca-944c-01e72ba0aa8d" /><br>
11. assemble in reverse order. Optional: Add a ziptie as strain relief and some silicone to seal the cable outlet.
