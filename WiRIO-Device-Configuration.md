Press the Setup button located at the WiRIO device to allow the device to go into Wi-Fi SSID/Password Configuration Mode.
When the device go into Configuration Mode, the Link indicator LED (Red Color) will turn in to ["Double Blink"](#Indicator_State) state.

In the Configuration Mode, the WiRIO device will turn itself into Wi-Fi Access Point. 
Lunch the WiRIO Device Configuration program in your Notebook Computer. Connect your Notebook computer Wi-Fi network to the WiRIO device access point.

Once Connected, 

![](https://github.com/Easyiot-Wirio/Doc/blob/master/Image/Wirio2%20Configuration%20Step.png)

1. Press the "Get Device" to detect the device.
2. Enter the SSID/Password and the WMS2 Server Address.
3. WiRIO Device support DHCP or fix IP configuration.
4. Once setting is fill in accordingly, press the "UPDATE SETTING" button to send the setting to the WiRIO Device.
5. When configuration is done, the device reboot and try to connect to the server using the latest setting provided.

<a name="Indicator_State"></a>
## WiRIO Device Status Indicator (Red Color LED)
The Indicator LED on and off display sequence will indicate the current network status of the WiRIO Device.
| LED Sequence | Description | Device State |
|--------------|--------------|-----------|
| Slow Blink | Blink Once every 1.5~2sec | The device currently try to connect to Wi-Fi network |
| Fast Blink | Blink Once every 1sec or less | The device connected to Wi-Fi network and now try to connect to WMS2 server|
| On | LED constantly on | The device is currently linked to the WMS2 server |
| Double Blink | Blink Twice every 1.5~2sec | The device is under configuration mode waiting to be connected by the PC's |
