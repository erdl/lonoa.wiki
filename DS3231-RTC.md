## Hardware Setup
As the Rigacci blog mentioned, the RTC we purchased did had a recharging circuit and the battery we used was a CR2032 which is non-rechargeable.  The surface-mount resistor was removed as shown in the diagram (200 ohm resistor).

![](https://gdurl.com/2HHt)

Continue on with rest of the hardware test as stated in the blog.

Here is how your setup should look like with the RTC connected, note only 5V/VCC, GND, SCL, and SDA need to be connected.  The 32K and SQW should be left not connected.

![](https://i.gyazo.com/3e1adf64da553255f1f6105a2a0d309e.png)
![](https://i.gyazo.com/db43889d44ba31f3f4a661852c62da34.png)
![](https://i.gyazo.com/d1cf22d58cc4b0829c65429aaf758330.png)

## Software Setup
The documentation in the [Rigacci blog](https://www.rigacci.org/wiki/doku.php/doc/appunti/hardware/raspberrypi_air#hardware_setup_and_test) was sufficient to properly install the RTC, although i skipped the AirPi software portion for now as i wanted to focus on getting the RTC working first.