<https://zhuanlan.zhihu.com/p/2050893879046623528>
# 1 **Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/95/9533880bc461132b.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/65c604bc76d87ef2.jpg)
**[DAQ-GP-AMmodbus](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=DAQ-GP-AMmodbus&zhida_source=entity)Is the conversion of air compressor Protocol to Gateway[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)A product launched for the conversion and reverse control ofData AcquisitionandProtocolfor air compressors[Gateway device](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E7%BD%91%E5%85%B3%E8%AE%BE%E5%A4%87&zhida_source=entity)Can be used for mainstream air compressor equipment such asRemote Monitoring. Realize the rapid integration of air compressor data into third-party systems such as PLC or DCS.**
**Through this Gateway, the operating status and parameters of the air compressor can be monitored, and the start, stop, loading, and unloading of the air compressor can also be controlled through serial communication. This Gateway can connect 5 devices simultaneously without additional configuration[Atlas](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF&zhida_source=entity)/Ingersoll Rand and other air compressors form an air compressor group control network.[host computer](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)Software or PLC can be used through RS485 interface [Modbus RTU](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity) Protocol， You can connect with the network Real-time.**
# **2 Ordering specifications and selection**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4e4965985cb152b2.jpg)
# **3 Service Philosophy**
**Our company solemnly promises:**
**You are not only purchasing products, but also providing meticulous and thoughtful technical support services！！！( =^\_^= )**
**This product only requires ordinary workers to connect and install it on site! No debugging required!**
**We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.**
**As an expert in industrial Data Acquisition, Shucai IoT provides free IoT solution consulting services!**
# **4 Product characteristic parameters**
**Model: DAQ-GP AMmodbus**
**Function: Atlas, etc[screw air compressor](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E8%9E%BA%E6%9D%86%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Communication Gateway, the upper computer or PLC can monitor the air compressor through Modbus communication.**
**Interface: MKLAN -1-to-many connection with the air compressor controller;**
**A and B - Modbus (485)**
**Attachment: Power adapter, air compressor communication connector**
## **4.1 Electrical Characteristics**
**Working power supply: 220V AC, 60mA**
## **4.2 install Explanation**
**The air compressor panel is as follows:**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bc/bc1a548585738691.jpg)
**The AC air compressor forms a "hand-in-hand" network, which is ultimately connected to the MKLAN interface of DAQ-GP AMmodbus, and the upper computer or PLC is connected through the Modbus interface.**
**Connect the DB9 plug to the controller's LAN plug; The upper computer is connected to the "AB" terminal through a Modbus (485) cable;**
**Set the addresses on the controller panel to 1~10, and the corresponding Modbus slave addresses are 1~10;**
**When accessing the upper computer, collect data according to Modbus slave addresses 1-10, and use the table in Part 3 for the address table. Support one to many handle bus connection.**
## **4.3 communication characteristic**
**Default transmission method: RS485, Modbus RTU**
**Wireless transmission method: 4G/[LoRa](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)/WiFi/Ethernet cable**
**Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/, Can customize other Protocol**
**Data forwarding: Any public network server**
## **4.4 structural characteristics**
**Size specification: 122 \* 84 \* 24 (mm)**
## **4.5 work environment**
**Temperature -30 ° C to 75 ° C, humidity 0 to 95%**
# **5Typical application cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4e996262b87bf201.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/53/533f949f3dbbd100.jpg)
# **6 [data reporting](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)Communication Protocol**
## **6.1 Protocol Explanation**
**Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide the public IP address and port number of the cloud server when receiving data.**
**Example of JSON format data message:**
**{"[IMEI](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=IMEI&zhida_source=entity)":860344048491162,"RotateSpeed":254,"ICCID":"1119205006447538"}**
**Message parsing:**
**{**
**Pressure: 2000//Exhaust pressure MPa**
**ID ":" 860344048491162 "//Device ID**
**}**
**Protocol Reception Test**
**Network debugging assistant can be used[NetAssist](https://zhida.zhihu.com/search?content_id=277181601&content_type=Article&match_order=1&q=NetAssist&zhida_source=entity)Conduct reception testing.**
## **6.2 Protocol Customization**
**If you need to customize other communication Protocol, you can contact the business personnel for communication.**
# **7 platform integration**
## **7.1 Default platform**
**The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/501918587708e25d.jpg)
**Computer browser interface**