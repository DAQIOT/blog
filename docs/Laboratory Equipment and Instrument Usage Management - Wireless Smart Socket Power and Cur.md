<https://zhuanlan.zhihu.com/p/499130898>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/77753cc460344999.jpg)
DAQ-GP-SC4G is an intelligent metering socket with wireless transmission function, which can collect data such as voltage, current, power, and power consumption of electrical devices. The product uses 4G/WiFi to establish communication with the cloud platform. Regularly report the detected device operating parameters to the cloud platform to enable users to monitor the working status of electrical equipment.
This product is easy to use and does not require user configuration. Simply plug it in and it will automatically connect to[cloud platform](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=3&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)And automatically report data.
This product comes with a plug and socket, which is easy to install and widely used for current monitoring and collection of 220V electrical equipment. It can be used to determine the on/off working status of the equipment, analyze the equipment's startup usage rate[utilization rate](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=1&q=%E7%A8%BC%E5%8A%A8%E7%8E%87&zhida_source=entity)Waiting for the scene.
**raft-node="block" data-draft-type="table" data-size="normal" data-row-style="normal">**
|  |  |  |
| --- | --- | --- |
| model | transmission method | Feature Description |
| DAQ-GP-SC4G | 4G wireless | 4G communication, 220V AC power supply. As the device is set to be online for a long time by default, it can support remote configuration and parameter debugging. On site installation and power connection are all that is needed. |
| DAQ-GP-SCwifi | WiFi wireless | WiFi communication, 220V AC power supply |
| DAQ-GP-SC[LoRa](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=1&q=LoRa&zhida_source=entity) | LoRa wireless | LoRa communication, 220V AC power supply, requires supporting Gateway for use |
| DAQ-GP-SC485 | 485 wired | 485 communication interface, Modbus RTU communication Protocol, 220V power supply |
## **1.1** **Collection characteristics**
Collection type: Communication
Range: 0~10A
Number of channels: 1 channel for current/voltage/power/energy acquisition
Collection frequency: 10 seconds to 24 hours, supports remote configuration
Accuracy: 10 mA
GPS positioning (customized): Supports AGPS, indoor accuracy ranging from 10 meters to 1 kilometer
## **1.2** **Electrical Characteristics**
Power supply mode: 220V AC AC
Product's own power consumption: less than 5W
## **1.3** **Communication characteristics**
Antenna type: Built in antenna
Transmission method: 4G/NB IOT/LoRa
Communication Protocol: TCP/UDP/[MQTT](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/HTTP, etc
Data forwarding: Any public network server
## **1.4** **structural characteristics**
Material: PC plastic (shell)
Size: 210 \* 57 \* 340 mm
Installation method: socket adapter type
Line length: Total length of 2 meters
## **1.5** **Working environment**
Temperature -25 ° C to 60 ° C, humidity 0 to 95% (non condensing)
Altitude: not exceeding 2000 meters
## **2** **Core advantages of the product**
Ø Comes with a built-in socket plug, easy to install
Ø Support custom registration and heartbeat packages to facilitate platform differentiation of devices
Ø Supports any private IoT cloud platform and configuration software, providing data Protocol docking
Ø Support Alibaba Cloud, Baidu Tiangong OneNet、 Mainstream cloud platforms such as Tencent Cloud
Ø Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance
## **3** **Data reporting communication Protocol**
Default TCP/UDP Protocol, reported in JSON string format. Contains current value and device ID number.
{
"U": 221, //Voltage value, in volts
"I": 2.62, //Current value, unit ampere
"P": 579, //Power value
"ID": "860344048491162", //Device ID
"lon":106, //Longitude
Lat ": 29//Latitude
T ": 1623727703//timestamp
}
## **3.1** **Protocol Customization**
If you need to customize other docking Protocol, such as MQTT, docking configuration software, etc., you can contact the business personnel for communication.
## **4** **platform integration**
## **4.1** **Platform data display**
The product can be connected to our designated industrial IoT platform upon leaving the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
Computer browser interface
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
Mobile WeChat Access Interface
## **4.2** **User specified platform**
It is customized to connect with third-party platforms and supports[modbus](https://zhida.zhihu.com/search?content_id=199049567&content_type=Article&match_order=2&q=modbus&zhida_source=entity)/TCP/UDP/MQTT/HTTP and other mainstream interfaces Protocol.