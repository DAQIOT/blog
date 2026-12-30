<https://zhuanlan.zhihu.com/p/2073015718183023156>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
|  |
| --- |
As a professional provider ofIoT,Data Acquisition, andsolution,[Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Expert (professional account), Shanghai DAQ-IoT Technology Editor daq iot, would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data acquisition solutions and an expert in industrial data [acquisition](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor from Shanghai DAQ-IoT Technology Co., Ltd. introduces the following content here and sincerely welcomes everyone to discuss and exchange ideas.
**Main Title:**Case Study of Equipment Renovation for the Whole Process of Xinjiang Spinning Mill Data Acquisition\_[PLC](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=PLC&zhida_source=entity)/Eliminate all boards/old equipment in one go
**Subtitle:**Textile workshop equipment networking\_[MES](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=MES&zhida_source=entity)System Docking - Industrial IoT Gateway Helps Upgrade the Intelligence of Northwest Cotton Spinning Industry
1. **Project Background: The Digital Wave of Xinjiang Cotton Spinning under the Policy Wind**  
   When it comes to Xinjiang, your first reaction may be cotton, Hotan Jade, Dapanji - but today we are talking about a "silent revolution" that Xinjiang's cotton textile industry is experiencing.  
   In recent years, with the continuous increase in policy and financial support from the government forSmart Manufacturing, the Xinjiang region has[Digital workshop](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=%E6%95%B0%E5%AD%97%E5%8C%96%E8%BD%A6%E9%97%B4&zhida_source=entity)The construction is in full swing. Cotton textile enterprises are eagerly preparing to improve production efficiency, stabilize product quality, optimize user experience through technological means, and ultimately achieve a magnificent transformation from "traditional manufacturing" to "Smart Manufacturing", firmly establishing a foothold in the fierce market competition.  
   However, ideals are full, reality is tough - many textile factories eagerly bought MES and put it on the big screen, looking down: the equipment in the workshop is still "fighting on its own", and the data cannot come out at all. This is the starting point of the project we are going to talk about today.
2. **Project requirements and on-site research: Only by understanding the situation can we prescribe the right medicine**
2.1 **Customer core demands**
When this spinning enterprise located in Xinjiang found Shanghai DAQ-IoT Web Technology, their requirements were very clear:
* **Full parameter acquisition:**Collect all the process parameters, operating status, and output information of the equipment, without missing any of them
* **Real-time Chemical analysis:**Data cannot be slept in on the device, it needs to be collected and analyzed byReal-time
* **MES deep integration:**Seamlessly integrate with the existing MES system of the enterprise to jointly create an intelligent and digital workshop
* **Cost reduction and efficiency improvement:**Improve production efficiency, reduce operating costs, and achieve efficient, intelligent, and customized production modes
2.2 **Workshop Status Survey: A Typical 'Equipment Island' Disaster Zone**
The engineer team of the editor came in and looked at it. Wow, this scene is too typical in the textile industry:
* The equipment brands are diverse, the time span is large, and the communication Protocol is varied. Information is not interconnected, forming a series of "data chimneys"
* Real-time relies entirely on manual on-site operations and data copying, resulting in serious waste of human resources. The management wants to see the production volume of Real-time? Sorry, we'll talk about it after the class monitor finishes running a lap
* Production efficiency is low, and fault detection relies solely on the experience of experienced craftsmen who listen to sound and touch temperature, lacking data support
The equipment list that needs to be connected to Data Acquisition covers the entire spinning process:
| Process steps | Device type |
| --- | --- |
| Opening and cleaning | Cotton Catcher |
| Qinghua | Cross fiber machine |
| comb, sort out, organize, arrange, streamline | carding machine |
| drawing | Head and |
| roving | roving frame |
| fine yarn | [spinning frame](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=%E7%BB%86%E7%BA%B1%E6%9C%BA&zhida_source=entity)(1568 spindles/129 spindles/503 spindles multi model mixed line) |
From cotton picking to fine yarn, the entire production line never falls off - this is what we call the 'whole process Data Acquisition'.
3. **Data acquisition architecture design: a four layer architecture that allows data to flow freely**
Faced with such a "World Equipment Expo", the solution designer ofShanghai DAQ-IoTNetwork Technology demonstrated their expertise. The overall architecture adopts the industry's mature three-layer progressive model of "edge collection+cloud forwarding+MES consumption":
| Summary of Core Architecture: Through the intelligence ofGatewayand[serial port server](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Collect data from four completely different types of devices, namely PLC, PC, board, and old equipment, to the edge server, and then pass it through[MQTTProtocol](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=MQTT%E5%8D%8F%E8%AE%AE&zhida_source=entity)Forward to the cloud platform, MES system pulls data from the cloud for analysis and processing, and finally displays it intuitively on the workshop screen. |
| --- |
To break it down, the entire data link is divided into four key links:
1. **Perception access layer:**Intelligent Gateway+serial server+wireless bridge+speed Sensor, each performing their own duties, "compiling" all device data from different interfaces and Protocol
2. **Edge Computing layer:**The edge server is responsible for data aggregation,Protocolparsing, and local caching. Even if the network is down, there is no need to worry. The data is stored locally and automatically replenished after recovery
3. **Cloud transport layer:**Adopting MQTT lightweight IoT Protocol, low bandwidth, high reliability, suitable for complex network environments in textile workshops
4. **Application Display Layer:**After the MES system retrieves data, in-depth analysis is conducted, and the workshop screen Real-time displays key indicators such as output, efficiency, and equipment status
What is the biggest benefit of this architecture?**Do not select equipment, do not modify the original system, and do not stop construction**——These three points are essential for a running textile factory.
4. **On site Implementation Record: Four Types of Equipment, Four Ways of Playing**
The most difficult part of Data Acquisition in the textile workshop is not writing code, but on-site construction - the situation of each equipment is different, and "one equipment, one strategy" is necessary. Below, we will break down the specific access methods for four types of devices.
4.1 **Category 1: PLC equipment - Mitsubishi, Delta, and Hexin, one by one breaking through**
PLC is the "brain" of textile equipment and also the most data rich place. But the reality is that many PLC serial ports have been compromised[HMI](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=HMI&zhida_source=entity)The human-machine interface is occupied. Can't we unplug the HMI just to collect data?
Engineers from Shanghai Data Collection have clever tricks——**Specially designed serial port monitoring cable**The magic of this wire lies in its ability to "listen" to the conversation between HMI and PLC without affecting their original communication, and copy out the data. It's like connecting a recording device in parallel on a telephone line, where both parties have no sensation but the data has already been obtained.
Specifically for different brands of PLCs:
| PLC brand | Access equipment | Implementation |
| --- | --- | --- |
| Mitsubishi PLC | Data Acquisition IoT Intelligence Gateway | Serial port occupied by HMI → Special serial port monitoring cable connected in parallel → WiFi connected to workshop network → Data Acquisition completed |
| [Delta PLC](https://zhida.zhihu.com/search?content_id=281608072&content_type=Article&match_order=1&q=%E5%8F%B0%E8%BE%BEPLC&zhida_source=entity)(White version) | Data Acquisition IoT Intelligence Gateway | Serial port occupied by HMI → Special serial port monitoring cable connected in parallel → WiFi connected to workshop network → Data Acquisition completed |
| Delta PLC (black version) | Data Acquisition IoT Intelligence Gateway | Free serial port → Direct serial port → WiFi connection to workshop network → Data Acquisition completed |
| Hexin PLC | Data acquisition IoT serial port server | Serial port occupied by HMI → Special serial port monitoring cable connected in parallel → WiFi connected to workshop network → Data Acquisition completed |
See that? Both are PLCs, some use intelligent Gateway, while others use serial servers; Some use monitoring lines, while others connect directly to idle ports.**There is no universal solution, only targeted medicine**——This is a true portrayal of industry Data Acquisition.
4.2 **Category 2: PC devices - "Ethernet direct connection" solution for cross fiber machines**
The foreign fiber machine is quite special, its control system is an industrial PC, and all data is stored in the computer. The simplest, roughest, and most stable way for this type of device is——**Directly connected to the internet port**。
Implementation method: Retrieve data from the network port of the heterogeneous PC through a wireless bridge, and then connect to the workshop production network via WiFi. No need to install any software, no need to change any configuration, just plug in the internet cable and run cleanly.
4.3 **Category 3: Board equipment - the "listening and data retrieval" tactic of the roving machine**
The control core of the roving equipment is a self-developed board with a built-in serial port, but it is also occupied by the HMI. What should I do? Old way, go to the monitoring line!
The data acquisition IoT serial server is connected in parallel with the roving board through a specially designed serial monitoring cable to obtain data without affecting the original HMI communication, and then uploaded through WiFi. The entire process has zero interference with the original operation of the equipment, and the operator cannot detect it at all.
4.4 **Category 4: Old equipment - "Sensor" external solution for fine yarn machines**
The most troublesome thing is the old equipment for fine yarn production. These 'veterans' have served for a long time, without PLC or communication interfaces, and operate purely mechanically. To make them "speak up", the only way is to use the cheat Sensor.
solution: Install a rotational speed Sensor on the spinning machine, and the data acquisition IoT serial port server collects the operating status and key operating parameters of the equipment through Sensor, and then connects to the workshop production network through WiFi. Although the data dimension is not as rich as PLC, at least it can know whether the equipment is running or stopped, the speed, and the running time - for old equipment, this is already a breakthrough from 0 to 1.
| Editor's note: Many textile factories worry about "replacing all old equipment" when it comes to digital transformation. This project tells us: no need to change! By combining theSensorplugin with a serial server, old devices can still connect to the internet and collect data. The cost of renovation is much lower than equipment replacement, and the ROI (return on investment) is very considerable. |
| --- |
5. **Data Acquisition、 Storage and Display Full Link**
Data collection is only the first step, whether it can be stored, visible, and used well is the key to measuring the success or failure of the plan.
5.1 **Collection side: Seven channels of data, advancing in parallel**
The entire project deployed seven channels Data Acquisition, corresponding to:
* Intelligent Gateway collects Mitsubishi PLC data
* Intelligent Gateway collects data from Delta PLC (white and black models)
* Wireless bridge collects PC data from different fiber machines
* Serial server collects data from the roving board
* Serial server collects data from Hexin PLC
* Serial server+speed Sensor to collect data from old spinning equipment
Each channel is independently configured and runs independently, without interfering with each other, and any problems with one channel do not affect the Data Acquisition of other devices.
5.2 **Transmission side: MQTT cloud platform, lightweight and efficient**
All collected data is uniformly forwarded to the cloud platform through MQTT Protocol. Why choose MQTT? Because it was originally designed for the IoT scene:
* **Lightweight:**The minimum packet header is only 2 bytes, with extremely low bandwidth usage, suitable for workshop WiFi environments
* **Publish/subscribe mode:**By subscribing to the corresponding topic in the MES system, data can be received, completely decoupling
* **QoS Quality Assurance:**Support "at least once delivery" and "exactly once delivery", with no packet loss for critical data
* **Testament message:**When the device goes offline abnormally, the platform can sense it in real time and respond quickly to alarms
5.3 **Display side: MES large screen, clear at a glance**
After the MES system pulls data from the cloud platform, it is cleaned, calculated, and analyzed, and finally presented on the workshop screen. The manager stands in front of the big screen, with a panoramic view of the entire production line'sReal-timeoutput, equipment OEE, operating status, and fault alarms, no longer having to run around the workshop with walkie talkies.
6. **Equipment connectivity status**
After intense construction by the on-site implementation team, the full process equipment networking from cotton gripper, cross fiber machine, carding machine, drawing machine, roving machine to fine yarn machine was finally achieved. The summary of various device access situations is as follows:
| Equipment category | Access method | Data source | network transmission |
| --- | --- | --- | --- |
| Mitsubishi/Delta PLC | Intelligent Gateway | Serial port (listening/direct connection) | WiFi → Workshop Network |
| Hexin PLC | serial port server | Serial port monitoring | WiFi → Workshop Network |
| Fiber machine PC | wireless bridge | Ethernet port | WiFi → Workshop Network |
| Roving board | serial port server | Serial port monitoring | WiFi → Workshop Network |
| Old fine yarn equipment | Serial Server+Sensor | Rotational speed Sensor | WiFi → Workshop Network |
Five types of devices, five connections, and finally converging into one data stream - this is the charm of industrial IoT:**No matter what device, interface, or era you are on, I can connect you to the internet.**
7. **Project Implementation Results: From 'Invisible' to 'Clear at a Glance'**
After the project went online, the deep integration of IoT and MES created a truly intelligent workshop for this Xinjiang spinning enterprise. The specific results are reflected in the following dimensions:
7.1 **Production management level**
* **Data Acquisition and Real-time monitoring:**Equipment operation status, process parameters, and output data are updated in seconds, allowing management to keep track of workshop dynamics anytime, anywhere
* **Production process optimization:**Identifying bottleneck processes based on real data, optimizing production scheduling and process parameters, significantly improving production efficiency
* **Production visualization:**The workshop screen Real-time displays key indicators, marking a leap from "black box production" to "transparent factory"
7.2 **Quality control level**
* **Quality Control:**Automatic alarm for deviation of process parameters from standard values, reduced defect rate, and improved product consistency
* **Quality traceability:**The production data of each batch of products is traceable, and the problem positioning has shifted from "guessing based on experience" to "speaking based on data"
7.3 **At the device level O&M**
* **Equipment maintenance and management:**Transitioning from 'post repair' to 'predictive maintenance' significantly reduces downtime due to malfunctions
* **Equipment utilization improvement:**Real-time Monitor the on/off status of equipment to reduce idle and standby waste
7.4 **At the level of business decision-making**
* **Resource optimization:**Refined management of manpower, energy consumption, and materials to reduce operating costs and resource consumption
* **Collaborative work:**Data sharing among production, quality, equipment, and management departments, breaking down departmental barriers
* **Safety and Compliance:**Trace the operational data of key equipment to meet safety production and industry regulatory requirements
* **Innovation and Continuous Improvement:**Establishing a data-driven continuous improvement mechanism to lay the foundation for subsequent intelligent upgrades
| To summarize the project value in one sentence: This combination of IoT and MES not only helps customers improve production efficiency and product quality, but also effectively reduces production costs and resource consumption - digital transformation is not about buying concepts with money, but about improving real benefits. |
| --- |
8. **Finally, it is important to choose the right partner for textile digitization**
This Xinjiang spinning mill project is just one of the many cases ofShanghai DAQ-IoTTechnology in the textile industry. Our industrial intelligence Gateway and serial servers have been running on various textile equipment, from printing and dyeing factories on the southeast coast to spinning workshops on the northwest border, from setting machines, grinding machines to cotton grabbing machines and spinning machines.
If you are also a manager of a textile enterprise and are worried about the following issues:
* The workshop equipment has a variety of brands and Protocol, and the data cannot be collected
* Bought MES system but lacked data support, becoming an 'empty shelf'
* Old equipment doesn't know how to connect to the internet, worried about the high cost of renovation
* PLC serial port is occupied by HMI, I don't know how to bypass and retrieve data
* I want to do digital transformation but don't know where to start
Welcome to contact Shanghai DAQ-IoT Network Technology. We provide one-stop services from solution design, on-site research, equipment selection to installation and debugging, platform docking, and training O&M.**You are not only buying products, but also providing meticulous and thoughtful technical support services!**(=^\_^=)
**About Shanghai DAQ-IoT Network Technology Co., Ltd**
Shanghai DAQ-IoTNetwork Technology Co., Ltd. (DAQ-IoT) focuses on the industrial field ofIoT, with core products including industrial intelligenceGateway, serial servers, 4G/WiFi wireless acquisition terminals, various industrialSensorand TERM0042TTOKEN software platforms. The company's products support Modbus to MQTT conversion, mainstream PLC Protocol parsing, and multi platform integration, and are widely used in industries such as textiles, energy, environmental protection, and Smart Manufacturing. Our mission is to enable every industrial device to speak up and create real business value through data.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a4/a4890c4ede9f6a44.jpg)
**Contact Information**
* Company Name: Shanghai DAQ-IoT Network Technology Co., Ltd
* Company official website:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com)
* Service scope: Industrial enterprises in various provinces and cities across the country, providing on-site installation and commissioning services
* Core Business: Industrial Data Acquisition, Equipment Networking, MES System Integration, Energy Consumption Monitoring, Intelligent Factory solution