<https://zhuanlan.zhihu.com/p/1982505668855481598>
## **1** **Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bff1345f340d74bb.jpg)
RJ45 Ethernet port version host
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/34/34982412ac9f375c.jpg)
DAQ-GP-THLAN temperature and humidity sensing terminal is a wired transmission based on Ethernet port launched byShanghai DAQ-IoTTechnology Co., Ltd,[modbus TCP](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=modbus+TCP&zhida_source=entity)Protocolis a universal temperature and humidity sensor powered by a wide DC voltage, capable of collecting temperature and humidity data in the environment. WiFi transmission can be customized,[mqttProtocol](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=mqtt%E5%8D%8F%E8%AE%AE&zhida_source=entity)Waiting for other versions ofSensor.
Network temperature and humidity terminals are widely used in industrial and agricultural isothermal humidity measurement scenarios.
## **2** **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## **3** **Implementation Standard**
GB 5170.4-85 "Basic Parameter Calibration Method for Environmental Testing Equipment of Electrical and Electronic Products - Temperature Change Test Equipment"
## **4** **Product characteristic parameters**
## **4.1** **Collection characteristics**
Temperature range: -40 ° C~120 ° C
Temperature accuracy: ± 0.5 ° C
Humidity range: 0~100% RH
Humidity accuracy: ± 0.1 RH
## **4.2** **Electrical Characteristics**
Power supply method: 12V DC power supply (power interface: DC5.5 \* 2.1mm female socket, positive inside and negative outside)
Working power consumption: less than 5W
## **4.3** **Communication characteristics**
Transmission method: Ethernet port
Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/ModBus RTU/modbus TCP, Can customize other Protocol
Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.
[heartbeat packet](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packets, which can be set as signal strength.
Registration Package: Supports custom registration packages that can be set as IMEI codes.
Positioning: Support[LBS base station positioning](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=LBS%E5%9F%BA%E7%AB%99%E5%AE%9A%E4%BD%8D&zhida_source=entity)Convenient for querying device location.
## **4.4** **Working environment**
Temperature range of -40 ° C to 75 ° C, humidity range of 0 to 95%
## **5** **Core advantages of the product**
**u** **Easy installation, quick deployment, helping the IoT project to land quickly**
**u** **Support custom registration and heartbeat packages to facilitate platform differentiation of devices.**
**u** **Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol**
**u** **Support Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Mainstream cloud platforms such as Tencent Cloud**
**u** **Support external multiple channels Sensor**
**u** **Non invasive collection that does not affect the normal operation of the equipment**
**u** **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance**
Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide server IP addresses and port numbers when receiving data.
## **6** **Communication routine**
## **6.1** **[register address](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=%E5%AF%84%E5%AD%98%E5%99%A8%E5%9C%B0%E5%9D%80&zhida_source=entity)**
|  |  |  |  |
| --- | --- | --- | --- |
| register address | PL or configuration address | Content | operation |
| 0000H | 40001 | Humidity | read-only |
| 0001H | 40002 | temperature | read-only |
## **6.2** **Example and explanation of communication Protocol**
**[MBAP message header](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=MBAP%E6%8A%A5%E6%96%87%E5%A4%B4&zhida_source=entity)Transaction processing identifier: 2 bytes;[Protocol identifier](https://zhida.zhihu.com/search?content_id=267525420&content_type=Article&match_order=1&q=%E5%8D%8F%E8%AE%AE%E6%A0%87%E8%AF%86%E7%AC%A6&zhida_source=entity): 2 bytes; Byte length: 2 bytes**
**Data transmission method: TCP transmission**
**Address: Current address of the device**
**Verification code: None**
**Attention: When temperature and humidity are read through TCP software, the data is enlarged by 10 times.**
Example: Using TCP debugging software to read the current temperature and humidity (sent in hexadecimal, received in hexadecimal):
Send command code:
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| MBAP message header | address | function code | starting address | Register length |
| 000000000006 | 01 | 03 | 00 00 | 00 02 |
Receive instruction code:
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| MBAP message header | address | function code | Return the number of valid bytes | Humidity | temperature |
| 000000000007 | 01 | 03 | 04 | 01F5 | 00FD |
Humidity: 01F5 (hexadecimal) → 501 (decimal)=50.1% RH
Temperature: 00FD (hexadecimal) → 253 (decimal)=25.3 ℃
**Example of JSON format data message:**
{"T":27.8,"H":67.1,"ID":"860344048491162"}
**Message parsing:**
{
"T": 32.1, //Temperature
"H": .64.8, //Humidity
ID ":" 860344048491162 "//Device ID
}
## **6.3** **Protocol Reception Test**
NetAssist, a network debugging assistant, can be used for receiving testing.
## **6.4** **Protocol Customization**
If you need to customize other communication Protocol, you can contact the business personnel for communication.
## **7** **Application Cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)