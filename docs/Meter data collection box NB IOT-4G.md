<https://zhuanlan.zhihu.com/p/708460250>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c96244ff44020d82.jpg)
**1、 Product Overview**
[SC-GP-IR4G](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=SC-GP-IR4G&zhida_source=entity)The wireless infrared meter reading terminal is a universal gas meter reading terminal launched byShanghai DAQ-IoTTechnology Co., Ltd., which is based on infrared communication, 4G wireless transmission, and DC wide voltage power supply. It can collect electrical energy data, voltage, current, power factor and other electrical parameter data of State Grid electricity meters.
Introduction to Infrared Meter Reading Principle: The infrared photoelectric probe reads the parameter information of the smart meter through the infrared optical port at regular intervals and uploads it. The infrared meter reader has the function of infrared signal modulation and demodulation, which modulates binary digital signals into a pulse sequence with a frequency of 38KHz and drives the infrared emitting diode to send them out in the form of infrared light pulses; The transceiver converts the received optical pulse into an electrical signal, which is then amplified, filtered, and processed before being sent to the demodulation circuit for demodulation, restoring it to a binary digital signal. After message parsing, it is sent to the server in a specified format (such as JSON).
Wireless infrared meter reading terminal supports GPRS/2G/4G/[NB-IOT](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=NB-IOT&zhida_source=entity)/LoRa communication method greatly simplifies on-site deployment time and reduces construction costs. This terminal supports various meter reading scenarios for electric meters, gas meters, and other instruments with infrared communication interfaces, suitable for electric energy meters Data Acquisition, Smart City Data Acquisition, power monitoring Data Acquisition, energy-saving and emission reduction data monitoring system Data Acquisition, energy consumption monitoring system PV system Data Acquisition, intelligent monitoring Data Acquisition, robots Data Acquisition, intelligent security system Data Acquisition Cloud platform system Data Acquisition;[Calibration of electric energy meter](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%A1%A8%E6%A0%A1%E9%AA%8C&zhida_source=entity)Inspection and testing platform; Specially suitable for meter reading in PV power generation systems and for meter reading in situations where the lead seal of the State Grid electricity meter is completely sealed and cannot be opened.  
**2、 Ordering specifications and selection**
|  |  |  |
| --- | --- | --- |
| model | transmission method | Feature Description |
| [SC-LP-IR](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=SC-LP-IR&zhida_source=entity)NB | wireless | NB IoT/LoRa communication, powered by long-life lithium batteries, suitable for situations with low acquisition frequency and difficult external power supply. |
| SC-GP-IR4G | wireless | 4G communication, 220V AC/12V DC power supply, suitable for situations with high acquisition frequency or convenient external power supply. Because the device is set to be online for a long time by default, it can support remote configuration parameter debugging, and only needs to be installed and powered on on-site. |
| SC-GP-IR485 | wired | Individual infrared probe, 458 rpm infrared transceiver, transparent transmission. Users need to consider the integration of the electric meter Protocol. |
| SC-GP-IR485-modbus (customized version) | wired | Infrared acquisition, RS485 interface, universal[modbusProtocol](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=modbus%E5%8D%8F%E8%AE%AE&zhida_source=entity)Users do not need to consider the integration of the electric meter Protocol. |
| SC-GP-IRLAN | Wired Ethernet | Infrared acquisition, RJ45 interface, supports reporting data in modbusRTU Protocol (virtual serial port) or JSON format. |
| SC-GP-IRWiFi | wireless | WiFi communication supports reporting data in modbusRTU Protocol (virtual serial port) or JSON format. |
**3、 Service concept**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!  
**4、 Execution standards**
《Q/GDW 1365—2013 [Intelligent energy meter](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E7%94%B5%E8%83%BD%E8%A1%A8&zhida_source=entity)Technical Specification for Information Exchange Security Authentication "State Grid Standard
《[Multi functional energy meter communication Protocol](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=%E5%A4%9A%E5%8A%9F%E8%83%BD%E7%94%B5%E8%83%BD%E8%A1%A8%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity) DLT645-2007 "National Standard
Three phase Intelligent Energy Meter Type Specification Q/GDW1356-2013 "State Grid Standard  
**5、 Product characteristic parameters**  
5.1 Collection Characteristics
Infrared carrier frequency: 38 kHz
Communication baud rate: 1200~115200 bps, adaptive according to the communication parameters of the energy meter
Infrared communication distance: ≤ 10 meters
Communication angle: ≤ 15 degrees
Infrared communication Protocol: Complies with IEC62056-21 (IEC1107) and DL/T-645 1997 and 2007 standards, supports modbus Protocol.
**5.2 Electrical Characteristics**
Power supply method: 12V DC power supply (power interface: DC5.5 \* 2.1mm female socket, positive inside and negative outside)
Working power consumption: less than 5W
**5.3 Communication Characteristics**
Wireless transmission method: GPRS/NB IOT/LoRa/WiFi
Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/ModBus RTU, Can customize other Protocol
Data forwarding: Any public network server
Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.
Heartbeat Package: Supports custom heartbeat packages that can be set to signal strength.
Registration Package: Supports custom registration packages that can be set as IMEI codes.
Positioning: Supports LBS base station positioning, making it convenient to query device location.
**5.4 Structural Characteristics**
Antenna type: suction cup or rubber stick external antenna (optional internal antenna)
![图片](https://picx.zhimg.com/v2-7766f2f7a54b794109588bba55252613_1440w.jpg)![图片](https://picx.zhimg.com/v2-8eff81ef6d96d94149e3b27ce9edeb5c_1440w.jpg)
Suction cup antenna, small chili glue stick antenna
* Material: ABS plastic (shell)
* Main protection level: IP64
* Main installation method: adhesive installation  
  **5.5 Working environment**
* Temperature -30 ° C to 75 ° C, humidity 0 to 95%
**6 Core advantages of the product**
* u **Easy installation, quick deployment, helping the IoT project to land quickly**
* u **Support custom registration and heartbeat packages to facilitate platform differentiation of devices.**
* u **Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol**
* u **Support Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Tencent Cloud Mainstream Cloud Platform**
* u **Support external multiple channels Sensor**
* u **Non invasive collection that does not affect the normal operation of the equipment**
* u **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to reduce personnel costs for on-site construction and maintenance**
**7、 Data reporting communication Protocol**
7.1 **Protocol Explanation**
Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide the public IP address and port number of the cloud server when receiving data.
**Example of JSON format data message:**
{"Energy":3456.71,"ID":"868956048640233"}
**Message parsing:**
{
"Energy": 3456.71, //Total electrical energy, unit degree
ID ":" 860344048491162 "//Device ID
}
**Multi parameter collection version data format:**
{
"Fflat": 0, //Positive flat electricity quantity
"Fpeak": 28.91, //Positive peak electricity
"Fsharp": 105.6, //Positive peak power
"Ftotal": 105.15, //Positive total electricity consumption
"Fvalley": 23.29, //Positive valley electricity
"ID": "865650045071202", //Wireless infrared meter reader ID
"Rflat": 0, //Reverse flat electricity quantity
"Rpeak": 0, //Reverse peak electricity consumption
"Rsharp": 0, //Reverse peak power
"Rtotal": 0, //Reverse total electricity consumption
"Rvalley": 0, //Reverse valley level electricity consumption
"actPower": 13.715, //Total active power
ActPowerA ": 4.524,//A-phase active power
ActPowerB ": 0,//B phase active power
ActPowerC ": 9.191,//C-phase active power
Current A ": 40,//Phase A current
Current B ": 70,//B phase current
Current C ": 50,//C phase current
"fac": 0.414, //Total power factor
FacA ": 0.707,//A-phase power factor
FacB ": 0,//B-phase power factor
FacC ": 0.707,//C-phase power factor
"lastMRtotal": 0, //Last month's total reverse electricity consumption
"lastMtotal": 0, //Last month's positive total electricity consumption
"reactPower": 13.715, //Total reactive power
ReactPowerA ": 4.524,//A-phase reactive power
ReactPowerB ": 0,//B-phase reactive power
ReactPowerC ": 9.191,//C-phase reactive power
VolA ": 210,//Phase A voltage
VolB ": 221,//B phase voltage
VolC ": 217//C phase voltage
}
7.2 **Protocol Reception Test**
NetAssist, a network debugging assistant, can be used for receiving testing.
7.3 **Protocol Customization**
If you need to customize other communication Protocol, you can contact the business personnel for communication.
8 **platform integration**
8.1 **Default platform**
The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e2/e229f9dad416d1b1.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/55/557e1426df1bef40.jpg)
Mobile WeChat Access Interface
8.2 **User specified platform**
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=245567467&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating a product and adding a device, the user needs to provide a triplet: {ProductKey, DeviceName, DeviceSecret} and the MQTT topic to be published.
For example, the values of a triplet are:
ProductKey = b0FMK1Ga5cp
DeviceName = 862991419835241
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q
Taking OneNet platform integration as an example, after creating products and adding devices on China Mobile's OneNet platform, users need to provide product IDs and device registration codes.
For example:
ID：332590
Registration code: DGRUa7Vr9KYGunwJ
**9、 Application Cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3d/3da997c7fec80613.jpg)
External power supply method
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/97/97da417ba3840246.jpg)
**10、 Installation precautions**
1) Please refer to the link for installation tutorial:[https://jingyan.baidu.com/article/a65957f4bf778565e77f9b47.html](https://link.zhihu.com/?target=https%3A//jingyan.baidu.com/article/a65957f4bf778565e77f9b47.html)
Or search for keywords on Baidu:**Non contact remote meter reading solution for State Grid electric energy meters through infrared acquisition**
2) Align the infrared emission and reception holes with the infrared devices that need to be used for communication. During the communication process, please ensure that the communication distance and tilt angle are within the technical requirements, otherwise it will seriously affect the communication effect.
3) This product comes with a built-in SIM card, and the annual data usage fee is approximately 10-20 yuan based on the reported data frequency. Users can also use their own SIM card, which needs to be confirmed in advance.
**Product Advantages**Easy installation, quick deployment, helping the IoT project to land quickly
Support custom registration and heartbeat packages to facilitate platform differentiation of devices.
Support any IoT cloud platform and configuration software, provide data Protocol docking
Support Alibaba Cloud, Baidu Tiangong OneNet、 Tencent Cloud Mainstream Cloud Platform
Support external multiple channels Sensor
Non invasive collection that does not affect the normal operation of the equipment
Support remote configuration of parameters, FOTA remote upgrade, reducing personnel costs for on-site construction and maintenance