![](http://rexstjohn.com/wp-content/uploads/2015/04/sessionscp.png)
Being able to use the IDE of your choice to develop for Intel Edison is very freeing. I wanted to share a Windows pro-tip about how to use a simple drag and drop action over the local network to deploy code to your Intel Edison using the SCP protocol.

* First, simply download and install WinSCP on your Windows machine:<a href="http://winscp.net/eng/index.php">Click here to download WinSCP</a>.
* Make sure your Intel Edison and Windows machine are both online on the same network
* Make sure you have the latest Windows drivers installed
* You *must* run through basic Intel Edison configuration ("$configure_edison") and have set a name,  password for your Edison before this will work

Setup:
* In WinSCP click the "New Site" icon on the upper left
* Select "SCP" using the File protocol drop down
* Enter in your Intel Edison's IP address into the Host name area
* Leave Port as 22
* Enter in your username and password you set for your Edison (user may be root)
* Click "Save." There is an option to save your password you can select if you like.
* Click "Login"

From now on, you can drag files to your Edison (they will appear in the /home/root directory which is where your PuTTy sessions will take you by default). You can double click on files to edit them directly on the device using your editor of choice!
![](http://rexstjohn.com/wp-content/uploads/2015/04/scpexp.png)