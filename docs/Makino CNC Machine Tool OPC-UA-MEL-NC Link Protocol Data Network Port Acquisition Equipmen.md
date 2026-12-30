<https://zhuanlan.zhihu.com/p/22716703324>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT *Editor daq iot*  Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/59/59e0d9a228c22744.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d1/d14830fe247f8043.jpg)
The parameter types supported for acquisition are as follows:
2）[MEL](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=MEL&zhida_source=entity) Management functions
Obtain MEL version information.
Obtain [MES](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=MES&zhida_source=entity) version information.
Obtain EDM message resources.
3) Alarm management function
Obtain EDM NC alarm information.
4) Operating status management function
Obtain the current status of the EDM CNC system.
Obtain current coordinate data and modal data.
5) Program running status management function
Obtain data related to [DEM](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=DEM&zhida_source=entity) NC program operation.
6) Program data management function
Transfer/receive programs to/from EDM NC.
Obtain the program list of EDM NC.
Delete programs in EDM NC.
7) Parameter management function
Obtain EDM CNC parameter data.
8) Macro management function
Obtain macro variables of EDM NC.
9) Tool and workpiece management function
Obtain the workpiece coordinate offset data of the EDM CNC lathe.
Obtain EDM CNC electrode offset data.
10) I/O management function
Obtain [EDM machining](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=%E7%94%B5%E7%81%AB%E8%8A%B1%E5%8A%A0%E5%B7%A5&zhida_source=entity)  CNC functions and machine operation switch status NC.
11) Machining condition management function
Obtain machining condition settings of EDM CNC.
12) Maintenance management function
Obtain EDM CNC machining tracking data and running time
----------------------------Solution-------------------------------
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
### Functional Overview
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity) TheData Acquisitionsystem is a set of equipment and management software that runs on theEdge Computingmachine. It is mainly used for collecting, controlling, storing, querying, displaying, and uploading data from various instruments and equipment (PLC, injection molding machine, CNC machine tool, electric meter, flow meter, etc.).
The main functions of the system include:
* Flexible transmission configuration (links, storage, devices, factors, upload services)
* Data Acquisition and upload
* Real-time Monitoring (device, upload)
* Alarm configuration and monitoring
* Data storage and querying (tables, charts [Web API](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=Web+API&zhida_source=entity)）
* Configuration and visualization design
* User and permission management
* Multi language interface support
### Runtime environment
| project | Requirement |
| --- | --- |
| Operating system | Windows、Linux |
| Software infrastructure environment | .NET 6 |
| [Client browser](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity) | Edge、Chrome、Firefox、[Safari](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=Safari&zhida_source=entity), Opera, etc. |
| Collect system access address | http://localhost:16801/scada.html |
| Configuration visualization access address | http://localhost:16804/diagram.html |
### Supported Devices
### Support communication links
The communication links supported by the system include:
| Link type | communication link |
| --- | --- |
| TCP | TCP client |
|  | TCP server |
| serial port | Serial UART |
| UDP | UDP |
| HTTP | HTTP server |
|  | HTTP client |
| [OPC](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=OPC&zhida_source=entity) | [OPC-UA](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity) |
|  | OPC-DA |
| [MQTT](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) | MQTT-TCP |
|  | MQTT-[WebSocket](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=WebSocket&zhida_source=entity) |
### Support communication Protocol
Some communication protocols supported by the system include (**continuously updated**）：
| Protocol Type | Main Protocol | Child Protocol |
| --- | --- | --- |
| PLC communication Protocol | [Modbus](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=Modbus&zhida_source=entity) | Modbus-RTU |
|  |  | Modbus-TCP |
|  |  | Modbus-ASCII |
|  | [Siemens S7](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=%E8%A5%BF%E9%97%A8%E5%AD%90Siemens+S7&zhida_source=entity) |  |
|  | [Mitsubishi MELSEC](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=%E4%B8%89%E8%8F%B1MELSEC&zhida_source=entity)  Communication Protocol | MELSEC-1E |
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
|  | [IEC104](https://zhida.zhihu.com/search?content_id=253565710&content_type=Article&match_order=1&q=IEC104&zhida_source=entity) |  |
| Environmental Monitoring Communication Protocol | HJ212 |  |
|  | SL651 |  |
|  | SZY206 |  |
### Noun explanation
### equipment
The system collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
### factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for a measuring instrument, the following attributes can be referred to as a factor:
* Latest measurement value (measurement value)
* Current device status: Measuring, Standby, Fault, etc. (status)
* Start measurement, stop measurement (control unit)
### link
The physical connection method between the system and the device, as well as the basic communication Protocol, refers to the part below the link layer during the communication process. For example, using a serial communication cable and UART communication Protocol; Or use Ethernet cable and TCP/IP communication Protocol. Support multiple devices to share a link.
### drive
A functional module that implements functions such as collection, uploading, and storage. According to functional division, it includes collection driver (realizing collection communication Protocol parsing), upload driver (realizing upload communication Protocol parsing), link driver (realizing specific link connection and data transmission and reception), storage driver (realizing specific database storage and operation), etc.
### Upload service
The system uploads data to the platform or other devices using specific links and communication Protocol.
### Upload factor
The factors to be uploaded to the platform or other devices.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bffc9a77b8b3c5f2.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9d667b84931ddbf8.jpg)