WS80 is a reliable sensor, nevertheless it has some issues:
* parts of the case will yellow in sunlight (cosmetic)
* Silicon plug covering USB port may slip out or picked out by birds.
* The mounting tube ends within the bottom part. if sealing fails and tube is facing slightly downwards, water can fill the lower section.
* This serial data mod only works to certain firmware, so upgrading stalls.
Therefore it is not recommended for new builds.

The WS80 can be modified to output the measurement data via UART as a human readable debug message. We can parse this data to extract the current wind data. To do so, the debug mode must be enabled by changing a resistor and adding wires to access the UART port in a waterproof way.
1. Open the top cover by turning it counter-clockwise
<br><img src="https://github.com/user-attachments/assets/69ede230-85af-40b0-aa9d-05bc1d01fab3" height="335"> <img src="https://github.com/user-attachments/assets/154a9a88-f108-4fff-b6f2-d4e207646e53" height="335">
2. Remove the 4 screws to take off the upper plastic frame. This allows us to have more space and don't burn the plastic when soldering
<br><img src="https://github.com/user-attachments/assets/d9152716-750c-4979-ba30-046cd67a868e" width="350">
3. (optional) remove the RF chip to save some power and avoid RF interference.
<br><img src="https://github.com/user-attachments/assets/2e45e9db-2c5c-4c5f-9f40-d8002fd6f269" width="350">
4. Add a wire from testpoint T6 and pin 6 of U2. Remove resistor R4 and add a 10kOhm resistor from T7 to VCC
<br><img src="https://github.com/user-attachments/assets/92382132-8988-4481-86cd-7bce996543b6" width="350">
5. Open the lower part of the sensor by removing the 4 screws and cut all around the silicon sealed gap. Lever the two parts apart with a cutter.
<br><img src="https://github.com/user-attachments/assets/be4555d1-c508-4ac5-80d1-313254449c00" width="350">
6. Remove the supercap. Desolder its terminals, remove the shrinktube on the top and carefully pull it out (most difficult part). When removed, remove the old heating wire and drill a hole for the new wire in the same position. The hole should be as much in the center as possible, but not completely centered as there will be the mounting screw. Install the wire, strip it to your needs and place the supercap back in place. Add some silicone for sealing the cable.
7. Connect the UART data line (TX on sensor) to T46. To supply the sensor with external 3.3V connect to positive and negative of the battery holder
<br><img src="https://github.com/user-attachments/assets/7b07b653-9ba7-45a4-83b0-6f17aa7696f3" width="350">
8. Test the UART output of the sensor, assemble in reverse order. Add some silicone to seal the lower part.

9. For mounting the sensor with some distance to a pole a 50cm long 15mm or 16mm aluminium tube is used. I recommend 16mm tubes as they have a better fit. Press/rotate the tube into the counterpart of the WS80 until you completely cover the 3mm hole. Mark both positions of the holes. Remove the tube, drill the holes and check for fit.
<br><img src="https://github.com/user-attachments/assets/c962cbe6-8862-47ca-8d4f-4bee60c9fc7c" width="350"><br>
If it fits, drill the holes on the other side of the tube for the pole mount. Leave a bit of space for a cable gland in the end. Make sure it is 90° off to the sensor.
<br><img src="https://github.com/user-attachments/assets/3c726dc5-7d70-4b0c-b826-cbe5632a9da6" width="350"><br>
Put in the plastic counterpart and place it with a tweezer while fastening a M4x12 screw
<br><img src="https://github.com/user-attachments/assets/a32865e2-ecac-4c02-bb80-e49aa9c17def" width="350"><br>
The result should look like this.
<br><img src="https://github.com/user-attachments/assets/5cb3fdaa-f0ac-42c0-ba51-8205732abc22" width="350"><br>
<br><img src="https://github.com/user-attachments/assets/c9951228-d66a-48cc-ae10-484050d8c64a" width="350"><br>
Add a cable gland to avoid water getting in the tube. Make it fit using some electrical tape. This depends on your inner diameter of the tube.
<br><img src="https://github.com/user-attachments/assets/ef3c482d-08da-401c-84d5-28561b46d50b" width="350"><br>
Ready to mount
<br><img src="https://github.com/user-attachments/assets/c3714150-8aae-47c6-b62e-056702b0254f" width="350"><br>

I recommend adding a 10-20 ohm resistor in the VCC line of the WS80 sensor to limit the current during turn on. Otherwise it may occur that the P-Ch MOSFET on the breezedude (for under voltage turn off of the sensor) may get fried.






