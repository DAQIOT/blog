<https://zhuanlan.zhihu.com/p/23055602331>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/40/4075401fd8b411b9.jpg)
[SC-GP-CTNB](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=SC-GP-CTNB&zhida_source=entity) Socket type wireless current acquisition Sensor, using 4G/NB-IOT（[NB-IoT](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=%E7%AA%84%E5%B8%A6%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)）Ways and Clouds
Establish communication on the platform. Report the detected working current of the equipment to the cloud platform for users to monitor the working status of the electrical equipment.
This product is easy to use and does not require user configuration. Simply plug it in and it will automatically connect to[cloud platform](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=2&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)And automatic reporting
data
This product comes with a plug and socket, which is easy to install and widely used for current monitoring and collection of 220V electrical equipment. It can be used for
To determine the on/off working status of equipment, analyze the usage rate of equipment during startup, and other scenarios.
**2 Service Philosophy**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(**
=^\_^=
**)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
**3 Product Features**
**3.1 Collection Characteristics**
Collection type: Communication
Range: 0~10A
Number of channels: 1 current acquisition channel
Collection frequency: 10 seconds to 24 hours, supports remote configuration
Accuracy: 10 mA
GPS positioning: Supports AGPS, indoor accuracy ranging from 10 meters to 1 kilometer
**3.2 Electrical Characteristics**
Power supply mode: 220V AC
**3.3 Communication Characteristics**
Antenna type: Built in antenna Shanghai DAQ-IoT Network Technology Co., Ltd
5
Transmission method: 4G/NB-IOT/[LoRa](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)
Communication Protocol: TCP/UDP/[MQTT](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/HTTP, etc
Data forwarding: Any public network server
**3.4 Structural Characteristics**
Material: PC plastic (shell)
Protection level: IP65
Installation method: socket adapter type
Line length: Total length of 2 meters
**3.5 Working environment**
Temperature -25 ° C to 60 ° C, humidity 0 to 95% (non condensing)
Altitude: not exceeding 2000 meters
**4 Core advantages of the product**

Comes with a built-in socket plug, easy to install

Support custom registration and heartbeat packages to facilitate platform differentiation of devices

Support any private IoT cloud platform and[configuration software](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Provide data Protocol docking

Support Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Mainstream cloud platforms such as Tencent Cloud

Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=253633345&content_type=Article&match_order=1&q=FOTA&zhida_source=entity) Remote upgrade to minimize personnel costs for on-site construction and maintenance
**5 Data Reporting Communication Protocol**
Default TCP/UDP Protocol, reported in JSON string format. Contains current value and device ID number.
{
"U": 221, //Voltage value
"I": 2.62, //Current value
"P": 579, //Power value
ID ":" 860344048491162 ",//ID Shanghai DAQ-IoT Network Technology Co., Ltd
"lon":106, //Longitude
Lat ": 29//Latitude
T ": 1623727703//Latitude
}
**5.1 Protocol Customization**
If you need to customize other docking Protocol, such as MQTT, docking configuration software, etc., you can contact the business personnel for communication.
**6 Platform docking**
**6.1 Platform Data Display**
The product can choose to connect to our designated open industrial IoT platform when it leaves the factory. The platform interface is as follows: