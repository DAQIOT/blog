<https://zhuanlan.zhihu.com/p/678372149>
![图片](https://picx.zhimg.com/v2-4306559d259cec0d67c631557784c464_1440w.jpg)![图片](https://picx.zhimg.com/v2-91c903aaf4bb6da249c69ec6e8b02dc7_1440w.jpg)
[DAQ-GP-TLL4G](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=DAQ-GP-TLL4G&zhida_source=entity)The wireless liquid level Sensor terminal is a wireless liquid level measurement product launched by Shanghai DAQ-IoT Network Technology Co., Ltd. The principle is to use a Wheatstone bridge on a diffusion silicon wafer, and apply pressure to the measured medium (gas or liquid) to change the resistance value of the bridge wall (piezoresistive effect), generating a differential voltage signal. This signal is then converted into a standard analog signal or digital signal corresponding to the range by a dedicated amplifier, and can be further converted into the pressure corresponding to the liquid level of the measured liquid. Due to the proportional relationship between different liquid level depths and liquid pressure, this proportional relationship can be used to determine the water level of the liquid being measured. This product has strong anti-interference, overload and impact resistance, low temperature drift, high stability, and high measurement accuracy, making it an ideal liquid level measuring instrument in the field of industrial automation.
Sensor The terminal supports 4G/WiFi by default/[LoRa](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)Waiting for communication methods, supporting[MQTT](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)、 HTTP and other communication methods can overcome wireless communication obstruction caused by special on-site environments, greatly simplifying on-site deployment time and reducing construction costs.
model
Feature Description
DAQ-GP-TLL4G
4G communication, 12~36V DC power supply
DAQ-GP-TLLWiFi
DAQ-GP-TLLLoRa
SDAQ-GP-TLLNB
WiFi transmission method
LoRa transmission method
NB transmission method (customized, battery powered)
2 Service Philosophy
Our company solemnly promises:
You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! ( =^\_^= )
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
3 Product Features
3.1 Temperature Collection Characteristics
Collection type: liquid water level
Range: 0~50 m, other ranges can be customized
Accuracy: ± 0.5
Collection frequency: 1 second to 24 hours, supports remote configuration
3.2 Electrical Characteristics
Power supply mode: battery power or 12-36V DC
3.3 Communication Characteristics
Wireless transmission method: 4G/[NB-IOT](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=NB-IOT&zhida_source=entity)/LoRa/WiFi
Communication Protocol: MQTT/TCP/UDP/HTTP/SSL/ModBus RTU, customizable with other Protocol
Data forwarding: Any public network server
Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.
[heartbeat packet](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packets, which can be set as signal strength.
Registration Package: Supports custom registration packages, which can be set as[IMEI](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=IMEI&zhida_source=entity)The code.
Positioning: Support[LBS base station positioning](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=LBS%E5%9F%BA%E7%AB%99%E5%AE%9A%E4%BD%8D&zhida_source=entity)Convenient for querying device location.
3.4 Structural Characteristics
Material: PC plastic (shell)
Main protection level:[IP65](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=IP65&zhida_source=entity)，
Main dimensions: 200mm × 94mm × 60mm
Main installation method: wall mounted or screw fastened
Probe installation method: immersion type
3.5 Working environment
Environmental temperature: -20 ° C to 85 ° C, humidity: 0 to 95% (no condensation, no condensation)
4 Core advantages of the product
Easy installation, fast deployment, and assistance in the rapid implementation of theIoTproject
V probe is waterproof, dustproof, and anti clogging
V supports custom registration and heartbeat packages, making it easy for the platform to distinguish devices
V supports any private IoT cloud platform and[configuration software](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Provide data Protocol docking
V supports Alibaba Cloud and Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)、OneNet、[Tencent Cloud](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E8%85%BE%E8%AE%AF%E4%BA%91&zhida_source=entity)Waiting for mainstream cloud platforms
V supports remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade, greatly reducing personnel costs for on-site construction and maintenance
5 Data Reporting Communication Protocol
5.1 Protocol Analysis Explanation
Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide the public IP (or domain name) address and port number of the cloud server when receiving data.
Example of JSON format data message:
{"depth":122,"ID":"860344048491162"}
Message parsing:
{
Depth ": 122//Liquid level depth value, unit: cm
ID ":" 860344048491162 "//Device ID
}
5.2 Protocol Customization
If you need to customize other communication Protocol, you can contact the business personnel for communication.
6 Platform docking
6.1 Default Platform
The product is connected to our designated industrial IoT platform by default when it leaves the factory. The platform interface is as follows:
Example of PC browser interface
Example of WeChat Access Interface on Mobile
6.2 User specified platform
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating products and adding devices, users need to provide a[triple](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E4%B8%89%E5%85%83%E7%BB%84&zhida_source=entity): {ProductKey, DeviceName, DeviceSecret} and the MQTT topic to be published.
For example, the values of a triplet are:
ProductKey = b0FMK1Ga5cp
DeviceName = 862991419835241
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q
7 Precautions
This product comes with a default built-in feature upon leaving the factory[IoT SIM card](https://zhida.zhihu.com/search?content_id=238879637&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91SIM%E5%8D%A1&zhida_source=entity)The traffic fee is about 20 yuan per year, including free technical support and maintenance fees. If you need to use your own SIM card, please inform us in advance