<https://zhuanlan.zhihu.com/p/2098743990585660308>
**catalogue**
1 Project Overview 1
1.1 Project Background 1
1.2 Construction Objective 1
1.3 Scope of Construction and Design Principles 1
2 Current situation and demand analysis 2
2.1 Current situation on site 2
2.2 Existing Problems 2
2.3 Functional Requirements 3
2.4 Non functional Requirements 3
3 Overall Plan Design 3
3.1 Overall System Architecture 3
3.2 Technical Route 4
3.3 Network Topology and Data Flow 5
4 On site Data Acquisition Plan 5
4.1 Inverter[Data Acquisition Principle](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%8E%9F%E7%90%86&zhida_source=entity)5
4.2 Selection of Collection Equipment 5
4.3 Design of Data Collection Items 6
4.4 On site renovation and wiring 6
5 Platform Function Design 7
5.1 Real-time Monitoring 7
5.2 Historical Data and Curve 7
5.3 Alarm Management 7
5.4 Statistical Reports and Energy Consumption Analysis 7
5.5 User and Permission Management 7
6 Remote Monitoring Application 8
6.1 Computer Browser (Web End) 8
6.2 Mobile App End 8
7 System Security and Reliability 8
8 Deployment Implementation Plan 8
8.1 Implementation Steps 8
8.2 Project Schedule 9
8.3 Testing and Acceptance 9
Appendix A Site Photos 11
Appendix B Frequency Converter Collection Point Table (Example) 15
## Project Overview
### 1.1 Project Background
The frequency converter is the core of the transmission control of production line equipment, and its operating frequency, current, bus voltage, fault codes and other parameters directly reflect the operating status and energy consumption level of the equipment. In the existing poultry slaughtering and processing production line, multiple frequency converters of different brands (covering[Delta](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E5%8F%B0%E8%BE%BEDELTA&zhida_source=entity)Zhengtai CHNT, Envision INVT, SUNYE, CHiNSC, WENLE, ALPHA, etc., respectively drive various workstation equipment such as chains, hot claws, hair removal and flocking, melon unloading, segmentation, pre cooling, wells, nail machines, and pressure rollers.
At present, the frequency converter only supports local panel operation and local viewing, and the equipment operation data is scattered on the panels of each frequency converter, making it impossible to collect Real-time. Management personnel are unable to timely grasp whether the transmission equipment in each section of the production line is operating normally, whether there are fault alarms, and how the energy consumption level is. After a fault occurs, it often requires manual inspection in front of the cabinet one by one. The efficiency of troubleshooting is low, the response is not timely, and historical data is missing, making it difficult to support Device Management and energy consumption analysis.
To change the above situation, Shanghai DAQ-IoT Network Technology Co., Ltd. relies on its own industrial Protocol to convert Data Acquisition Gateway and IoT cloud platforms, and designs a set of IoT for this project[Variable frequency drive Data Acquisition Remote Monitoring system](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E5%8F%98%E9%A2%91%E5%99%A8%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)The system collects key operating parameters of each frequency converter and uploads them to the cloud platform without changing the existing frequency converter and production line control logic, achieving "computer browser+mobile app" anytime and anywhere, comprehensively improving equipment observability and efficiency.
### 1.2 Construction Objectives
The construction objectives of this project include: firstly, Real-time collecting key data such as operating frequency, output current, bus voltage, operating status, and fault codes of frequency converters at each workstation; The second is to achieve multi terminal Remote Monitoring through mobile apps and computer browsers, allowing users to monitor device operation status anytime and anywhere; Thirdly, establish a historical database that supports curve queries, statistical reports, and energy consumption analysis; The fourth is to implement fault alarm and message push, and shorten the fault response time; The fifth is to provide data foundation for subsequent equipment health management and energy-saving optimization.
### 1.3 Scope of Construction and Design Principles
The construction scope covers the deployment of on-site frequency converters Data Acquisition and Gateway, cloud platform construction, Remote Monitoring terminal (mobile app and computer browser), as well as supporting installation, debugging, and training services.
The design principles are as follows: firstly, it is safe and reliable. Data Acquisition adopts non-invasive access, does not change the existing electrical control and protection logic, and the communication link has safety protection; Secondly, it is compatible and open, supporting multiple brands of frequency converters and Modbus standard Protocol. The platform has an open data interface, making it easy for other devices to connect in the future; Thirdly, it is easy to use and convenient, with an intuitive interface between the mobile app and the browser, reducing the threshold for use; Fourthly, it is scalable, with a layered and decoupled system architecture that supports the expansion of the number and location scale ofGatewayaccording to the production line scale; The fifth is economic applicability, try to reuse existing cabinet resources as much as possible, and reduce renovation costs.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f5/f5fa369a85e59ce2.jpg)
## 2 Current situation and demand analysis
### 2.1 Current situation on site
After on-site investigation, multiple frequency converters of different brands and power levels are centrally installed in the frequency converter cabinet. The on-site control cabinet is used for centralized installation, and there are a large number of power and signal cables arranged inside the cabinet. The frequency converter drives the following workstation equipment: chain conveyor (one hanging chain, seven hanging chain), hot claw hot hair, hair pulling and flocking (breast hair machine, flocking machine controlled by cold machine, stable cold machine controlled by cold machine), melon unloading machine, thermal segmentation and dividing instrument (east), pressure roller feed, tapping head, nail machine, No. 6 stable quasi, working well, pre cooling, etc. The production line process covers the entire process of poultry slaughtering and processing.
The brands and main application stations of on-site frequency converters are shown in the table below.
Table 2-1 Distribution of on-site frequency converter brands and application workstations
| Inverter brand | Main application workstations/equipment | communication capability | Remark |
| --- | --- | --- | --- |
| Delta | Pressure roller in, hot claw, tapping head, dividing device (east), hot cutting | RS485 standard Modbus | The frequency converter supports remote frequency setting |
| Chint CHNT | Pre cooling, working well, multi circuit equipment | RS485 standard Modbus | Including SLP100 and other series |
| INVT, INVT | Unloading machine, seven hanging chain, etc | RS485 standard Modbus | — |
| SUNYE | One hanging chain, two points outside, leaving two pallets inside, etc | RS485 standard Modbus | Digital panel display |
| CHiNSC | Chest hair machine, flocking cooler control, etc | RS485 standard Modbus | — |
| WENLE/ALPHA/Other | Stability and nail machine No. 6, etc | RS485 standard Modbus | Brand and model to be checked and verified on-site |
Explanation: The above table is preliminarily identified and organized based on on-site photos. The specific brands, models, quantities, and communication interfaces are subject to on-site inventory verification.
### 2.2 Existing Problems
One is that the data is not visible: the operating parameters of the frequency converter are stuck on the equipment panel and cannot be viewed remotely; Secondly, there is a lag in fault detection: equipment alarms can only be detected through manual inspections, lacking proactive alarms and message push notifications; Thirdly, there is a lack of historical data: there is no accumulated operational data, making it difficult to conduct equipment health analysis and energy consumption benchmarking; The fourth issue is the high cost of O&M: troubleshooting requires checking each unit in front of the cabinet, and the coexistence of multiple brands increases maintenance complexity; The fifth issue is extensive management: there is a lack of unified data dashboards and reports, making it difficult to quantify information such as equipment status, energy consumption, and utilization.
### 2.3 Functional Requirements
The system should meet the following functional requirements:
1. Real-time Monitoring: Online display of various frequency converter operating frequency, output current, output voltage, bus voltage, operating status and other Real-time data;
2. Historical query: Provides historical data storage and curve playback, supports querying by time period and device;
3. Fault alarm: Alarm for events such as over limit, shutdown, and fault codes Real-time, and notify through the mobile app push notification;
4. Statistical report: Generate statistical reports on runtime, start stop frequency, energy consumption, etc., and support export;
5. Energy consumption analysis: Analyze electricity consumption by workstation and production line to assist in energy-saving management;
6. Multi terminal access: supports remote access between computer browsers and mobile apps (iOS/Android);
7. Permission management: Assign viewing and operating permissions according to roles to ensure system security.
### 2.4 Non functional Requirements
Non functional requirements include: the system has high reliability, Gateway supports network interruption and local caching, and data is not lost due to network interruption; Capable of security, communication encryption, permission isolation, and log tracking; Equipped with Scalability, supporting smooth access to more devices and locations; Easy to use, with a simple interface and user-friendly operation; Economical, with controllable renovation costs and easy maintenance.
## 3 Overall Plan Design
### 3.1 Overall System Architecture
The system adopts the "on-site equipment layer -[Data Acquisition layer](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%B1%82&zhida_source=entity)The four layer architecture of network transport layer platform application layer is shown in Figure 1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5f/5f9542b5eef16624.jpg)
Figure 1 Overall architecture diagram of the frequency converter Data AcquisitionRemote Monitoringsystem
On site equipment layer: The frequency converters at each workstation of the production line are connected via RS485 bus [Modbus RTU](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity) Protocol networking, and can also expand sensing devices such as AC/DC current and voltage Sensor, power collection and monitoring devices.
Data Acquisition layer: using [IOT](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=IOT&zhida_source=entity) Gateway Industrial Protocol converts Data Acquisition Gateway to Modbus data from the frequency converter [MQTT](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) +Upload to the cloud platform in JSON format, or use the DAQ for IIOT edge Data Acquisition system to undertake larger scale Data Acquisition storage and processing.
Network transport layer: Industrial Ethernet, 4G wireless, or WiFi wireless methods are selected according to the site conditions, and the collected data is encrypted and uploaded to the cloud platform through MQTT/TCP.
Platform application layer: relying on[Data acquisition cloud platform](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)(IoTIndustrial Data Center) realizes data storage, processing, and visualization, supporting multi terminal access through computer browser web, mobile app (iOS/Android), and on-site large screen/data acquisition dashboard.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f8358812b8503d6f.jpg)
### 3.2 Technical roadmap
The technical route adopts the standard industrial IoT data link: frequency converter (Modbus RTU slave) → Data Acquisition Gateway (Modbus master, Protocol conversion) → cloud platform (MQTT access, data parsing and storage) → application terminal (web/mobile app). The overall system follows the Modbus RTU fieldbus, MQTT message and JSON data exchange format, with good openness and universality, supporting integration with any mainstream cloud platform and configuration software.
### 3.3 Network Topology and Data Flow
The on-site frequency converter RS485 bus is connected to Data AcquisitionGateway, and Gateway is connected to the site nearby[Industrial Ethernet Switches](https://zhida.zhihu.com/search?content_id=286347647&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E4%BB%A5%E5%A4%AA%E7%BD%91%E4%BA%A4%E6%8D%A2%E6%9C%BA&zhida_source=entity)For workshops without wired network conditions, Gateway has a built-in 4G module that uploads data through mobile networks; The data is uploaded to the data acquisition cloud platform through an encrypted channel. After the platform completes parsing, storage, and alarm judgment, it pushes the Real-time data and alarm messages to the mobile app and browser. Both on-site personnel and management personnel can access remotely through authorized accounts, and the data flow is fully closed-loop and controllable.
## 4 On site Data Acquisition plan
### 4.1 Principle of frequency converter Data Acquisition
Frequency converters generally support RS485 communication interfaces and follow Modbus RTU Protocol, providing operating parameters and status information to the outside world through the Holding Register. Data AcquisitionGatewayAs a Modbus master, it polls the addresses of each frequency converter according to a set cycle, reads its operating frequency, set frequency, output current, output voltage, bus voltage, output power, operating status word, fault code, cumulative operating time and other register data, parses and uploads them in JSON format.
It should be noted that there are differences in the definition of register addresses for different brands of frequency converters. When officially implemented, it is necessary to check and determine the point table based on the communication manual of each brand of frequency converter, and the on-site measured data shall prevail.
### 4.2 Selection of collection equipment
The core acquisition device of this scheme is the IOT Gateway Industrial Protocol conversion Data AcquisitionGateway. This Gateway supports Modbus to MQTT+JSON conversion, can be configured with an interface, and independently collects data from mainstream brand frequency converters, PLCs, Modbus instruments, and DLT645 smart meters; Supports RS232/485/422 serial ports and Ethernet, 4G, WiFi networking methods; Supports multiple reporting methods such as MQTT/TCP/UDP/HTTP, and can be integrated with any IoT cloud platform and configuration software. The main characteristic parameters are shown in the table below.
Table 4-1 Main Parameters of IOT Gateway Industrial Protocol ConversionData AcquisitionGateway
| project | Technical parameters |
| --- | --- |
| power supply method | 9~24V wide voltage (positive inside and negative outside, standard power socket/two-wire terminal method) |
| working power consumption | Less than 5W |
| Serial port type | RS232/RS485/RS422 (dual 485485A/485B) |
| Communication Protocol | MQTT / TCP / UDP / HTTP / Modbus RTU， Can customize other Protocol |
| Internet connection method | Industrial Ethernet (WAN/LAN × 2), 4G, WiFi |
| Reporting format | Modbus → MQTT + JSON |
| working temperature | -40~85℃ |
| Overall dimensions | 109×87×45mm |
For scenarios that require simultaneous monitoring of the input side electrical energy of the frequency converter, the deployment of AC/DC current and voltage Sensor (DC4~20mA/0~5V/0~10V or RS485 output) or multi loop AC wireless voltage and current Sensor (power collection monitor) can be expanded to achieve the collection of electrical parameters such as voltage, current, power, and electricity consumption monitoring.
### 4.3 Design of Data Collection Items
For frequency converters, it is recommended to collect key data items as shown in the table below. The actual register address shall be based on the communication manual of each brand of frequency converter.
Table 4-2 Key Acquisition Data Items of Frequency Converter (Example)
| data item | Explanation | Typical registers/addresses | Purpose |
| --- | --- | --- | --- |
| Operating frequency (Hz) | Current output frequency of the frequency converter | Function code/register (subject to manual) | Real-time Monitor the operating status |
| Set frequency (Hz) | Target setting frequency | Function code/register (subject to manual) | Compare settings and operation |
| Output current (A) | Current on the output side of the frequency converter | Function code/register (subject to manual) | Load and overload monitoring |
| Output voltage (V) | Voltage on the output side of the frequency converter | Function code/register (subject to manual) | Power supply status |
| Bus voltage (V) | DC Bus Voltage | Function code/register (subject to manual) | Power abnormality warning |
| Running status word | Run/Stop/Reverse/Fault, etc | Status word register (subject to manual) | Equipment start stop monitoring |
| Fault code | Latest fault code | Fault register (subject to manual) | Fault alarm location |
| Accumulated running time | Accumulated power on/operating time | Register (subject to manual) | Equipment lifespan and maintenance |
### 4.4 On site renovation and wiring
The on-site renovation follows the principle of "not changing the control logic and not damaging the original circuit": firstly, connect each frequency converter to an RS485 communication line (A/B dual line) and set a slave station address, and merge it into the RS485 bus inside the frequency converter cabinet; The second is to connect the bus to the COM1/COM2 serial port of Data AcquisitionGateway, which is installed nearby in the cabinet or on the cabinet side, using a 9-24V DC power supply; Thirdly, according to the on-site network conditions, Gateway can be connected to the switch through Ethernet cables or connected to the network using 4G modules; The fourth is to configure the communication parameters of the frequency converter (baud rate, data bits, parity bits, slave address) and the Gateway collection point table.
On site construction must be carried out under power-off conditions, following electrical safety regulations to ensure reliable grounding of the communication line shielding layer, separate wiring of power and signal lines, and avoid electromagnetic interference affecting communication stability.
## 5 Platform Function Design
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ff/ffd7661073803624.jpg)
### 5.1 Real-time Monitoring
The platform visually displays the operating status of each frequency converter Real-time, including operating frequency, output current, bus voltage, running/stopping/fault status, etc. It supports multiple presentation methods such as equipment list, status card, Real-time numerical curve, etc; Abnormal devices are alerted with a clear target recognition prompt, click to view detailed parameters.
### 5.2 Historical data and curves
The platform persistently stores collected data, supports querying historical data by device and time period, and draws operating curves to compare different operating conditions during different time periods; Support curve scaling, multi curve stacking, and data export, providing a basis for equipment operation analysis and fault tracing.
### 5.3 Alarm Management
The platform provides two types of mechanisms: threshold alarm and event alarm. Threshold alarm judges anomalies such as exceeding the upper limit and falling below the lower limit; Event alarms trigger events such as shutdowns, fault codes, and communication interruptions. After the alarm is generated, the platform promptly notifies relevant personnel through mobile app push notifications, SMS, and other methods, and keeps alarm records, supporting alarm confirmation and processing in a closed loop.
### 5.4 Statistical Reports and Energy Consumption Analysis
The platform automatically generates statistical reports on daily, weekly, and monthly operating hours, start stop frequency, and failure frequency. It also supports statistics on the electricity and energy consumption of frequency converters and supporting equipment by workstation and production line, forming energy consumption analysis charts to assist management personnel in identifying high energy consuming equipment and abnormal energy consumption, and providing data support for energy-saving optimization.
### 5.5 User and Permission Management
The platform supports multi-user and multi role management, assigning viewing and operation permissions based on roles to achieve permission isolation; Operation logs and data traceability ensure system security and accountability.
## 6 Remote Monitoring application
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3c/3c30f595cd9e9ad7.jpg)
### 6.1 Computer Browser (Web End)
Management personnel can access the data acquisition cloud platform through a computer browser and view modules such as global device overview,Real-timedata, historical curves, alarm centers, and statistical reports without installing a client; Support filtering and viewing by workshop, workstation, and equipment dimensions; Support large screen display, which can project the overall operating status to the workshop or office area large screen, achieving centralized and visual control.
### 6.2 Mobile App End
The system is equipped with a mobile app (supporting iOS and Android), which allows administrators andO&Mpersonnel to view the device status, receive fault alarm notifications, view historical data and statistical reports at any time on their mobile devices. Even if not on site, one can quickly grasp the operation status of the production line equipment and respond to abnormalities, truly achieving "anytime, anywhere Remote Monitoring".
## 7 System Security and Reliability
The design of system security and reliability includes: firstly, Data Acquisition is non-invasive and does not change the original electrical control and protection logic; The second is communication encryption, where the upload channel uses encrypted transmission to prevent data from being stolen or tampered with; Thirdly, Gateway will continue transmission after network interruption. When the network is interrupted, data will be cached locally and automatically replenished after recovery to ensure data integrity; The fourth is permission control, authorizing by role and leaving traces of operations; The fifth is redundancy and backup. Cloud platform data is regularly backed up to ensure data security; The sixth is equipment level protection. Gateway adopts industrial grade design, wide voltage and wide temperature operation, and adapts to the on-site environment.
## 8 Deployment Implementation Plan
### 8.1 Implementation steps
1. On site investigation and point counting: Verify the brand, model, quantity, communication interface, and workstation correspondence of the frequency converter to form the final collection point table;
2. Scheme refinement and configuration design: Determine the bus networking, selection quantity, point table, and alarm strategy forGateway;
3. Equipment arrival and prefabrication: Gateway, Sensor, communication cables and other materials are in place and pre configured;
4. On site installation and wiring: power-off construction, completion of RS485 bus laying, Gateway installation, power supply and networking;
5. Joint debugging test: Configure the communication parameters of the frequency converter and the collection point table, check the accuracy of the data point by point, verify alarms and network disconnection continuation;
6. Platform deployment and training: Open accounts, configure dashboards and alarms on the cloud platform, and organize operational training;
7. Trial operation and acceptance: After the trial operation is stable, organize project acceptance and deliver documents.
### 8.2 Project schedule
The project implementation cycle is determined based on the number of on-site frequency converters and construction conditions, and can generally be divided into two stages: the first stage is to complete the deployment and data integration of Hardware, and achieve the basic Remote Monitoring; The second stage is to deepen the platform's functionality and configure statistical reports. The specific construction period shall be subject to the contract agreement.
### 8.3 Testing and Acceptance
The test content includes: accuracy verification of each frequency converter Data Acquisition, upload and refresh of Real-time, integrity of historical data, alarm triggering and push, multi terminal access function, and verification of network disconnection and transmission continuation. Acceptance is based on test records and stable operation period, and the delivery content includes equipment list, point table, configuration document, operation manual, and acceptance report.
## 9 Expected Benefit Analysis
The expected benefits of this project include: firstly, improving the observability of equipment, Real-time mastering the operating status of transmission equipment in each section of the production line, and transforming "passive inspection" into "active monitoring"; The second is to shorten the fault response time, push the fault alarm Real-time, and reduce downtime losses; The third is to accumulate operational data, provide data support for equipment health management and preventive maintenance, and extend the service life of equipment; The fourth is to support energy consumption management, analyze electricity consumption by workstation and production line, identify high energy consuming links, and help save energy and reduce costs; The fifth is to improve management efficiency by reducing the frequency of on-site inspections and lowering the cost of manual labor for multiple platforms.
## Appendix A Site Photos
The following are photos of the on-site inspection of the frequency converter cabinet, reflecting the situation of centralized installation and coexistence of multiple brands of frequency converters.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f7/f702fad37b8ecda2.jpg)
Figure A.1 Inverter Cabinet Site (1): Delta, Chint and other multi brand inverters and workstation identification
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d7/d7006b04f3b476de.jpg)
Figure A.2 Inverter Cabinet Site (II): SUNYE Inverter, Chain, and Unloader Workstation
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f0/f0cca0b6b38da062.jpg)
Figure A.3: On site frequency converter cabinet (III): SUNYE, Envision, Chint, WENLE and other frequency converters
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c7/c78ca67f56c309bd.jpg)
Figure A.4 Inverter Cabinet Site (IV): Top and bottom arrangement of multiple inverters and control labels for each workstation
---
## Appendix B: Frequency Converter Collection Point Table (Example)
The following table is a template for compiling the collection point table. When it is officially implemented, it should be supplemented according to the brand and model of each frequency converter. The register address should be based on the communication manual of each brand.
Table B.1 Frequency Converter Collection Point Table (Example, subject to on-site verification)
| Serial number | Device Name | Brand | slave address | data item | register address | dimension | sampling cycle | Remark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | One hanging chain frequency converter | SUNYE | 1 | operating frequency | — | Hz | 2s | To be verified |
| 2 | One hanging chain frequency converter | SUNYE | 1 | Output current | — | A | 2s | To be verified |
| 3 | One hanging chain frequency converter | SUNYE | 1 | Operating status | — | — | 2s | To be verified |
| 4 | Seven link chain frequency converter | INVT | 2 | operating frequency | — | Hz | 2s | To be verified |
| 5 | Breast hair machine frequency converter | CHiNSC | 3 | operating frequency | — | Hz | 2s | To be verified |
| 6 | Pre cooled frequency converter | CHNT | 4 | operating frequency | — | Hz | 2s | To be verified |
Explanation: This table is an example template. Parameters such as station address, register address, and acquisition cycle need to be determined according to the actual situation during the on-site inventory and configuration stage. The final official point table confirmed by both parties shall prevail.