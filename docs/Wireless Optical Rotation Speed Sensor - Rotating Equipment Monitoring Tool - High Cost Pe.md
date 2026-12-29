<https://zhuanlan.zhihu.com/p/2121233639560188439>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b8/b8400ff089c8b93b.jpg)
Product Overview  
SC-GP-[RPM](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=RPM&zhida_source=entity)4G/[LoRaWAN](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=LoRaWAN&zhida_source=entity)The wireless speed monitoring device is a product based on infrared optics launched byShanghai DAQ-IoTTechnology Co., Ltd/[Hall element](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E9%9C%8D%E5%B0%94%E5%85%83%E4%BB%B6&zhida_source=entity)The principle of inductive magnetic conductor is realized through the processing of internal precision circuits[Speed measurement](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E8%BD%AC%E9%80%9F%E6%B5%8B%E9%87%8F&zhida_source=entity)The instrument. Can be used to detect the rotational speed of various types of rotating machinery.  
Application areas: SC-GP-RPM4G/LoRaWAN wireless speed detector can be widely used for measuring the speed and gear speed of large rotating machinery (such as steam turbines, compressors, motors, fans, pumps) in the power, metallurgy, petrochemical, and paper industries. At the same time, it is widely used in the fields of workpiece processing speed monitoring, steel pipe coating speed monitoring, and gear speed measurement.  
Ordering specifications and selection  
**model**  
**Feature Description**  
DAQ-GP-RPM4G/LoRaWAN  
4G transmission, conventional 12v DC power supply, suitable for situations with convenient power supply and high acquisition frequency  
DAQ-LP-RPM4G/LoRaWAN  
4G transmission, powered by a 3.6V battery, with a range of 1-2 years depending on the acquisition frequency, suitable for situations with low acquisition frequency and inconvenient power supply.  
DAQ-GP-RPMLoRaWAN  
Lora transmission, 12V DC power supply  
……..  
Customization (transmission methods such as RS485, wifi, Ethernet interface, etc.)  
service idea  
**Our company solemnly promises:**  
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**  
This product only requires ordinary workers to connect and install it on site! No debugging required!  
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated location[cloud platform](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)。  
As an expert in industrial Data Acquisition, Shucai IoT provides free IoT solution consulting services!  
Product characteristic parameters  
Collection characteristics  
Measurement range:  
0~15000 revolutions per minute (60 per lap)[measurement point](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E6%B5%8B%E7%82%B9&zhida_source=entity)）  
0~30000 revolutions per minute (30 measuring points per circle)  
0~9000000 revolutions per minute (1 measuring point per lap)  
Measurement accuracy: 0.5%  
Tested material: iron, magnet (other metal materials need to be specified)  
Electrical Characteristics  
Working power supply: DC 12V  
Power consumption: less than 5W  
Installation features  
Installation gap: recommended 0.5~3mm  
Installation Diagram
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/07/0792725dfcd91418.jpg)
Communication characteristics  
Wireless transmission method: 4G/LoRa/WiFi/Ethernet cable  
Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/, Can customize other Protocol  
Data forwarding: Any public network server  
Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.  
[heartbeat packet](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packets, which can be set as signal strength.  
Registration Package: Supports custom registration packages that can be set as IMEI codes.  
structural characteristics  
Probe size:[M16](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=M16&zhida_source=entity)\*1\*80mm  
Working environment
* Temperature -30 ° C~75 ° C, humidity 0~95%
Core advantages of the product
* **Easy installation, quick deployment, helping the IoT project to land quickly**
* **Support custom registration and heartbeat packages to facilitate platform differentiation of devices.**
* **Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol**
* **Support Alibaba Cloud and Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)、 OneNet、 Tencent Cloud Mainstream Cloud Platform**
* **Support external multiple channels Sensor**
* **Non invasive collection that does not affect the normal operation of the equipment**
* **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance**
Typical application cases
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee77af913164bb0e.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/05/05ceb004ae91d693.jpg)
Data reporting communication Protocol  
Protocol Explanation  
Multiple push methods such as UDP/TCP/MQTT/HTTP are required for users to receive data[cloud server](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E4%BA%91%E7%AB%AF%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Public IP address and port number.  
**Example of JSON format data message:**  
{"IMEI":860344048491162,"RotateSpeed":254,"ICCID":"1119205006447538"}  
**Message parsing:**  
{  
RotationSpeed ": 2000//RPM  
ID ":" 860344048491162 "//Device ID  
}  
Protocol Reception Test  
NetAssist, a network debugging assistant, can be used for receiving testing.  
Protocol Customization  
If you need to customize other communication Protocol, you can contact the business personnel for communication.  
platform integration  
Default platform  
The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9e/9efa7061cd26e5dd.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/81/81fd40b776495cb5.jpg)
Mobile WeChat Access Interface  
User specified platform  
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=290425683&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating the product and adding the device, the user needs to provide a triplet: {ProduRPMKey, DeviceName, DeviceSecret} and the MQTT topic to be published.  
For example, the values of a triplet are:  
ProduRPMKey = b0FMK1Ga5cp  
DeviceName = 862991419835241  
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q  
Taking OneNet platform integration as an example, after creating products and adding devices on China Mobile's OneNet platform, users need to provide product IDs and device registration codes.  
For example:  
ID：332590  
Registration code: DGRUa7Vr9KYGunwJ  
Installation precautions
1. The product comes with a built-in SIM card, and the annual data usage fee is approximately 10-20 yuan based on the reported data frequency. Users can also use their own SIM card, which needs to be confirmed in advance.