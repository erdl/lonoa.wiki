# Warning: This VOC sensor can't be used on the Raspberry Pi. See issue #39. 

## Hardware Setup

I was able to complete the setup by following the [documentation provided by Adafruit](https://learn.adafruit.com/adafruit-ccs811-air-quality-sensor/raspberry-pi-wiring-test).  If you ever buy parts from adafruit or sparkfun, they normally provide great documentation.  

![](https://i.gyazo.com/987f5f74168df2ae5d6f338e0c56eca1.jpg)
![](https://i.gyazo.com/564a8153a4af0797317612be3b216c90.png)

## Software Setup
We would need to manually set the baudrate for the sensor so
    
    sudo vim /boot/config.txt

Add the following line to the file 

    dtparam=i2c_baudrate=10000

I took the [CCS811_example.py](https://github.com/adafruit/Adafruit_CCS811_python/blob/master/examples/CCS811_example.py) provided by Adafruit and modified it will save the recorded values to a .csv file.