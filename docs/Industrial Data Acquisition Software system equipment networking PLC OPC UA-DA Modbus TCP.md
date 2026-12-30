<https://zhuanlan.zhihu.com/p/24768697120>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)editor *daq-iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
| Shanghai DAQ-IoT Network Technology Co., Ltd. Data Acquisition System User Manual |
| --- |
|  |
|  |
| Version: V 4.1 |
|  |
| department | Product Department | Classification | Internal disclosure |
| --- | --- | --- | --- |
| File Number |  | Author |  |
| Creation Date | 2022 | Last updated | 2022.04 |
**1 System Overview 5**1.1 Function Overview 51.2 Operating Environment 51.3 Supporting Devices 6*1.3.1 Support communication link 61.3.2 Support communication Protocol 6*1.4 Definition of Nouns 8*1.4.1 Equipment 81.4.2 Factor 81.4.3 Link 81.4.4 Driver 81.4.5 Upload Service 81.4.6 Upload Factor 8**2 Service Philosophy 93 Software Installation and Certification 10**3.1 Installing 10 on a 64 bit Windows system*3.1.1 Environment Preparation 103.1.2 Software Installation 10*3.2 Open the management page 113.3 System authentication 14**4 Transmission and Storage Configuration 15**4.1 Transmission Architecture 154.2 Driver Management 154.3 Data Acquisition Configuration 16*4.3.1 Storage Plan 164.3.2 Link Configuration 184.3.3 Device Configuration 20*4.4 Data Upload Configuration 214.5 Configuration Import and Export 23*4.5.1 Configuration Export 234.5.2 Configuration Import 23**5 Real-time Monitoring 25**5.1 System Start Stop 255.2 Equipment Monitoring 255.3 Upload Monitoring 26**6 Historical data query 27**6.1 Data Query 276.2 Table Format 276.3 Chart Format 28**7 Alarm Configuration and Monitoring 29**7.1 Alarm Configuration 297.2 Alarm Storage 297.3 Alarm Monitoring 307.4 Alarm Query 31**8 User and Permission Management 32**8.1 Default User 328.2 User Role 32**9 Configuration Visualization 33**9.1 Function Overview 339.2 Application Examples 339.3 Interface Introduction 34*9.3.1 Visualization homepage 349.3.2 Visualization design page 349.3.3 Visualization operation page 36*9.4 Data Sources 37*9.4.1 Data Reference 379.4.2 Text Data Source 389.4.3 Conditional Data Source 389.4.4 Chart Data 38*9.5 Event 38*9.5.1 Event Overview 389.5.2 Factor Modification Event 399.5.3 Value Change Event 399.5.4 Page Switching Event 39***Appendix 1 Equipment Status Code 40 Appendix 2 Data Sources and Expressions 41**A2.1 Variable Reference 41A2.2 Expression Type 41A2.3 Factor Configuration Expression 41**Appendix 3 MODBUS Configuration Instructions 43**A3.1 Driver and link selection 43A3.2 Acquisition interval selection 43A3.3 Storage mode 43A3.4 Channel type 43A3.5 Bit wise value 44A3.6 Continuous address 44
## System Overview
### Functional Overview
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)TheData Acquisitionsystem is a set of equipment and management software that runs on theEdge Computingmachine. It is mainly used for collecting, controlling, storing, querying, displaying, and uploading data from various instruments and equipment (PLC, injection molding machine, CNC machine tool, electric meter, flow meter, etc.).
The main functions of the system include:
* Flexible transmission configuration (links, storage, devices, factors, upload services)
* Data Acquisition and upload
* Real-time Monitoring (device, upload)
* Alarm configuration and monitoring
* Data storage and querying (tables, charts[Web API](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=Web+API&zhida_source=entity)）
* Configuration and visualization design
* User and permission management
* Multi language interface support
### Runtime environment
| project | Requirement |
| --- | --- |
| Operating system | Windows、Linux |
| Software infrastructure environment | .[NET 6](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=NET+6&zhida_source=entity) |
| [Client browser](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity) | Edge, Chrome, Firefox, Safari, Opera, etc |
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
| OPC | OPC-UA |
|  | OPC-DA |
| [MQTT](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) | MQTT-TCP |
|  | MQTT-WebSocket |
Note:**For more support of Protocol, please refer to our Protocol driver table**
### Support communication Protocol
The partial communication supported by the system Protocol includes:
| Protocol Type | Main Protocol | Child Protocol |
| --- | --- | --- |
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
## Service Philosophy
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!
## Software installation and certification
### Install on 64 bit Windows system
### Environment Preparation
Before installing the system, please ensure that NET6 has been successfully installed. You can download and install it from Microsoft's official website NET6。
| [https://download.visualstudio.microsoft.com/download/pr/9b8baa92-04f4-4b1a-8ccd-aa6bf31592bc/3a25c73326e060e04c119264ba58d0d5/dotnet-sdk-6.0.418-win-x64.exe](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/9b8baa92-04f4-4b1a-8ccd-aa6bf31592bc/3a25c73326e060e04c119264ba58d0d5/dotnet-sdk-6.0.418-win-x64.exe) |
| --- |
If it is an older Windows system, the following essential packages may need to be installed first (if the service cannot be started during the installation process, it is usually necessary to install the essential packages):
Essential Package 1:
| [https://download.visualstudio.microsoft.com/download/pr/b929b7fe-5c89-4553-9abe-6324631dcc3a/296F96CD102250636BCD23AB6E6CF70935337B1BBB3507FE8521D8D9CFAA932F/VC\_redist.x64.exe](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/b929b7fe-5c89-4553-9abe-6324631dcc3a/296F96CD102250636BCD23AB6E6CF70935337B1BBB3507FE8521D8D9CFAA932F/VC_redist.x64.exe) |
| --- |
Essential Package 2:
| [https://download.microsoft.com/download/0/8/E/08E0386B-F6AF-4651-8D1B-C0A95D2731F0/Windows6.1-KB3063858-x64.msu](https://link.zhihu.com/?target=https%3A//download.microsoft.com/download/0/8/E/08E0386B-F6AF-4651-8D1B-C0A95D2731F0/Windows6.1-KB3063858-x64.msu) |
| --- |
### software installation
After downloading the installation package, run the installation program as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a9/a91dd376cad2b150.jpg)
Select the installation directory and click the start installation button to complete the system installation.
### Open the management page
After the system installation is completed, you can use a modern browser (recommended Edge or Chrome) to enter the address bar http://localhost:16801/scada.html Visit the management page. As the system requires login, the first step is to enter the login page:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/10/10e9c0fbbf0a9d4b.jpg)
Default system account:
| account | password | Explanation |
| --- | --- | --- |
| admin | 123456 | No user management permission |
| super | 123456 | All permissions |
After logging in, you can enter the system homepage, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/355f44afe710300b.jpg)
If necessary, the system can freely switch interface languages. The following image shows the English interface:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/cab1d0a895a0dfb9.jpg)
### System authentication
The system has a 14 day trial period, and after the trial period ends, the system needs to be authenticated before it can be used normally (otherwise the system cannot collect data). The authentication operation is completed on the system configuration page (Settings ->System Configuration):
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/00/004b6599551caa10.jpg)
The authentication process is as follows:
1. Copy the machine code and provide it to the supplier.
2. Obtain certification documents from suppliers.
3. Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
## Transmission and storage configuration
### Transmission architecture
Collecting, uploading, and storing[System Architecture Diagram](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E5%9B%BE&zhida_source=entity)as shown below
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a1/a1edd3c2986bd97a.jpg)
In general, the core function of the system is to collect data from devices, store the data, and upload it to the platform. Each transmission requires the use of a communication link and some form of communication Protocol. So, the entire transmission and storage process will have the following modules:
* communication link
* Collect Protocol
* Upload Protocol
* Storage solution
For each module, the system adopts a driver+configuration mode to meet the requirements. Taking the storage solution as an example, the storage driver contains code to store data in a certain database (such as MySQL), while the storage configuration includes connection strings and when to store these contents.
### Driver Management
Drivers are code libraries that implement specific functions and can be imported into the system as needed. The following is the management page for the collection driver:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/50c7970ef8658fd2.jpg)
Generally, drivers are obtained from suppliers, uploaded to the system, and can be used after configuration. For specific application scenarios, drivers can also be developed independently based on the development documentation.
### Data Acquisition Configuration
Data Acquisition requires configuration of storage scheme, communication link, and communication Protocol.
### Storage solution
Each device can choose different storage solutions (or all devices can choose the same storage solution). The storage scheme management page (Storage Management ->Storage Scheme) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cb/cbcc6b3336cc8186.jpg)
In the storage scheme, you can choose the type of database to store, storage timing, whether to store status, data format, etc.
### Support database
The system supports databases such as SQLite, SQL Server, MySQL, etc.
### concatenate strings
For SQLite databases, fill in the file path with the connection string, such as:
| D:\db\mydb.db |
| --- |
The typical connection string format for SQL Server is:
| Data Source=MY-COMPUTER\SQLEXPRESS;Initial Catalog=mydb;User Id=sa;Password=password; |
| --- |
The typical connection string format for MySQL is:
| User ID=root;Password=password;Host=localhost;Port=3306;Database=mydb; |
| --- |
### Storage timing
There are two types of storage timing, namely interval time and specified time.
The interval time needs to be filled in with a time unit of ms, and the data will be stored once each time this interval is reached. For example, filling in 60000 means storing once a minute.
The format for filling in the specified time is: 'HH: mm HH: mm HH: mm', which only supports filling in hours and minutes. At a designated time each day, data will be stored once. For example, if you fill in '08:00 12:00 16:00', the data will be stored once at 8:00, 12:00, and 16:00 respectively.
### data format
Data formats include strings and numbers. If all the data collected by the system is digital, it is recommended to use digital format, which can save space and improve performance. If the data includes non numeric strings, only string format can be selected.
### storage state
After selecting the storage status, the database stores both the data and the current state of the storage device. When the device is offline, the collected data will still be the last collected value. The specific values of equipment status are shown in Appendix 1.
### Database maintenance
After the transmission configuration is modified, the database structure will be modified accordingly. In order to clean up redundant structures and data, the system provides three maintenance operations:
Clean table structure: Clear unused columns and tables.
Clear data: Clear all data.
Rebuilding Table Structure: Clear the old structure and data, and recreate the table structure.
### Link configuration
The link configuration page (transmission configuration ->link configuration) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c9771c4b0682b1ec.jpg)
The currently supported link types and the required configurations are shown in the table below:
| Link type | Content to be configured |
| --- | --- |
| TCP client | Server IP, server port, connection timeout, disconnection and reconnection interval |
| Serial UART | Serial port number, baud rate, checksum, data bit, stop bit |
| TCP server | Server IP and server port |
| UDP | Remote IP, Remote Port, Near IP, Near Port |
| OPC-UA | Service URL, certificate directory, certificate subject, username, password |
| MQTT | Basic Protocol, MQTT host, MQTT port, username, password, subscription topic |
| HTTP client | URL |
| HTTP server | IP address and port |
### Device Configuration
### Device Configuration
Device configuration mainly refers to the configuration of communication Protocol. The device configuration page (Transmission Configuration ->Device Configuration) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/85a259e1d5bd02a2.jpg)
The device uses different drivers, and the configuration information may vary. But certain information needs to be configured for all devices, as shown in the table below:
| Configuration content | Explanation |
| --- | --- |
| Using Drivers | The driver used by the device can be selected from the drivers added on the driver collection page. |
| Using links | The link used by the device can be selected from the link configuration page. |
| Storage solution | The storage scheme used by the device can be selected from the storage schemes added on the storage scheme page. |
| sampling interval | The frequency at which the terminal sends commands to the device during data collection. Unit milliseconds. |
| Receive wait | The expected time for the device to respond normally after the terminal sends a command to the device. Unit milliseconds. |
| Cycle waiting | The waiting time for entering the next instruction cycle after the end of one instruction cycle. Unit milliseconds. |
### Factor configuration
The device contains factors (devices without added factors generally do not collect data), and the factor configuration page (from the device configuration page, click the button on the far right of a device to enter) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/46/46d14807989d0fff.jpg)
The information required to configure factors varies depending on the device with different drivers. Several common attributes are described as follows:
| Configuration content | Explanation |
| --- | --- |
| unit | Data unit. |
| decimal places | The decimal place of the data when displayed is -1, and the original value is taken. Ignore this configuration for data in the database. |
| Whether to store | Only by checking it will the data be stored in the database. |
| expression | Calculate and convert the data, as detailed in Appendix 2. |
### Data upload configuration
Data upload requires configuring communication links and communication Protocol. The configuration of the communication link is consistent with the data collection.
The upload service configuration page (transmission configuration ->upload configuration) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3a/3a95fe37d34d53bb.jpg)
The upload factors that need to be configured in the upload service can be configured on the upload factor configuration page (from the upload configuration page, click the button on the far right of a certain upload service to enter), as shown in the following figure:
The configuration content may vary depending on Protocol, and the following are the common attributes of each upload factor:
encoding
For most uploads Protocol, if filled in, they are uploaded with the code, and if not filled in, they are uploaded with the original name of the factor. For example, for MQTT upload Protocol, assuming the factor is device 1 factor 1, if no encoding is filled in, the uploaded topic is data/device 1 factor 1; If encoding code1 is filled in, the uploaded topic is data/code1.
### Configure import and export
### Configure export
Export the configuration in the configuration export page (Transfer Configuration ->Configuration Export), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/99/9921ad69020d4b3d.jpg)
During the export process, it is necessary to select the export device and upload service. When exporting, the relevant link configuration and storage scheme will be exported simultaneously.
### Configure import
Import the configuration in the configuration import page (Transfer Configuration ->Configuration Import), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/72/721c580a7dc2949f.jpg)
When importing configurations, the following options can be selected according to the actual situation:
Clear configuration: Clear all configured content.
Direct overwrite: Clear all original configurations first, and then add imported configurations.
Supplementary configuration: Add import configurations incrementally. If the original configuration and the import configuration have the same ID or name, the import configuration will not be used.
## Real-time Monitoring
### System start stop
At the position of the system title bar, you can start or stop the system, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1b/1bca070d78db1b4d.jpg)
The start stop here refers to the start stop of the entire system (including collection and upload). If you want to pause a certain device or upload service, you can operate it on the device monitoring and upload monitoring pages (disable or enable).
### Equipment Monitoring
If you need to view the current collection status, you can open the device monitoring page (Data Monitoring ->Device Monitoring), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/70ad689c21476f63.jpg)
On this page, you can:
* Check the Real-time status of the device. For an explanation of the equipment status, please refer to Appendix 1.
* Check the Real-time value of each factor and the current data time.
* Enable or disable the device.
* Reverse control equipment, modify factor values. This operation will send modification and write commands to the device, and is not a virtual modification.
### Upload monitoring
On the upload monitoring page (Data Monitoring ->Upload Monitoring), you can view the current upload status, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/11/11e56fdbed148b68.jpg)
At the same time, uploads can be paused on this page.
## Historical data query
### data query
Historical data can be queried using tables or charts. If no data is found during data query, possible reasons include:
* When configuring factors, whether to store is not checked.
* Database configuration, storage timing is not stored.
* Collection has not been initiated.
* There hasn't been any legitimate data yet.  
  **Table format**  
  The data queried using a table format is detailed data. The data query page (Statistical Analysis ->Data Query) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/97/97fcad98da1c6424.jpg)
