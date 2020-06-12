Each WiRIO device during power up will auto connect to the nearby Wi-Fi Access point using the SSID/Password pre-configure in the device by user.
Once connected to the Wi-Fi network, the device will immediately connect to the WiRIO Management Server (WMS2) and report itself.

One WMS2 server capable to handle multiple number of WiRIO devices. Total number of the WiRIO devices will be depending on on the Server hardware resource provide.

Below is the basic network architecture of the WMS2 and WiRIO devices,
![](https://github.com/Easyiot-Wirio/Doc/blob/master/Image/WMS2%20Network%20layout.png)

Since the WiRIO devices will be making connection to the WMS2 server, the WMS2 server can be location in the cooperate private network, Virtual Private Cloud or Virtual Public Cloud.

If there is any network outage causing the WiRIO device disconnected from the WMS2 server, once the network connectivity resume, the WiRIO devices will immediately report back to the WMS2 server without human intervention.

Example of the WiRIO devices implementation to measure temperature and humidity using WiRIO device model CM120-C01 are as below,
![](https://github.com/Easyiot-Wirio/Doc/blob/master/Image/WiRIO%20Temp_Hum%20Node-red%20example.png)
The End user back server system that responsible to collect and keep the history are developed using IBM Node-Red server. The Node-Red server will connect to the WMS2 server and communication using JSON notation. When the WiRIO device is power up, it will auto connect to the WMS2 server and update WMS2 with the latest Temperature and Humidity information from time to time. 
Once WMS2 received the real time data from the WiRIO Device, it will immediately push information back to the user's Node-Red server.
End user can access the history data and real time record in the Node-Red server, either through PC or user's mobile devices.
The Node-Red server can also further process the acquired Temperature and Humidity sensor data for usage of other back end server.