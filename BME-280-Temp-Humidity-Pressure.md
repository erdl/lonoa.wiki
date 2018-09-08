## Hardware Setup
With the BME280 it is capable of communicating either through I2C and SPI.  I decided to connect it with I2C since we already have multiple I2C devices connected in parallel.  Here is how your setup should look like with the BMP280 connected.  Note that we would only need to connect 5V/VCC, GND, SCL, and SDA for I2C.  The 3Vo, SDO, and CS pins are left unconnected since we are not communicating through SPI. 

![](https://i.gyazo.com/a8d621b0891bc3ef4d9ca75bb2a632ff.png)
![]()

## Software Setup
I followed the [Adafruit repository](https://github.com/adafruit/Adafruit_Python_BME280) to closely to get the sensor to begin reading, specifically using the [BME280 library](https://github.com/adafruit/Adafruit_Python_BME280/blob/master/Adafruit_BME280.py) and the [example script](https://github.com/adafruit/Adafruit_Python_BME280/blob/master/Adafruit_BME280_Example.py).

## Notes
[BME280 Datasheet](https://cdn-shop.adafruit.com/datasheets/BST-BME280_DS001-10.pdf)
* Temperature Accuracy: ±1°C (pg.10)
* Barometric Pressure Accuracy: ±1hPa (pg.9)
* Relative Humidity Accuracy: ±3% (pg.2)