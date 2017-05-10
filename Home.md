Welcome to the disaster-radio-nodemcu wiki!

# Getting started 
Folks that flash nodemcu onto esp8266 often block out the painful memory of connecting to the the board and flashing the firmware for the first time.

This page attempt to record attempts to flash specific esp8266 boards with specific nodemcu firmware versions.  

It is often difficult to determine exactly which model of ESP8266 you are using. To help identify your particular model, the following link maybe helpful:  
    http://www.esp8266.com/wiki/doku.php?id=esp8266-module-family  
If you are unable to connect to your board or unable to successfully flash it, you will have to identify it solely by picture.  

In addition to various models of the ESP8266, there are also numerous development boards. (note: It is highly recommended that you purchase a dev board, we will not discuss the wiring necessary for a bare bones ESP8266).  
##
This firmware and flashing method is known to work on the following variations of ESP8266s and dev kits:  

ESP-01 dead bug wiring and FTDI adapter  
ESP-07 dead bug wiring and FTDI adapter  
ESP-12F on WeMos D1 mini  
ESP-12E/Q on NodeMCU v1.0 

# pre-reqs

1. nodemcu (runs on the chip) - created at https://nodemcu-build.com 
1. pip/python version (to help flashing) - pip --version pip 9.0.1 from /usr/local/lib/python2.7/dist-packages (python 2.7)
1. esptool (flasher) - v1.3 from https://github.com/marcelstoer/nodemcu-pyflasher @ a233e6f3f3cd068c0ee591b02d056c3f306c0502


# run-through for ESP-12F on WeMos D1 mini - May 2017 

settings 
host os - ubuntu 16.04 - 

baud rate - 115200

flash mode - dual flash (dio)

erase flash - yes, wipes all data

firmware - nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin 

firmware sha256 - 8d0a5daee808ebe9a13c89f0192713c35ec0f5d6344a86d8b20c6cf6876f8716

## Flashing NodeMCU
You can use the nodemcu-flaser if you prefer; however, this is little more than a GUI wrapper for the python package, esptool. It is recommended to simply become familiar with esptool, since it is more versatile. To install esptool:
```
pip install esptool
```
(every time you flash)
```
esptool.py -p /dev/ttyUSB0 erase_flash
esptool.py -p /dev/ttyUSB0 write_flash -fm dio 0x00000 nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin
```

expected results during / after flashing: 
```
Connecting.... 
Running Cesanta flasher stub... 
Erasing flash (this may take a while)... 
12.6 seconds Connecting.... 
Auto-detected Flash size: 32m Running Cesanta flasher stub... 
Flash params set to 0x0240 Writing 581632 @ 0x0... 
Wrote 581632 bytes at 0x0 in 50.3 seconds (92.5 kbit/s)... 
Leaving... 
Verifying just-written flash... 
Flash params set to 0x0240 Verifying 0x8d9c0 (580032) bytes @ 0x00000000 in flash against ~/disaster-radio-nodemcu/firmware/nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin... 
-- verify OK (digest matched)U
```

verify that the nodemcu firmware runs by:

## Getting wifi SSID

1. connect to esp8266 using ```sudo screen /dev/ttyUSB0 115200``` 
2. type ```=wifi.app.getconfig()```
3. expected result something like ```> ESP_2161DB```

4. verify that in your wifi network list, you see this SSID

## Let there be light - controlling the dev board LED

For devboard XYZ, you can turn on the LED by executing -

first set pin 4 to be an output (this is actually GPIO2 which is connected to the blue LED)
```gpio.mode(4, gpio.OUTPUT)```

Now write the a value of 0 to this pin (the led is wired to be active low)
```gpio.write(4, gpio.LOW)```

Turn it off by:
```gpio.write(4, gpio.HIGH)```

for further examples: http://www.nodemcu.com/index_en.html  
api docs: http://nodemcu.readthedocs.io/en/master/
