![](http://rexstjohn.com/wp-content/uploads/2015/02/Screen-Shot-2015-02-24-at-10.37.10-PM.png)
I have been thinking for some time it would be fantastic to be able to edit code files directly on Intel Edison via a web browser over the local network. Fortunately, I discovered a powerful and elegant Node.js based web IDE called [Nide](http://coreh.github.io/nide/) which makes this workflow completely possible and easy to set up!

## Installing and using Nide on Intel Edison

First, open a terminal to your Edison and install Nide using NPM:
``` bash
$ npm install -g nide
```
Then, in the directory where your code is located, call:
``` bash
$ nide init
$ nide -b
```
_Note: You must append the "-b" option. Nide's default behavior is to open a web browser in place (which Edison doesn't have), resulting in errors. Adding the "-b" flag indicates you want to run Nide without a browser._

Next, you will see something like this:

``` bash
Nide running at http://localhost:8123
```
Assuming your PC is on the same network as your Intel Edison, you should be able to navigate to the IP address of your Edison (which must be online for this to work) and append the port (in the above example, 8123) to see the Nide editor.

_Note: If you are unsure of your Intel Edison's local IP address, run "$ifconfig" in your Edison's terminal and look for the IP address associated with "eth0."_

Once you do that, you can edit your Intel Edison project code directly via your web browser, no need to deploy code, it saves automatically in place as you edit!