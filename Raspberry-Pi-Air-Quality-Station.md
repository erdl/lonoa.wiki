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

Here is how your setup should look like with the RTC connected.

![](https://scontent-lax3-1.xx.fbcdn.net/v/t34.0-12/28907783_1558172054231277_281432904_n.jpg?oh=df7dca9ef76e47876a343830bc0595e1&oe=5AAB01AA)


So as to why we needed a RTC, the raspberry pi does not have a built-in RTC like your computer.  [Reason why is because it is so that the manufacturer can save money.](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html)  The raspberry pi instead asks a server when it boots up to keep track of time, however this relies on internet connection. Since we were dealing with timestamps we thought it was necessary to use a RTC which will keep track of time for the raspberry pi.
# VOC/CO2 

# Useful Diagrams

Raspberry Pi 2 Model B GPIO Header
![](https://i.stack.imgur.com/yWGmW.png)