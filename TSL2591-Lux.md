## Hardware Setup
The TSL2591 is capable of communicating either through I2C and SPI.  Again, I decided to connect it with I2C since we already have multiple I2C devices connected in parallel.  Here is how your setup should look like with the TSL2591 connected.  Note that we would only need to connect 3V/VIN, GND, SCL, and SDA for I2C.  The 3Vo pin is left unconnected. 

Refer to the following [adafruit page](https://learn.adafruit.com/adafruit-tsl2591/python-circuitpython) for hardware wiring under the "Python Computer Wiring" header.
![](https://i.gyazo.com/5756980dc7a6991253babd6be5e7c8b2.png)
![]()

## Software Setup
Unfortunately Adafruit only provided a circuitpython example repository, so i followed this [tsl2591 repository](https://github.com/maxlklaxl/python-tsl2591/blob/master/tsl2591/read_tsl.py) and followed how to use the library to pull data.

## Notes
[TSL2591 Datasheet](https://cdn-shop.adafruit.com/datasheets/TSL25911_Datasheet_EN_v1.pdf)
No mention about accuracy