<https://zhuanlan.zhihu.com/p/2050592215282496061>
## 1 **Product Overview**
**[DAQ-SP-X4G](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=DAQ-SP-X4G&zhida_source=entity)It is a solar powered wireless dissolved oxygen pH collector launched byShanghai DAQ-IoTTechnology. It supports 4G wireless communication by default and can be customized with other communication options such as wifi, [LoRa](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)Wait.**
**This product is specifically designed for measuring dissolved oxygen in water and can be used in fields such as food, pharmaceuticals, experiments, aquaculture, and environmental monitoring. This Sensor uses[Fluorescence measurement method](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E8%8D%A7%E5%85%89%E6%B5%8B%E9%87%8F%E6%B3%95&zhida_source=entity)By using oxygen atoms to treat special materials[fluorescence quenching](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E8%8D%A7%E5%85%89%E6%B7%AC%E7%81%AD&zhida_source=entity)The principle is to measure dissolved oxygen in water. This measurement method is stable, reliable, has a long lifespan, is not affected by water quality, is not affected by ion interference, and usually does not require calibration. It is currently the best method for measuring dissolved oxygen.**
**The product is equipped with a rechargeable lithium battery, outdoor rainproof, and comes with a universal bracket for easy outdoor installation. Built in 4G IoT SIM card can be directly connected[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)You can directly view data information on your mobile WeChat or website. Suitable for various remote monitoring scenarios where outdoor power supply is inconvenient.**
## **2. Ordering specifications and selection**
## **3 Service Philosophy**
**Our company solemnly promises:**
**You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! ( =^\_^= )**
**This product only requires ordinary workers to connect and install it on site! No debugging required!**
**We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.**
**Free consultation service forIoTsolution!**
## **4 Product characteristic parameters**
### **4.1 Collection Characteristics**
**Collection type: Liquid**
**Dissolved oxygen measurement range: 0-20mg/L (ppm) 0-200% saturation**
**Dissolved oxygen precision: below 5ppm: ± 0.2ppm (0.2mg/L) above 5ppm: ± 0.3ppm (0.3mg/L)**
**Device acquisition frequency: 10 seconds/time**
**Temperature measurement range: 0-40 ℃**
**Temperature measurement accuracy: ± 0.1 ℃**
**PH measurement range: 4-11**
**PH value accuracy: 0.1**
### **4.2 Electrical Characteristics**
**Solar panel power: 4.2W Dissolved oxygen Sensor: 0.24W**
**Device power consumption:<=3W (default)**
**Battery capacity: 4Ah (expandable)**
### **4.3 Communication Characteristics**
**Wireless transmission mode: 4G/NB-[IOT](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=IOT&zhida_source=entity)/LoRa/WiFi**
**Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP/UDP/HTTP/SSL/ModBus RTU, Can customize other Protocol**
### **4.4 Structural characteristics**
**Overall dimensions of the host: 175 × 165 × 45mm**
**Protection level:[IP65](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=IP65&zhida_source=entity)**
### **4.5 Working environment**
**Temperature -20 ℃~60 ℃**
### **4.6 Installation precautions**
**[Waterproof connector](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E9%98%B2%E6%B0%B4%E8%BF%9E%E6%8E%A5%E5%99%A8&zhida_source=entity)Try to keep it above the water surface and avoid prolonged immersion in the water**
**The default measurement depth is about 35cm**
**Be sure to ensure that the sensitive membrane is clean, intact, and undamaged (if contaminated, gently wipe with a soft cloth and water)**
## **5 Data formats**
### **5.1 [data reporting](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)Explanation of Communication Protocol Analysis**
**Data supports multiple push methods such as UDP/TCP/MQTT/HTTP, and users need to provide cloud servers to receive data[public IP](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E5%85%AC%E7%BD%91IP&zhida_source=entity)(or domain name) address and port number.**
**JSON format[data packet](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8A%A5%E6%96%87&zhida_source=entity)Example:**
**{"T":27.8,"H":67.1,"ID":"860344048491162"}**
**Message parsing:**
**{**
**"T":32.1, //Temperature**
**H ": 4.6,//pH value**
**Dissolved Oxygen: 71%//Dissolved oxygen percentage**
**ID ":" 860344048491162 "//Device ID**
**}**
### **5.2 Protocol Customization**
**If you need to customize other communication Protocol, you can contact the business personnel for communication.**
## **6 Application Cases**
### **6.1 System Framework**
**Users can also specify that the cloud platform supports any private IoT cloud platform and[configuration software](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Provide data Protocol docking support for Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=277120881&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Mainstream cloud platforms such as Tencent Cloud**
**The product is connected to our designated industrial IoT platform by default when it leaves the factory. The platform interface is as follows**
**Example of PC browser interface**
**Example of WeChat Access Interface on Mobile**
## **7 Common Problems**
**Do not immerse theSensorconnector in water during installation**
**The online long-term measurement equipment needs to be soaked for at least 1 hour during the first use, and the measurement data will be more accurate only after the fluorescent film is fully hydrated.**
**Normally, the dissolved oxygen in tap water that has been aerated for more than 1 hour is about 100%**
**When manually cleaning, simply rinse gently with clean water unless necessary, and do not scratch the fluorescent film with your nails.**