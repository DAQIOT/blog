<https://zhuanlan.zhihu.com/p/2052698110443382126>
# 1 **Product Overview**
## **1.1 Functional Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/53/539aff9a368cb6cb.jpg)
**[IOT](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=1&q=IOT&zhida_source=entity) Gateway Gateway is an industrial Protocol conversion Data Acquisition Gateway launched by Shanghai DAQ-IoT Network Technology Co., Ltd. support[Modbus](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)Convert MQTT to JSON. Support MQTT connection to cloud servers, support interface configuration, independently collect data from mainstream brand industrial PLC/Modbus instruments/DLT645 smart meter instruments, which can be converted into JSON format data and uploaded to[cloud server](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=2&q=%E4%BA%91%E7%AB%AF%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity). It also supports as a regular transparent transmission[serial port server](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)And Modbus Gateway. Supports Ethernet interface/4G/WiFi interface. RS232/485/422 three types of serial ports.**
## **1.2 Protocol support**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a0/a0256d62370bcfa3.jpg)
**Note: The above are not all Protocol drivers. The new Protocol is constantly being developed and updated...**
**Latest Protocol reference link:**
**Data Acquisition IoT Data Acquisition Protocol Driver Table**
**[https://kdocs.cn/l/cddPp7qYeMXs](https://link.zhihu.com/?target=https%3A//kdocs.cn/l/cddPp7qYeMXs)**
# **2 Service Philosophy**
**Our company solemnly promises:**
**You are not only purchasing products, but also providing meticulous and thoughtful technical support services！！！( =^\_^= )**
**For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!**
**We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）**
**Free consultation service forIoTsolution!**
# **3 Core advantages of the product**
**u Easy installation, quick deployment, helping the IoT project to land quickly**
**u Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol**
**u Support mainstream cloud platforms such as Alibaba Cloud**
**u support Data is directly stored in the database**
# **4 Product characteristic parameters**
**Electrical characteristics:**
**Power supply mode: wide voltage of 9~24V (positive inside and negative outside, standard power socket; two-wire terminal mode)**
**Working power consumption: less than 5W**
**Communication Protocol:**
**MQTT/TCP/UDP/HTTP/ModBus RTU, Can customize other Protocol**
**Structural characteristics:**
**Dimensions: Length x Width x Height=109 x 87 x 45 mm**
**Work environment:**
**Temperature: -40~85 ℃**
# **5 Data reporting communication Protocol**
## **5.1 Protocol Explanation**
**Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide server IP addresses and port numbers when receiving data.**
**Example of JSON format data message, determine the message format based on the specific device being collected:**
**{"ID":"866714044842879","XXX":3456.71}**
**Message parsing:**
**{**
**"XXX": 3456.71, //Collected physical quantities**
**ID ":" 860344048491162 "//Device ID**
**}**
## **5.2 Protocol Reception Test**
**Network debugging assistant can be used[NetAssist](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=1&q=NetAssist&zhida_source=entity)Conduct reception testing.**
## **5.3 Protocol Customization**
**If you need to customize other communication Protocol, you can contact the business personnel for communication.**
# **6 Quick Use Tutorial**
**In order to facilitate customers to quickly get started after obtaining Gateway, the following will introduce the quick usage method of IOT getway industrial Protocol conversion Data Acquisition Gateway.**
## **6.1 Preparatory work**
**1. A 9V-36V DC power supply, with the positive and negative wires connected to the Gateway 24+and 24- interfaces respectively.**
**2. One Ethernet cable, with one end plugged into Gateway LAN1 or LAN2, and the other end connected to a computer.**
**3. If you need to use the 4G function, prepare a 4G data card and place it in the card slot at the top of Gateway (if you don't use the 4G function, you don't need to put the 4G card).**
**4. Install the accessory antenna onto Gateway.**
## **6.2 Gateway Power on**
**After completing the preparation work, power on Gateway and the Gateway Run light will start flashing after about 15 seconds. Wait for about 10 seconds before proceeding to the next step.**
****6.3**Gateway Initialization**
**1. The LAN1 or LAN2 port ofGatewayis connected to the computer through a network cable. Open the computer's browser (browser requirements), enter 192.168.100.1 in the browser address bar, and enter the Gateway management interface.**
**The first time you enter the web management interface, there will be an initialization process. Firstly, select the language, which defaults to 'automatic' here.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b1/b15659491bb71c07.jpg)
**3. Next, configure the user password. Please note that only the password needs to be configured, the username cannot be changed and is fixed as admin**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d0/d0383c9a14fef62a.jpg)
**After completing the input, click submit to complete the initialization settings for Gateway. Attention here: Remember your password. If you forget your password, Gateway can only be reset, and all configurations will be lost at that time.**
## **6.4 Enter the configuration interface**
**All functions ofGatewaycan be configured on the management interface. Firstly, use the password you just set to log in.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1c/1c7ea28eaaeefb4a.jpg)
**Enter[Gateway](https://zhida.zhihu.com/search?content_id=277473674&content_type=Article&match_order=19&q=%E7%BD%91%E5%85%B3&zhida_source=entity)Management interface:**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1c/1cecd67d69a457d2.jpg)
**Gateway Configuration interface**
## **6.5 Data Acquisition**
**Enter the Gateway management interface, click on the left menu bar Services - Sub Devices, and add sub devices. Add according to your own device model. Click the sub device point table button to add a point table.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/56/56f9c5153123343b.jpg)