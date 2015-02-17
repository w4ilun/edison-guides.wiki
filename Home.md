## Quick Start For Hackathons:

We have had some issues with the Intel Edison image ending in "_15" relating to a "ERRCONNREFUSED" being thrown by Intel XDK. The [workaround is to use the firmware from this link.](https://drive.google.com/folderview?id=0B6gHgawzKtxCM29zOHdSckh4em8&usp=sharing&tid=0B6gHgawzKtxCV2M3THJvaTFQek0)

* Step 1: Flash Edison: [Flash Edison](https://communities.intel.com/docs/DOC-23193)
* Step 2: Download and setup XDK: [Set up XDK](https://github.com/mashery/edison-guides/wiki/Setting-up-Intel-Edison---Intel-XDK) (You will need to register an account)
* Step 2a: Follow these instructions [to get Edison online.](https://communities.intel.com/docs/DOC-23147)
* Step 3: Clone [this repo containing](https://github.com/mashery/edison-guides/tree/master/recipies/Cylon-JS%20Sensor%20Examples) the Intel XDK sample project with [Cylon.js examples for every sensor.](https://github.com/mashery/edison-guides/wiki/Cylon.js-and-Intel-IoTDevKit-Example-Sketches) or [the project for Johnny-Five.](https://github.com/rwaldron/johnny-five/wiki/Johnny-Five-and-Intel-IoTDevKit-Example-Sketches)

_Note: Make sure that both your development computer and your Intel Edison make use of the same provided Wi-Fi access point or they will not find each other. _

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
* [Intel Edison + Octoblu](https://www.hackster.io/virgilvox/intel-edison-octoblu)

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

### Serial to USB
http://www.ftdichip.com/Drivers/VCP.htm

### Bloop CLI tools for OSX
https://www.npmjs.com/package/bloop