During power up of WiRIO devices, the device will auto connect to the nearby Wi-Fi Access point using the SSID/Password pre-configure in the device by user.

Once connected to the Wi-Fi network, the device will immediately connect to the WiRIO Management Server (WMS2) and report itself.

One WMS2 server is capable to handle multiple number of WiRIO devices. Total number of the WiRIO devices will be depending on the Server hardware resource provide.

Below is the basic network architecture of the WMS2 and WiRIO devices,

![](https://github.com/Easyiot-Wirio/Doc/blob/master/Image/WMS2%20Network%20layout.png)

Since the WiRIO devices will be making connection to the WMS2 server and not the other way around, the WMS2 server can be location in the cooperate internal private network, Virtual Private Cloud or Virtual Public Cloud.

If network outage happen causing the WiRIO devices disconnected from the WMS2 server, once the network connectivity is resumed, the WiRIO devices will immediately report back to the WMS2 server without human intervention.

Example of the WiRIO devices implementation to measure the building surrounding temperature and humidity using WiRIO device model CM120-C01 are as below,

![](https://github.com/Easyiot-Wirio/Doc/blob/master/Image/WiRIO%20Temp_Hum%20Node-red%20example.png)

The End user back end server system that responsible to collect and keep the history data is developed using IBM Node-Red server. The Node-Red server will connect to the WMS2 server and communication using JSON string notation. 

When the WiRIO device is power up, it will automatic connect to the WMS2 server and update WMS2 with the latest Temperature and Humidity information from time to time.
 
Once WMS2 received the real time data from the WiRIO Device, it will immediately push the information back to the user's Node-Red server.

End user can access the history data and real time sensor information in the Node-Red server, either through PC or user's mobile devices.

The Node-Red server can also process the acquired Temperature and Humidity sensor data for further data analysis required by user's other back end server.