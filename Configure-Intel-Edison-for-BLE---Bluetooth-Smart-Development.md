Thanks to Fab-Lab.eu for compiling this awesome reference in the Intel community forum. [Link](https://communities.intel.com/docs/DOC-23431?sr=stream&ru=354950)

Note: There is a known issue with “[bluetoothd](https://github.com/sandeepmistry/bleno/issues/84)” creating it’s own GATT server automatically and blocking Bleno from doing this on Edison. The solution is to [kill](http://rexstjohn.com/notes-for-getting-bleno-and-intel-edison-working-together/) it or disable it permanently. Otherwise, you will see the service advertised but it will disconnect before you can read any data.

Assuming you have a current Intel Edison (this guide may be subject to change if new updates are released), perform the following steps:

* Plug both your Micro-USB cables into Edison (which has been snapped into a large Arduino break-out board)
* Open terminal and type: “screen /dev/cu.(TAB to autocomplete your Edison port name) 115200 -L” as [per the Intel Guides](http://www.intel.com/edison/getstarted)

Now lets turn on BLE (again, quoted from Fab-Lab.eu’s guide linked above):

``` bash
rfkill unblock bluetooth
src/gz edison http://repo.opkg.net/edison/repo/edisonhciconfig 
hci0 up
```

``` bash
vi /etc/opkg/base-feeds.conf 
src/gz all http://repo.opkg.net/edison/repo/all
src/gz edison http://repo.opkg.net/edison/repo/edison
src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32
```

_Note: “vi” is a barebones text editor which has some confusing syntax. Copy and paste (e.g. vi’s insert mode) the above three lines into the .conf file indicated and then close vi by hitting “Shift + :” (to leave Insert mode) after making the above edit and then typing “wq” and hitting enter to write the change and then quit._

Before we proceed, make sure your Edison is online via Wi-Fi. Now run:

``` bash
opkg update
opkg install bluez5-dev
```

Next, we will install Bleno and Noble, useful Node.js utilities for doing fun stuff with BLE and Javascript:

``` bash
npm install -g async
npm install noble
npm install bleno
```

The key to getting Bleno working seems to be this (see the bug linked above):

``` bash
rfkill unblock bluetooth
killall bluetoothd (or, more permanently) systemctl disable bluetooth
hciconfig hci0 up
```

Once this is done, you should be able to use Edison with Bluetooth LE.