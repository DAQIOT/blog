<https://zhuanlan.zhihu.com/p/1890073684754019175>
As a professional provider of IoT, Data Acquisition, and solution, I am a data acquisition IoT editor *daq-iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ff/ffb3bd2f6f48e5d8.jpg)
The DAQ for IIOT Universal Industrial Data Acquisition system is a set of equipment and management software running on the Edge Computing machine, mainly used for data acquisition, control, storage, query, display, and upload of various instruments and equipment (PLC, injection molding machine, CNC machine, electric meter, flow meter, etc.).
The main functions of the system include:
* Flexible transmission configuration (links, storage, devices, factors, upload services)
* Data Acquisition and upload
* Real-time Monitoring (device, upload)
* Alarm configuration and monitoring
* Data storage and querying (tables, charts[Web API](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=Web+API&zhida_source=entity)）
* Configuration and visualization design
* User and permission management
* Multi language interface support
### Runtime environment
| project | Requirement |
| --- | --- |
| Operating system | Windows、Linux |
| Software infrastructure environment | .NET 6 |
| [Client browser](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity) | Edge, Chrome, Firefox, Safari, Opera, etc |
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
| OPC | [OPC-UA](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity) |
|  | OPC-DA |
| MQTT | MQTT-TCP |
|  | MQTT-WebSocket |
Note:**For more support of Protocol, please refer to our Protocol driver table**
### Support communication Protocol
The partial communication supported by the system Protocol includes:
| Protocol Type | Main Protocol | Child Protocol |
| --- | --- | --- |
| PLC communication Protocol | [Modbus](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=Modbus&zhida_source=entity) | Modbus-RTU |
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
|  | [IEC104](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=IEC104&zhida_source=entity) | Master and slave modes |
| Environmental Monitoring Communication Protocol | [HJ212](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=HJ212&zhida_source=entity) |  |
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
## service idea
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!
## Software installation and certification
### Install on 64 bit Windows system
### Environment Preparation
Before installing the system, please ensure that NET6 has been successfully installed. You can download and install it from Microsoft's official website NET6。
[https://download.visualstudio.microsoft.com/download/pr/9b8baa92-04f4-4b1a-8ccd-aa6bf31592bc/3a25c73326e060e04c119264ba58d0d5/dotnet-sdk-6.0.418-win-x64.exea](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/9b8baa92-04f4-4b1a-8ccd-aa6bf31592bc/3a25c73326e060e04c119264ba58d0d5/dotnet-sdk-6.0.418-win-x64.exe)
If it is an older Windows system, the following essential packages may need to be installed first (if the service cannot be started during the installation process, it is usually necessary to install the essential packages):
Essential Package 1:
[https://download.visualstudio.microsoft.com/download/pr/b929b7fe-5c89-4553-9abe-6324631dcc3a/296F96CD102250636BCD23AB6E6CF70935337B1BBB3507FE8521D8D9CFAA932F/VC\_redist.x64.exea](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/b929b7fe-5c89-4553-9abe-6324631dcc3a/296F96CD102250636BCD23AB6E6CF70935337B1BBB3507FE8521D8D9CFAA932F/VC_redist.x64.exe)
Essential Package 2:
[https://download.microsoft.com/download/0/8/E/08E0386B-F6AF-4651-8D1B-C0A95D2731F0/Windows6.1-KB3063858-x64.msua](https://link.zhihu.com/?target=https%3A//download.microsoft.com/download/0/8/E/08E0386B-F6AF-4651-8D1B-C0A95D2731F0/Windows6.1-KB3063858-x64.msu)
### software installation
After downloading the installation package, run the installation program as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/12/12f3093623efc2ed.jpg)
Select the installation directory and click the start installation button to complete the system installation.
### Open the management page
After the system installation is completed, you can use a modern browser (recommended Edge or Chrome) to enter the address bar http://localhost:16801/scada.html Visit the management page. As the system requires login, the first step is to enter the login page:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aa7b1984aafe8c13.jpg)
Default system account:
| account | password | Explanation |
| --- | --- | --- |
| admin | 123456 | No user management permission |
| super | 123456 | All permissions |
After logging in, you can enter the system homepage, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b9/b9e7069f6ea202ae.jpg)
If necessary, the system can freely switch interface languages. The following image shows the English interface:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/89/89d687d3c3fe1f5b.jpg)
### System authentication
The system has a 14 day trial period, and after the trial period ends, the system needs to be authenticated before it can be used normally (otherwise the system cannot collect data). The authentication operation is completed on the system configuration page (Settings ->System Configuration):
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8a/8ae723b750dd453a.jpg)
The authentication process is as follows:
1. Copy the machine code and provide it to the supplier.
2. Obtain certification documents from suppliers.
3. Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
## Transmission and storage configuration
### Transmission architecture
Collecting, uploading, and storing[System Architecture Diagram](https://zhida.zhihu.com/search?content_id=255810253&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E5%9B%BE&zhida_source=entity)as shown below