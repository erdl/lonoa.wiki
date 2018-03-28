# DS3231 RTC
## Software Setup
The documentation in the wiki was sufficient to properly install the RTC, although i skipped the AirPi software portion for now as i wanted to focus on getting the RTC working first.

## Hardware Setup
As the blog mentioned, the RTC we purchased did had a recharging circuit and the battery we used was a CR2032 which is non-rechargeable.  The surface-mount resistor was removed as shown in the diagram (200 ohm resistor).

![](https://www.rigacci.org/wiki/lib/exe/fetch.php/doc/appunti/hardware/raspberrypi/rtc-zs-042-raspberry-pi.jpg)

Continue on with rest of the hardware test as stated in the blog.

Here is how your setup should look like with the RTC connected, note only 5V/VCC, GND, SCL, and SDA need to be connected.

![](https://i.gyazo.com/f5b44e1e8c17dae68c97078b89b4d326.png)
![](https://i.gyazo.com/4cbf0fd79b839cefba5a110ddeb95fcf.png)

So as to why we needed a RTC, the raspberry pi does not have a built-in RTC like your computer.  [Reason why is because it is so that the manufacturer can save money.](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html)  The raspberry pi instead asks a server when it boots up to keep track of time, however this relies on internet connection. Since we were dealing with timestamps we thought it was necessary to use a RTC which will keep track of time for the raspberry pi.