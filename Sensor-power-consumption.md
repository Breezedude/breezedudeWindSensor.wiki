

### Power consumption comparison
(UART mod, avg, indoor, external 3.3V, no solar, RF IC removed)
| Sensor (Firmware)     | avg power Sensor only [mA] | breezedude compatible |breezedude min. firmware version|
|-----------------------|--------------------|---------------------|----------|
| WS80 (1.2.8)          | 1.2                | yes                 |2025-02-14|
| WS80 (1.2.9)          | 14¹                | **no**              |     -    |
| WS80 (1.3.1)          | 14¹                | **no**              |     -    |
| WS85 (1.0.9)          | 0.90-1             | yes                 |2025-02-14|
| WS85 (1.1.2)          | 0.95-1             | yes                 |2025-02-14|

¹ WS80 1.2.9 and 1.3.1 Firmware with UART mod does not switch to deepsleep, therefore the power consumption is very high. In addition the SHT30 sensor will not provide T/H readings.