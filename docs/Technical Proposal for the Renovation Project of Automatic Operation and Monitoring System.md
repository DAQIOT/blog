<https://zhuanlan.zhihu.com/p/2068023532064338452>
**[Automatic operation and monitoring system for air compressor station](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E7%A9%BA%E5%8E%8B%E6%9C%BA%E7%AB%99%E8%87%AA%E5%8A%A8%E8%BF%90%E8%A1%8C%E4%B8%8E%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)Technical Proposal for Renovation Project**
|  |
| --- |
**DAQ-IOT[Data Collection IoT](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)**
**1、 Overview of Data Acquisition IoT Solution**
**1.1 Project Background**
In modern manufacturing industries such as chemical engineering, electronics, food, and medicine, compressed air is the core power source in the production process, and its supply stability directly affects product quality and production efficiency. At present, there are two air compression stations 51 # and 15 # in the plant, and a total of 8 Atlas Copco air compressors and supporting air storage tanks, drain valves and other equipment are configured. With the deepening of enterprise digital transformation, the traditional air compressor station management mode has exposed the following prominent pain points:
**Low efficiency of manual inspection and large data blind spots**  
Each air compressor operates independently and relies on on-site recording of exhaust pressure, temperature, and other parameters byO&Mpersonnel. The data has poor timeliness and limited coverage, and the actual gas pressure at the end of the pipeline network cannot be grasped byReal-time, resulting in a large monitoring blind spot.
**Experience in starting and stopping equipment, serious energy waste**  
The start stop and loading/unloading of air compressors rely entirely on manual judgment, and it is impossible to accurately adjust the number of operating units based on actual pressure fluctuations in the pipeline network. This often leads to phenomena such as "multiple units running without load" or "excessive pressure overflow", resulting in serious energy waste and high operating costs.
**● Delayed fault response and high risk of gas supply safety**  
Equipment abnormalities and fault alarms rely on on-site personnel to detect and cannot be alerted and dealt with in a timely manner; After a single device fails and shuts down, manual operation is required to switch to the backup machine, which poses a risk of gas supply interruption and affects production continuity.
**O&M Management is extensive and lacks data support**  
Lack of systematic equipment operation and maintenance records, making it difficult to quantify the health status of equipment; Historical data cannot be traced, and energy efficiency analysis and fault diagnosis lack data basis. O&M relies solely on experience for decision-making.
**The station building is unmanned, and there is a lack of safety supervision**  
The air compressor room is mostly in unmanned mode, and there is a lack of remote visual monitoring methods for equipment operation status and on-site environment (smoke, fire, etc.), which poses safety hazards.
**1.2 Plan Objectives**
Shanghai DAQ-IoTNetwork Technology Co., Ltd. relies on more than ten years of technological accumulation in the industrial field ofIoT, combined with[Atlas air compressor](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Original factory communication capability, tailor-made for this project**Perception layer - Transport layer - Platform layer - Application layer**The renovation plan for the automatic operation and monitoring system of the four layer architecture air compressor aims to achieve the following core objectives:
**● Full quantity Data Acquisition:** Realize the collection of full parametersReal-timeof 8 Atlas air compressors, 4 air receivers, 13 drain valves and pipe network end pressure, and the accuracy of Data Acquisition is ≤± 0.5%;
**Intelligent joint control operation:** Based on the actual pressure at the end of the pipeline network, automatic linkage control of the air compressor cluster is achieved, with on-demand start stop and intelligent rotation, to maintain stable pipeline pressure within the set range and save energy and reduce consumption;
**Remote visual control:** The integration of configurable monitoring screens and video surveillance enables remote visualization of the on-site reality of the air compressor station, achieving unmanned intelligent management;
**● full lifecycle Management:** Establish electronic records for equipment, provide intelligent maintenance reminders, manage fault records, and transform "passive maintenance" into "active maintenance";
**● Data driven decision-making:** Massive data storage and in-depth analysis, generating energy efficiency reports and operating trends, providing quantitative basis for O&M optimization and energy-saving transformation.
**1.3 Design Principles**
This plan strictly follows the following design principles to ensure that the system technology is advanced, stable, reliable, and economically practical:
**● Original factory adaptation principle:** Adopt the original Atlas factory[Gateway 4.0 Communication Module](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=Gateway4.0%E9%80%9A%E8%AE%AF%E6%A8%A1%E5%9D%97&zhida_source=entity)Docking with the air compressor controller, native Protocol direct connection, zero compatibility risk, and 100% data integrity;
![图片](translated_images\空压机站自动运行与监控系统改造项目技术方案 - 知乎/img_1.jpg)
**● Principle of integrated software and hardware:** The self-developed Hardware software for data collection and IoT is deeply adapted, with full link connectivity and no third-party compatibility issues. The system stability has been verified through extensive industrial scenarios;
**Principle of non-invasive modification:** Sensor, Gateway and other equipment are installed in a snap on or guide rail manner, without changing the original control system circuit. The construction period is short and does not affect normal production;
**● Hierarchical decoupling principle:** The responsibilities and interface standards of the perception layer, transport layer, platform layer, and application layer are clear, facilitating subsequent expansion and upgrading, and protecting investment;
**● Safety and reliability principle:** independent[Industrial Control Network](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E5%B7%A5%E6%8E%A7%E7%BD%91&zhida_source=entity)Deployment, local data collection and control, network disconnection does not affect the core control logic; Three level permission management, leaving a trace throughout the operation to ensure system security.
**2、 Overall system architecture**
**2.1 Overview of Architecture**
![图片](translated_images\空压机站自动运行与监控系统改造项目技术方案 - 知乎/img_2.jpg)
This system adopts the classic four layer architecture design of industrial IoT, from bottom to top:**Perception layer, network transport layer, platform service layer, application display layer**The layers are connected through the standardProtocol, which has clear logic and strong scalability.
| ┌----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------││ [DAQ for IIOT](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)Data Acquisition Engine │ Intelligent Control Engine │ Time Series Database │ Video Streaming Service │ User Permission Management │ Message Alarm Service │ API Gateway │-------- │ Network transmission layer │ Industrial gigabit switch │ Optical fiber transceiver │ Independent industrial control network │ Firewall │ -------------------------- -------------------------- │ Perception layer │ Atlas Gateway 4.0 │ End pressureSensor│ Intelligent drain valve │ Video surveillance camera │ Smoke/fire detection │ Gas storage tank monitoring 󧳴-------------------------------------------------------------------------------- |
| --- |
**2.2 Responsibilities of Each Level**
**Perception layer:** The front-end of the system data source is responsible for collecting the operating parameters, status information, and environmental data of all equipment in the air compression station. The core equipment includes the original Atlas Gateway4.0 communication module, end pressureSensor, intelligent drain valve control module, video surveillance camera, etc.
**Network Transport Layer:** Build an independent industrial control network using gigabit switches and fiber optic links to ensure high-speed and stable transmission of equipment data and video streams. Two air compression stations are connected to the central control room via optical fiber, achieving long-distance communication.
**Platform service layer:** The core brain of the system is deployed with the self-developed DAQ for IIOT universal industrial Data Acquisition system and intelligent control engine, which completes core functions such as data parsing, storage, calculation, and control logic execution, and is matched with Time Series Database to achieve efficient storage and retrieval of massive data.
**Application Display Layer:** User oriented interactive interface developed using Vue+Element UI technology stack, providing configuration monitoring, remote controlDevice Management、Data Analytics、 Video fusion and other functional modules, supporting multi terminal access for central control large screen, PC end, and mobile end.
**3、 Hardware System Design**
**3.1 Layout of Air Compression Station Hardware**
This project involves two air compression stations, and the configuration ofHardwareis as follows:
| Air compression station number | Number of air compressors | Number of gas storage tanks | Number of drain valves | End pressure measuring point | Video camera |
| --- | --- | --- | --- | --- | --- |
| 51 # air compression station | 2 units | 1 piece | 3 of them | two o'clock | 3 routes |
| 15 # Air Compression Station | 6 units | 3 of them | 10 of them | four o'clock | 5 routes |
| Total | 8 units | 4 of them | 13 of them | six o'clock | Route 8 |
**3.2 Data Acquisition and Communication Module**
**3.2.1 Air compressor communication: Atlas Gateway 4.0 original module**
In order to ensure perfect compatibility with Atlas air compressor controller, this project uses the latest Atlas original Gateway4.0 communication module, which is directly connected to the air compressor controller through the native communication Protocol to achieve full parameter reading and remote control.
**Core advantages:**
**● Native Protocol adaptation:** Support the latest controller model of Atlas air compressor, Protocol 100% original compatibility, no need for reverse analysis, data integrity and stability far beyond the third-party general module;
**● Full parameter acquisition:** It can read hundreds of parameters such as exhaust pressure, exhaust temperature, oil temperature, oil pressure, operating status, loading/unloading status, cumulative operating time, cumulative loading time, start stop frequency, fault code, maintenance reminder, etc., covering the full dimensional information of the equipment;
**Remote closed-loop control:** Support remote start/stop, load/unload, pressure threshold setting and other control command issuance. Control commands are directly written into the air compressor controller, with fast response speed and high reliability;
**● Plug and play:** Standard interface docking with air compressor control cabinet, no need to modify the original circuit, easy installation and debugging, and does not affect equipment quality assurance.
**Deployment plan:**
* 51 # air compressor station: equipped with one Gateway4.0 module, aggregating data from two air compressors through a switch;
* 15 # Air compressor station: equipped with 2 Gateway4.0 modules (each connected to 3 air compressors), aggregating data from 6 air compressors through a switch.
**3.2.2 End pressure detection: Industrial grade pressure Sensor+DAQ-GP-IOTGW data acquisition instrument**
Deploy high-precision pressure collection devices at key nodes at the end of the compressed air pipeline network in the factory area, Real-time to collect remote real gas pressure data, providing core data support for automatic linkage control of air compressors.
**Pressure Sensor selection:**
| parameter item | technical indicators |
| --- | --- |
| range | 0~1.6MPa (suitable for the rated gas supply pressure in the factory area) |
| precision | ± 0.25% FS (better than ± 0.5% of demand) |
| output signal | 4~20mA / RS485 Modbus RTU |
| Degree of protection | IP65 |
| working temperature | -20℃~+85℃ |
| power supply | DC24V |
| Material | 304 stainless steel shell, suitable for humid and dusty working conditions |
Adopting industrial grade diffusion silicon pressure Sensor, the core parameters are as follows:
**DAQ-GP-IOTGW Universal Data Acquisition Instrument:**
The pressure Sensor signal is connected to the DAQ-GP-IOTGW universal data acquisition instrument for data aggregation and uploading. This device is an edge intelligent collection terminal independently developed byShanghai DAQ-IoT, which integratesData Acquisition, storage, andEdge Computing. It is the core product of this solution.
**Core features:**
**● Multi interface design:** Supports multiple AI analog inputs, DI/DO switches, RS485 serial ports, Ethernet ports, and can simultaneously connect to various devices such as pressure Sensor, drain valve status feedback, flow meters, etc;
**● Edge Computing Ability:** Built in ARM Cortex-A7 processor, supporting local data preprocessing, exception filtering, threshold alarm, reducing platform side computing pressure;
**Local data cache:** Built in large capacity storage, supports network interruption and transmission, automatically synchronizes historical data after network recovery, without losing any collection points;
**Industrial grade design:** Wide temperature range (-40 ℃~+75 ℃), wide voltage power supply, lightning protection and anti-static design, suitable for harsh industrial environments;
**● Protocol Rich:** Supports various Modbus RTU/TCP, MQTT, HTTP, etc. Protocol, and can flexibly interface with upper computer systems.
**Deployment plan:**
* 51 # air compression station: equipped with 1 DAQ-GP-IOTGW data acquisition instrument, connected to 2 end pressure measuring points, 3 drain valve status and control signals;
* 15 # Air compression station: equipped with 2 DAQ-GP-IOTGW data acquisition instruments, connected to 4 end pressure measuring points, 10 drain valve status and control signals.
**3.2.3 Intelligent drain valve control module**
Add intelligent control devices to the drainage valves of the gas storage tanks and pipelines to achieve remote timed automatic drainage and manual control.
**Scheme design:**
**● Electromagnetic valve modification:** Install an electric solenoid valve at the back end of the original mechanical gate valve (the front end of the solenoid valve retains the existing mechanical gate valve for manual shutdown during maintenance), and control the on/off of the solenoid valve through the DO output channel of the DAQ-GP-IOTGW data acquisition instrument;
**● Status feedback:** Configure valve position feedback signals, connect to the DI channel of the data acquisition instrument, and monitor the valve switch status to ensure that control instructions are executed properly;
**● Timing control:** Support automatic opening/closing of the drain valve according to the set time, with flexible configuration of drainage duration to avoid manual operation omissions and ensure dry operation of the equipment;
**● Remote manual:** Support remote manual operation of the drain valve on the upper computer to meet the requirements of special working conditions.
**3.3 Video Surveillance Hardware**
**3.3.1 Camera deployment**
Deploy high-definition network cameras in two air compression stations to achieve remote visibility of the station building site without blind spots. The camera supports intelligent smoke/fire recognition function, providing additional security for station building safety.
**51 # compressed air station (3 routes):**
* Camera 1: Covering the area of two air compressor units, monitoring the operation status of the equipment;
* Camera 2: Covering the entrance and exit of the station building, recording the entry and exit of personnel;
* Camera 3: Covering the storage tank and pipeline area, monitoring key equipment.
**15 # Air Compression Station (Route 5):**
* Camera 1-3: Covering 6 air compressor units in different zones, monitoring 2 devices on each channel;
* Camera No. 4: Covering the power distribution room and monitoring electrical equipment;
* Camera No. 5: Covering the entrances and exits of the station building and inspection channels.
**Core parameters of the camera:**
| parameter item | technical indicators |
| --- | --- |
| resolution | 4 million pixel high-definition |
| Sensor | 1/2.7" CMOS |
| minimum illuminance | 0.01Lux (color)/0.001Lux (black and white) |
| Degree of protection | IP67 (outdoor type)/IP64 (indoor type) |
| video encoding | H.265+ |
| Smart features | Smoke detection, flame detection, motion detection |
| interface | RJ45 10/100M Ethernet |
| power supply | DC12V / PoE |
**3.3.2 Storage and transmission equipment**
**Network Video Recorder (NVR):** Configure one 8-channel NVR, supporting synchronous access and recording of 8-channel 1080P videos, equipped with a 4TB monitoring grade hard drive to meet video storage requirements for over 30 days;
**● Gigabit switch:** Each air compression station is equipped with one industrial grade gigabit switch for network aggregation of devices such as cameras, Gateway 4.0 modules, and data acquisition instruments;
**Fiber optic transceiver:** The two air compression stations are connected to the central control room via fiber optic cables, equipped with industrial grade fiber optic transceivers to ensure stable and delay free long-distance data and video transmission.
**3.4 Central control room servers and network equipment**
**● Central control server:** Deploy one industrial grade server, equipped with DAQ for IIOT Data Acquisition system, intelligent control engine, database and configuration monitoring software, to complete core functions such as data storage, logical operation, video forwarding, and interface services;
**Core switch:** The central control room is equipped with a gigabit core switch, which aggregates the data and video streams uploaded by two air compression stations and connects the server to the monitoring screen;
**● Monitoring large screen:** Configure a 55 inch industrial grade monitoring screen (or splicing screen) for displaying configuration monitoring images, video monitoring images, data reports, and other content;
**UPS uninterruptible power supply:** Configure UPS for core equipment such as servers, switches, and NVRs to ensure that the system can operate continuously for at least 30 minutes after a power outage, preventing data loss and abnormal equipment downtime.
**3.5 Hardware Wiring and Installation Specification**
**● Cable selection:** Data communication uses shielded twisted pair (RS485) and Category 5e/6 Ethernet cables, video signals use Category 6 Ethernet cables, power cables use RVV sheathed wires, and all cable specifications comply with electrical installation standards;
**Wiring specifications:** Strictly follow electrical installation standards, use shielded cable wiring, stay away from high-voltage lines and power equipment, and completely avoid electromagnetic interference; Clear markings for line laying, color coded wiring, and numbered archiving for easy maintenance in the later stage O&M;
**Installation requirements:** Sensor、 The camera should be securely installed and treated with waterproof, dustproof, and moisture-proof measures; The equipment inside the control cabinet is installed using guide rails, and the wiring terminals are labeled in accordance with regulations; Install rainproof boxes on outdoor equipment;
**● Grounding protection:** All equipment casings and metal cable trays are reliably grounded, with lightning protection grounding resistance ≤ 4 Ω, ensuring the safety of equipment and personnel.
**4、 Software System Design**
**4.1 Technical Architecture**
This system adopts a modern web architecture with front-end and back-end separation, balancing system stability, scalability, security, and interface usability.
**4.1.1 Selection of Technology Stack**
| hierarchy | Technology Selection | Explanation |
| --- | --- | --- |
| frontend framework | Vue 3 + Element Plus | Mainstream front-end framework, rich components, high development efficiency, suitable for configuration visualization requirements |
| Backend framework | Spring Boot + Spring Cloud | Java enterprise level technology ecosystem, mature and stable, supporting High Concurrency data processing |
| Data Acquisition Engine | DAQ for IIOT | Data acquisition IoT self-developed industrial Data Acquisition system, responsible for communication between underlying devices and Data Acquisition |
| Intelligent Joint Control Engine | Self developed joint control engine | Built in air compressor cluster linkage control logic, millisecond level command response |
| Time Series Database | [InfluxDB](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=InfluxDB&zhida_source=entity) / TDengine | Open source Time Series Database, specially optimized for industrial time-series data, with excellent write/query performance |
| Relational database | MySQL | Store structured data such as user permissions, device profiles, configuration parameters, etc |
| Video streaming media | ZLMediaKit | High performance streaming media server, supporting multiple types such as RTSP/RTMP/HLS/WebRTC Protocol |
| Message Middleware | RabbitMQ / MQTT | Decoupling various service modules to ensure reliable message transmission |
| Deployment method | DockerContainerization | Simplified deployment andO&M, supporting rapid scalability and version rollback |
**4.1.2 Software Layered Architecture**
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ │∝---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ┘ |
| --- |
**4.2 DAQ for IIOT General Industrial Data Acquisition System**
DAQ for IIOT is a general-purpose industrial system developed independently byShanghai DAQ-IoT. It is the underlying core of the entire software system and is responsible for data access,Protocolparsing,Data Cleaningand storage for all front-end devices.
**Core functions:**
**● Multiple Protocol supports:** Built in Atlas air compressor standard point table, supports more than 20 industries Protocol such as Modbus RTU/TCP, MQTT, OPC UA, and can flexibly interface with various equipment;
**● Second level collection:** The collection frequency can reach up to 1 second per time, ensuring data integrity and system response delay of ≤ 2 seconds;
**●Data Cleaning：** Built in algorithms for abnormal data filtering, jump detection, interpolation compensation, etc., ensure data quality;
**Local storage:** Support local database storage, data retention period can be configured as needed, and support network interruption and transmission;
**●Edge Computing：** Built in threshold alarm logic, triggering an alarm locally when device parameters exceed the limit, with a response delay of less than 1 second;
**● Forwarding and uploading:** Support forwarding data to third-party platforms (such as enterprise energy management platforms, MES systems, etc.) with standard API interfaces.
**4.3 Configuration display function**
By using configuration visualization technology, the real layout of two sets of air compression station buildings is restored, achieving integrated display of equipment, pipeline network, data, and video, and achieving "what you see is what you get".
![图片](translated_images\空压机站自动运行与监控系统改造项目技术方案 - 知乎/img_3.jpg)
**4.3.1 Factory and Equipment Configuration**
**● Realistic restoration:** Strictly follow the actual layout of the 51 # and 15 # air compressor stations to draw the configuration screen, accurately mark the direction and installation points of the air compressor, air storage tank, drain valve, pipeline network, and ensure that the equipment location corresponds completely to the site;
**● Status color identification:** Visually display the status of the air compressor Real-time in differentiated colors:
* 🟢 **Green** - Load and run
* 🔵 **blue** - Uninstall and run
* ⚪ **grey** - Shutdown and standby mode
* 🟡 **Yellow** - Under maintenance
* 🔴 **red** - Fault alarm
**Suspension parameters:** When hovering the device icon with the mouse, core parameters such as exhaust pressure, exhaust temperature, and cumulative operating time of the device will pop up and be displayed at a glance.
**4.3.2 Pipeline pressure monitoring**
**● Real-time Pressure display:** Mark the pressure values of each end pressure measuring point in the configuration screen, dynamically refresh the values, and automatically mark them in red if they exceed the limit;
**Pressure trend curve:** Display the pressure change curve of the pipeline network in the past 24 hours/7 days/30 days, supporting mouse zoom and pan operations;
**Threshold annotation:** The interface is marked with upper and lower pressure threshold lines (green dashed lines), and the time point of the fault occurrence is automatically marked at the corresponding position of the curve, making it easy to quickly analyze the cause of pressure fluctuations.
**4.3.3 Video image fusion display**
**● Multi channel video access:** Support the synchronization of 8-channel camera Real-time images to the configuration screen, and can freely switch between single/4/8 split screen modes;
**● Low Latency Transmission:** Video frame transmission delay ≤ 1 second, smooth frame, supports H.265 hard decoding;
**● Alarm linkage:** When the device alarm is triggered, the configuration screen automatically switches to the camera screen of the corresponding fault area, realizing the linkage between data abnormality and real monitoring, and remotely grasping the on-site situation.
**4.4 Remote control function**
Establish a remote control system with graded permissions and operation traces, eliminate illegal operations, ensure the safety of equipment operation, and control logic strictly conforms to Atlas equipment operation specifications.
**4.4.1 Operation permission control**
**● Three level permission division:**
* **Administrator privileges:** Having full system operation permissions, able to configure parameters, manage users, and modify control logic;
* **Operator Permissions:** Can perform daily operations such as device start stop, loading/unloading, parameter adjustment, etc;
* **Browser permissions:** Only able to view monitoring screens and data, without any operational permissions.
**● Secondary verification mechanism:** All remote control operations must be verified twice by entering the account and password to prevent accidental operations;
**● Leave traces throughout the operation:** All operation records are automatically and permanently saved, including the operator, operation time, operation content, and operation results, supporting traceability queries and audits.
**4.4.2 Remote control of equipment**
**● Remote start stop:** Support remote start/stop of air compressor. Before starting, the system automatically verifies that the equipment has no faults, no alarms, and meets the starting conditions before execution; Before shutting down, the system automatically performs an uninstallation operation and issues a shutdown command after the equipment is completely unloaded to protect the equipment from damage;
**● Loading and unloading control:** Support remote manual loading/unloading of air compressors to meet special working conditions requirements;
**Batch operation:** Support batch start stop and batch loading/unloading of multiple devices to improve operational efficiency.
**4.4.3 Parameter specification adjustment**
**● Threshold parameter adjustment:** Support modifying parameters such as pressure loading/unloading threshold, alarm threshold, and data sampling frequency for each air compressor;
**● Safety range restrictions:** The loading/unloading threshold is limited to 0.5~0.7MPa (the safety range can be adjusted according to the actual needs on site), and if it exceeds the range, the system will automatically intercept it to prevent unreasonable parameter settings from affecting production;
**● Modification confirmation mechanism:** After the parameter modification, it needs to be confirmed twice to take effect, and the modification record should be kept synchronously, including the values before and after the modification, the modifier, and the modification time.
**4.4.4 Manual intervention mode**
**● One click switching:** When there is an abnormality in the automatic control mode, it can be switched to manual mode with one click, without pressure fluctuations during the switching process, ensuring the continuity of gas supply;
**● Independent control:** In manual mode, it can independently control the start stop, loading and unloading of a single device without affecting the normal operation of other devices;
**● Maintenance mode:** Support setting the device to "maintenance status" and automatically removing it from the running queue to avoid misoperation during maintenance.
**4.5 Device Management Function**
Establish independent electronic records for each air compressor to achieve the management offull lifecyclefrom installation to disposal, replacing traditional paper ledgers and achieving standardization and intelligence ofO&M.
**4.5.1 Electronic Records of Equipment**
Establish a complete electronic file for each Atlas air compressor, including the following information:
**● Basic information:** Equipment model, factory number, rated power, rated displacement, rated pressure, installation date, commissioning date, maintenance manufacturer, maintenance contact person, etc;
**● Operating data:** Accumulated running time, cumulative loading time, cumulative unloading time, start stop frequency, loading frequency, fault frequency, etc. (automatically updated byReal-time);
**● Maintenance records:** Maintenance date, maintenance content, maintenance personnel, replacement parts list, maintenance cost, etc. (manually filled in, supports attachment upload);
**● Fault record:** Fault time, fault code, fault description, handling results, maintenance personnel, downtime, etc. (automatically and manually supplemented).
**4.5.2 Intelligent maintenance reminder**
**● Maintenance cycle configuration:** Collect maintenance cycle requirements data for equipment in the air compressor control panel, and support setting maintenance cycles based on operating hours and calendar time;
**● Early warning:** 7 days before the expiration of maintenance, the system will automatically pop up a window to prompt the administrator and push message notifications (supporting SMS, WeChat, email, etc.);
**● Overdue alarm:** If the maintenance period is exceeded and not executed, the system will continuously alert and remind to avoid equipment running with problems caused by overdue maintenance.
**4.5.3 Fault Ledger Management**
**● Automatic inclusion:** When equipment failure occurs, the system automatically records the fault code, fault time, and operating parameters at the time of the fault, forming a fault ledger;
**● Manual supplementation:** O&M personnel can supplement information on fault cause analysis, handling measures, replacement parts, etc., and improve fault records;
**● Filter queries:** Support multi-dimensional filtering and querying by device, time, fault level, fault code, etc;
**● Fault statistics:** Automatically calculate the frequency and average interval of equipment failures（[MTBF](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=MTBF&zhida_source=entity)）Indicators such as Mean Time to Repair (MTTR) provide data support for fault prediction and equipment optimization.
**4.6 Data storage and analysis functions**
Build a massive data storage and deep analysis system to provide accurate data support for energy consumption optimization andO&Mdecision-making.
**4.6.1 Long term data storage**
**● Full quantity Data Acquisition:** The system automatically collects and stores comprehensive information such as pipeline pressure, equipment operating status, fault alarms, operation records, energy consumption data, etc;
**● Storage cycle:** The retention period of historical data shall not be less than 1 year (which can be extended to 3-5 years according to demand), meeting the traceability and energy consumption analysis requirements ofO&M;
**● Storage strategy:** Adopting a hybrid storage strategy ofTime Series Databaseand relational database, high-frequency time-series data is stored in InfluxDB/TDengine, and structured data is stored in MySQL, balancing performance and flexibility;
**● Data export:** Support exporting to CSV/Excel format for easy offline organization and analysis;
**Multi dimensional query:** Data queries are accurate to the minute and support multi-dimensional filtering queries based on time range, device number, and data type.
**4.6.2 Depth Data Analytics and Reports**
**Pressure trend analysis:** Automatically generate daily/weekly/monthly trend charts of pipeline pressure changes, annotate upper and lower pressure limits, and visually display pressure fluctuations;
**Analysis of Equipment Operating Efficiency:** Calculate the loading rate, no-load rate, and operating efficiency of individual/total station equipment, and identify inefficient operating modes;
**Energy consumption statistical report:** Generate a single/full station energy consumption statistical report, including indicators such as electricity consumption, gas production, and energy consumption per unit of gas production;
**Equipment load rate analysis:** Analyze the load distribution of each device to provide a basis for optimizing the configuration of the unit;
**● Operating status parameter report:** Report on operating status parameters of air compressor (including discharge records), data granularity: hours;
**● Automatic report generation:** Support automatic generation and scheduled push of daily, weekly, and monthly reports to reduce manual statistical workload.
**4.7 Intelligent linkage automatic control module**
Based on accurate pressure data collected on-site, a closed-loop intelligent linkage control logic is established to achieve collaborative operation of 8 air compressor clusters. The outlet pressure is automatically adjusted strictly according to the pressure requirements of the pipeline network, ensuring constant pressure and energy conservation.
**4.7.1 Control principle**
Taking the actual pressure at the end of the pipeline network as the control objective, a closed-loop control strategy of "pressure feedback+predictive regulation" is adopted:
**Pressure feedback control:** Real-time monitors the pressure at the end of the pipeline network. When the pressure is below the set lower limit, the standby machine will automatically start to supplement the air volume; When the pressure exceeds the set upper limit, the redundant unit will be automatically unloaded or shut down;
**● Predictive adjustment:** Based on the historical gas consumption law and the current pressure change trend, predict the gas load change, adjust the number of operating units in advance, and avoid large pressure fluctuations;
**● PID fine adjustment:** Fine adjust the loading/unloading ratio of the operating unit to maintain stable pipeline pressure within the set range and reduce frequent start stop.
**4.7.2 Control Mode**
**● Automatic mode:** The system automatically controls the start stop, loading and unloading of all air compressors based on the pressure of the pipeline network, without the need for manual intervention;
**● Manual mode:** Manually control the start stop, loading and unloading of each device separately, suitable for scenarios such as maintenance and special working conditions;
**● Semi automatic mode:** The system provides control suggestions, which are manually confirmed and executed, balancing automation and safety.
**4.8 Equipment Start Stop Priority Algorithm**
adopt**Balance of runtime priority+adaptation to working conditions**Algorithm to avoid uneven equipment wear and prolong overall service life.
**4.8.1 Startup Priority**
When the pressure in the pipeline decreases and it is necessary to start the standby unit, select the starting equipment in the following priority order:
1. **The backup machine with the shortest cumulative running time will be prioritized for startup** - Balance the operating time of each device to avoid excessive wear and tear on a single unit;
2. **Under long-term conditions, low-power units are given priority** - Start low-power equipment when there is a small demand for air flow, improve operational efficiency, and save energy and reduce consumption;
3. **Fault/maintenance equipment automatically exits the operation queue** - Ensure that problematic devices are not activated to ensure safety.
**4.8.2 Shutdown Priority**
When the pressure in the pipeline increases and it is necessary to reduce the operation of the units, choose to shut down the equipment in the following priority order:
1. **The machine with the longest cumulative running time on that day will be shut down first** - Balance the daily operating load;
2. **First, shut down the redundant units in a single station and maintain the minimum number of operating units in a single station** - Ensure that at least one unit is kept in operation at each station to avoid the risk of gas supply interruption caused by a complete shutdown of a single station;
3. **Uninstall before shutting down** - First perform the uninstallation operation, wait for the device to be completely uninstalled before stopping to protect the device.
**4.8.3 Run time balancing mechanism**
**● Rotation threshold configuration:** Support custom configuration of rotation thresholds based on the running time of a single device (such as triggering rotation after running for 100 hours);
**● Smooth switching:** When the operating time reaches the threshold, the system smoothly switches to standby unit operation, and there is no significant fluctuation in pipeline pressure during the switching process;
**● full lifecycle Equilibrium:** Realize the equal distribution of operating hours among each unit withinfull lifecycle, avoid excessive wear and tear of individual equipment, and extend the overall service life.
**4.8.4 Optimization of Working Condition Adaptation**
The system can calculate the optimal (most energy-efficient) operating plan through intelligent algorithms based on data such as pipeline pressure and execute:
**● Optimal Unit Combination:** Based on the current gas load, calculate the most energy-efficient unit combination scheme (such as 1 high-power vs 2 low-power), and automatically select the optimal scheme for operation;
**● Load rate optimization:** Maintain the operation of the unit in the high-efficiency load range (usually 70%~90% load rate) to avoid inefficient no-load or overload operation;
**● Dynamic adjustment:** Dynamically adjust the operation plan according to changes in gas load, and always maintain the optimal energy efficiency state.
**4.9 Auxiliary Function Module**
**4.9.1 Intelligent Drainage Control**
**● Timed drainage mode:** Support automatic opening of drain valve according to set time, configurable drainage duration, on-demand drainage, water-saving and energy-saving;
**● Configurable cycle:** The drainage cycle and duration can be configured separately according to the equipment, adapting to the drainage needs of different gas storage tanks and pipelines;
**● Manual control:** Support remote manual opening/closing of drain valves to meet temporary drainage needs;
**● Status monitoring:** Real-time monitors the status of the drain valve switch and automatically alarms in case of malfunction.
**4.9.2 Fault alarm**
**● Graded alarm:** Divided into three levels based on urgency: general warning, important alarm, and emergency fault, with differentiated push strategies;
**● Multiple alarm methods:** Support multiple methods such as pop-up prompts, sound and light alarms, SMS notifications, WeChat push notifications, email notifications, etc., to ensure timely delivery of alarms;
**● Alarm content:** Label the faulty equipment, fault code, fault description, and handling suggestions, and guide the O&M personnel to quickly handle them;
**● Alarm records:** All alarm records are fully stored and support query, statistics, and export.
**4.9.3 Smoke and Fire Alarm**
**Intelligent recognition:** Using the AI intelligent analysis function of the camera, Real-time monitors the smoke and flames inside the station building, and immediately alarms if any abnormalities are detected;
**● Linkage mechanism:** When the alarm is triggered, the corresponding area video screen will automatically pop up, and at the same time, the sound and light alarm will be linked to remind the on duty personnel;
**Event recording:** The video is automatically locked and stored before and after the alarm, making it easy to trace and analyze afterwards.
**4.9.4 Permission Management**
**● User management:** Support functions such as user addition, deletion, modification, query, password reset, account deactivation, etc;
**● Role management:** Support custom roles and flexible configuration of menu and operation permissions for each role;
**● Operation log:** Record all user login and operation behaviors, support audit traceability;
**● Data permissions:** Support viewing permissions for data configuration by station building and equipment, meeting the management needs of multiple departments and roles.
**5、 System Security and Reliability Design**
**5.1 Network Security**
**● Independent industrial control network:** The system independently establishes an industrial control network, which is physically isolated from the office network or isolated through a firewall. Data is collected directly from the site without going through other platforms of the company, ensuring data security and control independence;
**Firewall protection:** Deploy industrial firewalls at the boundary of industrial control networks, configure strict access control policies, and only allow necessary ports to pass through Protocol;
**● Intrusion detection:** deploy[Network intrusion detection system](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E7%BD%91%E7%BB%9C%E5%85%A5%E4%BE%B5%E6%A3%80%E6%B5%8B%E7%B3%BB%E7%BB%9F&zhida_source=entity)， Real-time Monitor abnormal access behavior, promptly detect and block network attacks.
**5.2 Data Security**
**● Data encryption:** Sensitive data transmission adopts SSL/TLS encryption, and sensitive fields in the database are encrypted and stored;
**● Automatic backup:** Database automatic scheduled backup, supporting full backup and incremental backup, backup data stored in different locations;
**● Data recovery:** Support one click data recovery to ensure quick recovery in case of data damage;
**● Network interruption and continuation:** The edge collection end supports local data caching, which ensures that data is not lost after network interruption and automatically synchronizes after recovery.
**5.3 Control Security**
**Local control:** The core control logic is executed at the local edge, without relying on the cloud/server, and server failures do not affect on-site device control;
**● Fault tolerance:** The system has fault tolerance function, automatically isolating single device faults without affecting the normal operation of other devices;
**● Manual/Automatic Switching:** Support seamless switching between manual/automatic modes, and can quickly switch between manual control under special working conditions to ensure production continuity;
**● Safety interlock:** Perform safety checks before executing control instructions, such as checking the equipment status before startup and uninstalling before shutdown, to prevent damage to the equipment caused by misoperation.
**5.4 System reliability**
**24/7 operation:** The system supports continuous and stable operation 24/7, with an average time between failures (MTBF) of ≥ 10000 hours;
**Industrial grade Hardware:** AllHardwaredevices adopt industrial grade design, with wide temperature range, wide voltage range, anti-interference, and are suitable for harsh environments in industrial sites;
**Watchdog mechanism:** Both the software andHardwareare equipped with a watchdog mechanism, which automatically restarts and recovers in case of system abnormalities;
**● UPS power supply:** The core equipment is equipped with UPS uninterruptible power supply to ensure the sustainable operation of the system after power outage.
**6、 System Implementation and Deployment Plan**
**6.1 Implementation cycle planning**
The estimated total duration of this project is**45 working days**It will be implemented in five stages:
| stage | Job content | construction period |
| --- | --- | --- |
| Phase 1: Preliminary Preparation | On site precise survey, equipment point confirmation, Atlas equipment communication commissioning, technical disclosure, material procurement | 7 days |
| Phase 2: Hardware Construction | Pressure Sensor and drain valve installation, camera deployment, line laying, Gateway 4.0 module installation, network setup, control cabinet debugging | 15 days |
| Phase Three: Software Development and Debugging | Configuration screen drawing, backend logic development, frontend interface development, database construction, software Hardware joint debugging, video access debugging | 12 days |
| Phase Four: System Trial Operation | No load trial operation, loaded trial operation, pressure linkage logic optimization, permission configuration, fault simulation testing | 8 days |
| Stage 5: Acceptance and Training | Full functional acceptance of the project, specialized training forO&Mpersonnel, system delivery, and transfer of complete documentation | 3 days |
**6.2 Precautions for on-site construction**
**● Segmented construction:** During the construction period, avoid the peak production period in the factory area and adopt a segmented construction method. First, complete the renovation of a single air compressor station without affecting the normal gas supply in the factory area;
**● Safety regulations:** Hardware Installation strictly follows safety regulations, with proper power-off, grounding, and anti-static treatment to eliminate safety hazards; Wear safety protective equipment for high-altitude operations;
**● Non stop production renovation:** The installation of equipment such asSensorandGatewayadopts a non-stop mode, and the debugging of the air compressor communication module is carried out during the downtime of the equipment to minimize the impact on production;
**● Signal recycling:** Maximize the reuse of existing Sensor and its signal cables on site, complete signal access without damaging the original circuit, and ensure that the original energy management system data is not affected;
**● Gradual debugging:** During the debugging period, gradually fine tune the pressure control parameters, optimize the linkage logic, and ensure stable pressure in the pipeline network without significant fluctuations;
**Professional construction:** The installation of Gateway4.0 module is operated by professional personnel to ensure the normal adaptation of the original factory communication Protocol, without damaging the original circuit of the equipment or affecting the equipment warranty.
**6.3 Sensor and the principle of utilizing old signals**
**● Evaluate the utilization of old materials:** Before the implementation of the project, evaluate the existing pressure, temperature, flow rate, and signal cables on site to confirm whether the accuracy, range, and output signal meet the requirements ofSensor, and maximize the utilization of old materials that meet the requirements;
**● Signal allocation:** Using a signal distributor to achieve one input and two outputs, one supplying the original energy management system and the other supplying the monitoring system of this project, completing signal acquisition without damaging the original circuit;
**● Data protection:** During the signal access process, ensure that the data continuity, accuracy, andReal-timeof the original energy management system are not affected; After signal allocation, verify and record that the deviation of the collected values on the energy system side is within the allowable range;
**● Emergency recovery:** If there is signal interference or data interruption, restore the original system connection as soon as possible to ensure the normal operation of the original system;
**● Cooperate with debugging:** When data verification, range modification, report verification, and other debugging are required in the energy system, on-site cooperation should be provided within 24 hours, and the signal distributor wiring terminals should be opened for separate testing.
**7、 Training and after-sales support**
**7.1 Training Program**
To ensure that users can proficiently use and maintain the system, we provide multi-level and comprehensive training services:
**● O&M personnel training:**
* System operation training: daily operations such as configuration monitoring, remote control, alarm processing, report query, etc;
* Equipment maintenance training: Hardware Equipment daily inspection, common fault troubleshooting and handling;
* Training method: on-site practical training+training manual, with a training duration of no less than 2 days.
**● Administrator training:**
* System management training: user permission management, parameter configuration, data backup and recovery;
* Advanced functional training: joint control logic adjustment, report customization, system maintenance, etc;
* Training method: on-site training+remote guidance, with a training duration of no less than 1 day.
**● Training materials:**
* Provide system operation manual, Hardware maintenance manual, and software administrator manual;
* Provide training videos for future review and new employee training.
**7.2 Warranty period service**
**● Warranty period:** 12 months, the warranty period starts from the date of final acceptance;
**● Free services:** Free maintenance, troubleshooting, software upgrades during the warranty period, and lifetime technical support;
**● Response time:** When there is a quality issue with the equipment, respond quickly within 4 hours. If on-site service is required, arrive at the site of Party A within 48 hours;
**● Warranty extension:** For parts that are replaced or repaired during the warranty period, the warranty period of the part will be recalculated for 12 months from the date of completion of the replacement/repair.
**7.3 Post warranty services**
**Continuous technical support:** Continue to provide technical support services after the warranty period and promptly address any issues with the equipment;
**● Discounted maintenance:** After the warranty period, the maintenance cost will be discounted to Party A, and paid maintenance service options will be provided;
**● Outsourced parts service:** Responsible for providing quality information and service requirements to the supporting manufacturers of the purchased parts, urging them to send personnel to the site in a timely manner for processing;
**● System upgrade:** Provide software version upgrade services to continuously optimize system functionality and performance.
**7.4 Open Source Code**
**● Control program open:** The control program source code, Hardware configuration file, software tools, etc. of the integrated control system are fully open to Party A for equipment maintenance, troubleshooting, and later automation and intelligent upgrading and transformation during use;
**● Open database structure:** Provide a complete database table structure description to support Party A in developing reports and integrating with other systems;
**API interface openness:** Provide standard API interface documentation to support Party A in uploading system data to other platforms of the company for use in the future.
**8、 Value and benefits of the plan**
**8.1 Energy conservation and consumption reduction, reducing operating costs**
**On demand gas supply:** Intelligent control based on the actual pressure at the end of the pipeline network can avoid waste phenomena such as "multiple empty loads and high pressure", and is expected to achieve energy savings of 15% to 30% in the air compressor system;
**● Efficient operation:** Optimization algorithm for working condition adaptation, always maintaining the unit operating in the high-efficiency load range, and improving energy utilization efficiency;
**● Reduce empty load:** Automatic start stop+precise loading and unloading control significantly reduces equipment idle running time and lowers ineffective energy consumption.
**8.2 Unmanned operation reduces labor costs**
**●Remote Monitoring：** The air compression station is unmanned, allowing remote monitoring of equipment operation status and on-site scenes, reducing the frequency of on-site inspections;
**● Automatic operation:** Intelligent control and automatic adjustment, without the need for manual start stop or equipment rotation, significantly reducing the workload ofO&Mpersonnel;
**● Automatic drainage:** The intelligent drain valve automatically discharges water at regular intervals, replacing manual water discharge and saving manpower.
**8.3 Extend equipment lifespan and reduce maintenance costs**
**● Balanced operation:** Run time balancing algorithm to avoid excessive wear and tear on a single device and extend its overall service life;
**Predictive maintenance:** Intelligent maintenance reminder+fault trend analysis, transforming "post fault maintenance" into "preventive maintenance" to reduce sudden failures;
**● Standardized operation:** Standardize remote control to avoid equipment damage caused by misoperation and reduce maintenance costs.
**8.4 Stable gas supply to ensure production safety**
**● Stable pressure:** Closed loop intelligent control ensures stable pipeline pressure within the set range, avoiding the impact of overpressure or underpressure on production;
**● Fault self-healing:** Automatic isolation of equipment failures and seamless switching of backup machines to ensure uninterrupted gas supply;
**● Safety monitoring:** Video surveillance+smoke/fire alarm, visual supervision of station building safety, eliminating safety hazards.
**8.5 Data driven, improving management level**
**Data Transparency:** Full quantity Data Acquisition and visual display, equipment operation status is clear at a glance, and management decisions are supported by data;
**Energy efficiency analysis:** Depth Data Analytics and reports accurately locate energy waste points, providing quantitative basis for energy-saving transformation;
**● Standardized management:** [Device full lifecycle Management](https://zhida.zhihu.com/search?content_id=280568614&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E5%85%A8%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E7%AE%A1%E7%90%86&zhida_source=entity)， Standardize and digitize processes to enhance overall management level.
**9、 System Function List**
| Serial number | function item | Functional Description | Remark |
| --- | --- | --- | --- |
| 1 | There are no blind spots in the video surveillance of the 51 # and 15 # air compressor stations | 8-channel high-definition cameras, fully covered station building, supporting smoke/fire detection |  |
| 2 | Remote control and data display of equipment | Remote start stop, loading/unloading, Real-time data display, device alarm function | Supports both automatic and manual modes |
| 3 | End pressure detection device | 6 pressure measuring points at the end of the pipeline network, collected byReal-timefor automatic control |  |
| 4 | Intelligent drain valve for automatic drainage | 13 drain valves for timed automatic drainage, with mechanical gate valves retained at the front end of the solenoid valves |  |
| 5 | Supervise road flow and pressure monitoring | Combining the existing flow meters and pressure Sensor on the energy management platform to achieve data collection and analysis | Utilize old existing signals |
| 6 | Smoke and fire alarm | Camera AI intelligent recognition, alarm linkage video pop-up window |  |
| 7 | Intelligent control of air compressor cluster | Based on automatic start stop, loading and unloading of pipeline pressure, constant pressure control |  |
| 8 | Equipment start stop priority algorithm | Run time balance+working condition adaptation, automatic rotation |  |
| 9 | Configuration visualization monitoring | Factory real scene configuration, equipment status color identification, pressure trend curve |  |
| 10 | Video Fusion Display | Integrated video configuration screen, alarm linkage switching |  |
| 11 | Device full lifecycle Management | Electronic records, maintenance reminders, and fault records |  |
| 12 | Data Storage and Analysis | Over 1 year of historical data, multidimensional reports, trend analysis |  |
| 13 | Third level permission management | Administrators/Operators/Browsers, Operation Traces |  |
| 14 | Third party system integration | Reserved API interface, supporting integration with energy management platforms, etc |  |
**Shanghai DAQ-IoTNetwork Technology Co., Ltd**  
**DAQ-IoT makes Data Acquisition simpler**
*This plan is a customized technical solution, and the specific configuration can be adjusted according to the actual situation on site and customer needs.*