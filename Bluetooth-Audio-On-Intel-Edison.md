First, install pulse audio via opkg if not installed and unblock Bluetooth. Install drivers for Bluez etc. 
-------------
rfkill unblock bluetooth
-------------

Next, put your audio device into pairing mode:
-------------
bluetoothctl
$ agent
$ set agent KeyboardDisplay
$ default-agent
$ scan on
===locate the audio controller from the list
$ pair 33:33:33:33:33 with that audio controller
$ connect xx:xx:xx:xx
[exit bluetoothctl]
-------------
On the linux terminal, now play the file
—————
$ pactl list | grep -A1 SUSPENDED | grep Name (show list of devices suspended)
==scroll through the list and find the “sink"
==Look for thing that says “State suspended”, find the “sink” that is suspended
$ bluez_sink.[your mac address with colons as underscores]
$ pactl set-default-sink bluez_sink.[yourmacaddress]
----------------
Now use pulse audio (mplayer)
-----------------
Copy a wav file into Edison
------------------
$ “./mplayer youraudio.wav"

