## Hardware Setup
With the BMP280 it is capable of communicating either through I2C and SPI.  I decided to connect it with I2C since we already have multiple I2C devices connected in parallel.  Here is how your setup should look like with the BMP280 connected.  Note that we would only need to connect 5V/VCC, GND, SCL, and SDA for I2C.  The SDO and CSB pins are left unconnected since we are not communicating through SPI. 

![]()
![](https://i.gyazo.com/f0a8fc805dc9956f8fd6526ec5c9a292.png)

## Software Setup
I am using this [BMP280 library](https://github.com/mapko105/raspberry_BMP280_python/blob/master/Adafruit_BMP280.py) i found and followed [his example script](https://github.com/mapko105/raspberry_BMP280_python/blob/master/Adafruit_BMP280_example.py) to understand how to properly print out the values we wanted. 

## Notes
[BMP280 Datasheet](https://cdn-shop.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf)
* Temperature Accuracy: ±1°C (pg.8)
* Barometric Pressure Accuracy: ±1hPa (pg.8)
* Altitude Accuracy is not stated