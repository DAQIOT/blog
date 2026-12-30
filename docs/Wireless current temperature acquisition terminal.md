<https://zhuanlan.zhihu.com/p/10904425056>
# 1 **Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7f/7fa29621afa5e798.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bf8a3990484ef8c1.jpg)
[SC-GP-CT4G](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=SC-GP-CT4G&zhida_source=entity)Wireless current temperature acquisition Sensor terminal equipped with low power consumption and high sensitivity[Open type transformer](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E5%BC%80%E5%8F%A3%E5%BC%8F%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity), through[Principle of Electromagnetic Induction](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E7%94%B5%E7%A3%81%E6%84%9F%E5%BA%94%E5%8E%9F%E7%90%86&zhida_source=entity)Converting the high current on the primary side to the low current on the secondary side for current monitoring can sensitively detect the magnitude of the line current and report data wirelessly to the designated platform server at regular intervals.
Sensor Terminal supports the use of[4G/NB-IOT/LoRa/WiFi](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=4G%2FNB-IOT%2FLoRa%2FWiFi&zhida_source=entity)Communication method (external power supply and battery power supply default to 4G communication, customizable communication method (NB IoT/LoRa/WiFi)), overcomes wireless communication obstruction caused by special on-site environment, greatly simplifies on-site deployment time and reduces construction costs. This terminal can support up to 8 current acquisition channels, with a wide range of shapes and a wide measurement current range, using high-quality magnetic core materials, a switchable structure, and easy installation. It is used for current monitoring and acquisition in scenarios such as AC motors, lighting equipment, air compressors, heating, ventilation, and air conditioning devices, building self-control systems, industrial urban networks, and rural network renovation projects.
**model Feature Description**
DAQ-GP-CT4G
4G communication, conventional 12v DC power supply, suitable for high acquisition frequency and convenient external power supply occasions
DAQ-LP-CT4G
4G communication, powered by 3.6V lithium battery, suitable for situations with low acquisition frequency and difficulty in external power supply
DAQ-LP-CTLoRa
LoRa communication, powered by a 3.6V lithium battery, with low power consumption, provides battery devices with a longer lifespan.
# 2 **Service Philosophy**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
# 3 **Product Features**
## 3.1 **electric current Collection characteristics**
Acquisition type: DC/AC optional
Current range: 0~1000A optional
Maximum input: 100% (continuous)/150% (1 minute)
Current accuracy level: ± 2%
Number of channels: Supports 1-8 current or temperature acquisition channels simultaneously
Collection frequency: 1 second to 24 hours, supports remote configuration
## 3.2 **temperature Collection characteristics （ optional item ）**
Collection type: Electrical contact point temperature
Temperature range: -20 ℃ to+125 ℃
Temperature accuracy level: ± 1%
Collection frequency: 1 second to 24 hours, supports remote configuration
## 3.3 **Electrical Characteristics**
Power supply method: Battery powered or 12V DC/220V AC
Insulation impedance:>100M Ω (primary/secondary)
Power consumption: DAQ-GP-CT4G (external power supply) Power consumption:<5w
DAQ-LP-CT4G (battery powered) power consumption:<0.1W standby current:<3uA
DAQ-LP CTLoRa (battery powered) power consumption:<0.1W, standby current:<3uA
## 3.4 **communication characteristic**
Wireless transmission method: 4G/NB IOT/LoRa/WiFi
Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/ModBus RTU, Can customize other Protocol
Data forwarding: Any public network server
Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.
[heartbeat packet](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packets, which can be set as signal strength.
Registration Package: Supports custom registration packages that can be set as IMEI codes.
Positioning: Supports LBS base station positioning, making it convenient to query device location.
## 3.5 **structural characteristics**
Antenna type: suction cup or rubber stick external antenna (optional internal antenna)
Material: PC plastic (shell)
Main protection level: IP65
Main dimensions: 200mm × 94mm × 60mm
Transformer probe structure: open type
Main installation method: wall mounted or screw fastened
Installation method of transformer probe: suspended installation
Installation method of temperature probe: cable tie binding installation
## 3.6 **work environment**
Environmental temperature -25 ° C to 75 ° C, humidity 0 to 95% (non condensing)
# 4 **Core advantages of the product**
v **Easy installation, quick deployment, helping the IoT project to land quickly**
v **Support live and non-destructive installation, user equipment does not need to be powered off or shut down during installation**
v **Support custom registration and heartbeat packages to facilitate platform differentiation of devices**
v **Support any private IoT cloud platform and configuration software, providing data Protocol docking**
v **Support Alibaba Cloud and Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)、 OneNet、 Mainstream cloud platforms such as Tencent Cloud**
v **Support external multiple channels Sensor**
v **Non invasive measurement that does not affect the normal operation of the equipment**
v **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance**
# 5 **Data reporting communication Protocol**
## 5.1 **Protocol Explanation**
Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide the public IP (or domain name) address and port number of the cloud server when receiving data.
**Example of JSON format data message:**
{"Ia":56.7,"Ib":55.8,"Ic":49.3,"Ic":1.2,"deviceID":"860344048491162"}
**Message parsing:**
{
"Ia": 56.7, //The first current value
"Ib": 55.8, //Second current value (optional)
"Ic": 49.3, //4th current value (optional)
"Id": 1.2, //4th current value (optional)
Device ID ":" 860344048491162 "//Device ID
}
## 5.2 **Protocol Customization**
If you need to customize other communication Protocol, you can contact the business personnel for communication. This product offers free customized communication Protocol for orders over 1000 yuan.
# 6 **platform integration**
## 6.1 **Default platform**
The default connection of the product at the factory is designated by our company[Industrial IoT platform](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/87/87a46a23404e4d8f.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d5/d545852f766e2166.jpg)
Mobile WeChat Access Interface
## 6.2 **User specified platform**
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating products and adding devices, users need to provide a[triple](https://zhida.zhihu.com/search?content_id=251203752&content_type=Article&match_order=1&q=%E4%B8%89%E5%85%83%E7%BB%84&zhida_source=entity): {ProductKey, DeviceName, DeviceSecret} and the MQTT topic to be published.
For example, the values of a triplet are:
ProductKey = b0FMK1Ga5cp
DeviceName = 862991419835241
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q
# 7 **Application Cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cd/cd9ac0b3f27a0c82.jpg)
Monitoring of equipment operating status duration and utilization rate
# 8 **Precautions**
(1) The transformer probe provided with the product does not have waterproof function. If used outdoors, waterproof treatment is required.
(2) This product comes with a default built-in IoT SIM card at the factory, which is free for the first year. Starting from the following year, the data fee is approximately 20 yuan per year, including free technical support fees. If you need to use your own SIM card, please inform us in advance.