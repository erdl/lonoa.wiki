The Rigacci blog post for setting up the PMS5003 was not enough to get the sensor running, so for this sensor i will be explaining the steps i did to get it running.  This includes both the hardware and software portion of the sensor.
## Hardware Setup
To connect the sensor to the breadboard, I needed to modify the cable as i was not able to find an adapter for this specific female connector.

![](https://i.gyazo.com/33e563cb2bdcdee2ae966a0750aac2a9.png)

I contacted the blog writer on how he connected the sensor and here is his reply.
![](https://i.gyazo.com/670558cd1322a402b7d105e5f5298fe6.png)

Following his advice, I went ahead and spliced one end of the wire to a jumper wire, although if i were to do this again i would have [crimped the end to a female header similar to this blog post.](https://ourairquality.org/index.php/build-an-air-quality-monitor/) 
![](https://i.gyazo.com/9230738e7053a45e01e1feb0362f4ba0.jpg)

Now that the cable can be connected to the breadboard, refer to these two pictures below.  One is for the sensor pin to raspberry pi and the other is for pin numbering.

![](https://i.gyazo.com/899ee0e42087e2be9758245d0658295f.png)
![](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/pms5003_wires.jpg)

## Software Setup
Unlike the other sensors that we have been using, the PMS5003 communicates via serial line rather than i2c.  The communication protocol for the sensor is a 32 byte frame, which means that each "message" the sensor sends is 32 bytes long.  [To see what each byte of the frame is refer to pages 13 - 14 of the transport protocol-Active mode table.](http://www.aqmd.gov/docs/default-source/aq-spec/resources-page/plantower-pms5003-manual_v2-3.pdf)  To check the validity of each frame received, we can check for the following:
1. start/flag bytes - each frame begins with 0x42 (ascii 'B') followed by 0x4d (ascii 'M') 
2. frame length - compare the length of the frame received to the frame length byte
3. checksum - the sum of the frame values is equal to this check byte

[Resource to better understanding framing in serial communication](https://eli.thegreenplace.net/2009/08/12/framing-in-serial-communications)

We can check all of these cases if needed to, however many of the scripts i found for the pms5003 only checked for the start bytes and this is likely due to being unnecessary to check for all the conditions.

So the resulting data from the serial line is in binary format and can be parsed by using the unpack() method from struct library.  This portion was taken from the [adafruit's circuitpython example code.](https://github.com/adafruit/Adafruit_Learning_System_Guides/blob/master/PMS5003_Air_Quality_Sensor/PMS5003_CircuitPython/main.py#L36)
