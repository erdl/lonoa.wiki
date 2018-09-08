## Hardware Setup
With the Si7021 it is capable of communicating either through I2C and SPI.  Again, I decided to connect it with I2C since we already have multiple I2C devices connected in parallel.  Here is how your setup should look like with the Si7021 connected.  Note that we would only need to connect 3V/VIN, GND, SCL, and SDA for I2C.  The 3Vo pin is left unconnected. 

Refer to the following [adafruit page](https://learn.adafruit.com/adafruit-si7021-temperature-plus-humidity-sensor/circuitpython-code) for hardware wiring under the "Python Computer Wiring" header.
![](https://i.gyazo.com/a234e9c6ebad687a91f04f1a5dba7001.png)
![]()

## Software Setup
Unfortunately Adafruit only provided a circuitpython example repository, so i followed this [si7021 for the raspberry pi repository](https://github.com/Shoe-Pi/Si7021_pi/blob/master/Si7021.py).  Essentially pigpio is a library that allows us to directly read the bytes being transferred, then we need to convert the two 8 bit into a single 16 bit integer that we can manipulate.  The magic numbers that is adjusting the raw RH and temperature values is valid as these are the same numbers from the [adafruit si7021 library](https://github.com/adafruit/Adafruit_CircuitPython_SI7021/blob/master/adafruit_si7021.py).

[Si7021 Datasheet](https://www.silabs.com/documents/public/data-sheets/Si7021-A20.pdf)
* Temperature Accuracy: ±0.4°C (pg.1)
* Relative Humidity Accuracy: ±3% (pg.1)