<https://zhuanlan.zhihu.com/p/2112247215456625990>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=288875677&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution professional provider, industrial Data Acquisition expert (professional account), Shanghai DAQ-IoT technology editor daq iot would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq-iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dd/dd2a47a7905861ad.jpg)
**Construction Plan**
Date of Compilation: December 2026
Version number: V1.0
**Table of Contents**
[Chapter 1 Project Overview 1](https://zhuanlan.zhihu.com/%5Cl)[1.1 Project Background 1](https://zhuanlan.zhihu.com/%5Cl)[1.2 Construction Objective 1](https://zhuanlan.zhihu.com/%5Cl)[1.3 Construction Content 1](https://zhuanlan.zhihu.com/%5Cl)[1.4 Design Basis 2](https://zhuanlan.zhihu.com/%5Cl)[Chapter 2 Requirement Analysis 2](https://zhuanlan.zhihu.com/%5Cl)[2.1 Site and Network Status 2](https://zhuanlan.zhihu.com/%5Cl)[2.2 Data Acquisition Requirement 2](https://zhuanlan.zhihu.com/%5Cl)[2.3 Transmission networking requirements 3](https://zhuanlan.zhihu.com/%5Cl)[2.4 Data Platform Requirements 3](https://zhuanlan.zhihu.com/%5Cl)[2.5 Safety and Reliability Requirements 3](https://zhuanlan.zhihu.com/%5Cl)[Chapter 3 Overall Design 3](https://zhuanlan.zhihu.com/%5Cl)[3.1 Design Principles 3](https://zhuanlan.zhihu.com/%5Cl)[3.2 Overall Architecture 4](https://zhuanlan.zhihu.com/%5Cl)[3.3 System Composition 4](https://zhuanlan.zhihu.com/%5Cl)[3.4 Comparison of transmission technology routes 4](https://zhuanlan.zhihu.com/%5Cl)[Chapter 4 Design of On site Data Collection and Transmission System 5](https://zhuanlan.zhihu.com/%5Cl)[4.1 On site Data Acquisition Design 5](https://zhuanlan.zhihu.com/%5Cl)[4.2 4G point-to-point transparent transmission network design 5](https://zhuanlan.zhihu.com/%5Cl)[4.3 Interface and Connection Design 5](https://zhuanlan.zhihu.com/%5Cl)[4.4 Collection Point Layout 6](https://zhuanlan.zhihu.com/%5Cl)[4.5 Power Supply, Lightning Protection, and Grounding 6](https://zhuanlan.zhihu.com/%5Cl)[Chapter 5 Data Platform Design 7](https://zhuanlan.zhihu.com/%5Cl)[5.1 Platform Architecture 7](https://zhuanlan.zhihu.com/%5Cl)[5.2 Data Acquisition and Access 7](https://zhuanlan.zhihu.com/%5Cl)[5.3 Data Visualization Display 7](https://zhuanlan.zhihu.com/%5Cl)[5.4 Alarm and Data Storage 7](https://zhuanlan.zhihu.com/%5Cl)[5.5 Platform Security and Permissions 8](https://zhuanlan.zhihu.com/%5Cl)[Chapter 6 Equipment Selection and Configuration List 8](https://zhuanlan.zhihu.com/%5Cl)[6.1 Selection of Main Equipment 8](https://zhuanlan.zhihu.com/%5Cl)[6.2 Equipment Configuration List 8](https://zhuanlan.zhihu.com/%5Cl)[6.3 Supporting Materials and Auxiliary Materials 9](https://zhuanlan.zhihu.com/%5Cl)[Chapter 7 Business Quotation 9](https://zhuanlan.zhihu.com/%5Cl)[7.1 Quotation Explanation 9](https://zhuanlan.zhihu.com/%5Cl)[7.2 Quotation Details 10](https://zhuanlan.zhihu.com/%5Cl)[7.3 Business Terms 10](https://zhuanlan.zhihu.com/%5Cl)[Chapter 8 Implementation and O&M 11](https://zhuanlan.zhihu.com/%5Cl)[8.1 Implementation Principles and Organization 11](https://zhuanlan.zhihu.com/%5Cl)[8.2 Implementation Schedule 11](https://zhuanlan.zhihu.com/%5Cl)[8.3 Installation and Debugging 11](https://zhuanlan.zhihu.com/%5Cl)[8.4 Acceptance 11](https://zhuanlan.zhihu.com/%5Cl)[8.5 Training and After sales 12](https://zhuanlan.zhihu.com/%5Cl)[Chapter 9 Advantages of the Plan 12](https://zhuanlan.zhihu.com/%5Cl)[Appendix A System Topology Diagram 13](https://zhuanlan.zhihu.com/%5Cl)
## Chapter 1 Project Overview
### 1.1 Project Background
Corridors and tunnels are enclosed or semi enclosed confined spaces with poor natural ventilation conditions, making it difficult for gases to diffuse. Once toxic and harmful gases leak and accumulate during homework or operation, the concentration may rise to a hazardous level in a short period of time, directly threatening personnel safety and production operations. Therefore, continuous monitoring of the gas conditions in the corridor is necessary.
This project sets up Data Acquisition large screens at various monitoring points in the corridor to display the Real-time data of on-site monitoring instruments on the screen, making it convenient for on-site personnel to view on site. With the increasing management requirements, on-site inspection alone is no longer sufficient. It is also necessary to synchronize and upload the data on the large screen to the data platform for remote centralized monitoring, querying, and retention by management personnel.
Due to the limitations of the project site conditions, the Xinxiang project site does not have the conditions to deploy public network servers; And the data server is deployed in the Zhengzhou data center, which is located in two different places from the project site, nearly a hundred kilometers away. Therefore, this solution needs to solve the problem of cross city data transmission between the site and the data center without a public network server, while ensuring the stability of the link and the security of the data.
### 1.2 Construction Objectives
* Complete the Data Acquisition and aggregation of 12 monitoring points within the corridor to achieve centralized collection of on-site data.
* Establish a 4G point-to-point transparent transmission link between the Xinxiang site and the Zhengzhou data center, without relying on public network servers for relay.
* Complete data access, parsing, and storage in the Zhengzhou data center to form a unified data platform.
* Realize visual display of data, supporting Real-time viewing, status monitoring, and historical queries.
* The system meets the stability, safety, and maintainability requirements of industrial sites.  
  **1.3 Construction Content**
* On site collection: Configure 4G collection modules at 12 monitoring points, and connect the modules to the on-site Data Acquisition large screen through RS485 one-to-one connection.
* Data return: The sending module and the receiving module in the Zhengzhou computer room establish a 4G point-to-point transparent transmission channel, and the data does not pass through the public network server halfway.
* Computer room access: The receiving module is connected via a serial port[Communication management machine](https://zhida.zhihu.com/search?content_id=288875677&content_type=Article&match_order=1&q=%E9%80%9A%E8%AE%AF%E7%AE%A1%E7%90%86%E6%9C%BA&zhida_source=entity)The communication management machine is then connected to the server via Ethernet.
* Platform Display: Deployment[Industrial Data Acquisition system](https://zhida.zhihu.com/search?content_id=288875677&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Complete data access, parsing, and visualization display.
* Supporting implementation: including supporting content such as power supply, antenna, cable, configuration debugging, and technical support.  
  **1.4 Design Basis**  
  This plan is formulated based on the current relevant national standards and specifications, mainly including:
| Serial number | Standard Number | Standard Name |
| --- | --- | --- |
| 1 | GB/T 50493-2019 | Design standard for detection and alarm of combustible and toxic gases in petrochemical industry |
| 2 | GB 15322.1-2019 | Combustible gas detectors - Part 1: Industrial and commercial applications[Point type combustible gas detector](https://zhida.zhihu.com/search?content_id=288875677&content_type=Article&match_order=1&q=%E7%82%B9%E5%9E%8B%E5%8F%AF%E7%87%83%E6%B0%94%E4%BD%93%E6%8E%A2%E6%B5%8B%E5%99%A8&zhida_source=entity) |
| 3 | GB 16808-2025 | Combustible gas alarm controller |
| 4 | GB 12358-2024 | General technical requirements for gas detection and alarm instruments in workplace environments |
| 5 | GB 3836 series | Explosive environment related standards |
| 6 | GB 50116 | Design Specification for Automatic Fire Alarm System |
| 7 | GB/T 4208 | Protection level of shell (IP code) |
Table 1-1 Main Design Basis  
**Chapter 2 Requirements Analysis**  
**2.1 On site and Network Status**  
The project site is located in Xinxiang, and the data server is deployed in the Zhengzhou data center, which are located in different cities. There is no available public network server on site, and no dedicated line has been laid between the two locations. Using wired networking across cities not only requires high investment, but also has difficulty meeting the construction period requirements.  
The on-site monitoring points are scattered throughout the corridor, with large spans between them and limited wiring conditions in some areas. Therefore, the collection and transmission design on site should minimize the workload of cable laying and adopt a networking method that is easy to install and maintain.  
**2.2 Data Acquisition Requirements**
* All data from 12 monitoring points on site must be collected without omission.
* The collection needs to be connected to the on-site Data Acquisition large screen to read the monitoring data that has been gathered on the large screen.
* The collected data should include monitoring values, equipment status, and other information to meet the platform display requirements.
* The collection process shall not affect the normal display and operation of the on-site large screen.  
  **2.3 Transmission networking requirements**
* There is no public network server available between the site and the computer room, and point-to-point data transmission is required.
* The transmission link should be stable and reliable, supporting long-term continuous operation, and can automatically recover after a link interruption.
* Data transmission should have a certain level of security to avoid unauthorized access.
* On site installation should be simple and minimize wiring workload as much as possible.  
  **2.4 Data Platform Requirements**
* The platform should support centralized access and parsing of multi-channel collected data.
* Support the visualization display of Real-time data, including numerical values, status, and trends.
* Support the storage and querying of historical data for easy traceability afterwards.
* Provide prompts for abnormal states for timely handling.
* Divide access permissions by role, with the duty post viewing Real-time data and the management post viewing statistical information.  
  **2.5 Safety and reliability requirements**
* Encrypt the data transmission process to avoid plaintext exposure.
* Try to use short distance connections such as serial ports for data center access to reduce network exposure.
* Key equipment has the ability to disconnect and reconnect, as well as cache data, to avoid data loss.
* The power supply, interfaces, and cables have certain protective capabilities and can adapt to the on-site environment.  
  **Chapter 3 Overall Design**  
  **3.1 Design Principles**
* Progressiveness: adopt mature IoT acquisition and 4G transparent transmission technology, taking into account the field adaptability and technology foresight.
* Reliability: The link has the ability to automatically reconnect and resume at breakpoints, and critical nodes do not form a single point of dependence.
* Security: The data is transmitted through point-to-point transparent transmission and encrypted transmission, without passing through public network servers.
* Economy: Fully utilize existing monitoring screens and network conditions to control overall investment.
* Scalability: Layered decoupling design, adding points or replacing equipment in the later stage does not affect existing investment.  
  **3.2 Overall Architecture**  
  The system is organized into five layers: perception aggregation transformation platform display, with standard interfaces decoupling between layers. The replacement of equipment in any layer does not affect the existing investment in other layers. Data is uploaded layer by layer from bottom to top, and control instructions are issued in reverse along the same link.
| hierarchy | Corresponding equipment/system | Main functions | Interface method |
| --- | --- | --- | --- |
| perception layer | On site monitoring instruments | Collect parameters such as gas concentration | Instrument bus |
| aggregation layer | Data Acquisition Large screen | Collect on-site data and display it on site | RS485 |
| transfer layer | Sending/receiving 4G acquisition module | Data encapsulation and point-to-point transparent transmission | 4G/RS485/serial port |
| Platform layer | Communication management machine, server | Data access, parsing, and storage | Serial port/Ethernet |
| presentation layer | Industrial Data Acquisition system | Data Visualization Display | HTTP/HTTPS |
Table 3-1 Five layer Layered Architecture  
**3.3 System composition**
| subsystem | main equipment | quantity | Functional positioning |
| --- | --- | --- | --- |
| On site collection subsystem | Sending end 4G collection module | 12 units | Collect on-site large screen data and transmit it transparently |
| Data return subsystem | 4G acquisition module at the receiving end | 4 units | Receive on-site data and forward it to the computer room side |
| Computer room access subsystem | Communication management machine | 1 unit | Aggregate multiple data channels and upload them to the server in a unified manner |
| Platform subsystem | server | 1 unit | Carrying data storage and platform applications |
| Display subsystem | Industrial Data Acquisition system | 1 item | Data Visualization Display and Query |
Table 3-2 System Composition Overview  
**3.4 Comparison and selection of transmission technology routes**  
Based on the actual conditions of no public network servers on site and two locations belonging to Xinxiang and Zhengzhou, three feasible transmission routes were compared, and ultimately 4G point-to-point transparent transmission method was adopted.
| Plan | implementation method | advantage | limitation | applicability |
| --- | --- | --- | --- | --- |
| 4G point-to-point transparent transmission | Establish a dedicated channel for the sending/receiving module | No need for public network servers, fast deployment, low cost | Affected by the signal quality of the operator | This project adopts |
| Public network server transfer | Data is forwarded through a public network server | Convenient for centralized management | Requires a public server and a fixed public IP address | Not applicable |
| Wired dedicated line | Laying optical cables or renting dedicated lines | High bandwidth and low latency | High cross city investment and long cycle | Not applicable |
Table 3-3 Comparison and Selection of Transmission Technology Routes  
**Chapter 4 Design of On site Data Collection and Transmission System**  
**4.1 On site Data Acquisition Design**  
The instrument data from various monitoring points on site are first collected on the local Data Acquisition large screen, which completes the centralized display of the data. Connect a 4G data acquisition module at each large screen side, which is connected one-to-one to the large screen through RS485 and reads monitoring data from the large screen side.  
Adopting RS485 one-to-one connection, on the one hand, it does not affect the on-site display function of the original large screen, and on the other hand, it has simple wiring and strong anti-interference ability, suitable for long-distance transmission in corridors. The collection module is equipped with a built-in SIM card, powered by 12V and equipped with a 4G suction cup antenna, which can be flexibly arranged in the equipment box near the large screen.  
**4.2 4G point-to-point transparent transmission network design**  
A point-to-point transparent transmission channel is established between the sender module and the receiver module through the operator's 4G network. The data uploaded by the sender is directly received by the receiver without passing through a public network server. The link direction is clear and the path is unique.  
A single receiver module can interface with up to 4 transmitter modules simultaneously. In this project, one transmitting module is installed at each of the 12 monitoring points in the corridor, and four receiving modules are installed in the Zhengzhou computer room. They are grouped and paired according to regions to achieve unified transmission of 12 on-site data channels, effectively reducing the number of equipment on the computer room side.  
The key points of networking are as follows:
* The sender and receiver are paired by channel and bound one-to-one to avoid data crosstalk.
* After the channel is established, data is transmitted transparently, and the sending end does not change the original data format.
* After a link interruption, the module automatically reconnects and resumes transmission, reducing manual intervention.  
  **4.3 Interface and Connection Design**
| Connection segment | connection method | Explanation |
| --- | --- | --- |
| large screen ↔ Sending end module | RS485 | One on one connection, using shielded twisted pair cables |
| Sending end module ↔ Receiver module | 4G point-to-point transparent transmission | Exclusive channel, not through public network servers |
| Receiver module ↔ Communication management machine | serial port | Four 485 serial ports are respectively connected to four receiving modules |
| Communication management machine ↔ server | Ethernet | 2. Connect the road network to the computer room network at the entrance of the road network |
Table 4-1 Interface Modes of Each Connection Segment  
Construction points for RS485 and serial port connection:
* RS485 uses shielded twisted pair cables, hand in hand wiring, and adds 120 Ω terminal matching resistors at both ends of the bus.
* The shielding layer is grounded at one end to avoid the formation of ground loop interference.
* Before connecting the serial port, it is necessary to check the baud rate, data bits, stop bits, and checksum on both sides, and ensure that the parameters are consistent.  
  **4.4 Arrangement of Collection Points**  
  This project sets up a total of 12 Data Acquisition points, covering the main areas of the corridor. Each point is equipped with one 4G acquisition module at the transmitting end, which is connected one-to-one with the large screen via RS485. The specific locations are shown in the table below.
| Serial number | point name | Collection Method | Remark |
| --- | --- | --- | --- |
| 1 | Observation Cave No.1 in the Lower Warehouse | RS485 one-to-one | Configure one sending module |
| 2 | Observation Cave 2 # in the Lower Warehouse | RS485 one-to-one | Configure one sending module |
| 3 | 4 # Branch Hole | RS485 one-to-one | Configure one sending module |
| 4 | Zhongping Cave Drainage Corridor | RS485 one-to-one | Configure one sending module |
| 5 | Point 1 of the diversion tunnel | RS485 one-to-one | Configure one sending module |
| 6 | Point 2 of the diversion tunnel | RS485 one-to-one | Configure one sending module |
| 7 | Water diversion branch pipe | RS485 one-to-one | Configure one sending module |
| 8 | Middle drainage gallery 1 | RS485 one-to-one | Configure one sending module |
| 9 | Self flowing drainage hole point 1 | RS485 one-to-one | Configure one sending module |
| 10 | Self flowing drainage hole point 2 | RS485 one-to-one | Configure one sending module |
| 11 | Flat hole on cable outlet | RS485 one-to-one | Configure one sending module |
| 12 | Lower diversion tunnel | RS485 one-to-one | Configure one sending module |
Table 4-2 Overview of Monitoring Point Layout  
**4.5 Power Supply, Lightning Protection, and Grounding**
* Power supply: The acquisition module is powered by 12V DC and equipped with a 220V to 12V power adapter for nearby power supply.
* Antenna: The 4G suction cup antenna is installed on the outside of the equipment box or in an open position, avoiding metal obstruction to ensure signal quality.
* Lightning protection: Surge protectors are installed on the on-site power and signal lines, and the antenna feeders are connected to equipotential according to specifications.
* Grounding: The equipment box and cable shielding layer are reliably grounded, and the grounding resistance meets the on-site requirements.
* Protection: Cable laying through conduit, waterproof treatment of joints to adapt to humid environments in corridors.  
  **Chapter 5 Data Platform Design**  
  **5.1 Platform Architecture**  
  The data platform consists of four parts: data access, data processing, data storage, and application display. The communication management machine is responsible for aggregating multiple data streams received from the data center and uploading them to the server. The industrialProtocolsystem on the server side performsProtocolparsing, point mapping, and data storage, and presents them through a visual interface.  
  The platform adopts a B/S architecture, and management personnel do not need to install a client. They can access it through a browser, making it easy to view on multiple terminals.  
  **5.2 Data Acquisition and Access**
* The communication management machine is configured with 4 485 serial ports, which are respectively connected to 4 receiver modules and aggregate 12 point data channels.
* The communication management machine is connected to the computer room network through two network ports and uploads data to the server.
* On the server side, establish data mapping relationships based on points, and complete data parsing and verification.
* Identify missing or abnormal data to avoid outliers affecting the display.  
  **5.3 Data Visualization Display**
* Real-time Display: Display the current monitoring values of each point in the form of numbers, status lights, etc.
* Trend Display: Supports viewing historical trend curves at single or multiple points.
* Configuration screen: Organize the screen according to the corridor layout, visually reflecting the distribution of points.
* Historical query: Retrieve historical data based on time, location, and other criteria and export it.  
  **5.4 Alarm and Data Storage**  
  The platform supports configuring alarm thresholds by location. When the monitoring value reaches the set threshold, the interface will provide a prominent prompt for the on duty personnel to handle it in a timely manner. Alarm records and disposal records shall be retained together for retrospective purposes.  
  The data storage adopts a layered strategy: Real-time short-term high-density retention of data, and long-term retention of historical data after minute level aggregation, while ensuring query performance and controlling storage costs.  
  **5.5 Platform Security and Permissions**
* According to roles, the on duty position can view Real-time data and alarm information, while the management position can view statistical information.
* Verify the identity of platform access and leave a trace of key operations.
* The platform only opens necessary ports to the public to reduce exposure risks.  
  **Chapter 6 Equipment Selection and Configuration List**  
  **6.1 Selection of Main Equipment**
* 4G acquisition module: built-in SIM card, 12V power supply, 4G transmission, equipped with 4G suction cup antenna and 220V to 12V power adapter; Supports point-to-point transmission, with a single receiver capable of connecting to multiple senders.
* Communication management machine: 4-channel 485 serial port, 4G communication mode, 2-channel network port, used for aggregating multiple data and uploading.
* Industrial Data Acquisition system: for industrial instruments and equipment PLC、 Data Acquisition, control, storage, statistics, and uploading of objects such as CNC machine tools.
* Server: 16GB memory, 480GB high-speed solid-state drive, 24 inch high-definition display screen, supporting platform applications and data storage.  
  **6.2 Equipment Configuration List**
| Serial number | Name | Remark |
| --- | --- | --- |
| 1 | 4G acquisition module | Point to point transmission, 1 to 3 hosts |
| 2 | Communication management machine | 1 unit |
| 3 | Industrial Data Acquisition system | a |
| 5 | server | a |
| 6 | [IoTcard](https://zhida.zhihu.com/search?content_id=288875677&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E5%8D%A1&zhida_source=entity) | Matched with the collection module |
**6.3 Supporting Materials and Auxiliary Materials**
* IoT card: Used in conjunction with 4G acquisition module, configured by point.
* Antenna and feeder: 4G suction cup antenna and supporting feeder and adapter.
* Power supply: 220V to 12V power adapter and power cord.
* Cable: RS485 shielded twisted pair, serial port connection cable, network cable.
* Others: wiring terminals, equipment boxes, surge protectors, fasteners, etc.  
  **Chapter 7 Business Quotation**  
  **7.1 Quotation Explanation**
* This quotation is in Chinese yuan including tax, which includes equipment supply, configuration and debugging, and technical support.
* The quotation is valid for 30 days from the date of quotation.
* The quotation does not include the cost of on-site civil engineering, cable trays, and long-distance cable laying, which will be completed by the on-site conditions of Party A.
* IoT Card data is charged at a rate of 5G per month and per card per year, and is used in conjunction with the 4G data collection module.  
  **7.2 Quotation Details**
| Serial number | Name | model | Brief description | unit | quantity | Unit price | Total price | Remark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 4G acquisition module | SC-GP-GWRTU | Built in SIM card, 12V power supply, 4G transmission, equipped with 4G suction cup antenna, equipped with 220V to 12V power adapter | individual | 16 |  |  | Point to point transmission, 1 to 3 hosts |
| 2 | Communication management machine | DAQ-GP-DPU4G | 4 485 serial ports, 4G communication mode, 2 network ports | cover | 1 |  |  | — |
| 3 | Industrial Data Acquisition system | DAQ FOR IIOT | Collection, control, storage, statistics, and uploading of industrial equipment data | item | 1 |  |  | — |
| 4 | Configuration and debugging fees | — | Collection point configuration and debugging fee, free of configuration fee for points within 500 | Point/piece | 1 | 2 | 0 | free |
| 5 | server | — | 16GB high-frequency memory, 480GB high-speed solid-state drive, 24 inch high-definition display screen | Tai | 1 |  |  | — |
| 6 | IoTcard | — | 5G/month | Zhang/year | 16 |  |  | Matched with the collection module |
| 7 | Technical support | — | Free remote technical support and installation guidance provided | item | 1 | 0 | 0 | free |
| Total |  |  |  |  |  |  | 8780 |  |
Table 7-1 Business Quotation Details (Amount Unit: Yuan)  
**7.3 Business Terms**
| Clause | Content |
| --- | --- |
| Delivery time | Delivery within 10 working days after the contract takes effect and payment is received |
| Mode of transport | The supplier is responsible for delivering the goods to the designated location, and the freight is borne by the supplier |
| Payment method | 100% payment after contract signing |
| Warranty period | 12 months from the date of self acceptance, free repair or replacement for non-human damage during the warranty period |
| Technical support | Free remote technical support and installation guidance provided |
| training | Provide equipment usage and platform operation training |
Table 7-2 Summary of Business Terms  
**Chapter 8 Implementation and O&M**  
**8.1 Implementation Principles and Organization**  
The project will be implemented in the order of "machine room first, site later, and then joint debugging" to avoid waiting at both ends of the site and machine room. The supplier is responsible for equipment supply, configuration debugging, and remote technical support. The on-site installation is completed by the first party in accordance with the supplier's guidance and cooperation.  
During the implementation process, each point is numbered one by one to ensure that the equipment, channel, and point correspond one-to-one, facilitating subsequent maintenance and fault location.  
**8.2 Implementation Progress**
| stage | Job content | implementing entity | period |
| --- | --- | --- | --- |
| one | Plan confirmation and equipment stocking | supplier | 10 business days |
| two | Equipment arrival and on-site investigation | both sides | 2 working days |
| Three | On site installation and wiring | Party A cooperates | 5 working days |
| four | Channel configuration and link joint debugging | supplier | 3 working days |
| five | Platform deployment and trial operation | supplier | 3 working days |
| six | Acceptance and Training | both sides | 2 working days |
Table 8-1 Implementation Schedule  
**8.3 Installation and Debugging**
* On site side: Confirm the RS485 interface definition of the large screen, wire correctly according to A/B polarity, and complete one-to-one connection.
* Computer room side: Confirm that the serial port parameters of the receiving module are consistent with those of the communication management machine, and connect them separately into four serial ports.
* Channel configuration: Pair the sender and receiver to verify the connectivity and data integrity of the transparent transmission channel.
* Platform debugging: Complete point mapping and display configuration, verify data consistency with reality.  
  **8.4 Acceptance**  
  Acceptance checks are conducted on a point by point basis to confirm that the collected data from each point can correctly reach the platform and be displayed normally. The acceptance content includes equipment installation standardization, link connectivity, data accuracy, and platform functionality integrity. After passing the acceptance, both parties sign the acceptance form.  
  **8.5 Training and after-sales service**
* Training: Provide equipment wiring, channel configuration, and platform operation training, and deliver operating instructions.
* After sales: The warranty period is 12 months, and remote technical support and fault response are provided.
* O&M Suggestion: Regularly check the status of antennas, cables, and connectors, and pay attention to changes in the signal quality of the operator.  
  **Chapter 9 Advantages of the Plan**
* No need for a public network server: using 4G point-to-point transparent transmission to avoid public network exposure risks and adapt to the on-site conditions of this project.
* The link is simple and stable: the data path is unique, without intermediaries, the link direction is clear, and it is easy to maintain and troubleshoot.
* One to many networking: A single receiving module can be connected to multiple sending modules, with fewer devices and less space occupied on the data center side.
* Hierarchical decoupling: Five layer architecture standard interface, adding points or replacing equipment in the later stage will not affect existing investment.
* Cost controllable: Utilizing existing monitoring screens and 4G networks, there is no need to lay long-distance cables across locations.
## Appendix System Topology Diagram
The system is connected from the Data Acquisition large screen on site in Xinxiang to the 4G acquisition module at the sending end via RS485; Establish a 4G point-to-point transparent transmission channel between the sending module and the receiving 4G acquisition module in the Zhengzhou computer room; The receiving module is connected to the communication management machine through a serial port, and then the communication management machine is connected to the server. Finally, the data platform completes the display, and the overall topology is shown in the figure.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/95/95309bfeffd5baf3.jpg)
Figure 1 Schematic diagram of system topology