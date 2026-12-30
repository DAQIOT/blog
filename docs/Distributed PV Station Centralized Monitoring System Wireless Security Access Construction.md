<https://zhuanlan.zhihu.com/p/715549196>
[Distributed PV centralized monitoring system](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=1&q=%E5%88%86%E5%B8%83%E5%BC%8F%E5%85%89%E4%BC%8F%E9%9B%86%E4%B8%AD%E7%9B%91%E8%A7%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Wireless Security Access Area Construction Project - Shanghai DAQ-IoT Network Technology and Data Access Technology Solution
1. General Provisions
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. （1） This technical specification is applicable to the wireless security access area construction project of the distributed PV centralized monitoring system - equipment procurement and data access (hereinafter referred to as the "PV data acquisition IoT project").
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7f/7fa8ecf73aa2eaa5.jpg)
（2） This technical specification provides the minimum technical requirements and does not specify all technical details, nor does it fully quote relevant standards and specifications. The respondent should provide high-quality products and corresponding services that comply with this technical specification and industrial standards, and must meet the requirements of mandatory national safety, environmental protection, and other standards and specifications.
（3） The wireless security access area technology provided by the respondent should be mature, reliable, advanced, and proven to be a fully mature and reliable technical service through operational practice.
（4） The respondent shall fully guarantee the security, reliability, data integrity, and superiority of the wireless security access area construction project.
（5） If the respondent does not raise any objections in writing to the provisions of these technical terms, it means that the technical services provided by the respondent fully comply with the requirements of these technical terms.
（6） Any matters not covered in these technical terms shall be determined through consultation between both parties.
（7） When there is a contradiction between the standards implemented by the respondent and the standards listed in this specification, national standards and industry standards shall be followed. In the absence of such standards, special explanations must be provided and corresponding risks must be borne.
（8） This specification requires that the documents and materials provided by the respondent be in Chinese version.
（9） All construction involved in this technical specification will not have any adverse effects.
2、 Project Overview
XX company has deployed a distributed PV centralized monitoring system based on wireless networks, data aggregation, data storage, and application servers for the internal network of the centralized control center. Due to the lack of fiber optic cable laying conditions or high fiber optic cable laying costs in some stations, in order to achieve large-scale access and monitoring control of distributed power sources under the company's jurisdiction, it is necessary to use wireless access methods to achieve unified monitoring and control of household and commercial distributed power stations. Due to the wireless mode being an external network, it is not possible to directly access the high security level of the centralized control center intranet. Therefore, it is necessary to follow the principles of "security zoning, network specificity, horizontal isolation, and vertical authentication" to construct a wireless security access area, implement anti intrusion and anti theft measures in the centralized control center, meet the security requirements of the centralized control center, ensure that on-site and centralized personnel can access distributed PV operation data at any time, anywhere, and safely, timely handle equipment failures, and provide reliable guarantees for the future access of centralized control center data to the power grid dispatch.
By constructing a distributed PV centralized monitoring system wireless security access area, it is possible to securely encrypt and transmit data wirelessly from the station to the central control center, achieving secure isolation between the central control center and the external network, ensuring data security of the central control center, and achieving network security monitoring and management in the wireless security access area, comprehensively enhancing the prevention and control goals of "effective blocking of external intrusion, effective isolation of external interference, effective containment of internal intervention, and effective control of security risks".
3、 Service scope
The service scope of this PV data acquisition IoT project includes data access management, data processing management, network security management[Cloud platform data access](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=1&q=%E4%BA%91%E5%B9%B3%E5%8F%B0%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%85%A5&zhida_source=entity)Procurement of software and Hardware materials. By accessing, encrypting, isolating, and managing network security of station data, secure access to station data collection is achieved.
4、 Standards and specifications
This technical specification is formulated with reference to the following standards, and the respondent shall comply with the requirements of this technical specification. Requirements not specified in this technical specification shall be implemented in accordance with the following standards. The standards implemented by the respondent should meet the specifications and standards listed below.
GB/T 22239-2008 Information Security Technology - Basic Requirements for Security Level Protection of Information Systems
GB/T 22240-2008 Information Security Technology - Information System Security Level Protection Grading Guide
GB/T 25058-2010 Information Security Technology - Implementation Guidelines for Information System Security Level Protection
GB/T 25070-2010 Information Security Technology - Technical Requirements for Security Design of Information System Level Protection
Order No. 14 of the National Development and Reform Commission of the People's Republic of China on Safety Protection Regulations for Power Monitoring Systems
《[Regulations on Safety Protection of Power Monitoring System](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=2&q=%E7%94%B5%E5%8A%9B%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E8%A7%84%E5%AE%9A&zhida_source=entity)》(Order No. 14 of the National Development and Reform Commission)
《[Information security level protection](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=1&q=%E4%BF%A1%E6%81%AF%E5%AE%89%E5%85%A8%E7%AD%89%E7%BA%A7%E4%BF%9D%E6%8A%A4&zhida_source=entity)Management Measures "(Gongtongzi (2007) No. 43)
State Energy Security [2014] No. 317 Network and Information Security Management Measures for the Power Industry
General Plan for Safety Protection of Power Monitoring System (Guoneng Security [2015] No. 36)
Regulations on Network Security Operation and Management of State Grid Corporation of China's Power Monitoring System (Trial) "Tiaowang'an (2017) No. 109
Standardized Management Requirements for Safety Protection of Power Monitoring Systems (Diaozi (2016) No. 102)
Guiding Opinions of the National Energy Administration on Strengthening Network Security Work in the Power Industry (Guoneng Security [2018] No. 72)
GBT 22239-2019 Information Security Technology - Basic Requirements for Network Security Level Protection
Note: All technical specifications and regulations shall be implemented in accordance with the latest released requirements.
5、 Technical requirements
（1） Develop feasible construction plans and emergency response plans for the project;
（2） The respondent is responsible for the data access management, data processing management, network security management, software for cloud platform data access, and procurement of materials related to theHardwaredata acquisition IoT project. By implementing secure access encryption, isolation, and network security management, on-site data collection and access can be achieved. The system architecture diagram is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/36/361d6ed827a48028.jpg)
1. **Data access management**
Visualize the data acquisition dashboard management interface for data access.
### 1) Data Acquisition and Processing Protocol Configuration
The universal industrial Data Acquisition system fully supports commonly used standard universal Protocol in power systems, such as IEC-60870-104, IEC-60870-101, Modbus, IEC-61850, etc.
Support the conversion of station data into customized solutions that meet the requirements of the distributed PV centralized monitoring system in the central control center[MQTTProtocol](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=1&q=MQTT%E5%8D%8F%E8%AE%AE&zhida_source=entity)At the same time, it supports parsing MQTT data sent by the centralized monitoring system of the centralized control center's distributedPV, and forwarding it to the station in the standard power protocolProtocol.
The collection capability shall not be lower than all data that can be collected by the local monitoring system of PV station. The content of Data Acquisition includes but is not limited to the following: voltage, current, active power, reactive power, frequency, power factor of high-voltage equipment (parallel lines, collection lines, station transformers, feeder lines, etc.), and operation information of PV area equipment (inverters, box transformer measurement and control, meteorological stations, etc.);PVOperation status, displacement information, alarm and protection action information, communication status, etc. of on-site equipment; The electricity data of the gateway meter and other electricity meters.
Support functions such as data addition, subtraction, sorting, computation, and synthesis.
Through theData Acquisitionmanagement machine and data forwarding management machine, it is possible to view the communication point table andReal-timedata of each power station, record various operational information of the power station, and record remote control or adjustment instructions issued by the centralized control station.
The data forwarding management machine not only supports forwarding data to the centralized control platform, but also reserves interfaces for forwarding data to other platforms.
### 2) Operation and Control Configuration
Configure the PV substation to receive and execute switch control and inverter power adjustment commands from the monitoring center, and achieve forwarding configuration of control instructions for grid connected switches, high-voltage switches, and inverters.
### 3) Positive and reverse isolation data transmission configuration
1. Positive isolation  
   Positive isolation is used for transmitting data from the internal network to the external network direction. Positive isolation can transmit unidirectional information according to the requirements of network protection.
