<https://zhuanlan.zhihu.com/p/2078532294768320547>
**Affiliated enterprise**：[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)  
**Supporting Hardware**：[DAQ-GP-AM series air compressor Protocol acquisition Gateway](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=1&q=DAQ-GP-AM%E7%B3%BB%E5%88%97%E7%A9%BA%E5%8E%8B%E6%9C%BA%E5%8D%8F%E8%AE%AE%E9%87%87%E9%9B%86%E7%BD%91%E5%85%B3&zhida_source=entity)  
**Product positioning**Targeting industrial factory air compression stations, compatible with multiple brands[screw air compressor](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=1&q=%E8%9E%BA%E6%9D%86%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Implement locally [SCADA](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=1&q=SCADA&zhida_source=entity) Monitoring+remote monitoring through web pages and mobile devices; Support access and private deployment ofPublic Cloud, compatible with third-party configurations, MES, and SCADA systems, solving the problem of unified data collection and monitoring for mixed networking of multiple brands of air compressors.
**1、 Product Overview**
DAQ-GP-AMMonitor air compressor monitoring software is a professional air compressor station monitoring software suite developed by Shanghai DAQ-IoT for the screw air compressor industry. It is deeply compatible with DAQ-GP-AM air compressor Protocol analysis Gateway. Gateway Completed the analysis of private controllers for various brands of air compressors, and implemented software for data reception, storage, screen display, alarm push, report statistics, and historical traceability.  
Support mainstream air compressors in the market: Atlas, Ingersoll Rand, Sullair, Fusheng, Kaishan, Bausch, Jaguar, Pratt controllers, etc.  
can either**Factory intranet On-Premise, data does not leave the factory**It can also support cloud based remote viewing of computer web pages and mobile browsers; It is not mandatory to bind Public Cloud and can be integrated with customers' existing MES, ERP, and configuration systems. It is widely used for the renovation of existing air compressors in manufacturing factories and the monitoring of new air compressor stations.
**2、 Core software functions**
**2.1 Equipment Overview Dashboard（[air compressor station](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=4&q=%E7%A9%BA%E5%8E%8B%E7%AB%99&zhida_source=entity)Overview)**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/72/7278b07fbca37cc5.jpg)
1. Overview of the air compressor station on a large screen, with multiple air compressors displayed in a centralized and visualized manner. The equipment status is visually distinguished: running, loading, unloading, standby, fault, and maintenance expiration.
2. Summary statistics: total operating time, total loading time, and online/offline statistics of air compressor stations, comprehensive display of station level exhaust pressure and average temperature.
3. Equipment map view, which can manage air compressors by workshop and area grouping, and quickly locate abnormal equipment.
**2.2 Detailed operation data monitoring of a single unit**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dc2a772292d4ae8e.jpg)
Real-time reads the native parameters of the air compressor controller without the need for additional installation of a large number of Sensor:
* Running status: loading, unloading, shutdown, standby mode; Host exhaust pressure and exhaust temperature;
* Operating hours: total operating hours, loading hours, maintenance timing;
* Equipment protection parameters: oil differential pressure, filter differential pressure, motor current;
* Fault information: Real-time Fault code, fault description, fault occurrence time;
* Maintenance component timing: remaining maintenance time for oil filter, oil separator, lubricating oil, and air filter element.
The software supports single device detail page, refreshing the curve Real-time to view instantaneous operating conditions.
**2.3 Historical Data and Trend Curve**
1. Historical trend curves of parameters such as pressure, temperature, current, and loading status, supporting custom time interval queries (hour/day/week/month).
2. Persistent data storage, which can zoom in and view fluctuations during a certain period of time, is used to analyze on-site problems such as frequent loading and unloading of air compressors and unstable pressure.
3. Full recording of historical fault logs, recording the time of occurrence and recovery of faults, facilitating the investigation of the root cause of equipment failures afterwards.
**2.4 Multi level alarm management and message push**
1. Custom alarm threshold: high exhaust temperature, pressure exceeding limit, pressure difference exceeding limit, equipment offline shutdown, maintenance expiration warning.
2. Alarm classification: ordinary reminder, important alarm, emergency fault.
3. Alarm push method: software pop-up alarm; Support integration with enterprise WeChat and DingTalk message push; Can output alarm signals to the local PLC.
4. Alarm ledger: Alarm record query, confirmation, closed-loop management, which alarms have been processed and which are pending are clear at a glance.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/90dce419126e535b.jpg)
**2.5 Maintenance Management Module**
1. Automatically generate maintenance reminders based on the controller maintenance schedule, including oil content, oil filter, air filter, and lubricant expiration reminders.
2. Maintenance work order record: Enter maintenance time, replacement parts, maintenance personnel, and establish an electronic ledger for air compressor equipment maintenance.
3. Early warning of maintenance expiration to avoid damage to the air compressor caused by overdue use.
**2.6 Energy consumption statistics and analysis of air compression stations**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d7/d771a62a267637aa.jpg)
1. Combining external energy meters and compressed air flow meters, calculate the power consumption and gas production of a single air compressor, and calculate the unit cubic energy consumption.
2. Daily, weekly, and monthly energy consumption reports, exported to Excel for factory energy consumption analysis and energy-saving evaluation.
3. Statistics on equipment loading rate, identification of idle waste of air compressors, and providing data basis for optimizing air compressor stations.
**2.7 Multi terminal access capability**
1. PC end: Web page, directly accessed by browser, no need to install client, computer monitors all equipment of the air compressor station.
2. Mobile version: H5 mobile page, accessed through mobile browser, allowing you to check the status of the air compressor and view alarm messages anytime and anywhere without downloading the app.
3. Permission management: Administrators, O&M personnel, and viewers have multi-level account permissions, with different personnel assigned different viewing and operating permissions.
**2.8 Data docking and system integration (core advantage of Shanghai Data Acquisition)**
1. External output standards [Modbus TCP](https://zhida.zhihu.com/search?content_id=282739737&content_type=Article&match_order=1&q=Modbus+TCP&zhida_source=entity)、 MQTT Protocol， Can integrate with existing configuration software, SCADA, and MES systems of customers.
2. Two deployment modes:
* Mode A:**Privatization On-Premise**The entire software runs on the internal server of the factory, and all data is kept on the intranet without going through a third-party Public Cloud, meeting the requirements of factory data security control.
* Mode B: Cloud deployment, Gateway 4G/Ethernet cloud, remote access from external computers and mobile phones.
1. Support integration with third-party public IoT platforms to flexibly adapt to customers' existing digital systems.
**2.9 Adaptation to Old Equipment Renovation**
For old air compressors: if the controller supports communication ports, it can directly read controller data; The old machine has no communication interface, and the software supports connecting to the Gateway IO acquisition point to collect pressure, temperature, and fault switch signals, enabling the old equipment to also be connected to the monitoring system.
**3、 Software Hardware Supporting Architecture**
1. **Collect Hardware: DAQ-GP-AM series air compressor collection Gateway**  
   Gateway Analyze the private Protocol of each air compressor, convert it to the standard Protocol, and upload the air compressor data to DAQ-GP AMmonitor software. OneGatewaycan simultaneously connect multiple air compressors. Supports RS485, Ethernet, and 4G full network communication.
2. **Software DAQ-GP AMmonitor**  
   Deploy on local servers/industrial computers/cloud servers; Provide web services, PC、 Mobile H5 access; The database stores historical data, alarms, and reports.
**4、 Typical Project Application Scenarios (Shanghai DAQ-IoT Network Implementation Case)**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee5580955285637c.jpg)
1. **Air compressor station renovation project of a mechanical processing plant in Henan Province**  
   There are 6 air compressors on site, with mixed brands (Fusheng, Baoshi, Jaguar) and equipment of different ages. Deploy DAQ-GP-AM Gateway+DAQ-GP-AMMonitor monitoring software for intranet private deployment. Implement remote monitoring of the operating status of air compressors using workshop computers and mobile H5, push notifications for faults, digitize maintenance records, and integrate data with the factory MES system. Resolve the pain point of not being able to monitor multiple brands of air compressors uniformly.
2. **Jiangsu Auto Parts Manufacturing Factory New Air Compression Station Monitoring Project**  
   Four screw air compressors are installed in the air compression station, with external electrical and gas flow meters. The entire system realizes monitoring of pressure and temperature Real-time, export of energy consumption reports, viewing of office web pages by management personnel, checking of device status on mobile phones when going out, and automatic reminders of maintenance expiration.
3. **Guangdong Hardware Processing Factory Old Air Compressor Renovation Project**  
   Some of the air compressor controllers are outdated and lack communication. Gateway combines IO acquisition and DAQ-GP AMmonitor software to uniformly connect old and new equipment, achieving centralized monitoring of the entire station.
**5、 Summary of Product Features**
1. Deeply adapted to multiple brands of private air compressors Protocol, without the need to purchase original cloud modules separately for each air compressor;
2. Support private deployment, data can be kept on the factory intranet without mandatory annual fees;
3. Web+H5， Both computers and mobile phones can be accessed without the need to install dedicated apps;
4. Open interface for easy integration with existing digital systems such as MES and configuration in factories;
5. Balancing the renovation scenarios of both new and old air compressors, and adapting to existing factory projects.