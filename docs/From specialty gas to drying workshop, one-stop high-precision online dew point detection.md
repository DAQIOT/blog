<https://zhuanlan.zhihu.com/p/2050942502115481025>
# 1 **Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/7770be0068a6df3d.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/65c604bc76d87ef2.jpg)
**SC-GP-DP4G Wireless Dew Point Online Monitor[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)Introduce an industrial grade compact, portable online dew point transmitter that provides fast, stable, and repeatable temperature measurement.**
**Application area: It is suitable for[semiconductor industry](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A&zhida_source=entity)And various industrial applications, such as pure gas, dryers, glove boxes, drying rooms, additive production, compressed air, and other applications that require high-precision humidity control.**
# **2 Ordering specifications and selection**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/82/8203244256b535b6.jpg)
# **3 service idea**
**Our company solemnly promises:**
**You are not only purchasing products, but also providing meticulous and thoughtful technical support services！！！( =^\_^= )**
**This product only requires ordinary workers to connect and install it on site! No debugging required!**
**We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.**
**As an expert in industrial Data Acquisition, Shucai IoT provides free IoT solution consulting services!**
# **4 Product characteristic parameters**
## **4.1 Collection characteristics**
**Dew point range: -60 ° C~60 ° C (adjustable, subject to environmental impact)**
**Measurement accuracy: ± 2 ° C (in air or N2)**
## **4.2 Electrical Characteristics**
**Working power supply: DC 12V~30V**
**Power consumption: less than 5W**
## **4.3 communication characteristic**
**Wireless transmission method: 4G/[LoRa](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)/WiFi/Ethernet cable**
**Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/, Can customize other Protocol**
**Data forwarding: Any public network server**
**Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.**
**[heartbeat packet](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packets, which can be set as signal strength.**
**Registration Package: Supports custom registration packages, which can be set as[IMEI](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=IMEI&zhida_source=entity)The code.**
## **4.4 work environment**
**Probe operating temperature: -40 ° C~80 ° C**
# **5 Core advantages of the product**
**u Easy installation, quick deployment, helping the IoT project to land quickly**
**u Support custom registration and heartbeat packages to facilitate platform differentiation of devices.**
**u Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol**
**u Support Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Tencent Cloud Mainstream Cloud Platform**
**u Support external multiple channels Sensor**
**u Non invasive collection that does not affect the normal operation of the equipment**
**u Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance**
# **6 Typical application cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e0/e0a2ac8dcb66eab5.jpg)
# **7 [data reporting](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)Communication Protocol**
## **7.1 Protocol Explanation**
**Multiple push methods such as UDP/TCP/MQTT/HTTP are required for users to receive data[cloud server](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E4%BA%91%E7%AB%AF%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Public IP address and port number.**
**Example of JSON format data message:**
**{"IMEI":860344048491162,"Temperture":20,"Humidity":"17.54","DP":"12","ICCID":"1119205006447538"}**
**Message parsing:**
**{**
**Temperature ":" 20.2 "//Temperature**
**Humidity ":" 17.54 "//Humidity**
**DP ":" 12 "//Dew point**
**ID ":" 860344048491162 "//Device ID**
**}**
**Protocol Reception Test**
**NetAssist, a network debugging assistant, can be used for receiving testing.**
## **7.2 Protocol Customization**
**If you need to customize other communication Protocol, you can contact the business personnel for communication.**
# **8 platform integration**
## **8.1 Default platform**
**The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/501918587708e25d.jpg)
**Computer browser interface**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7b/7b9b56831d137cd8.jpg)
**Mobile WeChat Access Interface**
## **8.2 User specified platform**
**Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating products and adding devices, users need to provide a[triple](https://zhida.zhihu.com/search?content_id=277197522&content_type=Article&match_order=1&q=%E4%B8%89%E5%85%83%E7%BB%84&zhida_source=entity): {ProduRPMKey, DeviceName, DeviceSecret} and the MQTT topic to be published.**
**For example, the values of a triplet are:**
**ProduRPMKey = b0FMK1Ga5cp**
**DeviceName = 862991419835241**
**DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q**
**Taking OneNet platform integration as an example, after creating products and adding devices on China Mobile's OneNet platform, users need to provide product IDs and device registration codes.**
**For example:**
**ID：332590**
**Registration code: DGRUa7Vr9KYGunwJ**
# **9 Installation precautions**
**1) The product comes with a built-in SIM card, and the annual data usage fee is approximately 10-20 yuan based on the reported data frequency. Users can also use their own SIM card, which needs to be confirmed in advance.**