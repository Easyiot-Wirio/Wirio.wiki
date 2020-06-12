## Feature

<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/WiRIO%20CM120-c01%201.jpg" alt="CM120-C01" width="400"/>

### Sensor and Sensor Port
* Temperature and Humidity Sensor are based on AOSONG AM2320
* Digital signal output calibrated during manufacturing to ensure very high reliability and excellent long-term stability.
* Temperature resolution up to 0.1°C with accuracy up to ±0.5°C.
* Humidity resolution up to 0.1%RH with accuracy up to ±3%RH.
* Sensor output direct connect to the sensor port without any external component.
* No extra external power required for the sensor device.

### Input Power Supply
* Width input power supply voltage range from 9V to 24V DC.
* Build in DC/DC adapter to reduce power lost during power regulation.
* Terminal block connector and DC Jack for easy installation.

### Server Connectivity
* Support WiFi 2.4G 802.11 b/g/n and WPA/WPA2.
* Transmission power up to 16dBm±2 dBm.
* Receive sensitivities up to -90dBm.
* Build in internal antenna for easy installation.
* All communication with server is fully encrypted with AES-128

### Sensor Power Supply Output
* 5V Supply provided for sensor power supply requirement.
* Able to drive up to 5V 1A.

### Easy Integration with User Back-end System
* WiRIO Management Server (WMS) is provided for easy management of multiple WiRIO devices.
* Back End System only need to communicate with WMS to control and received information from WiRIO devices.
* Communication with WMS is based on JSON string.
* WMS server will be provided in multiple setup,
  * Standalone execution JAVA file for Windows and Linux
  * Docker container

# Hardware Electrical Specification
## Sensor Input: Relative Humidity
|Attribute | Value|
|----------|------|
|Resolution	|0.1%RH|
|Range	|0%RH to 99.9%RH|
|Accuracy|	±3%RH at 25°C|
|Repeatability|	0.1%RH|

<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/AM2023%20Relative%20Humidity%20of%20Maximum%20Error.png" alt="Relative Humidity of maximum Error" width="400"/>

## Sensor Input: Temperature
|Attribute | Value|
|----------|------|
|Resolution	|0.1°C|
|Range	|-40°C to 80°C|
|Accuracy|	±0.5°C|
|Repeatability|	±0.2°C|

<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/AM2320%20Maximum%20Error%20of%20the%20Temp%20Sensor.png" alt="Maximum Error of the Temperature Sensor" width="400"/>

## Wi-Fi Linkage
|Attribute | Value|
|----------|------|
|Frequency Range	|2412-2484Mhz|
|Antenna	|PCB|
|Transmit Power	|802.11b: 16±2 dBm (@11Mbps)|
| |802.11g: 14±2 dBm (@54Mbps)|
| |802.11g: 13±2 dBm (@HT20, MCS7)|
|Receiving Sensitivity	| CCK, 1Mbps: -90dBm|
| |CCK, 11Mbps: -85dBm|
| |6Mbps(1/2 BPSK): -88dBmv
| |54Mbps (3/4 64-QAM): -70dBm|
| |HT20, MCS7 (65Mbps, 72.2Mbps):-67dBm|
|Security	| WEP/WPA-PSK/WPA2-PSK|

## System Power	
|Attribute | Value|
|----------|------|
|Input Voltage	|9V to 24V DC|
|Current Usage	|250mA @ 12V, 125mA @ 24V|
|Output Supply Port	|5V @ 1A Max or According to Input voltage @ 1A Max|

# Environment Specification
|Attribute | Value|
|----------|------|
|Operating Temperature	|0°C  to 70°C|
|Storage Temperature	|-40°C  to 85°C, <90%RH|

# Physical Dimension Specification

<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/CM120-Top%20View.jpg" alt="CM-120 Dimension (Top View)" width="400"/>

CM-120 Dimension (Top View)
 

<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/CM120-Side%20View.jpg" alt="CM-120 Dimension (Side View)" width="400"/>

CM-120 Dimension (Side View)


<img src="https://github.com/Easyiot-Wirio/Doc/blob/master/Image/AM2320%20Dimension.png" alt="Sensor Dimension (in mm)" width="400"/>

Sensor Dimension (in mm)


# Other information
* [AM2320 Datasheet](https://github.com/Easyiot-Wirio/Doc/blob/master/Sensor/AM2320-Aosong.pdf)
* [CM120-C01 Specification](https://github.com/Easyiot-Wirio/Doc/blob/master/CM120%20Spec/Wirio%20CM120-C01%20Industrial%20Wireless%20Temperature%20and%20Humidity%20Adapter%20Spec.pdf)

