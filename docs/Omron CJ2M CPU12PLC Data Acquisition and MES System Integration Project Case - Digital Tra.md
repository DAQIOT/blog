<https://zhuanlan.zhihu.com/p/2096599039412385249>
**[Shanghai DAQ-IoT Network Technology](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80&zhida_source=entity)**
——Digital Transformation of Jiangxi Zhongyu New Materials Semiconductor Quartz Crucible Production Line——
Benchmark case· [Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity) ·Networking devices to the cloud
-------------------------------------------------------------------------------------------------------------
## Project Overview
Jiangxi Zhongyu New Materials Company is located in Shangrao, Jiangxi. It is a manufacturing enterprise specializing in semiconductor quartz materials and crucible products. Its core process equipment is the arc method semiconductor quartz crucible melting furnace (hereinafter referred to as "quartz furnace"). This device adopts[Omron CJ2M CPU12](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=%E6%AC%A7%E5%A7%86%E9%BE%99+CJ2M+CPU12&zhida_source=entity)The series PLC serves as the control core, combined with Delta's 22 inch touch screen to achieve local monitoring and operation, covering five axis servos of mold rotation, mold tilting, trolley movement, electrode lifting, electrode opening and closing, as well as hundreds of process parameters such as four fan frequency converters, three sets of vacuum pumps, blowing carbon rods, laser displacement, temperature and vacuum, and three-phase current and voltage.
In the process of digital upgrading in production, the customer's original equipment control system has been in a "information island" state for a long time: process data relies on manual on-site copying, and equipment status cannot be transmitted back Real-time,[MES system](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=MES+%E7%B3%BB%E7%BB%9F&zhida_source=entity)Lack of underlying real data, lack of data support for quality traceability and process optimization. Shanghai DAQ-IoT Network Technology Co., Ltd. was commissioned by the client to expand network capabilities by adding Ethernet modules to address the objective conditions of occupied serial ports and PLC without network ports on site [Fins](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=Fins&zhida_source=entity)(Network port) Protocol completes Data Acquisition and verifies it point by point with the Delta touch screen. Finally, the device Real-time data is passed through [MQTT Protocol](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=MQTT+%E5%8D%8F%E8%AE%AE&zhida_source=entity)Stable delivery to MES system, realizing digital networking of quartz furnace production line.
This project covers more than 700 collection points in the PLC point table, involving multiple types of signals such as data channels, switch values, timers, and Hardware I/O. It is a typical industrial Protocol project of "existing equipment without network port transformation+Protocol adaptation+data cloud docking", fully reflecting the company's comprehensive ability in cross brand control system transformation and on-site engineering services.
## 2. Project Background and Customer Requirements
### 2.1 Customer and Industry Background
Semiconductor quartz crucible is a key consumable for semiconductor processes such as single crystal silicon drawing, and its production requires extremely high precision in equipment process control, vacuum environment, arc heating, and electrode feed control. The quartz furnace, as the core equipment for crucible forming, integrates multiple systems such as precision servo positioning, multi-stage vacuum control, blowing/carbon rod process, laser displacement detection, and arc heating. It is a typical high-value and complex process industrial equipment.
### 2.2 Construction Motivation and Current Pain Points
The customer's factory is facing the following practical problems in the process of promoting Smart Manufacturing and MES digital management:
One is data silos. The PLC data of the equipment is only displayed through the local touch screen and cannot automatically enter the business system. The data of each link in the workshop is fragmented;
The second is manual transcription. Process parameters, production pace, energy consumption, and status rely heavily on manual recording by operators, which is inefficient, prone to errors, and has poor timeliness;
Thirdly, it is difficult to trace back. The production batch of crucibles and key process parameters (electrode depth, arc initiation vacuum, temperature, vacuum degree, current and voltage, etc.) cannot form a traceable historical data chain, making it difficult to accurately trace quality abnormalities;
The fourth limitation is internet connectivity. The on-site serial port has been occupied by the device, and the PLC itself has no network interface. The conventional solution of "directly connecting to the network port for data collection" cannot be implemented.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f9/f9c1db6a4cdb7ebe.jpg)
### 2.3 Core Requirements and Acceptance Objectives
The customer has proposed the following core requirement: to complete the PLC Data Acquisition and stably upload it to MES without causing destructive changes to the original control system and affecting the normal production of the equipment; The collected data must be consistent with the displayed values on the touch screen; The collection link has the ability of disconnection caching and automatic recovery; The implementation process needs to be completed on site, and the debugging cycle should be as short as possible to minimize the impact on production.
## 3 Project Difficulties and Technical Challenges
### 3.1 The on-site serial port is occupied and the PLC has no network port
The quartz furnace adopts Omron CJ2M CPU12 series PLC, and its serial communication interface has been occupied by the original system on site. Moreover, this model of PLC does not have an Ethernet port and cannot be directly accessed through the Ethernet port. If serial port branching or interrupting the original communication link is used, there is a risk of affecting the original control of the device. This is the core technical prerequisite constraint of this project and a common difficulty in the network transformation of most existing devices.
### 3.2 Complex equipment process and multiple locations
The quartz furnace control system has a large scale of point locations. According to the PLC symbol point table provided by the customer, there are 711 valid symbols in the entire table, covering 439 data channels (CHANNEL), 215 switch internal relays (BOOL), 37 timers, as well as buttons, limits, relays, indicator lights, and other Hardware I/O. The data includes not only analog process parameters, but also a large number of state variables, alarm variables, and control words. It is necessary to establish a clear acquisition mapping while ensuring no leakage or misalignment.
### 3.3 High requirement for data accuracy
The quartz furnace process is sensitive to data accuracy, and MES has strict consistency requirements for the collected values. The collection system cannot only be "readable", but must also be compared point by point with the local Delta touch screen display of the device to ensure that the values parsed by Gateway are consistent with what the operator sees, avoiding data confusion caused by byte order, data type, magnification conversion, or address offset.
### 3.4 Reliability requirements for MES docking
Production data needs to be stably uploaded to MES for a long time, and the collection link is required to support MQTT Protocol, have disconnection reconnection, local caching and retransmission mechanisms, and not lose data in case of network jitter or brief interruption, ensuring business continuity.
## 4 Technical Scheme Design
### 4.1 Overall System Architecture
The project adopts a three-layer architecture of "on-site equipment layer - acquisition/transmission layer - application layer": the on-site quartz furnace outputs data through Omron CJ2M CPU12PLC, and adds Ethernet modules to expand network capabilities; Data Acquisition Gateway reads point data through Fins (Ethernet) Protocol and completes parsing and verification; The data is published to the MES system and data center through MQTT Protocol, achieving full link connectivity of collection, transmission, and application. The system architecture is shown in Figure 1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/ea00e88c6df7857b.jpg)
**Figure 1 Omron CJ2M CPU12** **PLC Data Acquisition and MES docking system architecture diagram**
### 4.2 Hardware Selection and Network Transformation
In response to the constraint of PLC without network port, Omron CJ1W-EIP21 has been added on site（[EtherNet/IP](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=EtherNet%2FIP&zhida_source=entity)）Ethernet module, which extends the standard Ethernet communication capability of CJ2M CPU12 host through this module, opens up network channels without occupying or interfering with used serial port resources, and minimizes the risk of modifying existing equipment while keeping the original control system and process unchanged. The actual scene of the PLC module cabinet on site is shown in Figure 2.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a2154059dc2c246.jpg)
**Figure 2 On site Omron PLC Cabinet (CJ2M CPU12 and Extended Ethernet Module)**
Data Acquisition Gateway is a self-developed industrial Data Acquisition Gateway/software by Shanghai Shucai, responsible for point polling[Fins Protocol](https://zhida.zhihu.com/search?content_id=285948487&content_type=Article&match_order=1&q=Fins+%E5%8D%8F%E8%AE%AE&zhida_source=entity)Analysis, data type and scaling conversion, offline caching, and MQTT publishing are the data processing and cloud hub of the entire system.
### 4.3 Collecting Protocol and Data Link
The collection end adopts Omron Fins Protocol (Ethernet TCP/UDP), establishes communication with CJ2M CPU12 PLC through Ethernet module, and reads the process parameters and status of each data area (including DM data area, CIO area, timer area, etc.) in batches according to the point table. After being parsed, verified, and time stamped byGateway, the data is published to the MES subscription end via MQTT, forming a complete data link from PLC to Ethernet module to collection ofGateway, MQTT, and MES. To ensure data reliability, Gateway has built-in capabilities for disconnection reconnection, local caching, and breakpoint retransmission.
### 4.4 Collection Point Sorting and Data Classification
Based on the PLC symbol point table provided by the customer, the project systematically sorted and classified all points, established a list of collected points, and provided a basis for subsequent analysis, mapping, and MES integration. The point classification statistics are shown in Table 1.
| Point type | Explanation | Quantity (pcs) | Typical uses |
| --- | --- | --- | --- |
| Data Channel (CHANNEL) | DM area and other data/analog channels | 439 | Process parameters, location, temperature, vacuum, current and voltage, formula, etc |
| Internal Relay (BOOL) | CIO/W zone switch quantity | 215 | Automatic process, servo, valve, frequency conversion, alarm status |
| timer | T-zone time signal | 37 | Blowing air, delay, brake, protection time |
| Hardware I/O | Button/limit/relay/indicator light | 20 | System start stop, limit, valve/brake output, fault indication |
| Total | — | 711 | — |
**Table 1 Classification and Statistics of Collection Points**
### 4.5 Core Process Data Acquisition
Based on the characteristics of quartz furnace technology, the project focuses on collecting and uploading the following core process data as key fields for MES quality traceability and process analysis. Examples of core process points are shown in Table 2.
| data category | Representative point/parameter | Address Domain | Data Description |
| --- | --- | --- | --- |
| Electrode system | Electrode position, electrode depth, arc starting position, upper and lower soft limit of electrode | D1300/D1310/D1344/D1346, etc | Key parameters of electrode feed and arc control |
| Laser displacement | Laser position, laser displacement lower/upper limit/current value | D1340/D1672/D1692/D1862, etc | Distance detection between electrodes and markings |
| vacuum system | Vacuum degree, vacuum pressure, arc starting vacuum, vacuum valve, vacuum pump frequency | D1810/D2002-D2039, etc | Vacuum environment and pump group control |
| Temperature system | Starting temperature, ending temperature, temperature rise, and outlet temperature | D1802-D1804, etc | Process temperature control and temperature rise monitoring |
| Electrical parameters | Three phase current, three-phase voltage, average current/voltage, shutdown current | D1666-D1671/D1182-D1850, etc | Monitoring of arc heating power supply |
| Process cycle time | Cooking time, heating time, automatic time, and time of each stage | D170-D180/D182/D186/D192, etc | Production cycle and stage statistics |
| Blowing carbon rod | Upper and lower limits of blowing current, six blowing times, carbon rod gap, combustion coefficient | D142-D143/D911-D926/D1454, etc | Blowing and Carbon Rod Combustion Process |
**Table 2 Example of Core Process Data Acquisition Points**
### 4.6 Control Object and Status Collection
In addition to process parameters, the project also collects the status of various motion and control components of the quartz furnace, covering five axis servo, fan frequency conversion, vacuum and valve, and mold, providing data for equipment operation monitoring and alarm diagnosis. An example of controlling object points is shown in Table 3.
| object | Control/Status Elements | Address Domain |
| --- | --- | --- |
| Five-axis servo | Mold rotation, mold tilt, trolley movement, electrode lifting, electrode opening and closing (given/feedback/servo status) | D1000- D1620, etc |
| Fan frequency conversion | Furnace mouth/front/back of furnace top/supply fan (control word, given frequency, return frequency) | D51 – D57/D1550 – D1557/D1676, etc |
| Vacuum and valves | Vacuum pump 1/2/3 frequency, vacuum valve, feeding vacuum valve, exhaust valve, regulating valve | D1581-D1587/D2034-D2039, etc |
| Mold and soundproof door | Mold tilt angle, soundproof door switch, door closing degree | D1200-D1206/D900, etc |
**Table 3 Example of Control Objects and Status Collection Points**
## 5 Project Implementation and On site Debugging
### 5.1 Implementation Process
The project is progressing according to the standardized process of "research and sorting - network transformation - program integration - data verification - MES docking - testing and acceptance". Each link is completed by the company's engineers on-site, ensuring coordination with the customer's equipment team throughout the process and minimizing the impact of the transformation on production.
### 5.2 Engineer on-site debugging key actions
This project heavily relies on on-site engineering service capabilities, and key debugging actions include:
One is the implementation of network transformation. Complete the installation and wiring of the CJ1W-EIP21 Ethernet module within the customer shutdown window, plan the PLC side IP address and Gateway configuration reasonably, and ensure that the newly added network does not conflict with the original control network;
The second is point analysis and mapping. Combining the PLC symbol point table, confirm the data area address, data type, and byte order one by one, complete the mapping between the collection point list and MES fields, and avoid misalignment and missing points;
The third is the joint debugging ofProtocol. Configure Fins (Ethernet) collection parameters and optimize the batch reading and timeout/retry mechanism of Gateway for PLC to ensure stable reading without packet loss;
The fourth is on-site abnormal handling. To address issues such as data fluctuations and communication jitter during operation, we quickly locate and adjust the polling cycle, collection window, and caching strategy on site to ensure long-term stable operation.
### 5.3 Data verification and consistency assurance
To meet the data consistency requirements on the MES side, engineers compare the collected values of Gateway with the displayed values on the Delta 22 inch touch screen point by point, covering key process data such as electrode position, laser displacement, arc starting vacuum, temperature, vacuum degree, three-phase current and voltage, and pot making time. They also perform on-site calibration on points with differences in magnification, offset, or data types to ensure that the data received by MES is completely consistent with what the operator sees. The real scene of the on-site touch screen monitoring screen is shown in Figure 3.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/60/60007a375ea5fc31.jpg)
**Figure 3: On site Delta 22 inch touchscreen monitoring screen (data verification reference)**
## 6 Project Achievements and Customer Value
### 6.1 Deliverables
The project has delivered a complete and usable quartz furnace Data Acquisition and cloud system, mainly including:
One set of collection system (including Ethernet extension, collection Gateway/software, point list and field mapping document);
Connect with the MQTT data link of MES to achieve the upload of device data Real-time;
Complete collection point list and mapping document of core process data for customer's future expansion and maintenance;
A set of on-site implementation and debugging records, data verification reports, and acceptance materials.
### 6.2 Value brought to customers
One is automatic data collection, eliminating manual copying. Automatic transmission of process parameters and equipment status, reducing human errors and improving data timeliness and accuracy;
The second is to support quality traceability. Key process parameters such as electrode depth, arc initiation vacuum, temperature, vacuum degree, current and voltage form a historical data chain, and quality anomalies can be accurately traced back to specific processes and parameters;
The third is to connect the MES data link. Provide authentic and reliable underlying data for production scheduling, process monitoring, energy consumption statistics, and equipment OEE analysis;
The fourth is low-risk transformation. Under the premise of occupying the serial port and no network port in the PLC, the networking is completed by adding Ethernet modules without changing the original control system and process, ensuring the stable operation of the equipment.
## 7 Service Capability and Benchmark Significance
### 7.1 Technical Professionalism
This project covers Omron CJ2M CPU12 PLC, CJ1W-EIP21 Ethernet extension, Fins (Ethernet port) Protocol, MQTT cloud docking, and MES integration, spanning multiple technology stacks. The company has complete technical capabilities in selecting and transformingHardware, parsingProtocol, and platform integration. It is particularly skilled in handling scenarios such as "no network port, serial port occupation" for existing device networking transformation, and can completeData Acquisitionwithout damaging the original system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
### 7.2 Engineer's on-site debugging service capability
The entire project is implemented on-site by company engineers, covering the entire process of network transformation, point analysis,Protocoljoint debugging, data verification, and exception handling. It has the ability to quickly locate problems, perform on-site optimization, and ensure production continuity as a front-line service. For customers, turnkey on-site service reduces renovation risks, shortens launch cycles, and accumulates complete on-site implementation and acceptance data.
### 7.3 Copy Promotion Value
The quartz furnace/semiconductor material production line equipment generally has problems such as diverse control system brands, limited networking conditions, and data silos. The plan and implementation experience of this project can be quickly replicated in similar PLC control systems (Omron and other mainstream brands), equipment networking, and MES docking projects, providing a practical model for digital transformation of manufacturing enterprises.
## 8 About Us
Shanghai DAQ-IoTNetwork Technology Co., Ltd. is a technology service enterprise specializing in industrialIoTand equipmentData Acquisition. We specialize in PLC/Sensor/instrumentData Acquisition, equipment networking to cloud, MES/ERP docking, and industrialData Analytics, providing manufacturing enterprises with turnkey solutions from on-site renovation,Data Acquisitionto platform integration. We have solid technical expertise and frontline engineering service capabilities.
If you need to learn more details about this project or discuss cooperation, please feel free to contact us.
Company official website/business email: business@daq-iot.com
Our service commitment:
Turnkey on-site implementation, engineer on-site debugging, and minimizing the impact of the renovation process on production;
Quick response mechanism, providing one-on-one technical support for device networking,Data Acquisition, and MES docking needs;
Comprehensive after-sales O&M and continuous upgrade services ensure the long-term stable operation of the system, and support subsequent point expansion and platform integration.