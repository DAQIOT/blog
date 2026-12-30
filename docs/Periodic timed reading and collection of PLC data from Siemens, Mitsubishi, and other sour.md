<https://zhuanlan.zhihu.com/p/31817604283>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
[DAQ](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=DAQ&zhida_source=entity) for [IIOT](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a set of equipment and management running on theEdge Computingmachine  
Li software is mainly used for collecting, controlling, storing, querying, displaying, and uploading data of various instruments and equipment (PLC, injection molding machine, CNC machine tool, electric meter, flow meter, etc.).  
The main functions of the system include:  
Flexible transmission configuration (links, storage, devices, factors, upload services)  
Data Acquisition and upload  
Real-time monitoring (device, upload)  
Alarm configuration and monitoring  
Data storage and querying (tables, charts, etc.)[Web API](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=Web+API&zhida_source=entity)）  
Configuration and visualization design  
User and permission management  
The interface supports multiple languages  
1.2 **Runtime environment**
|  |  |
| --- | --- |
| project | Requirement |
| Operating system | Windows、Linux |
| Software infrastructure environment | .NET 6 |
| Client browser | Edge、Chrome、Firefox、Safari、[Opera](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=Opera&zhida_source=entity)wait |
| Collect system access address | http://localhost:16801/scada.html |
| Configuration visualization access address | http://localhost:16804/diagram.html |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/08/08f5dd609680c487.jpg)
1.3 **Supported Devices**  
1.3.1 Support for communication links  
The communication links supported by the system include:
|  |  |
| --- | --- |
| Link type | communication link |
| TCP | TCP client |
|  | TCP server |
| serial port | Serial UART |
| UDP | UDP |
| HTTP | HTTP server |
|  | HTTP client |
| OPC | [OPC-UA](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity) |
|  | OPC-DA |
| MQTT | MQTT-TCP |
|  | MQTT-WebSocket |
Continuously updated...  
1.3.2 **Support communication Protocol**  
The partial communication supported by the system Protocol includes:
|  |  |  |
| --- | --- | --- |
| Protocol Type | Main Protocol | Child Protocol |
| PLC communication Protocol | Modbus | Modbus-RTU |
|  |  | Modbus-TCP |
|  |  | Modbus-ASCII |
|  | Siemens S7 |  |
|  | Mitsubishi MELSEC Communications Protocol | MELSEC-1E |
|  |  | MELSEC-3C |
|  |  | MELSEC-3E |
|  |  | MELSEC-4C |
|  |  | MELSEC-4D |
|  |  | Mitsubishi-Fx |
| OPC Communication Protocol | OPC-UA |  |
|  | OPC-DA |  |
| MQTT communication Protocol | MQTT-JSON |  |
| Energy meter communication Protocol | DL/T645 |  |
|  | DLMS | DLMS-LN |
|  |  | DLMS-SN |
|  | IEC62056-21 |  |
|  | Edmi Command-Line |  |
| IEC Communication Protocol | IEC103 |  |
|  | IEC104 |  |
| Environmental Monitoring Communication Protocol | HJ212 |  |
|  | SL651 |  |
|  | SZY206 |  |
Continuously updated....................  
1.4 **Noun explanation**  
1.4.1 **equipment**  
The system collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.  
1.4.2 **factor**  
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for a measuring instrument, the following attributes can be referred to as a factor:  
Latest measurement value (measurement value)  
Current device status: Measuring, Standby, Fault, etc. (status)  
Start measurement, stop measurement (control unit)  
1.4.3 **link**  
The physical connection method between the system and the device, as well as the basic communication Protocol, refers to the part below the link layer during the communication process. For example, using a serial communication cable and UART communication Protocol; Or use Ethernet cable and TCP/IP communication Protocol. Support multiple devices to share a link.  
1.4.4 **drive**  
A functional module that implements functions such as collection, uploading, and storage. According to functional division, it includes collection driver (realizing collection communication Protocol parsing), upload driver (realizing upload communication Protocol parsing), link driver (realizing specific link connection and data transmission and reception), storage driver (realizing specific database storage and operation), etc.  
1.4.5 **Upload service**  
The system uploads data to the platform or other devices using specific links and communication Protocol.  
1.4.6 **Upload factor**  
The factors to be uploaded to the platform or other devices.
**1.3 Supporting devices**
**1.3.1**
**Support communication links**
The communication links supported by the system include: Shanghai DAQ-IoT Network Technology Co., Ltd
6
**Link type**
**communication link**
**TCP**
TCP client
TCP server
**serial port**
Serial UART
**UDP**
UDP
**HTTP**
HTTP server
HTTP client
**OPC**
OPC-UA
OPC-DA
**MQTT**
MQTT-TCP
MQTT-WebSocket
**1.3.2**
**Support communication Protocol**
The partial communication supported by the system Protocol includes:
**Protocol Type**
**Main Protocol**
**Child Protocol**
**PLC communication Protocol**
Modbus
Modbus-RTU
Modbus-TCP
Modbus-ASCII
[Siemens](https://zhida.zhihu.com/search?content_id=255385985&content_type=Article&match_order=2&q=%E8%A5%BF%E9%97%A8%E5%AD%90&zhida_source=entity) Siemens S7
Mitsubishi MELSEC Communications Protocol
MELSEC-1E
MELSEC-3C Shanghai DAQ-IoT Network Technology Co., Ltd
7
MELSEC-3E
MELSEC-4C
MELSEC-4D
Mitsubishi-Fx
**OPC Communication Protocol**
OPC-UA
OPC-DA
**MQTT communication Protocol**
MQTT-JSON
**Energy meter communication Protocol**
DL/T645
DLMS
DLMS-LN
DLMS-SN
IEC62056-21
Edmi Command-Line
**IEC Communication Protocol**
IEC103
IEC104
**Environmental Monitoring Communication Protocol**
HJ212
SL651
SZY206