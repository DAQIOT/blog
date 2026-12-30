<https://zhuanlan.zhihu.com/p/697835343>
| 【[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)】Data Acquisition System User Manual |
| --- |
|  |
|  |
| Version: V 2.1 |
|  |
| department | Product Department | Classification | Internal disclosure |
| --- | --- | --- | --- |
| File Number |  | Author |  |
| Creation Date | 2022 | Last updated | 2022.04 |
**1 Software Overview 3**1.1 Function Overview 31.2 Operating Environment 31.3 Supporting Devices 31.4 Definition of Terms 31.5 Usage Process 4*(1) The software first needs to be installed and authenticated. Before Data Acquisition, the system needs to be configured. After the configuration is completed, it enters daily use, usually for monitoring and data collection. four***2 Service Philosophy 43 Software Installation and Certification 5**3.1 Software Installation 53.2 Open Management Page 53.3 Software Authentication 6**4 Collection Configuration 7**4.1 Driver Management 74.2 Link Configuration 74.3 Device Configuration 8*4.2.1 Expression 94.2.2 Numerical Conversion 10*4.4 Database Management 10**5 Software Usage 11**5.1 Start stop collection 115.2 View device collection 115.3 View system messages 12**Appendix 6: Expressions Support Operations 13**
## Software Overview
### Functional Overview
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a device management software that runs onEdge Computingmachines, industrialGatewaymachines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment PLC、 The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
### Runtime environment
| project | Requirement |
| --- | --- |
| Operating system | Windows、Linux |
| Software infrastructure environment | [.NET5](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=.NET5&zhida_source=entity) |
| [Client browser](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity) | Edge, Chrome, Firefox, Safari, Opera, etc |
### Supported Devices
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods such as serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, includingProtocol[Modbus](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)、 OPC-UA, etc.
### Noun explanation
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use Ethernet RJ45 interface and TCP/IP communication Protocol. Support multiple devices to share a link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
### Usage process
The software usage process is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/be/befea7cacf73c5da.jpg)
(1) The software first needs to be installed and authenticated.
(2) Before Data Acquisition, the system needs to be configured.
(3) After the configuration is completed, it enters daily use, usually for monitoring and data collection start stop.
## service idea
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!
## Software installation and certification
### software installation
Before installing the software, please ensure that NET5 runtime has been successfully installed. You can download and install it from Microsoft's official website（[https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe）。](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe)
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/38/3873c1d648142d03.jpg)
Select the installation directory, agree to the user license Protocol, and click the start installation button to complete the software installation.
### Open the management page
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, the software management page needs to be opened.
Using a modern browser (recommended Edge or Chrome), input [http://localhost:28901/](https://link.zhihu.com/?target=http%3A//localhost%3A28901/%2520) To access the management page, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8e/8eccac27a0c1eddd.jpg)
### Software certification
The software requires authentication to function properly (otherwise the software cannot collect data). The authentication operation is completed on the software's About page:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6e/6e3bc2d86053d527.jpg)
The authentication process is as follows:
1. Copy the machine code and provide it to the supplier.
2. Obtain certification documents from suppliers.
3. Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
## collection configuration
### Driver Management
The driver management page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c5/c5d77944086f01a7.jpg)
You can download the corresponding device driver from the official website, upload it to the system, and it can be used by the device.
### Link configuration
The link configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9e/9e98edda3948ccc0.jpg)
The currently supported links and the required configurations are shown in the table below:
| Link type | Content to be configured | Remark |
| --- | --- | --- |
| TCP client | Server IP and port |  |
| serial port | Serial port number, baud rate, checksum, data bit, stop bit |  |
| TCP server | Server IP and port |  |
| UDP | Remote IP, port, local IP, port |  |
| OPC-UA client | Server URL, username, password | Only supports two login methods: anonymous and username. If the user is empty, it is considered anonymous |
| no transmission | None | Used for virtual devices |
**4.3 Equipment Configuration**
The device configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/87/87c3b1bc09f49562.jpg)
| Configuration content | Explanation |
| --- | --- |
| Using Drivers | The driver used by the device can be selected from the driver management page. |
| Using links | The link used by the device can be selected from the link configuration page. |
| Sending waiting time | The frequency at which the system sends commands to devices during data collection. Unit milliseconds. |
| Receiving waiting time | The expected time for the device to respond normally after the system sends a command to the device. Unit milliseconds. |
| Stop collecting error numbers | In a send receive loop, if an error occurs, the number of errors is incremented by 1. When the number of errors exceeds this value, wait for a period of time before starting the collection. |
| Stop collecting time | The time, in milliseconds, for stopping data collection after exceeding the error count limit. |
The device uses different drivers, and the configuration information may vary. But some information needs to be configured for all devices, as shown in the table below:
The device contains factors, and the factor configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b7/b7e38563882e0524.jpg)
Similarly, for devices with different drivers, the information required to configure factors also varies. The two common attributes are described as follows:
### expression
If there is a discrepancy between the expected display/upload value and the original value collected by the device, it can be configured through an expression. For example, if the unit of data collected is mg, but uploading data requires the unit to be g, then the original value needs to be divided by 1000 before uploading. Expressions support basic operations, including arithmetic operations, exponentiation operations[Trigonometric function operation](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0%E8%BF%90%E7%AE%97&zhida_source=entity)Wait, all supported operations can be found in section A1.
The reference to itself in the expression is {self}, and the reference to other factors is {device name. factor name}, for example:
| occasion | Existence factor | Expression writing |
| --- | --- | --- |
| The original unit is mg, and the unit g needs to be uploaded | Electronic scale. weight | {self}/1000 |
| There are Celsius measurement values that need to be uploaded in Fahrenheit at the same time | thermometer. Celsius | Temperature gauge. Celsius \* 1.8+32 |
### numerical conversion
Some values may not necessarily be displayed in numerical form, especially the status of the device. For example, for a certain device, state 0 represents standby, 1 represents measurement in progress, and 2 represents measurement completed. After collecting data, users may want to see the words' standby ',' measurement in progress', and 'measurement completed' instead of '0', '1', and '2'. At this point, numerical conversion can be configured. The format for numerical conversion is:
Original value 1=>Display value 1 | Original value 2=>Display value 2 |... | Original value n=>Display value n
For example, for the above example, the numerical conversion configuration is: "0=>standby | 1=>measurement in progress | 2=>measurement completed".
**4.4 Database Management**
The database management page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a6/a6459aa2c614d413.jpg)
On this page, you can:
* Select database type, currently available[SQLite](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=SQLite&zhida_source=entity)、 MySQL and[SQL Server](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=SQL+Server&zhida_source=entity)。
* The storage timing can be stored every few minutes or at a specified time point.
* Clean the data and delete factor columns that no longer exist.
* Clearing data usually involves clearing all data after the device configuration is completed.  
  **Software Usage**  
  **Start stop collection**  
  TheData Acquisitionsystem can start collecting data after the computer is turned on, and no additional operations are required for normal daily use. Under certain circumstances, such as equipment maintenance or configuration modification, data collection can be temporarily stopped. Click the pause/start button in the title bar to complete this operation:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ec9422e067c5beba.jpg)
