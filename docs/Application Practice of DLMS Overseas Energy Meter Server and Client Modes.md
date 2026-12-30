<https://zhuanlan.zhihu.com/p/2096639993242505374>
This article mainly includes the following content:
1、 Basic concepts of server and client
2、 Engineering Implementation of Server Mode
3、 Engineering Implementation of Client Mode
4、 Summary: Differences and Characteristics of Two Modes
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
## **1、 Basic concepts of server and client**
**How to achieve the integration of electric energy meters and advanced metering systems during the implementation of overseas AMI (Advanced Metering System) projects [HES](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=HES&zhida_source=entity) The communication docking between main stations is not just about debugging communication parameters, it is actually a matter involving IP resources, SIM card packages[NAT penetration processing](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=NAT+%E7%A9%BF%E9%80%8F%E5%A4%84%E7%90%86&zhida_source=entity)Architecture selection work for concurrent processing capability and O&M overhead.**
**On the other hand, in domestic projects, most electric energy meters rely on [HPLC](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=HPLC&zhida_source=entity) Carrier completes local network access [DCU](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=DCU&zhida_source=entity) Concentrator, which then uploads data to the main station; Some devices are also directly connected to the main station through 4G modules, and the communication logic is mainly completed by the communication module. The electricity meter itself belongs to the passive communication role and generally does not need to pay attention to the networking logic. But the common solution for overseas projects is different: the energy meter has a built-in cellular communication module (supporting 2G/3G/4G Cat.1/NBIoT), which establishes a communication link directly through the public network and HES front-end master station.**
**This direct communication link can be divided into two working forms at the engineering implementation level: the energy meter acts as a TCP server, or the energy meter acts as a TCP client. In DLMS/[COSEM](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=COSEM&zhida_source=entity) In theProtocolsystem, the definition of "server/client" is not the same at different levels, which can easily lead to confusion. Here is a clear distinction:**
**1. Transport Layer (TCP/IP)The party initiating the network connection is the TCP client; The party listening on the port and waiting for the other end to access is the TCP server.**
**2. Application layer (DLMS/COSEM)The electric energy meter always acts as the COSEM server, saving various OBIS objects and responding to the Get read, Set set, and Action execution instructions of the main station; The HES main station serves as the COSEM client, issuing commands related to reading and device control.**
**From this, we can understand the true meaning of "energy meter client mode":At the transport layer, the TCP connection is initiated by the electricity meter, while at the application layer, the electricity meter still passively responds to the master station's centralized reading instructionsThis also corresponds to the description in theProtocolspecification: after the meter completes the connection with HES, the application layer still runs in server mode, waiting for the master station to issue the meter reading task. To fully understand these two working modes, the core is to distinguish the different positioning and implementation differences between the server and client in the transport layer and application layer.**
## **2、 Engineering Implementation of Server Mode**
### **2.1 Function Description**
**The energy meter serves as a TCP (or UDP) server, continuously monitoring the specified port and waiting for HES or DCU to initiate a connection. After the establishment of the link is completed, except for the active reporting of events, all other services follow the passive interaction logic of "requests issued by the main station and responses returned by the electricity meter". The actual choice of TCP or UDP for the project depends on business requirements: TCP can ensure reliable data delivery; UDP has lower resource consumption and is suitable for high-frequency reporting services, but it needs to handle packet loss and duplicate messages on its own. The following text uses TCP as an example to illustrate, and UDP implements the same logic.**
**When the electricity meter operates in server mode, the communication module usually needs to support two TCP channels:**
**TCP channel role business purpose  
Channel 1 server meter reading service, passively receiving and responding to master station centralized reading requests  
Channel 2 client actively reports data such as events, alarms, load curves, etc**
**This is a crucial point: even if the meter operates in server mode, the device's active reporting of data still requires occupying a TCP client channel. Because the report is initiated by the electricity meter sending messages to the outside, it cannot rely on the server channel to complete the business. The server channel will not maintain a connection for a long time and is not suitable for active data push.**
### **2.2 OBIS objects that need to be configured**
**The second attribute under Class41 category is used to configure the server-side listening port number. Typical OBIS encoding example: 00:25.0.0.255.**
**The third attribute under Class42 category is used to read the IP address assigned to the electricity meter by the cellular network. Typical OBIS encoding example: 00:25.1.0.255.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fa/fa56ad677635a5b3.jpg)
## **3、 Engineering Implementation of Client Mode**
### **3.1 Function Description**
**The emergence of the client mode is due to the practical limitations of overseas cellular networks: after cellular network access, the IP address obtained by the energy meter is often not a fixed address. The allocation of operators is mostly [CGNAT](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=CGNAT&zhida_source=entity) The private network IP (10. x, 100.64. x network segment) or dynamically changing public network IP cannot be used by the main station to actively initiate a connection to the electricity meter with a fixed IP.**
**The corresponding solution is to switch the role of the transport layer: the energy meter acts as the TCP client and actively initiates a connection to the HES master station. On this basis, two core mechanisms that are not required by the server-side mode have been derived: device registration (Registration/Logon) and link heartbeat (Heartbeat).**
### **3.2 Registration: Online completion of file creation**
**The registration message is actively sent by the energy meter to the main station to inform it that "this meter has been put online". After receiving the message, the main station completes the creation of the meter's file.**
**·Working mechanism: Relying on DataNotification messages to report the meter serial number to the main station; By default, plaintext transmission is used without encryption or authentication processing; The network login action is triggered actively by the electricity meter, and the Protocol level does not require the main station to reply to messages.**
**·Basis for filing: The main station establishes a communication file based on the device serial number carried in the reported message,Do not use IP address as a filing identifierThis is also the core foundation for this mode to adapt to dynamic IP environments.**
**·Report content: The push content is defined by the push\_ort\_ist list in Push Setup On Connectivity (OBIS: 00:25.9.0.255, Class40). The first element of the list is fixed to the logical name of the object itself, followed by the data items that need to be reported; The industry standard configuration will push three items: network login OBIS object, device serial number OBIS object, and actual value of device serial number.**
**The list of key objects involved is as follows:**
**Number Class Category OBIS Encoding Attribute Object Meaning Data Type  
1 40 00:25.9.0.255 1 Push Setup On Connectivity logical name octetstring [6]  
2 1 00:96.1.0.255 1 Device Serial Number Object Logical Name octetstring [6]  
3 1 00:96.1.0.255 2 Device serial number Actual value octetstring**
**The IP and port information of the HES master station in client mode is stored in the 6th attribute of the Class29 category destination\_dest, in the format of IP: port, for example: 115.238.36.165:2892.**
**Message Example (Device Serial Number: 123456789012, including Protocol encapsulation layer) DataNotification. request Message: 00 01 00 01 00 66 00 33 0 F 00000001 0C 07 E8 04 05 03 0A 2C 2F FF 80 00 00 02 03 09 06 00 00 19 09 00 FF 09 06 00 00 60 01 00 FF 0A 0D 30 35 35 38 38 30 31 32 33 34 35 36 37**
**Message field parsing: 00 01- Protocol version; 00 01- Source logical address; 00 66- Target logical address; 00 33- Message length; 0F - Data Notification login identifier; 00000001——LongInvokeIdAndPriority； 0C 07 E8 04 05 03 0A 2C 2F FF 80 00 00- Time field; 02 03； 09 06 00 00 19 09 00 FF - OBIS object; 09 06 00 00 60 01 00 FF - OBIS object; 0A 0D 30 35 38 38 30 31 32 33 34 35 36 37- Equipment serial number.**
**Corresponding DataNotification. response response message: 00 01 00 01 00 01 00 Response parsing: 00 01- Version; 00 00- Source logical address; 00 01- Target logical address; 00 00- Message length.**
**Additional explanation: Some HES master stations will not return registration response messages. Thanks to the reliable transmission characteristics of TCP itself, the meter side can sense the connection status to determine whether the main station has received the online notification.**
### **3.3 Heartbeat: Link activation and fault identification**
**The heartbeat message is also actively sent by the energy meter to the main station, with the function of announcing to the main station that its communication link is available and maintaining a long connection state.**
**·Default heartbeat cycle: 2 minutes, parameters support configuration modification;**
**·Message payload: does not carry business data, only reports cellular signal strength, with a value range of 0-31;**
**·Interaction logic: The electricity meter sends a Request request message, and the main station must reply with a Response response message.**
**Example of heartbeat message [HeartBeat](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=HeartBeat&zhida_source=entity). Request: 01 00 01 00 03 00 03 01 11 04 Analysis: Version 0001, source address 0001, destination address 0000, message length 0003; 01 represents the heartbeat indicator; 11 is the signal strength; 04 is the data domain.**
**HeartBeat.Response：00 01 00 00 00 01 00**
**There are two conditions for triggering the meter to re execute the registration process. If either condition is met, re registration is required: the heartbeat message timeout has not received a response, and the device IP address has changed. The meter re reports the registration message, allowing HES to obtain the latest communication address of the device, which is also the core logic of adapting the client mode to the dynamic IP environment.**
### **3.4 OBIS Objects to be Implemented**
**In addition to the Class41 attribute 2 listening port and Class42 attribute 3 local IP address mentioned earlier, the client mode also requires the addition of two sets of configuration parameters:**
**1. HES server IP address and port, configured in Class29 property 6;**
**2. The heartbeat cycle is set to 120 seconds by default, and the parameters can be adjusted. Generally, custom OBIS entries are used to configure this parameter.**
**There are two implementation schemes for client mode TCP channels, choose one to deploy:**
**Description of the required number of TCP channels for application scenarios  
Reporting business and HES main station to the same address only requires one TCP client channel for meter reading, and reporting business to reuse the same connection, saving Hardware resources  
Report business docking to an independent server, with at least 2 TCP client channels different from the HES address. One channel connects to HES for meter reading, while the other connects to the reporting server to push event data**
**This is also a prominent advantage of the client mode in meters with limited memory resources: when meter reading and reporting point to the same service address, the entire machine only needs one TCP client channel; On the other hand, in the server-side mode, a minimum of 1 server-side channel and 1 client-side channel are required, totaling 2 channels.**
**http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)**
## **4、 Summary: Differences and Characteristics of Two Modes**
### **4.1 Comparison Table of Core Differences**
**Comparison Dimension Server Mode Client Mode  
Connect the initiator HES/DCU main station equipment energy meter  
Transport layer role meter as TCP server meter as TCP client  
The application layer role of the electric meter is COSEM server, and the passive response command is still COSEM server  
The IP address condition requires a fixed public IP address with a private APN, and the address can be routed; It can also be accessed through [SMS](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=SMS&zhida_source=entity) Report that your own IP supports dynamic IP and private network IP, and can run with a regular public network APN  
Essential working mechanism: port monitoring+passive response device registration, link heartbeat, abnormal re registration  
The minimum number of TCP channels is 2 (1 for server meter reading and 1 for client reporting), but only 1 can be used (meter reading reporting at the same address); If the addresses are different, 2 routes are required  
NAT penetration processing relies on the operator to complete static/port mapping configuration, and outbound connections naturally bypass NAT restrictions  
The concurrent pressure is concentrated in HES and needs to be expanded according to the scale planning of 10000 level equipment. The pressure is concentrated in HES to maintain long-term connections, and a single server can support approximately 10000 devices  
The communication performance ofReal-timeis high, and the main station can initiate access at any time, relying on long links; Constrained by the heartbeat preservation mechanism  
The consumption of server resources is relatively low, with short connections that can be disconnected upon completion of business. The consumption is high, and long-term connections need to be established and heartbeat messages need to be processed  
Long term online public network resource overhead results in higher resource consumption and relative savings  
O&MThe difficulty logic is simple, the stability is good, and the complexity is high. It is difficult to develop and debug state machines for reconnection and re registration  
The cost of static IP+private APN related to operators will incur monthly rent, which is about $525 per device per month. Using a regular APN does not require bearing static IP fees  
Adapt to small and medium-sized projects with private APNs and large-scale public network access projects with over 10000 units**
### **4.2 Industry Actual Networking Types**
**There are three common networking solutions for direct communication on construction sites, among which the first two are the two modes introduced in this article:**
**1. Dynamic IP, device long-term online (client mode)As a TCP client, the main station identifies the meter by device number and maintains the link through heartbeat. Both public and private network APNs can be used, and Real-time has excellent performance; But when the device scale is large, HES needs to perform horizontal expansion (a single machine can support about 10000 devices), and heartbeat messages will bring a small amount of traffic overhead. Generally, the Load Balancing component is used to solve the pressure.**
**2. Static IP, device long-term online (server mode)The electricity meter serves as a continuous listening port for the TCP server, and the main station establishes a connection as needed. Once the service is completed, the link is disconnected. The software logic is simple and reliable, with minimal server resource usage; But static IP needs to be configured, which consumes more public network resources.**
**3. Wake up mechanism combined with dynamic/static IPThe electricity meter is mostly offline. After receiving SMS or dial-up wake-up instructions, a communication link is established and the business is immediately disconnected upon completion of processing. Suitable for large-scale projects with strict requirements for traffic and server resources; But the interaction process is cumbersome and the communication status is difficult to control.**
### **4.3 Mode selection reference suggestions**
**✅ Priority should be given to using the server-side mode, as long as the following conditions are met:**
**1. The project volume is controllable, and static public IP addresses and private APNs can be applied to the operator;**
**2. Require the main station to be able to access the electricity meter at any time, and hope that the software on the electricity meter side can be implemented as simply and stably as possible;**
**3. TheO&Mteam has the ability to plan and configure APN and IP addresses.**
**✅ Priority should be given to using the client mode, as long as the following conditions are met:**
**1. Deploying in the public CGNAT network environment, local operators no longer sell IPv4 static addresses;**
**2. The number of project equipment has reached the level of tens of thousands, and we hope to rely on elastic expansion instead of static IP planning;**
**3. The project is cost sensitive and we hope to save on monthly expenses for static IP and private APN;**
**4. Can accept more complex state machine logic and a small amount of traffic overhead caused by heartbeats.**
**✅ Hybrid deployment plan:**
**1. A single electricity meter can enable two modes simultaneously (allowed by theProtocolspecification): reporting services go through the client channel, and meter reading services go through the server channel;**
**2. Deploy by region: Run server mode in regions with private APN resources, and run client mode in regions with public network environments.**
**In actual development, it is feasible for the energy meter to support the coexistence of two modes. The device relies on configuration parameters related to the client mode to control whether this function is enabled, while the server mode is generally kept normally open for passive TCP access by the main station; It's not just about choosing between two options. However, running in dual mode simultaneously will increase the consumption of meter memory resources and require the cellular communication module to support multiple TCP connections.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e8/e8541cc68a9b440e.jpg)
### **4.4 An easily overlooked industry consensus**
**There is no superiority or inferiority between the two working modes at theProtocollevel, the essence isThe division of labor selection for "which side bears the cost of network accessibility"。**
**·Server mode: Shifting costs to the network layer requires investment in IP resources, APN dedicated lines, and NAT mapping configuration;**
**·Client mode: The cost falls on the software implementation level, which requires handling complex state machines, heartbeat maintenance, and long-term connection maintenance. At the same time, the HES main station needs to be expanded and adapted.**
**With the depletion of IPv4 address resources, major operators are generally turning to CGNAT[PSM](https://zhida.zhihu.com/search?content_id=285965827&content_type=Article&match_order=1&q=PSM&zhida_source=entity)/EDRX power-saving strategy and client mode have gradually become the mainstream choice for overseas AMI projects. This can also explain why in recent years, HES interface specifications in the Middle East, Southeast Asia, and Africa have almost all set "login+heartbeat, 2-minute heartbeat cycle" as the standard requirement.**
**This article is for personal study and note taking. It is inevitable that there may be some carelessness. We welcome everyone to supplement and correct us.**