The Rigacci blog post for setting up the PMS5003 was not enough to get the sensor running, so for this sensor i will be explaining the steps i did to get it running.  This includes both the hardware and software portion of the sensor.
## Hardware Setup
To connect the sensor to the breadboard, I needed to modify the cable as i was not able to find an adapter for this specific female connector.

![](https://i.gyazo.com/33e563cb2bdcdee2ae966a0750aac2a9.png)

I contacted the blog writer on how he connected the sensor, but unfortunately, the author did not find a suitable male connector to solder to the PCB. Instead, on the PCB I used a 4x2 standard header pins (2.54mm step), albeit one annoying part was to cut the PMS5003 wire at one end, and to solder wires with Dupont standard female connector.

Following his advice, I went ahead and spliced one end of the wire to a jumper wire, although if i were to do this again i would have [crimped the end to a female header instead](https://ourairquality.org/index.php/build-an-air-quality-monitor/) as i could have directly plug the header to the gpio pins. 

After splicing, i tinned the wires with solder to strengthen the connection and finished it off with heat shrink tubing. [I followed this tutorial on splicing wire.](https://www.wikihow.com/Splice-Wire) The finished cable would like this.
![](https://i.gyazo.com/9230738e7053a45e01e1feb0362f4ba0.jpg)

Now that we have a cable that can be connected to the breadboard, refer to these two pictures below to on how to connect the sensor to the raspberry pi.  One is for the sensor pin to raspberry pi and the other is for pin numbering.

![](https://i.gyazo.com/899ee0e42087e2be9758245d0658295f.png)
![](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/pms5003_wires.jpg)

## Software Setup
### Overview
Unlike the other sensors that we have been using, the PMS5003 communicates via serial line rather than i2c.  The communication protocol for this sensor is a 32 byte frame, which means that each "message" the sensor sends is 32 bytes long.  [To see what each byte of the frame represents refer to pages 13 - 14 of the transport protocol-Active mode table.](http://www.aqmd.gov/docs/default-source/aq-spec/resources-page/plantower-pms5003-manual_v2-3.pdf)  Keep in mind that each byte is represented as an 8 bit binary data, this will be useful for understanding how to parse the data in a bit.

### Framing in serial communication
In serial communication, there are protocols built-in so that we can check the validity of the data we receive.  These mechanisms are there because data transfer is not always perfect due to various reasons.  With this in mind, in each frame along with data bytes there are special bytes that we can use to check if the frame we received has error.  Following the transport protocol table in the datasheet, we can check for the following:
1. start/flag bytes - each frame begins with 0x42 (ascii 'B') followed by 0x4d (ascii 'M') 
2. frame length - compare the length of the frame received to the frame length byte
3. checksum - the sum of the frame values is equal to this check byte

Frame length in this case is not particularly useful as the checksum byte is a much more powerful method of checking for error in the data as it is checking for the individual data values for each byte.

[Resource to better understand framing in serial communication](https://eli.thegreenplace.net/2009/08/12/framing-in-serial-communications)

### Parsing the frame
The resulting data from the serial line is in binary format where each data block is represented by two 8 bit binary (i.e. there is data 1 high 8 bits and data 1 low 8 bits).  To parse this into a data type that is usable, we can use the unpack() method from the struct library which will do the convert the two unsigned 8 bit integer into a unsigned 16 bit integer.  The format string is ">HHHHHHHHHHHHHH" was taken from the [adafruit's circuipython example code](https://github.com/adafruit/Adafruit_Learning_System_Guides/blob/master/PMS5003_Air_Quality_Sensor/PMS5003_CircuitPython/main.py#L36).  The '>' was taken from the example code, however i was not able to verify that this is the correct byte order.  The 'H' represents a conversion from unsigned short to an integer and the amount of 'H' should match the number of data were unpacking (we are unpacking data 1 - data 14 and therefore should have 14 'H')  Although in this case i was not able to verify if this the proper formatting string to unpack the data, i can do a manual conversion and check if the values we get are the same.

Along with the unpack() method, we can actually parsed the binary data manually by doing the conversion ourselves [as from this forum](http://forum.arduino.cc/index.php?topic=40978.0).  Both methods of unpacking should give us the same result.

Here is a visual guide of how the data is read from the serial line and then converted to a single 16 bit integer data value.
![](https://i.gyazo.com/aaa6f37bc5d15d59aa43cdf8691392d3.png)

### Data Output 

The parsed data will give us the following:
1. PM1.0, PM2.5, PM10.0 concentration (ug/m^3) standard units
2. PM1.0, PM2.5, PM10.0 concentration (ug/m^3) environmental units
3. Number of particles of sizes 0.3um, 0.5um, 1.0um, 2.5um, 5.0um and 10um per 0.1L of air