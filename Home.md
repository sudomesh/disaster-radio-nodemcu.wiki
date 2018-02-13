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
sudo pip install esptool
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
2. type ```=wifi.ap.getconfig()```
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

# esp-open toolchain!

If you have become bored with writing Lua scripts for your ESP8266, you may become curious about the numerous options for compiling directly from C code. You may even begin to think of building your own firmware in pure C. (note: you will always be limited by Espressif's [closed-source API](http://espressif.com/sites/default/files/documentation/2c-esp8266_non_os_sdk_api_reference_en.pdf)).

Folks that are tempted by the promises of pure C and full access to the API almost always completely forget how they originally built their gcc toolchain and got that first successful make. 

This guide is still relevant, but it is advisable to use a virtual machine for your gcc toolchain. Follow [this guide](http://www.esp8266.com/wiki/doku.php?id=toolchain#how_to_setup_a_vm_to_host_your_toolchain) if you wish to use a VM, otherwise continue.

This is an attempt to record one such attempt. It will be assumed that you have worked through the preceding NodeMCU/Lua guide and already have successfully used your machine for flashing one of the aforementioned dev boards.

We'll attempt to build the relatively popular [esp-open-rtos](https://github.com/SuperHouse/esp-open-rtos). But before we can do that we must build the [esp-open-sdk](https://github.com/pfalcon/esp-open-sdk) on which it is based. To do this:
```
git clone --recursive https://github.com/pfalcon/esp-open-sdk.git
```
and then move the folder to somewhere it can remain permanently, perhaps the ```/opt/``` director. The following worked well for:
```
sudo mv esp-open-sdk /opt/.
```
Now you can build the gcc toolchain as suggested in the esp-open-rtos instructions (go grab a coffee or slice of pizza, this will take awhile):
```
make toolchain esptool libhal STANDALONE=n
```
After finishing your coffee, return to the terminal and add the newly created toolchain to your PATH with the following command (assuming you used the path suggested in this guide):
```
export PATH=$PATH:/opt/esp-open-sdk/xtensa-lx106-elf/bin
```
Finally, we can move on to the original goal of setting up esp-open-rtos (unless you have yet to install esptool.py...if so, check out the previous guide, spoiler: you'll use pip):
```
git clone --recursive https://github.com/Superhouse/esp-open-rtos.git
```
This is repo can be stored anywhere convenient, perhaps in your home directory. However, before trying to flash any of the examples you may need to modify the ```parameters.mk``` file. This determines the default parameters for flashing your ESP8266. This can very based on the dev board you are using, however, you should be able to use the same parameters that worked when flashing the NodeMCU firmware. Assuming you are using one of the boards recommended in the previous guide, there should only be one change necessary. Open ```parameters.mk``` in your text editor of choice and change line that reads ```FLASH_MODE ?= qio``` to ```FLASH_MODE ?= dio```. If you are using some strange version of ESP8266, you may need to play around with other settings.

You will also need to create a new file called ```private_ssid_config.h``` within the ```include``` directory, and should read as follows:
```
#define WIFI_SSID "mywifissid"
#define WIFI_PASS "my secret password"
```
For open wireless networks, the WIFI_PASS constant should be left null, like so:
```
#define WIFI_SSID "peoplesopen.net"
#define WIFI_PASS ""
```
Finally, finally, finally, you can build one of the example programs using the following command from the root of the esp-open-rtos repo:
```
make flash -j4 -C examples/http_get ESPPORT=/dev/ttyUSB0
```
To check that the build and flash were successful, screen into the ESP8266 with screen:
```
screen /dev/ttyUSB0 115200
```
You should observe something like this:
```
Starting again!
Running DNS lookup for chainxor.org...
DNS lookup succeeded. IP=163.172.24.210
... allocated socket
... connected
... socket send success
<?xml version="1.0" encoding="utf-8" ?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
    "http://www.w3.org/TR/html4/strict.dtd">
<html>
  <head>
    <title>chainxor.org</title>
    <!-- I almost registered seexor.org, instead -->
  </head>
  <body>
    <div style="text-align:center; font-size:5em; margin-top:1.5em; white-space:nowrap">
            &oplus; &oplus; &oplus; &oplus; &oplus;
    </div>
    <div style="text-align:center; line-height:200%;">
      <a href="openwrt-zipit">OpenWRT for ZipIt Z2 handhelds</a><br/>
      <a href="rtorgmode">rtorgmode</a><br/>
      <a href="flickgel">flickgel</a><br/><br/>
      <a href="http://www.projectgus.com/">projectgus</a><br/>
    </div>
  </body>
</html>
... done reading from socket. Last read return=0 errno=128
successes = 15 failures = 0
```

If so, you have successfully built the esp-open-rtos and its prerequisite gcc toolchain! Woo-Hoo!
Perhaps now you can move on to building [esp-lisp](https://github.com/yesco/esp-lisp) which originally inspired this guide.

 

