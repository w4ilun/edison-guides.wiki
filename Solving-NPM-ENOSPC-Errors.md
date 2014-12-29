![](http://i0.wp.com/rexstjohn.com/wp-content/uploads/2014/11/Unknown.png)

If you are getting errors like the above with Intel Edison when using Intel XDK relating to “Error extracting update” or “Error: Command failed: x node_modules/” you may need to reset your Edison by opening a terminal (using SSH if Edison is online on the local network or a USB if you are wired) and run “reboot ota.”

Once you have done that, you will need to log into Edison and run “configured_edison –wifi” to get the Edison online again.