# Specification difference between CK-RX65N v1 board and v2 board

|#|Item|Change type|Content|V1 baseboard<br>[P/N:RTK5CK65N0S04000BE]<br>Cellular Cloud Kit<br>(RYZ014A Pmod)|V2 baseboard<br>[P/N:RTK5CK65N0S08001BE]<br>Wi-Fi Cloud Kit<br>(US159-DA16600EVZ Pmod)|
|----|----|----|----|----|----|
|1|PMOD I/F|Changed|IRQ of PMOD|Connect as IRQ|Connect as IRQ-DS (it can be used for Wake-up)
|2|PMOD I/F|Changed|Change default setting on PMOD to full flow control<br>1. UART with full flow control<br>2. IIC<br>3. SPI|Default: SPI/Control by either CTS or RTS for UART|Default: UART with full flow control|
|3|PMOD I/F|Added|UART full flow control (CTS & RTS) on Pmods|Not supported <br>(either CTS or RTS)|Supported <br>(it can ed changed by a jumper)|
|4|IIC I/F|Changed|Sensor Connection to RX65N|Sensors connect to 1 channel of IIC All sensors are conneted to channel 0|Sensors connect to 3 channels of IIC<br>Channel 0: HS3001, ICM-42605, and ICP-20100<br>Channel 1: ZMOD4510, and ZMOD4410<br>Channel 12: OB1203|
|5|IIC I/F|Added|IIC test pad (for waveform confirmation)|N/A|Supported|
|6|USB Serial Converter IC|Changed|USB to Serial conversion|RL78/G1C|FTDI (Improved throughput due to dropouts)|
|7|Sensor IC|Changed|Motion Tracking sensor|TDK 9-axis sensor |6-axis sensor (Dealing with EOL)|
|8|Sensor IC|Changed|Barometric pressure sensor |ICP-10101|ICP-20100  w/o level shifter|
|9|ADC|Added|Fix short on both motion and pressure sensor on AD0 pin.Connecting pin to GND gives the desired address. |N/A|Put a resister to DNF to allow users to fit to enable if needed.|
|10|USB|Changed|USB connecor type for USB Serial Converter|USB micro B|USB C|
|11|Ether|Added|Added resistors and capacitors on Ethernet pins (TP_AP, TP_AN, TP_BP, TP_BN)|N/A|Four 9.9ohm resistors and two 100nF caps to Ethernet connection|
|12|Sub Clock capacitor|Changed|Changed capacitor for X2(Sub Clock)|27pF|15pF|
|13|Power Supply|Added|Power Supply from VBUS of the USB Serial Converter IC|It does NOT connect the VBUS power supply from USB/SCI to the MCU line|Connect the VBUS power line from the USB Serial Converter IC|

# Details
![CK-RX65N](https://github.com/renesas/iot-reference-rx/assets/121073232/903df90f-d3ba-441a-8808-87175d9efe32)
![CK-RX65N_ページ_02](https://github.com/renesas/iot-reference-rx/assets/121073232/903df90f-d3ba-441a-8808-87175d9efe32)
![CK-RX65N_ページ_03](https://github.com/renesas/iot-reference-rx/assets/121073232/e304c6a4-df5f-4a19-afb9-b9baf07e3f22)
![CK-RX65N_ページ_04](https://github.com/renesas/iot-reference-rx/assets/121073232/76a0b6ec-080a-409e-8415-80a8526b44df)
![CK-RX65N_ページ_05](https://github.com/renesas/iot-reference-rx/assets/121073232/1102c778-3e2a-41e8-ba24-9d2d18cb70f1)
![CK-RX65N_ページ_06](https://github.com/renesas/iot-reference-rx/assets/121073232/eef2097c-c8ed-4818-a860-4c93c7f86c46)
![CK-RX65N_ページ_07](https://github.com/renesas/iot-reference-rx/assets/121073232/e8bde97f-1d30-4aa2-9e2d-bbffa6598205)
![CK-RX65N_ページ_08](https://github.com/renesas/iot-reference-rx/assets/121073232/22ec144c-c0b0-462a-ac39-2590c07a8836)
![CK-RX65N_ページ_09](https://github.com/renesas/iot-reference-rx/assets/121073232/4e3b8f90-f741-4672-a2fa-96e6a53a17d7)
![CK-RX65N_ページ_10](https://github.com/renesas/iot-reference-rx/assets/121073232/60a33654-0e9a-47b1-87e6-9c7a3f55c7e5)
![CK-RX65N_ページ_11](https://github.com/renesas/iot-reference-rx/assets/121073232/0a34a1a4-62f3-4dde-a9f8-66811de9fa24)
![CK-RX65N_ページ_12](https://github.com/renesas/iot-reference-rx/assets/121073232/9daa9c62-11e8-459b-9f14-0b9d51f7fa76)
![CK-RX65N_ページ_13](https://github.com/renesas/iot-reference-rx/assets/121073232/70423f73-2c3d-4af5-bb9a-938ea67e65a9)