Select the factor to be queried on the left side of the page, and choose the start time and end time to retrieve the results.  
When a symbol similar to [Ex] appears in front of the data (or the data starts with @), it indicates that the data is abnormal. At this time, the data is only a historical reserved value and cannot be used in practice. For example, when the link is disconnected or the device is disabled, if the query result still has a value, the result at this time is meaningless. The symbol in parentheses represents the device status, which can be referred to in Appendix 1.  
**Chart format**  
The data queried using charts is only brief data (when the amount of data is relatively large, not all data will be displayed in the chart). The data chart page (Statistical Analysis ->Data Chart) is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c2/c22d4383fe3043a0.jpg)
**Alarm configuration and monitoring**  
**Alarm configuration**  
Configure alarms on the alarm configuration page (Transmission Configuration ->Alarm Configuration), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/da/da642061173671c9.jpg)
Each alarm can be configured with information including alarm title, alarm level, and the conditions that trigger the alarm to occur. The expression used in the triggering condition is a logical expression, and the factor is enclosed in curly braces. For specific details, please refer to Appendix 2.  
**Alarm storage**  
By default, alarm information is not stored. When storage is required, the storage scheme needs to be set. Set the storage scheme on the alarm storage scheme settings page (Storage Management ->Alarm Storage Scheme), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/23/23d749668ebf0009.jpg)
In general, only the connection string needs to be filled in.  
Finally, return to the alarm configuration page (Transmission Configuration ->Alarm Configuration), click the second button in the upper right corner, and select the alarm storage scheme
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d7/d74df9653a2e2d40.jpg)
**alarm monitoring**  
The alarm information generated by the system Real-time can be viewed on the alarm monitoring page (Data Monitoring ->Alarm Monitoring):
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/701c1e29f9de1a73.jpg)
**Alarm Query**  
All alarm information generated by the system can be queried in the alarm query interface (statistical analysis ->alarm query), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/31/319bd2f0081e527d.jpg)
**User and permission management**  
**default user**  
The system defaults to having two users, as shown in the table below:
| account | password | authority |
| --- | --- | --- |
| admin | 123456 | [Super Administrator](https://zhida.zhihu.com/search?content_id=253976022&content_type=Article&match_order=1&q=%E8%B6%85%E7%BA%A7%E7%AE%A1%E7%90%86%E5%91%98&zhida_source=entity) |
| super | 123456 | Administrator |
After officially using the system, if permission control is required, the initial password should be changed.  
**user role**  
The roles and permissions defined by the system are shown in the following table:
| authority | visitor | Operator | Super operator | Administrator | Super Administrator |
| --- | --- | --- | --- | --- | --- |
| data query | have | have | have | have | have |
| Monitoring equipment | have | have | have | have | have |
| control device | None | have | have | have | have |
| Start stop system | None | None | have | have | have |
| Transmission configuration | None | None | None | have | have |
| System configuration | None | None | None | have | have |
| User Management | None | None | None | None | have |
**Configuration visualization**  
**Functional Overview**  
This system provides configuration and visualization functions, with powerful low code visualization building and orchestration capabilities. It is easy to configure, has rich controls, and has a high degree of customization. By combiningData Acquisitionwith the control system, it is possible to displayReal-timeand historical data, as well as control the deviceReal-time.  
The system supports the following functions:
* User defined images can be added (supporting formats such as JPG, PNG, GIF, SVG, etc.).
* User defined components can be added.
* Support data display components such as tables and charts.
* Can display Real-time data and historical data.
* Can send control commands to the device.
* Provide a large number of auxiliary design functions (auxiliary lines, rulers, magnetic attraction, alignment, etc.).
### Application examples
The following is a page designed using visualization features:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8d/8df9612a623b80b0.jpg)
### Interface Introduction
### Visualization homepage
The system homepage is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/11/1133b16f79eb763d.jpg)
Multiple views can be added on this page. For each view, click on the screen to enter the running page, and click on the design button in the bottom right corner to design the screen.
### Visual Design Page
The system design page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/59/594d38b054c59ca8.jpg)
### Page Administration
At the top of the design page is the title bar, click on the view name to modify the name, and click the preview button to enter the running page.
On the left side of the main body is the resource library, including component library and image library, which can be dragged to the main canvas.
On the right side of the main body is the attribute configuration panel. Selecting different elements will display their unique attribute configurations.
The center of the main body is the main canvas, where resources can be dragged and repositioned. Below the main canvas are the thumbnail and display scale, and the position of the main canvas can be moved and scaled through this area.
### General design steps
The general steps for designing a page are:
1. Drag resources from the resource library to the canvas.
2. Adjust the size and location of resources.
3. Modify the style, data source, and trigger events of resources.
### resource library
The system's resource library includes two types, namely component library and image library.
The elements in the image library are just simple images, and users can upload custom images. The supported formats include png, jpg, gif, svg, etc.
The elements in the component library contain code functionality and can provide rich interactive features, such as charts, progress bars, input boxes, etc. Users can also develop components based on the development documentation and upload them to the system for use.
### resource attributes
Different types of resources have different attributes, such as the attribute of rectangles having rounded corners and the attribute of pipes having flowing shapes. But all resources can be divided into three parts based on their attributes: style, database, and event.
The style section includes information such as size, position, color, font, etc.
The data source section defines how resources can dynamically change and complete the function by filling in expressions. For example, when the expression {D1. F1}==1 is filled in the display condition, the resource will be displayed when D1. F1 is 1, and hidden in other cases. For example, in text, after filling in an expression with the current value of {D1. F1}, the resource will display the following text when D1. F1 is 1: The current value is 1.
The event section defines what happens after performing some operations on resources on the running page. For example, if {D1. F1}=2 is filled in the click event, the system will issue a command to the device to modify the value to 2 after the user clicks on the resource. For example, when filling in<var1>=value in the input box modification event, when the user inputs something like 12.5 in the input box, the value of variable var1 will change to 12.5.
### Visual running page
The running page only contains the designed content without any additional page elements, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e6/e6d87397791f24b7.jpg)
On the running page, the available functions include:
* Display the device values collected by Real-time.
* Display data history.
* Display dynamically changing system processes.
* By manipulating page elements, issue commands and numerical values to the device.
* Switch to a different view page.
### data source
### data citation
In the data source, reference the factor and add parentheses outside the factor name. The expression is:
| {Device Name. Factor Name} |
| --- |
To reference a temporary variable in a data source, add angle brackets around the variable name, and its expression is:
| <Variable Name> |
| --- |
### Text data source
Text data sources can be used to write text normally, and reference expressions can be inserted where data needs to be referenced. For example:
| The current measurement value is: {D1. F1} mg/L |
| --- |
### Conditional Data Source
The conditional data source requires the written content to be a logical expression, such as:
| {D1.F1}>=10 && {D1.F2}<=30 |
| --- |
### Chart data
The format for reading factor data is:
| factor|factors|minutes|interval|format |
| --- |
The first factor is a fixed string.
Factors is a list of factor names separated by commas, such as D1.F1, D1.F2.
Minutes refers to the most recent number of minutes of data.
Interval is the number of minutes between each piece of data.
Format is the time display format, represented by yyyy, MM, dd, HH, and mm for year, month, day, and hour respectively.
Here is an example. Take the data of D1.F1 and D3.F1, take the data within one hour, and record it every 5 minutes. The time display format is HH: mm, so fill in the following content:
| factor|D1.F1,D3.F1|60|5|HH:mm |
| --- |
### event
### Event Overview
Each event can contain multiple instructions separated by semicolons, such as:
| Instruction 1; Instruction 2; Instruction 3 |
| --- |
Instruction types include modifying factors, modifying variables, switching pages, etc.
### Modify factor events
Modify the format of factor events to:
| {Device Name. Factor Name}=Value |
| --- |
Other values can be a fixed number or a variable, such as:
| {D1.F1}=<var1> |
| --- |
### Value change event
Some controls, such as input boxes, have value modification events. When an event occurs, use 'value' to refer to the newly modified value. The format is:
| Factor or variable=value |
| --- |
Here is an example to implement a function: add an input box and a button to the view, and when the button is clicked, send the value of the input box to factor D1.F1. To complete this function, you can enter the following in the input value change event:
| <var1>=value |
| --- |
Then, in the click event of the button, enter:
| {D1.F1}=<var1> |
| --- |
### Page switching event
The format for page switching events is:
| Page=page name [, new] |
| --- |
If you want to replace the current page, the command is:
| Page=page name |
| --- |
If you want to open a new page, add after the command, new， as shown below
| Page=page name, new |
| --- |
## Appendix 1 Equipment Status Code
The device status codes and their meanings are shown in the following table:
| code | Representative significance | root cause |
| --- | --- | --- |
| 0 | idle |  |
| 1 | Success |  |
| 2 | Disable |  |
| 3 | No need to collect data | The device has not been configured with any factors. |
| -1 | Link error | Link opening error, link disconnection, inability to send data, authentication failure. |
| -2 | No reply | I did not receive any response after sending the data. If everything is normal, it is possible that the waiting time for reception is set too short. |
| -3 | Data error | Error parsing after receiving data. If everything is normal, it is possible that the communication Protocol does not correspond or the configuration is incorrect. |
| -9 | Unknown error |  |
## Appendix 2 Data Sources and Expressions
### A2.1 Variable Reference
In device configuration, read and write Hardware by configuring a factor. Where expressions are used, this factor refers to the corresponding Hardware. Use device name The factor name represents the factor.
For example, adding a device D1 using Modbus Protocol, and then adding a factor F1 to read and write the value of register 40001 address. Well then, D1.F1， It represents register 40001.
In the expression, variables need to be written in curly braces:
| {Device Name. Factor Name} |
| --- |
For self referencing, you can use this:
| {this} |
| --- |
### A2.2 Expression Types
There are four types of expressions used in the system, namely:
Numerical expression: The calculated result is a numerical value, for example: {a} \* 2.5+3
Logical expression: The calculated result is a logical value, for example: {a}>10
Text expression: can only calculate the content in curly braces, without a fixed format, for example: the value of a is {a}mg /L
Command expression: There is an equal sign in the middle, with variables on the left and assignment content on the right of the equal sign, for example: {a}=10
### A2.3 Factor configuration expression
In factor configuration, an expression can be inputted. This is generally used in situations where there is a functional relationship between the collected values and the actual displayed values. For example, the collected values are in kilograms, but the storage requirements are in grams. So, after collecting this value, an expression needs to be used for conversion.
The factor configuration expression is a numerical expression. Taking the above example as an example, assuming the factor is D1. F1, in reality, this factor needs to be multiplied by 1000. The expression can be written as:
| {D1.F1}\*1000 |
| --- |
Since the factor filled in the expression is the current factor, this can also be used as a substitute, as follows:
| {this}\*1000 |
| --- |
When an expression simply multiplies by a multiplier or adds a deviation value (can only be multiplication or addition), it can be directly abbreviated as:
| \*1000 |
| --- |
or
| +10 |
| --- |
## Appendix 3 MODBUS Configuration Instructions
### A3.1 Driver and Link Selection
Modbus Protocol includes three types, namely Modbus RTU, Modbus TCP, and Modbus ASCII, and it is necessary to choose the appropriate acquisition driver according to the actual situation. All three types of communication Protocol can be conducted through TCP client or serial link.
### A3.2 Selection of Collection Interval
For Modbus communication Protocol, the acquisition interval and cycle waiting can be set to 0, and the reception waiting time needs to be above 100ms. If data confusion occurs when receiving data, it is usually caused by insufficient waiting time for reception. If this problem occurs, the waiting time for receiving can be appropriately increased. If you want to know a more accurate time, you can send a Modbus command to the device and observe the time of data response.
### A3.3 Storage Mode
Modbus Protocol defines various data storage spaces, including registers, coils, input registers, and input coils. Choose the storage mode according to the documentation instructions.
### A3.4 Channel Type
For registers, there are various channel types, including FLOAT, INT, BIT, etc; For coils, the channel type is only BIT.
The storage order of multi byte data may vary among different devices, and the selection should be based on the actual situation. The following is the commonly used byte order:
| data type | Common byte order |
| --- | --- |
| FLOAT | FLOAT1032 |
| INT | INT1032 |
| Unsigned | Unsigned10 |
| Signed | Unsigned10 |
### A3.5 Value by Position
If the storage mode is set to register and the channel type is set to BIT, the value can be taken by bit. The starting address is the address of the register, while the bit address indicates which bit of data to take. The bit address is from right to left, which means the rightmost bit is the 0th bit.
### A3.6 Continuous Address
If there are several factor channels of the same type with consecutive addresses, they can be configured once. Fill in a value greater than 1 in the number of channels, and the automatically created factor address will be adjusted according to the channel type. Here are the examples after filling in 5 channels:
| Storage mode | channel type | starting address | Location Address | Generate Address |
| --- | --- | --- | --- | --- |
| register | Signed10 | 0 | / | 0 1 2 3 4 |
| register | FLOAT1032 | 0 | / | 0 2 4 6 8 |
| coil | BIT | 0 | / | 0 1 2 3 4 |
| register | BIT | 0 | 13 | 0.13 0.14 0.15 1.0 1.1 |