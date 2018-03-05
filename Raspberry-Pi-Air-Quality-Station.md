# Introduction

# Basic Software Setup
Some system configuration for the Raspberry Pi needs to be set so that we are able to make use of the pi's various capabilities, so run 
> sudo raspi-config

in the terminal to open the configuration tool.  Then check the following configurations are set to:
> insert pic of screenshot

# VOC/CO2 

# Jason's Notes
raspberry pi internal clock is out of sync, need to change this first before setting the rtc clock
rtc is detected via i2c, however random 0x58 is being detected??? what is that