Welcome to the disaster-radio-nodemcu wiki!

# Getting started 

WELCOME TO RISEUP'S ETHERPAD!

 WARNING: this pad is accessible by anyone who has the address to this pad, if you used an obvious name for the pad, it could be guessed.
 WARNING: This pad will be DELETED if 30 days go by with no edits. There is NO WAY to recover the pad after this happens, so be careful!

  Riseup is a collective providing secure online communication tools for people and groups working on liberatory social change. If you appreciate the tools Riseup provides, please contribute! We rely on contributions by users to exist: https://riseup.net/donate




It is often difficult to determine exactly which model of ESP8266 you are using. To help identify your particular model, the following link maybe helpful:
    http://www.esp8266.com/wiki/doku.php?id=esp8266-module-family
If you are unable to connect to your your board or ubnable to successfully flash it, you will have to identify it soley by picture.

In addition to various models of the ESP8266, there are also numerous dev boards which you may have. (note: It is highly recommended that you purchase a dev board 

# Flashing the ESP8266 
Just like mothers forget their painful childbirth, folks that flash nodemcu onto esp8266 often block out the painful memory of connecting the the board and flashing the firmware.  

This page attempt to record attempts to flash specific esp8266 boards with specific nodemcu firmware versions.  

##   
esp8266 - esp12F on wimos d1 mini devboard
nodemcu - created at https://nodemcu-build.com 
pip/python version - pip --version pip 9.0.1 from /usr/local/lib/python2.7/dist-packages (python 2.7)
esptool version - v1.3 from https://github.com/marcelstoer/nodemcu-pyflasher @ a233e6f3f3cd068c0ee591b02d056c3f306c0502
host os - ubuntu 16.04 - 

baud rate - 115200
flash mode - dual flash
erase flash - yes, wipes all data
firmware - nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin 
firmware sha256 - 8d0a5daee808ebe9a13c89f0192713c35ec0f5d6344a86d8b20c6cf6876f8716)


log - 
Connecting.... 
Running Cesanta flasher stub... 
Erasing flash (this may take a while)... 
12.6 seconds Connecting.... 
Auto-detected Flash size: 32m Running Cesanta flasher stub... 
Flash params set to 0x0240 Writing 581632 @ 0x0... 
Wrote 581632 bytes at 0x0 in 50.3 seconds (92.5 kbit/s)... 
Leaving... 
Verifying just-written flash... 
Flash params set to 0x0240 Verifying 0x8d9c0 (580032) bytes @ 0x00000000 in flash against /home/jorrit/proj/sudomesh/disaster-radio-nodemcu/firmware/nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin... 
-- verify OK (digest matched)U

(every time you flash)
./esptool.py -p /dev/ttyUSB0 erase_flash
./esptool.py -p /dev/ttyUSB0 write_flash -fm dio 0x00000 nodemcu-master-11-modules-2017-04-03-06-33-17-integer.bin



verify that the nodemcu firmware runs by:

1. connect to esp8266 using [sudo screen /dev/ttyUSB0 115200 
2. type [=wifi.app.getconfig()
3. expected result something like: 
> ESP_2161DB

4. verify that in your wifi network list, you see this SSID

For devboard XYZ, you can turn on the LED by executing -

first set pin 4 to be an output (this is actually GPIO2 which is connected to the blue LED)
gpio.mode(4, gpio.OUTPUT)

Now write the a value of 0 to this pin (the led is wired to be active low)
gpio.write(4, gpio.LOW)

Turn it off by:
gpio.write(4, gpio.HIGH)

http://www.nodemcu.com/index_en.html for examples 
api docs: http://nodemcu.readthedocs.io/en/master/
