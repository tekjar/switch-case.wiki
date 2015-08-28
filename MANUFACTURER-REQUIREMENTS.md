#REQUIREMENTS
---

1. Switchboard should contain 4 switches. (Possible load --> Lights, fans)

1. Power ratings --> TDB

1. The switchboard should interface with esp8266 chip. Maybe it is better to isolate the main chip (which interfaces with the capacitive touch and controls the hardware) and esp8266 so that the switchboard will still work manually in case there is a problem with esp8266 code. We can interface the main chip with esp8266 through SPI or i2c.

2. State information is important. i.e Esp8266 should be able to query the current state of a switch from the main chip.

2. All the switches should be interfaced with current sensors for collecting power statistics of a device.

2. Dimming/speed control capable.

2. Esp8266 should be arranged in a way to optimize wifi signal range.

4. Capacitive touch, Beautiful and LED backlit. The more colors for the LED, the better. We'll use colors to communicate with the user. (For example, we'll use bright red if a device is using more power than specified limit per day)

6. Dimensions --> TDB

REFERENCE DESIGNS:

http://www.alibaba.com/product-detail/Koti-RF-Android-Supported-Touch-Screen_60179821348.html

http://www.alibaba.com/product-detail/UK-EU-Standard-Broadlink-Remote-Control_1522276665.html?s=p

http://www.alibaba.com/product-detail/Glass-panel-touch-screen-switch-board_60197215081.html