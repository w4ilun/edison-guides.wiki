These are derived from the instructions posted on [Cylon.js](https://github.com/hybridgroup/cylon-intel-iot) “intel-iot” repo README. I have expanded them to make life easier on people.

* Download and install the latest HoRNDIS [driver](http://joshuawise.com/horndis#available_versions)
* You may need to restart your computer, I seemed to have to do this
* Plug your Edison in via Micro-USB (make sure BOTH are plugged in)
* Open “System Preferences -> Network” on your Mac, you should see this:

![](http://i1.wp.com/rexstjohn.com/wp-content/uploads/2014/11/Edison.png)

Depending on what you named your Edison, you may also see “Multifunction Composite Gadget” if you haven’t named it yet.

NOTE: If the Configure IPv4 option is disabled, click the “Lock” in the lower left hand corner.

![](http://i2.wp.com/rexstjohn.com/wp-content/uploads/2014/11/Screen-Shot-2014-11-16-at-2.25.21-PM1.png)

Now select “Configure IPv4″ and choose “Use DHCP with Manual Address” and change it to “192.168.2.1,” which is Edison’s default IP address and click “Apply.”

![](http://i2.wp.com/rexstjohn.com/wp-content/uploads/2014/11/tetheredison.png)

Next, “ssh root@192.168.2.15″ in a terminal and answer “yes” when prompted.

![](http://i1.wp.com/rexstjohn.com/wp-content/uploads/2014/11/edison_.png)