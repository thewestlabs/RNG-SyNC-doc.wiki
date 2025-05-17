In case you face any issues (pvoutput not logging etc), please follow the instructions for debugging:

### Simple debugging

1. Find your device IP Address from the Bluetooth app. 
2. Go to your WiFi debug page `http://YOURIP/debug`

You should be able to see basic debugging information on this page.

### Advanced debugging

1. Connect the module to your laptop using a micro usb cable (while data cable connected to the controller)
2. Visit this [Debugging page](https://thewestlabs.github.io/RNG-SyNC-doc/serial.html) on your laptop chrome browser
3. Click on search button and connect to the serial device that shows up.

You should be able to see detailed logs on the page. If you are contacting me, please include these logs and possibly screenshots of your ble app.

### FAQ
**1. Not able to upload to PVOutput** 

Are you connected to internet (not just WiFi)? Does the Bluetooth app say your time is invalid? Are you uploading too often? Ideal interval for PVOutput is 5 mins. 

**2. Not able to upload to Home Assistant/MQTT** 

Are you using host name? Pico has trouble resolving host name, so always use IP. Are you able to connect to MQTT using [MQTT Explorer](http://mqtt-explorer.com/)? Does your password has any special chars like `&`?