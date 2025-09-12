### USB
There is a basic-debug of the Breezedude using the USB connection and the WebSerial terminal of the [configurator](https://install.breezedude.de/configurator.html). With this you can check for basic functionality and forward the WS80/WS85 UART debug messages to check the sensor output. As the USB connection changes the software behavior, in this mode it does not transmit FANET data.
<br><img src="https://github.com/user-attachments/assets/bcc4dead-2d0a-4888-989c-96821af080d8" width=350><br>

### UART
For full-debugging (normal operation with deepsleep) connect a TTL (3.3V) UART to Serial adapter to the TX1 pad on the bottom of the PCB. Remember to have a ground connected as reference.     

Software before 2025-09 can be debugged on the TX pin of UART sensor port (black connector).You can use an adapter cable or solder directly to the back of the PCB.
<br><img src="https://github.com/user-attachments/assets/9532ebc0-b718-42ab-80bd-a33b6b31093e" width=350><br>
Use a serial Terminal of your choice, like putty or hterm to view the data. This debug mode works while normal operation if `DEBUG=1` is enabled in the settings file. Make sure to disconnect USB for normal operation.

### I²C Display
For on-site testing a SSD1306 OLED display can be connected to the I2C connector (blue). The display needs to be connected on boot/reset and `DEBUG=1` enabled.     
This feature is not optimzed or frequently tested
<br><img src="https://github.com/user-attachments/assets/9c0d2d51-58a9-42d5-9385-d9bd8c2588dc" width=350><br>