2. Reverse isolation
Reverse isolation is used to transmit data from the external network to the internal network, and cannot transmit TCP or UDP packets. It can only transmit files.
### 4) Firewall data transmission configuration
Configure a firewall to achieve secure data transmission between the data forwarding server in the wireless secure access area and the data aggregation server of the distributed PV centralized monitoring system in the central control center.
### 5) Data link
Data Acquisition Gateway communicates with each distributed PV power station through a wireless private network. The central control center applies for a fixed IP address from the operator for link building with the wireless routers (with embedded 5G wireless network cards) of each PV station. The network requirements of the central control center are:
1. There is a fixed public IP address;
2. The bandwidth requirement for the secure access area is 500Mbps.
3. The IoT card of the industrial and commercial distributed station and the fixed IP address of the centralized control center are in the same private network.
4. **Data processing management**
Visualize the management interface for data processing.
### 1) Operating environment management
In order to configure, schedule, monitor and switch system tasks, a process scheduling management system should be provided, which manages and controls the processes running in each network node of the system, and provides a complete operation management interface display mechanism to manage and monitor the system's operation status across the entire network.
In order to achieve Real-time monitoring of nodes, the system adopts an online state configuration method. Firstly, each node and its attributes in the network are generated, and then the changed network configuration is sent to the running nodes through the network, so that the network runs according to the new configuration.
### 2) Management of Graph Model Point Table
Considering[distributed PV power station](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=2&q=%E5%88%86%E5%B8%83%E5%BC%8F%E5%85%89%E4%BC%8F%E7%94%B5%E7%AB%99&zhida_source=entity)There are many access sites, and the pressure of data and point table modeling is high. The system should provide a comprehensive graphic management tool that integrates drawing and database entry functions. During drawing, partial database input can be automatically and intelligently completed to reduce on-site workload and improve work accuracy.
The system provides a visual point table editing tool that facilitates the addition, copying, deletion, and modification of point tables. It can quickly configure point tables for inverters and transformer boxes of the same model, providing efficient access to power station data.
### 3) Data Acquisition Function
The transmission of system data should adopt an efficient data block transmission mechanism, with data blocks serving as the smallest unit of communication. TheGatewaylaunched by theShanghai DAQ-IoTnetwork allows users to customize the collection frequency and package it reasonably to improve collection efficiency. Data Acquisition Direct visualization configuration function, capable of adding, deleting, and editing sites or data points.
The system should support channel monitoring function, which can generate an alarm when a data transmission failure occurs at a certain data point or site, and notify the corresponding personnel to handle it.
Multiple redundancy methods should be supported. Support dual link redundancy, with redundancy switching time less than 3 seconds.
The data IoT collection cycle, method, parameters, etc. can be defined online and should support multiple commonly used protocols both domestically and internationally, allowing for flexible and convenient configuration of new protocols.
Analog and state data should have quality and source labels. The analog quantity can set the full code value, offset, and zeroing range. Capable of converting and checking engineering quantities of analog data in binary or BCD code.
### 4) Data processing function
### a) Analog data processing
Analog data processing mainly includes:
Quantity conversion. Reasonable range check: When the remote measurement exceeds the reasonable range set by the user, the Real-time database will not be refreshed.
Take the absolute value.
The symbol can be reversed, and the polarity of the analog quantity can be easily modified.
Stop updating/restoring (for individual plants, devices, or measurement points).
Prohibit remote adjustment and unlock (for individual plants or measurement points).
Related remote signal processing.
Related telemetry processing.
### b) State quantity data processing
State variable data processing mainly includes:
Polarity processing of state variables.
State change handling and alarm.
Dual position remote signaling processing and alarm.
Related remote signal processing and alarm.
Signal retention processing.
Signal synthesis.
Stop updating/restoring (for individual plants, devices, or measurement points).
Prohibit remote control/unlocking (for individual plants or measurement points).
### c) Electricity measurement data processing
The processing of electrical measurement data mainly includes:
Stop updating/restoring (for individual plants, devices, or measurement points).
Verification of abnormal values in electrical measurements.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c96244ff44020d82.jpg)
### 5) Data monitoring function
Provide a backend Real-time data viewing tool, which can view the Real-timeData Acquisitionand data refresh time uploaded by each power station.
It can display the channel connection status between the centralized control data receiving server and each power station.
It is possible to display the communication point table and Real-time data (including remote signaling, telemetry, power consumption, etc.) of multiple power stations simultaneously in the form of a TAB page, making it convenient for the monitoring center to view the data of multiple power stations simultaneously.
Provide point table and Real-time data search function for easy searching and locating of data points.
### 6) Data forwarding function
The system has the ability to forward data to third parties and provides multiple data interfaces. According to the standard power communication Protocol, it can simultaneously send Real-time data with different requirements to multiple systems.
The uploaded information can be customized according to the requirements of the centralized control center. In addition to the centralized control center, interfaces can be reserved for other systems to facilitate later access to substation information.
Protocol conversion. The data forwarding function supports converting station data into customized MQTT (Protocol) that meets the requirements of the distributed PV centralized monitoring system in the central control center. At the same time, it supports parsing the MQTT (Protocol) data sent by the distributed PV centralized monitoring system in the central control center and forwarding it to the station in the standard power protocol (Protocol).
**7) System deployment diagram**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/91/91ef907fdc7627fe.jpg)
**(3) Network Security Management**
### 1) Asset Management
Complete the access configuration of collection objects such as switches, servers and workstations, firewalls, isolation devices, and monitoring devices to achieve equipment information collection.
### 2) Alarm settings
It is possible to configure the reporting alarm information for each device.
### 3) Alarm monitoring
Realize the viewing of monitoring device alarm events, and filter and view alarm information based on time, asset name, keywords, etc.
### 4) Communication management
Implement clock synchronization for monitoring devices and configure communication ports for collection objects.
### 5) Log management
Ability to view log information, and filter and view logs based on time, keywords, log type, log level, etc.
**(4) Cloud platform data access**
Implement cloud platform data access function. After obtaining the data from the inverter manufacturer's cloud platform, forward the HTTP network Protocol to the power 104 Protocol and forward it to the Data Acquisition server.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bc/bcd8cc7055597e89.jpg)
1) The existing distributed PV centralized monitoring system has been retrofitted with cloud platform data access functionality and can be deployed separately on cloud platform data access servers for operation.
2) Develop access functions for other cloud platforms that have not been connected.
3) Develop the function of converting network Protocol into electricity 104 Protocol.
4) Implement data interface between cloud platform access software and secure zone Data Acquisition server.
6、 Construction period and quality assurance requirements
（1） Construction period requirement: Distributed PV centralized monitoring system wireless security access area construction project - equipment procurement and data access.
（2） Quality assurance requirements: The data access management, data processing management, network security management, cloud platform data access, and other data stability, integrity, andReal-timerequirements should be guaranteed.
Bill of Quantities (BOQ)
| Serial number | project | Specification and model | unit | quantity of work | Remark |
| --- | --- | --- | --- | --- | --- |
| 1 | Data Acquisition Server | Domestic brand, rack mounted server, height ≤ 2U. Equipped with 2 Kunpeng 920-5220 processors (each CPU, ≥ 32 physical cores, main frequency 2.6GHz); 512GB memory, supporting 16 memory slots; 2 \* 480G SSD hard drive, standard with 2GB RAID card, can support configuring 12 SATA/SAS hard drives with 3.5-inch shelves; Comes standard with 2 900W AC power supplies; No DVD available; Guide rail style. | Tai | 1DAQ-IOT | Including domestic operating systems |
| 2 | Positive isolation device | Domestic brand, packet throughput ≥ 470Mbps, data forwarding delay ≤ 1ms; Having the inspection report from State Grid Electric Power Research Institute. | Tai | 1 |  |
| 3 | Reverse isolation device | Domestic brand, reverse isolation device, data packet throughput ≥ 470Mbps, data signature rate ≥ 186 times/second; possess[State Grid Electric Power Research Institute](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=2&q=%E5%9B%BD%E7%BD%91%E7%94%B5%E5%8A%9B%E7%A7%91%E5%AD%A6%E7%A0%94%E7%A9%B6%E9%99%A2&zhida_source=entity)Inspection report. | Tai | 1 |  |
| 4 | Vertical encryption device | Domestic brand, 1) Maximum concurrent encrypted tunnel count: 1024; 2) 100M LAN， Tunnel establishment delay<1s; 3) plaintext packet throughput: ≥ 1600Mbps; 4) Password packet throughput: ≥ 460Mbps; 5) Packet forwarding delay:<1ms; 6) Full load packet dropout rate: 0. Having inspection report from State Grid Electric Power Research Institute. | Tai | 2DAQ-IOT | 1 for secure access area, 1 for cloud platform access encryption |
| 5 | Data forwarding server | Domestic brand, rack mounted server, height ≤ 2U. Equipped with 2 Kunpeng 920-5220 processors (each CPU, ≥ 32 physical cores, main frequency 2.6GHz); 512GB memory, supporting 16 memory slots; 2 \* 480G SSD hard drive, standard with 2GB RAID card, can support configuring 12 SATA/SAS hard drives with 3.5-inch shelves; Comes standard with 2 900W AC power supplies; No DVD available; Guide rail style. | Tai | 1 | Including domestic operating systems |
| 6 | firewall | Domestic brand, 1U rack structure; Standard configuration includes 6 10/100/1000 Base-T copper ports; Equipped with one expansion slot; Equipped with 2 USB interfaces; Standard configuration includes one pair of Hardware bypass interfaces; Configure AC redundant power supply; Throughput ≥ 0.6Gbps, concurrent connections ≥ 800000, new connections ≥ 38000 per second; Equipped with IPsec VPN function, redundancy function, and NAT function; Support the log specification of document No. 1084 for electricity. | Tai | 1DAQ-IOT |  |
| 7 | Monitor | Domestic high-quality, 27 inch display, resolution ≥ 2560x1440, refresh rate ≥ 170Hz, response time ≥ 1ms. | Tai | 1DAQ-IOT | Placed in the centralized control duty room, used to display security event alarm information in the safety zone. |
| 8 | Remote switch for computer room equipment | Domestic high-quality, 17 inch display, resolution ≥ 1280x1024, working voltage: AC 90~264V, DC12V. | Tai | 1DAQ-IOT | Data access and processing management software used to display secure areas |
| 9 | switch | Domestic brand access switch: Switching capacity ≥ 1.28Tbps; Packet forwarding rate ≥ 426Mpps; Support business expansion slots ≥ 1, support 24 gigabit electrical ports, and configure dual power supplies; Supports MAC table entries ≥ 32K. | Tai | 2DAQ-IOT。com |  |
| 10 | router | Domestic brand router: packet forwarding capability ≥ 220Mpps; Module slots ≥ 8, machine height ≤ 2U, support power redundancy, power supply ≥ 2; The power supply, fan, and board are highly reliable and support hot swapping, without the need for configuration commands; Hot swappable function of the board; Support SAC application blocking, URL filtering, and firewall functions. | Tai | DAQ-IOT |  |
| 11 | cabinet | Dimensions (width \* depth \* height) 600 \* 1200 \* 2000mm, flat mesh door, front door single opening, rear door double opening, excluding side panels, movable wheels, and support feet, configuration: 1. 50 sets of matching screws and nuts, 2. 2. Standard with 2 vertical wiring boards; Comes standard with 2 sets of PDU mounting boards; 4. Standard windshield. | cover | 1DAQ-IOT |  |
| 12 | [Type II Network Security Monitoring Device](https://zhida.zhihu.com/search?content_id=247140811&content_type=Article&match_order=1&q=II%E5%9E%8B%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8%E7%9B%91%E6%B5%8B%E8%A3%85%E7%BD%AE&zhida_source=entity)(including probe) | Collecting information throughput ≥ 2000 pieces/s; supporting monitoring object quantity (total number of monitoring objects inside and outside assets) ≥ 500, supporting network security management platform quantity ≥ 10; The processing time for uploading event information is ≤ 1s; the processing time for remote retrieval is ≤ 3s; it supports local storage of collected information, saving at least 6 months of collected information, and can store at least 7 million event records; Support local storage for uploading event information, saving uploaded event information for at least 12 months; The number of local log audit records is ≥ 300000; Through IRIG-B synchronization, the time accuracy is ≤ 1ms, and through SNTP synchronization, the time accuracy is ≤ 10ms; without external clock source calibration, the 24-hour timekeeping error does not exceed 1s; the mean time between failures (MTBF) is ≥ 30000h. | Tai | 1 | Contains 2 probes. |
| 13 | server | 2288HV5 server, 8 \* 2.5 disks, 2 \* Intel Xeon Gold 5220R (2.2GHz/24 Core/150W) processor, 10 \* 32G DDR4 3200 memory, 480G \* 2 SSD, 6 \* 1.2T SAS 10K 2.5 hard drive, SR430C-M 1G (LSI3108) SAS/SATA RAID card-RAID0,1,5,6,10,50,60-12Gbs-1GB Cache, two port 1GbE Gigabit Ethernet card, two port 10GbE 10G Ethernet card, 2 \* 900W power rail. | Tai |  |  |
| 14 | Network Security Workstation | Commercial, i7-12700F 32GB memory 1T mechanical+512G solid-state RTX A2000-6G independent, win11。 23.8 inches (1920 \* 1080). Containing keyboard mice. | Tai |  | Huawei or other domestic brands. Management software for installing Type II network security monitoring devices. |
| 15 | Cloud platform access server | 2288HV6 server, 8 \* 2.5 disks, 1 \* Intel Xeon Gold 5318Y (2.1GHz/20 Core/125W) processor, 4 \* 32GB DDR4 external frequency 3200 memory, 1.2T \* 2 SSDs, SR430C-M 2G (LSI3108) SAS/SATA RAID card-RAID0,1,5,6,10,50,60-12Gbs-1GB Cache, two port 1GbE Gigabit Ethernet card, 2 \* 900W power rail | Tai |  | To support data access for 10000 inverters, 2 servers are required. |
| 16 | Data access management software | Real site station data access management function, providing software for data access management, including: (1) high and low voltage station data access. Including Data Acquisition and processing Protocol configuration, operation and control configuration, isolation data transmission configuration, and firewall data transmission configuration functions. (2) Household cloud platform data access. | cover |  |  |
| 17 | Data processing management software | Implement management functions such as operating environment management, graph model point table management, protocol conversion, encryption and decryption for data access to secure areas, and provide software for data processing. | cover |  |  |
| 18 | Cloud platform access management software | Implement cloud platform data access function. After obtaining the data from the inverter manufacturer's cloud platform, forward the HTTP network Protocol to the power 104 Protocol and forward it to the Data Acquisition server. | cover | DAQ-IOT |  |
| 19 | Station IoT card traffic fee (including dedicated line) | The data fee for each station's IoT card (bound to a fixed IP address) for one year (with monthly data of ≥ 30G per card), including the data fee for the security zone dedicated line for one year. | Zhang Nian | DAQ-IOT | There are currently 27 connected cables, including 4 for Jinhu low voltage, 7 for Jinhu high voltage, and 15 for Huangqiao, including a one-year traffic fee for the safety zone dedicated line. |
| 20 | Implementation of IoT card replacement at the station | The secure access area requires the IoT cards of the station to be able to bind a fixed IP address in order to ensure secure data exchange with the secure area. The existing IoT cards of the station are non fixed IP cards. In order to connect station data to the secure access area, it is necessary to replace the existing non fixed IP IoT cards with IoT cards that can bind a fixed IP address. | Human · Heaven |  |  |
| 21 | Installation and debugging services | Installation and debugging of equipment and software | cover |  |  |