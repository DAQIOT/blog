<https://zhuanlan.zhihu.com/p/1188848983>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/93/930c6a4211313f4c.jpg)
1.1 Scope of Application
This guideline applies to the energy consumption measurement devices in the dynamic monitoring system for energy consumption of national office buildings and large public buildings (hereinafter referred to as the system)[Data Acquisition Device](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%99%A8&zhida_source=entity)Energy consumption data transmission between data centers at all levels.
This guideline specifies the network structure of data transmission systems, the functions of system equipment, as well as the process and format of data transmission.
This guideline does not limit the content of system extensions, but the extended content must not conflict with the system structure, device functions, transmission processes, and data formats used or retained in this guideline.
According to the development of communication technology, this guideline will be revised in a timely manner.
1.2 Reference Standards
The provisions contained in the following standards and specifications, which are referenced in this guideline, constitute the provisions of this guideline and have the same effect as this guideline.
DL/T645-1997 Multi functional Meter Communication Protocol
[CJ/T188](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=CJ%2FT188&zhida_source=entity)Technical conditions for data transmission of household measuring instruments in 2004
[GB/T 19582](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=GB%2FT+19582&zhida_source=entity)-Based on 2008[ModbusProtocol](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=Modbus%E5%8D%8F%E8%AE%AE&zhida_source=entity)Industrial Automation Network Specification
[GB 9254](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=GB+9254&zhida_source=entity)-1998 Radio Interference Limits and Measurement Methods for Information Technology Equipment
GB/T 17168-1998 Information technology equipment - Immunity limits and measurement methods
GB/T 17626-1998 Electromagnetic Compatibility Testing and Measurement Techniques
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5c/5c106234648c50b2.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/708d8d8eabce0122.jpg)
2.1 Energy consumption monitoring system
[Energy consumption monitoring system](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=2&q=%E8%83%BD%E8%80%97%E7%9B%91%E6%B5%8B%E7%B3%BB%E7%BB%9F&zhida_source=entity)TheHardwaresystem and software system refer to the online monitoring and dynamic analysis of energy consumption in key buildings by installing classification and sub item energy consumption measurement devices in government office buildings and large public buildings, using remote transmission and other means to collect energy consumption data in a timely manner.
2.2 Classification of energy consumption
Classified energy consumption refers to energy consumption data collected and organized based on the main types of energy consumed by government office buildings and large public buildings, such as electricity, gas, water, etc.
2.3 Sub item energy consumption
Sub item energy consumption refers to energy consumption data collected and organized based on the main uses of various types of energy consumed by government office buildings and large public buildings, such as air conditioning electricity, power electricity, lighting electricity, etc.
2.4 Measuring device
Measurement device is a general term for instruments and auxiliary equipment used to measure building energy consumption such as electricity, water, gas, heat (cooling), etc.
2.5 Data Acquisition Device
Data Acquisitionis a device that collects electrical energy or other energy consumption information within an area. It collects, processes, and stores information from various meters under its jurisdiction through channels, and exchanges data with the data center through remote channels.
2.6 [Data relay station](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%AD%E8%BD%AC%E7%AB%99&zhida_source=entity)
In order to reduce the server load of the data center and optimize network transmission efficiency, a data transfer station is established. The data transfer station collects and caches the energy consumption data of monitored buildings within its management area, and forwards it completely to the higher-level data center. The data transfer station is not responsible for data processing and handling, and may not permanently store data.
2.7 Data Center
The data center collects and stores energy consumption data of monitored buildings within its management area, and processes, analyzes, displays, and publishes the energy consumption data within the area. Data centers are generally located in cities with ministerial level, provincial (autonomous region, municipality directly under the central government) level, and a large number of monitoring buildings. Data centers other than ministerial level should upload various classified and summarized data to ministerial level data centers step by step.
3 **General provisions for data transmission systems**
3.1 System composition
The energy consumption data transmission system consists of theData Acquisitionsubsystem, the transmission subsystem from the monitoring building to the data center (or data transfer station), and the transmission subsystem from the data center (or data transfer station) to the higher-level data center.
3.1.2 TheData Acquisitionsubsystem includes monitoring various measuring devices,Data Acquisitiondevices, andData Acquisitionchannels in the building.
3.2 General Provisions
3.2.1 The measuring device shall comply with the provisions of the "Technical Guidelines for Design and Installation of Building Sub item Measurement" in this system. The measuring device should have data communication function and use physical interfaces and communication Protocol that comply with industry standards.
3.2.2 In addition to complying with the provisions of this guideline, theData Acquisitiondevice should also meet the functional requirements of theData Acquisitiondevice in the Technical Guidelines for Sub item Energy Consumption and Data Center Construction and Maintenance of this system, and comply with the provisions for wiring, installation, and construction in the Technical Guidelines for Building Sub item Measurement Design and Installation of this system.
3.2.3 Data transfer stations and data centers shall comply with the provisions of the "Technical Guidelines for Data Center Construction and Maintenance" of this system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
4 **System connection method**
4.1 Connection between measuring device andData Acquisition
4.1.1 Various wired or wireless physical interfaces that comply with relevant industry intelligent instrument standards should be used between the measuring device and the Data Acquisition.
4.1.2 For electric energy meters, refer to the industry standard DL/T 645-1997 "Multi functional Meter Communication Protocol" for implementation.
4.1.3 For water meters, gas meters, and heat (cold) meters, refer to the industry standard CJ/T 188-2004 "Technical Conditions for Data Transmission of Household Measuring Instruments".
4.1.4 Data Acquisition Device access to network
The Data Acquisition device should use wired or wireless access to the network based on IP Protocol bearer.
4.2 Network access for data transfer stations, data centers, and ministerial level data centers
Data transfer stations, data centers, and ministerial level data centers should use dedicated lines to access the transmission network and have fixed IP addresses or network domain names.
5 **Data Acquisition Device functional requirements**
5.1 Data Acquisition
5.1.1 TheData Acquisitionshould support two modes of data center command acquisition and active timed acquisition, and the timed acquisition cycle can be flexibly configured from 10 minutes to 1 hour.
5.1.2 One Data Acquisition shall support Data Acquisition for no less than 32 measuring devices.
5.1.3 OneData Acquisitionshould support simultaneous measurement of different types of energy consumption devices, including electric energy meters (including single-phase electric energy meters, three-phase electric energy meters, multifunctional electric energy meters), water meters, gas meters, heating (cooling) meters, etc.
5.2 Data Processing
5.2.1 Data Acquisition should support the parsing of energy consumption data from metering devices.
5.2.2 Data Acquisition should support the processing of energy consumption data from metering devices, including:
(1) Using the principle of addition, summarize a certain energy consumption data from multiple branches;
(2) Using the principle of subtraction, remove irrelevant branch data from the total energy consumption to obtain a certain energy consumption data;
(3) Using the principle of multiplication, calculate a certain energy consumption data through typical branches.
5.2.3 Add additional information such as energy consumption type, time, and building code to the remote data packet format for data packaging.
5.3 Data Storage
TheData Acquisitiondevice should be equipped with a dedicated storage space of no less than 16MB, supporting storage of energy consumption data for 7-10 days.
5.4 Remote Data Transmission
5.4.1 Data Acquisition The device should transmit the collected energy consumption data at regular intervals. Generally, it is required to upload sub item energy consumption data every 15 minutes, and non sub item energy consumption data every hour.
5.4.2 Before remote transmission, the Data Acquisition device should encrypt the data packet.
5.4.3 If the data cannot be transmitted remotely at a scheduled time due to transmission network failure or other reasons, the Data Acquisition device should use the stored data for breakpoint continuation after the transmission network returns to normal.
5.4.4 Data Acquisition should support concurrent sending of data to multiple data centers (servers).
5.5 Configuration and Maintenance
5.5.1 Data Acquisition should have local configuration and management functions.
5.5.2 Data Acquisition should support receiving commands such as queries and timing from the data center.
5.5.3 TheData Acquisitiondevice should support the localization and diagnosis of subsystem faults and report fault information to the data center.
5.5.4 The replacement of faulty measuring devices shall not affect the normal operation of other parts of theData Acquisitiondevice.
5.5.5 Data Acquisition should have automatic recovery function, which can restore normal working status from faults in unmanned situations.
5.6 Other
5.6.1 Data Acquisition shall comply with relevant national and industry electromagnetic compatibility standards.
The mean time between failures (MTBF) ofData Acquisitionshould not be less than 30000 hours.
5.6.3 Data Acquisition should use low-power Embedded System, with a power of less than 10W, and should not use PC based systems.
5.6.4 It is strictly prohibited to design background programs on the Data Acquisition device, which may cause illegal remote control or unauthorized transmission of data packets to other servers.
5.7 Equipment Performance
According to the functional requirements in this chapter, the performance indicators and electromagnetic compatibility indicators of theData Acquisitiondevice should meet the requirements in Appendix 1.
6 **Data transmission process and communication Protocol**
6.1 Transmission between measuring device andData Acquisition
6.1.1 A master-slave half duplex communication method is used between the measuring device and the Data Acquisition device. The slave responds to the request command from the host, and the Data Acquisition is the communication host, while the metering device is the communication slave.
6.1.2 TheData Acquisitionshould support two modes: sending request commands to the measuring device based on data center commands and actively timing them.
6.1.3 The communication between the measuring device and theProtocoldevice shall comply with relevant industry standards. For electric energy meters, refer to the industry standard DL/T 645-1997 "Multi functional Meter Communication Protocol" for implementation. For water meters, gas meters, and heat (cold) meters, refer to the industry standard CJ/T 188-2004 "Technical Conditions for Data Transmission of User Measuring Instruments". support[Modbus Open Protocol](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=Modbus%E5%BC%80%E6%94%BE%E5%BC%8F%E5%8D%8F%E8%AE%AE&zhida_source=entity)Refer to the national standard GB/T 19582-2008 "Industrial Automation Network Specification Based on Modbus Protocol" for implementation.
6.1.4 For measuring devices without industry communication standards, other Protocol supported by Data Acquisition can be used.
6.2 Transmission betweenData Acquisitionand Data Center
6.2.1 Data remote transmission should use a data network based on IP Protocol, and TCP Protocol should be used at the transport layer.
6.2.2 When data is transmitted remotely, the data center establishes TCP listening. The Data Acquisition device does not start TCP listening. The Data Acquisition device initiates a connection to the data center. After TCP is established, it maintains a constant connection state and does not actively disconnect. The Data Acquisition device sends heartbeat packets to the data center at regular intervals and monitors the status of the connection. Once the connection is disconnected, it re establishes the connection.
After the TCP connection is established, the data center should authenticate the identity of the Data Acquisition device. The specific authentication process can be found in Appendix 2.
6.2.4 The data and commands transmitted between theData Acquisitiondevice and the data center should be encrypted. The specific encryption method is described in Appendix 2.
After completing identity verification, the data center uses heartbeat packets to time the Data Acquisition device and verifies the Data Acquisition mode.
6.2.6 In the active timed transmission mode, when a network failure occurs, the Data Acquisition device should store the data that was not reported properly by Real-time, and resume transmission after the network connection is restored to normal.
6.2.7 When energy consumption data cannot be collected correctly due to a malfunction of the measuring device orData Acquisition, theData Acquisitionshould send a fault message to the data center.
6.2.8 The content described in this section corresponds to the flowchart in Appendix 3.
7 **Application layer packet format**
7.1 The application layer data packets of this system use XML format and are transmitted remotely in text form. All interaction data packets between Data Acquisition devices and data centers contain corresponding building codes and Data Acquisition device codes.
7.2 Identity Verification
7.2.1 Request Data Packet
7.2.2 Random Sequence Data Packet: Contains a certain length of random sequence
7.2.3 MD5 Value Data Packet: Contains Verified MD5 Values
7.2.4 Authentication Result Data Packet: Contains authentication results
7.3 System Timing and Heartbeat
7.3.1 Request Data Packet
7.3.2 Response Data Packet: System Time
7.4 Configuration Verification
7.4.1 Request Data Packet
7.4.2 Response packet: includes the set Data Acquisition cycle
7.5 Data Remote Transmission Packet
7.5.1 When the Data Acquisition processor processes energy consumption data, it includes packet number, energy consumption data classification/item code, collection time, and energy consumption data.
7.5.2 When energy consumption data is transmitted remotely without being processed by theData Acquisitiondevice, it includes data packet number, metering device number, collection time, and energy consumption data.
7.5.3 When performing breakpoint retransmission, the total number and number of packets to be retransmitted must also be included.
7.6 Specific[XML packet format](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=XML%E6%95%B0%E6%8D%AE%E5%8C%85%E6%A0%BC%E5%BC%8F&zhida_source=entity)Refer to Appendix 4.
7.7 The data packet format can be extended without affecting the basic functions of the system.
**Appendix 1 Data Acquisition Device Performance Indicators and Electromagnetic Compatibility Requirements**
1. Performance index requirements
Appendix 1 Data Acquisition Performance Index Requirements
|  |  |
| --- | --- |
| parameter | Indicator requirements |
| Collection interface | At least have RS-485 interface |
| Collecting communication speed | The maximum speed is not less than 9600bps |
| Collect communication Protocol | Supports DL/T645-1997, CJ/T188-2004, GB/T19582-2008, each interface is independently configurable |
| Support the number of measuring devices | No less than 32 units |
| sampling cycle | According to data center commands or active scheduled collection, the timing cycle can be configured from 10 minutes to 1 hour |
| Data processing method | Analyze Protocol, perform addition, subtraction, and multiplication operations, and add additional information |
| storage capacity | Not less than 16MB |
| Remote transmission interface | At least one wired or wireless interface |
| Remote transmission cycle | According to the collection cycle Real-time remote transmission |
| Number of supported data servers | At least 2 |
| Configure/maintain interfaces | Having a local configuration/maintenance interface |
| Network function | Receive commands, report faults, encrypt data, resume breakpoint transmission, DNS resolution |
| power | Less than 10W |
2. Electromagnetic compatibility requirements:
(1) GB/T 17626.2-1998 Electromagnetic Compatibility Testing and Measurement Techniques [Electrostatic discharge immunity test](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=%E9%9D%99%E7%94%B5%E6%94%BE%E7%94%B5%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)》Level 3 or above;
(2) GB/T 17626.3-1998 "Electromagnetic Compatibility Testing and Measurement Techniques - Radio Frequency Electromagnetic Field Radiation Immunity Test" Level 2 or above;
(3) GB/T 17626.4-1998 Electromagnetic Compatibility Testing and Measurement Techniques [Electrical Fast Transient Pulse Swarm Immunity Test](https://zhida.zhihu.com/search?content_id=249260008&content_type=Article&match_order=1&q=%E7%94%B5%E5%BF%AB%E9%80%9F%E7%9E%AC%E5%8F%98%E8%84%89%E5%86%B2%E7%BE%A4%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)》Level 3 or above;
(4) GB/T 17626.5-1998 "Electromagnetic Compatibility Testing and Measurement Techniques - Surge (Impulse) Immunity Test" Level 3 or above;
(5) GB 9254-1998 "Radio disturbance limits and measurement methods for information technology equipment" is qualified;
(6) GB/T 17618-1998 "Information technology equipment - Immunity limits and measurement methods" is qualified.
**Appendix 2 Data Acquisition Device Authentication Process and Data Encryption**
1. Identity authentication process
The data center uses the MD5 algorithm for Data Acquisition authentication, with a key length of 128 bits. The specific process is as follows:
(1) After the TCP connection is successfully established, theData Acquisitionsends an identity authentication request to the data center;
(2) The data center sends a random sequence to the Data Acquisition device;
(3) TheData Acquisitioncombines the received random sequence with the locally stored authentication key to form a connection string, calculates the MD5 value of the connection string, and sends it to the data center;
(4) The data center compares the received MD5 value with the local calculation result. If they match, the authentication is successful; otherwise, the authentication fails.
The authentication key is stored in the local file system of the data center and Data Acquisition device, and the data center can update the authentication key of Data Acquisition device through the network.
2. Data encryption
Encrypt XML packets using AES encryption algorithm, with a key length of 128 bits. The encryption key is stored in the local file system of the data center and Data Acquisition device, and the data center can update the encryption key of Data Acquisition device through the network.
**Appendix 3 Data Acquisition Communication Process between Device and Data Center**
Figure 3 Data Acquisition Communication Process between Device and Data Center
\*After successful connection, the Data Acquisition device sends heartbeat packets to the data center at regular intervals to maintain the validity of the connection
\*\*Data Acquisition Select between active timing and passive query modes based on system configuration
\*\*\*The processing function of theData Acquisitiondevice for energy consumption data is selected based on the system configuration
**Appendix 4: XML Data Format for Data Transmission**
**1. Authentication packet (id\_malidate)**
<?xml version="1.0" encoding="utf-8" ?>
<root>
<! -- General Part -->
<!--
Building\_id: Building number
Gateway\_id: Collector ID
Type: The type of authentication packet
-->
<common>
<building\_id>**XXXXXX**</building\_id >
<gateway\_id>**XXX**</gateway\_id >
<type>**One of the following four types of operations**</type>
</common>
<! -- Authentication -->
<! -- There are 4 types of operations
Request: Collector requests authentication (this packet is sent by the collector to the server)
Sequence: The server sends a random sequence with valid sequence sub elements (this packet is sent by the server)
Sent to the collector)
Md5: The collector sends the calculated MD5, and the md5 sub element is valid (this data packet is sent by the collector to the server)
Result: The server sends the verification result, and the result sub element is valid (this data packet is sent by the server to the collector)
-->
<id\_validate operation="**request/sequence/md5/result**">
<sequence >**XXXXXXXX** </sequence >
<md5>**XXXXXXXX**</md5>
<result >**pass/fail**</result >
</id\_validate>
</root>
**2. Heartbeat/Timing Data Packet (Heart\_teat)**
<?xml version="1.0" encoding="utf-8" ?>
<root>
<! -- General Part -->
<!--
Building\_id: Building number
Gateway\_id: Collector ID
Type: The type of heartbeat/timing packet
-->
<common>
<building\_id>**XXXXXX**</building\_id >
<gateway\_id>**XXX**</gateway\_id >
<type>**One of the following two types of operations**</type>
</common>
<! -- Heartbeat/Timing ->
<! -- There are 2 types of operations
Notify: The collector regularly sends survival notifications to the server
Time: The server sends timing information after receiving a survival notification, at which point the child element time is valid
-->
<heart\_beat operation="**notify/time**">
<time>**YYYYMMDDHHMMSS**</time>
</heart\_beat>
</root>
**3. Energy consumption remote transmission data packet**
<?xml version="1.0" encoding="utf-8" ?>
<root>
<! -- General Part -->
<!--
Building\_id: Building number
Gateway\_id: Collector ID
Type: Type of energy consumption remote transmission data packet
-->
<common>
<building\_id>**XXXXXX**</building\_id >
<gateway\_id>**XXX**</gateway\_id >
<type>**One of the following 5 types of operations**</type>
</common>
<! -- Energy consumption remote transmission -->
<! -- There are 4 types of operations
Query: Server query Data Acquisition tool, no child elements required
Reply: The collector's response to server queries
Report: Energy consumption data regularly reported by the collector
Continuous: Energy consumption data that the collector resumes from a breakpoint
Consensus\_ack: After receiving all continuation packets, the server responds to the breakpoint continuation without the need for child elements
There are 5 types of elements
Sequence element: The sequence number of data sent by the collector to the server
Parser element: Whether the data sent to the server has been parsed by the collector
Time element: Data Acquisition Time
The 'total' element is valid during breakpoint retransmission, indicating the total number of packets that need to be retransmitted
Current element: Valid during breakpoint retransmission, representing the number of the current breakpoint retransmission packet
Port element: The device number of the measuring device, with an ID attribute
Function element: The specific acquisition function of each measuring device, with the following three attributes:,
ID attribute: Data Acquisition function number of the measuring device (for use with multifunctional energy meters)
Coding attribute: Energy consumption data classification/item coding
Error attribute: The status code for this feature indicating an error, with 0 indicating no error
-->
<data operation="**query/reply/report/continuous/continuous\_ack**">
<sequence>**XXXXXXXX**</sequence>
<parser>**yes/no**</parser>
<time> **YYYYMMDDHHMMSS** </time>
<total>**XXX**</total>
<current>**XXX**</current>
<meter id="**1**">
<function id="**1**" coding="**XXX**" error="**XXX**">**Data 1**</function>
<function id="**2**" coding="**XXX**" error="**XXX**">**Data 2**</function>
</meter>
<meter id="**2**">
<function id="**1**" coding="**XXX**" error="**XXX**">**Data 1**</function>
<function id="**2**" coding="**XXX**" error="**XXX**">**Data 2**</function>
</meter>
</data>
</root>
**4. Configure information packet (config)**
<?xml version="1.0" encoding="utf-8" ?>
<root>
<! -- General Part -->
<!--
Building\_id: Building number
Gateway\_id: Collector ID
Type: Configure the type of information packet
-->
<common>
<building\_id>**XXXXXX**</building\_id >
<gateway\_id>**XXX**</gateway\_id >
<type>**One of the two types of operations**</type>
</common>
<! -- Configuration Information -->
<! -- There are 2 types of operations
Period: Indicates the server's configuration of the collector's collection period, and the period sub element is valid
Period\_ack: Indicates the response of the collector to the server's collection cycle configuration information
-->
<config operation="**period/period\_ack**">
<period>**15**</period>
</config>
</root>