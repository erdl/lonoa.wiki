# Introduction
For this project we will be following a [blog post for a Raspberry Pi Air Quality Station from rigacci.org.](https://www.rigacci.org/wiki/doku.php/doc/appunti/hardware/raspberrypi_air)  However we will be taking a slight detour from the original part of the blog, so here is what we will be using.

* [Raspberry Pi 2 Model B V1.1](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
* [Adafruit CCS811 Air Quality Sensor Breakout - VOC and eCO2](https://www.adafruit.com/product/3566)
* [Plantower PMS5003 for PM2.5 and PM10](http://www.aqmd.gov/docs/default-source/aq-spec/resources-page/plantower-pms5003-manual_v2-3.pdf)
* [BMP280 for Atmospheric Pressure, Humidity, and Temperature](https://www.ebay.com/itm/BMP280-Pressure-Sensor-Module-Arduino-High-Precision-Atmospheric-Replace-BMP180-/253311461972?hash=item3afa8a2a54%3Ag%3AmCUAAOSws8VZ4mAT&nma=true&si=8Auf0%252BB8CJd0aChw9QLfWYnVaQ0%253D&orig_cvip=true&rt=nc&_trksid=p2047675.l2557)
* [DS3231 AT24C32 Real Time Clock](https://www.ebay.com/itm/DS3231-AT24C32-IIC-precision-Real-time-clock-RTC-memory-module-For-Arduino/201478295970?hash=item2ee90ad1a2:g:UA8AAOSwHQ9WYHza)
* [Canakit Raspberry Pi Wifi Adapter](https://www.canakit.com/raspberry-pi-wifi.html)

I will be following the blog post line by line for the majority of the tutorial and will try my best to stick with the blog post to avoid confusion, however i will be writing notes in each section as a filler if there were things that i thought were missing.

For the wiring diagrams, i will be using fritzing and will be adding one sensor module at a time to finally work our way to the [completed wiring diagram like so.](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/airpi_fritzing-view.png)

# Basic Software Setup
To open up the configuration for the raspberry pi, run the following in the command line
> sudo raspi-config

I was not able to install the following packages for the installation portion, however i did not find it to be necessary for what we were trying to accomplish with the air quality station.
> TODO: put packages that were not able to install


# DS3231 RTC
## Software Setup
The documentation in the wiki was sufficient to properly install the RTC, although i skipped the AirPi software portion for now as i wanted to focus on getting the RTC working first.

## Hardware Setup
As the blog mentioned, the RTC we purchased did had a recharging circuit and the battery we used was a CR2032 which is non-rechargeable.  The surface-mount resistor was removed as shown in the diagram (200 ohm resistor).

![](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/rtc-zs-042-raspberry-pi.jpg)

Continue on with rest of the hardware test as stated in the blog.

Here is how your setup should look like with the RTC connected, note only 5V/VCC, GND, SCL, and SDA are needed to be connected.

![](https://i.gyazo.com/f5b44e1e8c17dae68c97078b89b4d326.png)
![](https://i.gyazo.com/4cbf0fd79b839cefba5a110ddeb95fcf.png)

So as to why we needed a RTC, the raspberry pi does not have a built-in RTC like your computer.  [Reason why is because it is so that the manufacturer can save money.](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html)  The raspberry pi instead asks a server when it boots up to keep track of time, however this relies on internet connection. Since we were dealing with timestamps we thought it was necessary to use a RTC which will keep track of time for the raspberry pi.

# CCS811 CO2/VOC
So this sensor was not used in the blog post, however i was able to complete the setup by following the [documentation provided by Adafruit](https://learn.adafruit.com/adafruit-ccs811-air-quality-sensor/raspberry-pi-wiring-test).  If you ever buy parts from adafruit or sparkfun, they normally provide great documentation.  I was able to get the sensor working fine by following the guide.

![](https://i.gyazo.com/987f5f74168df2ae5d6f338e0c56eca1.jpg)
![](https://i.gyazo.com/564a8153a4af0797317612be3b216c90.png)

# PMS5003 
The guide for setting up the PMS5003 was pretty lackluster and confusing so i will be taking snippets from the blog and combining it with information i find online.  This is to include the hardware and software portion for the sensor.
## Hardware Setup
So in the blog he completely left out on how he actually hooked up the sensor to his board as the PMS5003 uses some type of female 8 pin connector that i was not able to find a male connector for.  
![](https://i.gyazo.com/33e563cb2bdcdee2ae966a0750aac2a9.png)

I contacted the blog writer on how he connected the sensor and here is his reply.
![](https://i.gyazo.com/670558cd1322a402b7d105e5f5298fe6.png)

Following his advice, I cut the connector off the cable and spliced each wire to the end of a jumper wire.  Then i soldered the spliced wire to ensure connectivity and finished it off with heat shrink tubing to protect the splice.  The end result looks like this.  
![](https://i.gyazo.com/9230738e7053a45e01e1feb0362f4ba0.jpg)

Here is a [guide on how to hand splice wires together](https://www.knowyourparts.com/technical-resources/electrical/hand-wire-splicing-technique/).

For wiring the sensor to the raspberry pi 3, refer to these two pictures.  One is for the sensor pin to raspberry pi and the other is for pin numbering.
![](https://i.gyazo.com/899ee0e42087e2be9758245d0658295f.png)
![](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/pms5003_wires.jpg)

## Software Setup
links
not i2c, pms5003 communicates through serial line which is why we use uart
https://learn.sparkfun.com/tutorials/serial-communication
https://gist.github.com/lackofdream/bc8649d647240ef14311
https://www.raspberrypi.org/forums/viewtopic.php?t=120926&start=50

# Useful Diagrams

Raspberry Pi 2 Model B GPIO Header
![](https://i.stack.imgur.com/yWGmW.png)