<https://zhuanlan.zhihu.com/p/642896528>
Monitor the power on and online status, Real-time power consumption, power, voltage and other electrical energy data and make statistics to know the equipment utilization rate and fault information
**Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4a/4a6569431ca9abe1.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5a/5ac0746d45d4d774.jpg)
DAQ-GP-SC4G is a wireless transmission device launched byShanghai DAQ-IoTTechnology Co., Ltd[smart metering](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E8%AE%A1%E9%87%8F&zhida_source=entity)The socket can collect data such as voltage, current, power, and power consumption of electrical equipment. The product adopts 4G/WiFi mode and[cloud platform](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Establish communication. Regularly report the detected device operating parameters to the cloud platform to enable users to monitor the working status of electrical equipment.  
This product is easy to use and does not require user configuration. Simply plug it in and it will automatically connect to the cloud platform and report data.  
This product comes with a plug and socket, which is easy to install and widely used for current monitoring and collection of 220V electrical equipment. It can be used to determine the on/off working status of the equipment, analyze the equipment's startup usage rate[utilization rate](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E7%A8%BC%E5%8A%A8%E7%8E%87&zhida_source=entity)Waiting for the scene.  
**2. Ordering specifications and selection**
| model | transmission method | Feature Description |
| --- | --- | --- |
| DAQ-GP-SC4G | 4G wireless | 4G communication, 220V AC power supply. As the device is set to be online for a long time by default, it can support remote configuration and parameter debugging. On site installation and power connection are all that is needed. |
| DAQ-GP-SCwifi | WiFi wireless | WiFi communication, 220V AC power supply |
| DAQ-GP-SC[LoRa](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=LoRa&zhida_source=entity) | LoRa wireless | LoRa communication, 220V AC power supply, requires supporting Gateway for use |
| DAQ-GP-SC485 | 485 wired | 485 communication interface, Modbus RTU communication Protocol, 220V power supply |
**3 Service Philosophy**  
Our company solemnly promises:  
You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! ( =\_= )  
This product only requires ordinary workers to connect and install it on site! No debugging required!  
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.  
Free consultation service forIoTsolution!  
**4 Product Features**  
4.1 Collection Characteristics  
Collection type: Communication  
Range: 0~10A  
Number of channels: 1 channel for current/voltage/power/energy acquisition  
Collection frequency: 10 seconds to 24 hours, supports remote configuration  
Accuracy: 10 mA  
GPS positioning (customized): Supports AGPS, indoor accuracy ranging from 10 meters to 1 kilometer  
4.2 Electrical Characteristics  
Power supply mode: 220V AC AC  
Product's own power consumption: less than 5W  
4.3 Communication Characteristics  
Antenna type: Built in antenna  
Transmission method: 4G/NB-[IOT](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=IOT&zhida_source=entity)/LoRa  
Communication Protocol: TCP/UDP/[MQTT](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/HTTP, etc  
Data forwarding: Any public network server  
4.4 Structural characteristics  
Material: PC plastic (shell)  
Size: 210*57*340 mm  
Installation method: socket adapter type  
Line length: Total length of 2 meters  
4.5 Working environment  
Temperature -25 ° C to 60 ° C, humidity 0 to 95% (non condensing)  
Altitude: not exceeding 2000 meters  
**5 core advantages of the product**  
Comes with a built-in socket plug, easy to install  
Support custom registration packages and[heartbeat packet](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity), facilitating platform differentiation of devices  
Support any private IoT cloud platform and[configuration software](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Provide data Protocol docking  
Support Alibaba Cloud and Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)、OneNet、[Tencent Cloud](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E8%85%BE%E8%AE%AF%E4%BA%91&zhida_source=entity)Waiting for mainstream cloud platforms  
Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance  
**6[data reporting](https://zhida.zhihu.com/search?content_id=230996625&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)Communication Protocol**  
Default TCP/UDP Protocol, reported in JSON string format. Contains current value and device ID number.  
{  
“U”: 221, //Voltage value, in volts  
“I”: 2.62, //Current value, unit ampere  
“P”: 579, //Power value  
“ID”: “860344048491162”, //Device ID  
“lon”:106, //Longitude  
Lat ": 29//Latitude  
“t”:1623727703 //**[timestamp](https://link.zhihu.com/?target=https%3A//www.yashinu.com/)**  
}
6.1 Protocol Customization  
If you need to customize other docking Protocol, such as MQTT, docking configuration software, etc., you can contact the business personnel for communication.  
**7 Platform Integration**  
7.1 Platform Data Display  
The product can be connected to our designated industrial IoT platform upon leaving the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/27/27a97eb62b661af5.jpg)
```
电脑端浏览器界面
```
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/47/474e7a21f8b5aefb.jpg)
Mobile WeChat Access Interface  
7.2 User specified platform  
It is customized to interface with third-party platforms and supports mainstream interfaces such as modbus/TCP/UDP/MQTT/HTTP Protocol.  
**8 Application Cases**