Additionally, it should be noted that every time**modify configuration**Afterwards, it is necessary to**Restart collection**Only then will it take effect.  
**View device collection status**  
If you need to view the current collection status, you can open the device monitoring page, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a1/a150a94cc3c31df7.jpg)
On this page, you can:
* Check the Real-time status of the device.
* Check the Real-time value of each factor and the current data time.
* Enable or disable the device.
* Reverse control equipment, modify factor values.  
  **5.3 Viewing System Messages**  
  If you need to view the specific communication messages between the Data Acquisition system and the device, you can open the system message page, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/57/571c6f21e80fcef8.jpg)
On this page, you can view three types of messages, namely:
* System message: a message generated by the operation of the system.
* Collecting messages: Byte stream messages generated during the collection process.
* Counter control message: a byte stream message generated during the counter control process.
## Appendix expression supports operations
The operations supported in the expression include:
| Operational grouping | operation | example |
| --- | --- | --- |
| Basic operations | add | 1+2 |
|  | reduce | 4-8 |
|  | ride | 9 \* 20 |
|  | divide | 6/4 |
|  | exponentiation | 6^3 |
|  | modulo | 10%3 |
|  | scientific notation | 3.45e5 |
|  | square root | sqrt(4) |
|  | natural logarithm | ln(5) |
|  | Common logarithms | lg(7) |
|  |  |  |
| Trigonometric function operation | sine | sin(3) |
|  | Inverse sine wave | asin(4) |
|  | [cosine](https://zhida.zhihu.com/search?content_id=243204898&content_type=Article&match_order=1&q=%E4%BD%99%E5%BC%A6&zhida_source=entity) | cos(5) |
|  | arccosine | acos(4.3) |
|  | tangent | tan(7.3) |
|  | Anyway, cut it | atan(3) |
|  |  |  |
| logical operation | and | 1&&0 |
|  | or | 1||FALSE |
|  | not | !TRUE |
|  |  |  |
| comparison operation | equal to | 3==4 |
|  | not equal to | 3!=4 |
|  | less than | 3<4 |
|  | less than or equal to | 3<=4 |
|  | greater than | 3>4 |
|  | greater than or equal to | 3>=4 |
|  |  |  |
| bitwise operation | bitwise AND | 75&39 |
|  | Position or | 12|83 |
|  | Bitwise XOR | 43432^|21 |
|  | Reverse position | ~43432 |
|  | Move to the left | 123<<4 |
|  | sftr | 43432>>2 |
|  |  |  |
| Statistical operations | minimum | min(1,2,3) |
|  | maximum | max(1,2,3) |
|  | average value | avg(1,2,3) |
|  | cumulative value | sum(1,2,3) |