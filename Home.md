## New to Edison? Start here:

* Step 0: Orientation

You probably have an Intel Edison module (aka "Edison") boxed with either the Edison Mini Breakout Board or the Edison Arduino Breakout Board. These are Intel-packaged products and contain a link inside the box to [intel.com/edison/getstarted](http://intel.com/edison/getstarted).

You may also have an Edison module with a Sparkfun Block or other breakout boards from DFRobot or others. The functionality of each of these boards is similar but not identical, we'll attempt to address both common and specific questions and issues here.

**Notes**

Edison ships with a Linux distribution built with [Yocto](https://www.yoctoproject.org/) installed, but that image has updated multiple times since initial release. **Be sure and check your firmware version, as suggested in Step 1 below, for the latest fixes and features.**

Edison includes downloadable Intel-supported development environments for **Node.js** (the IoT XDK) and **Arduino**. Depending on your hardware configuration and needs, you may want to investigate both of these. The development tools are available for **Linux**, **Windows**, and **MacOS** hosts and require connection to Edison via USB or WiFi.

Edison is capable of running alternate operating systems and distributions. One such example is [Ubilinux](http://www.emutexlabs.com/ubilinux), based on **Debian Stable**. 

You may have a **Grove Starter Kit** from Seeed Studios, or you may have other sensors or shields, or other application ideas, a growing collection of links and useful information will be collected here to help with all of these... 

* Step 1: Flash Edison: [Flash Edison](https://communities.intel.com/docs/DOC-23193)
* Step 2a: Download Intel Arduino IDE: [Intel Edison Software](https://www-ssl.intel.com/content/www/us/en/do-it-yourself/downloads-and-documentation.html#edisonsoftware)
* Step 2b: Download and setup XDK: [Set up XDK](https://github.com/mashery/edison-guides/wiki/Setting-up-Intel-Edison---Intel-XDK)
* Step 3: Use Cylon with Sensors: [Cylon.js with Seeed Sensor Kit Tutorial](http://cylonjs.com/documentation/tutorials/dreamforce-2014/)

## Useful Links

### Official Intel Edison Documentation
* [Edison Product Brief](https://communities.intel.com/docs/DOC-23139)
* [Getting started guide](https://communities.intel.com/docs/DOC-23147)
* [Flashing Intel Edison](https://communities.intel.com/docs/DOC-23193)

### Official Intel Edison Software
* [Download Edison Images](https://communities.intel.com/docs/DOC-23242) 
* [Intel Arduino IDE (Needed to develop using Arduino sketches](https://communities.intel.com/docs/DOC-23242)
* [Intel XDK IoT Edition](https://software.intel.com/en-us/html5/xdk-iot)

### Third party links and information

* [PWM Guide by Emutex](http://www.emutexlabs.com/project/215-intel-edison-gpio-pin-multiplexing-guide)
* [Cylon.js with Seeed Sensor Kit Tutorial](http://cylonjs.com/documentation/tutorials/dreamforce-2014/)
* [Edison CLI](https://github.com/AdamMagaluk/edison-cli)
* [Johnny-Five Edison](https://github.com/rwaldron/galileo-io/)
* [Mashery APIs for Intel Edison](https://software.intel.com/en-us/blogs/2014/10/26/mashery-apis-with-intel-edison-with-intel-xdk)
* [Control your Edison with Web Sockets](https://medium.com/@monkeytypewritr/control-your-intel-edison-in-realtime-with-websockets-f16e49b2b2c8tw-b5931d74fca5-1418768622097)

## FAQ

[FAQ](https://github.com/mashery/edison-guides/wiki/Frequently-Asked-Questions)

## Configuring Edison Package Repo

**For the standard Yocto-based Edison Linux installation**

Follow these instructions:
[Repo Configuration Instructions](http://alextgalileo.altervista.org/edison-package-repo-configuration-instructions.html)

To be able to install these packages:
[Precompiled packages list for Edison](http://repo.opkg.net/edison/repo/)

## Where to buy components

[Check out SparkFun's selection of expansion boards](https://www.sparkfun.com/products/13024)

## Edison Bluetooth Guide
https://communities.intel.com/docs/DOC-23618

### Seeed Sensor Kit Up and Running
https://github.com/mashery/edison-guides/wiki/Up-and-running-with-Seeed-Sensor-Kit-and-Intel-Edison

### BLE + Bluetooth Smart setup for Edison 
https://github.com/mashery/edison-guides/wiki/Configure-Intel-Edison-for-BLE---Bluetooth-Smart-Development

### Intel Edison Wi-Fi Setup
https://github.com/mashery/edison-guides/wiki/Intel-Edison-Wi-Fi-Guide

### Intel Edison XDK Setup
https://github.com/mashery/edison-guides/wiki/Setting-up-Intel-Edison---Intel-XDK

### Turn Intel Edison into an iBeacon 
https://github.com/mashery/edison-guides/wiki/Lets-turn-Intel-Edison-into-an-iBeacon

### Tethering Edison via USB 
https://github.com/mashery/edison-guides/wiki/Tethering-Edison-via-SSH-on-OSX---Yosemite

### Bloop CLI tools for OSX
https://www.npmjs.com/package/bloop