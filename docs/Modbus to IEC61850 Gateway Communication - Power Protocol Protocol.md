<https://zhuanlan.zhihu.com/p/1898340356577264329>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*editor* Daq iot would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e6/e698de0030eb4412.jpg)
[DAQ](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=DAQ&zhida_source=entity) for [IIOT](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a device management software that runs onEdge Computingmachines, industrialGatewaymachines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment[PLC](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=PLC&zhida_source=entity)The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
## **1.1** **Supported Devices**
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods such as serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus[OPC-UA](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity)Wait.
## **1.2** **Noun explanation**
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use specific[Communication Protocol](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=2&q=%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity)Communicate. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use Ethernet RJ45 interface and TCP/IP communication Protocol. Support multiple devices to share a link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
## **1.1** **Usage process**
The software usage process is shown in the following figure:
(1) The software first needs to be installed and authenticated.
(2) Before Data Acquisition, the system needs to be configured.
(3) After the configuration is completed, it enters daily use, usually for monitoring and data collection start stop.
## **2** **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!
## **3** **Software installation and certification**
## **3.1** **software installation**
Before installing the software, please ensure that[.NET5](https://zhida.zhihu.com/search?content_id=256843950&content_type=Article&match_order=1&q=.NET5&zhida_source=entity)The runtime has been successfully installed. You can download and install it from Microsoft's official website（[https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe）。](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe)
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure:
Select the installation directory, agree to the user license Protocol, and click the start installation button to complete the software installation.
## **3.2** **Open the management page**
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, the software management page needs to be opened.
Using a modern browser (recommended Edge or Chrome), input [http://localhost:28901/](https://link.zhihu.com/?target=https%3A//link.z%3C/u%3Ehihu.com/%3Ftarget%3Dhttp%253A//localhost%253A28901/) To access the management page, as shown in the following figure:
## **3.3** **Software certification**
The software requires authentication to function properly (otherwise the software cannot collect data). The authentication operation is completed on the software's About page:
The authentication process is as follows:
1. Copy the machine code and provide it to the supplier.
2. Obtain certification documents from suppliers.
3. Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
## **4** **collection configuration**
## **4.1** **Driver Management**
The driver management page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/39/396eca6b85c3baa7.jpg)
You can download the corresponding device driver from the official website, upload it to the system, and it can be used by the device.
## **4.2** **Link configuration**
The link configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2c/2c887fcb484e420d.jpg)
The currently supported links and the required configurations are shown in the table below:
|  |  |  |
| --- | --- | --- |
| Link type | Content to be configured | Remark |
| TCP client | Server IP and port |  |
| serial port | Serial port number, baud rate, checksum, data bit, stop bit |  |
| TCP server | Server IP and port |  |
| UDP | Remote IP, port, local IP, port |  |
| OPC-UA client | Server URL, username, password | Only supports two login methods: anonymous and username. If the user is empty, it is considered anonymous |
| no transmission | None | Used for virtual devices |
**4.3 Equipment Configuration**
The device configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d9/d97b350c9699fd28.jpg)
|  |  |
| --- | --- |
| Configuration content | Explanation |
| Using Drivers | The driver used by the device can be selected from the driver management page. |
| Using links | The link used by the device can be selected from the link configuration page. |
| Sending waiting time | The frequency at which the system sends commands to devices during data collection. Unit milliseconds. |
| Receiving waiting time | The expected time for the device to respond normally after the system sends a command to the device. Unit milliseconds. |
| Stop collecting error numbers | In a send receive loop, if an error occurs, the number of errors is incremented by 1. When the number of errors exceeds this value, wait for a period of time before starting the collection. |
| Stop collecting time | The time, in milliseconds, for stopping data collection after exceeding the error count limit. |
The device uses different drivers, and the configuration information may vary. But some information needs to be configured for all devices, as shown in the table below:
The device contains factors, and the factor configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/26fec47c118511ed.jpg)