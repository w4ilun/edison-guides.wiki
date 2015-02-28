![](http://i2.wp.com/rexstjohn.com/wp-content/uploads/2014/09/Screen-Shot-2014-09-18-at-1.14.55-PM.png)
Intel Edison is a tiny computer for building compelling #inteliot hardware hacks. This is a quick intro on how to pair Edison with Intel XDK over a local network.

## Getting Started Tips:

* You will need Intel Edison + some kind of mounting board which allows you to SSH into the device / serial into the device to configure Wi-Fi capability
* This will not work on many public networks (where Wi-Fi “Isolation Mode” is enabled). If isolation mode is turned on, you will not be able to use [Bonjour Browser](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0CB8QFjAA&url=http%3A%2F%2Fwww.tildesoft.com%2F&ei=kD_yVIK8HOjCsASQ3oGQDw&usg=AFQjCNHHDCCDvyX5TYYllx6vos2nH-bopQ&sig2=fzUl4rpsvHm-GAIvnH3P-Q&bvm=bv.87269000,d.cWc) to detect the Edison once it is on the local network and you will not be able to pair it with XDK or SSH into it!
* Download the Bonjour Browser, a utility for detecting Edison on the local network
* Download and install Bloop, a tool I have written to automate many common command-line tasks with Edison

## Setting Up XDK

[Download Intel XDK IoT Edition](https://software.intel.com/en-us/html5/xdk-iot). Once you install, register for an account and sign into XDK, you should see the following option available under the “New Projects” templates. Click the template to get started with a new Intel XDK project for IoT applications with Intel Edison.

![](http://i1.wp.com/rexstjohn.com/wp-content/uploads/2014/09/Unknown.png)

## Getting Edison on Wi-Fi

The instructions for getting Intel Edison on Wi-Fi are here. If you are on OSX, skip to these directions.

## Pairing XDK with Edison

Assuming you have gotten Edison online we can now proceed to deploy code to XDK.

If you haven’t done so already, download the Bojour Browser, a utility for detecting other devices on your local network.

In your XDK project,  click the drop down and see if there is an “Edison” option listed. If not, open the Bojour Browser and find the IP address and port of your Edison. Then select input “Add Manual Connection” and input the Edison IP Address and Port information from the  Bonjour Browser (see below)

![](http://i1.wp.com/rexstjohn.com/wp-content/uploads/2014/09/Screen-Shot-2014-09-18-at-1.25.33-PM.png)

## Dealing with Intel XDK Whitelist Warning

![](http://i0.wp.com/rexstjohn.com/wp-content/uploads/2014/09/new.jpg?zoom=2&resize=640%2C376)

If you are getting the “Authorization Required(401)” warning from Intel XDK, you will need to perform the following steps:

* Click the blue underlined text in the below dialog to reveal your current IP address (as below)
* Open Terminal and type in “screen /dev/cu.usbserial” (Tab) to complete then add “115200 -L”
* E.g.  “screen /dev/cu.usbserial-XASAAA 115200 -L” (follow these instructions)
* If you are developing on a Mac, I suggest using Bloop to automate this process
* Once you have logged into your Edion via the Terminal, run the command:
* “xdi-whitelist –add 192.168.1.3” (that is two “-” symbols in front of “add”, not one)  (replace the IP address with the one you get from the below dialog)
* Once you submit, you should get a message “192.168.1.3 added to whitelist!”
* You should now be able to run Node.js via Intel XDK IoT Edition by clicking the “Hammer” icon
