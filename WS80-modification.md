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
7. Connect the UART data line (TX on sensor) to T46. To supply the sensor with external 3.3V connect to positive and negative of the battery holder
<br><img src="https://github.com/user-attachments/assets/7b07b653-9ba7-45a4-83b0-6f17aa7696f3" width="350">
8. Test the UART output of the sensor, assemble in reverse order. Add some silicone to seal the lower part.





