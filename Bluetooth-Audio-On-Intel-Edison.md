_I apologize in advance, these are working notes I took during a hackathon from a developer who got Edison working as an audio source via Bluetooth. Some steps may be missing. If you find anything wrong here tweet at me @rexstjohn so I can fix it. Thanks to @hippiehacker for sharing this solution._

There is a video of how to do this here:  [click for video.](https://t.co/6V2UjokHEy)

First, install PulseAudio via opkg if not installed and unblock Bluetooth (see rfkill instruction below). Install drivers for Bluez etc. [There are some steps over here.](https://github.com/mashery/edison-guides/wiki/Configure-Intel-Edison-for-BLE---Bluetooth-Smart-Development)

`$ rfkill unblock bluetooth`

Next, put your audio device into pairing mode. Then, on your Intel Edison do this:

``` bash
$ bluetoothctl (opens the bluetooth agent)...
$ agent
$ set agent KeyboardDisplay
$ default-agent
$ scan on
```

Locate the audio controller from the list:

``` bash
$ pair xx:xx:xx:xx (with the audio controller you get from scan on, your Bluetooth speaker)
$ connect xx:xx:xx:xx
```

On the linux terminal, now play the file

``` bash
$ pactl list | grep -A1 SUSPENDED | grep Name (show list of devices suspended)
```
Scroll through the list and find the “sink." _Hint: Look for thing that says “State suspended”, find the “sink” that is suspended._

It will look like this: _bluez_sink.[your mac address with colons as underscores]_

``` bash
$ pactl set-default-sink bluez_sink.[yourmacaddress]
```

Now use PulseAudio / mplayer to play your audio file. Copy a wav file into Edison (probably using scp), then play it like this:

`$ “./mplayer youraudio.wav"`