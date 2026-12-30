<https://zhuanlan.zhihu.com/p/617552157>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*editor* Daq iot would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8c/8ca54098629d6a9c.jpg)
The DAQ for IIOT Universal Industrial Data Acquisition system is a device management software that runs on Edge Computing machines, industrial Gateway machines, or ordinary computers. It is mainly used to manage various industrial instruments and equipment PLC、 The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
## **1.1** **Supported Devices**
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods such as serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus, OPC-UA, and more.
## **1.2** **Noun explanation**
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use a network cable[RJ45 port](https://zhida.zhihu.com/search?content_id=225365027&content_type=Article&match_order=1&q=RJ45%E6%8E%A5%E5%8F%A3&zhida_source=entity), using TCP/IP communication Protocol. Support multiple devices to share a link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
## **1.1** **Usage process**
The software usage process is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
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
Before installing the software, please ensure that NET5 runtime has been successfully installed. You can download and install it from Microsoft's official website（[https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe）。](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe)
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure:
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
Select the installation directory, agree to the user license Protocol, and click the start installation button to complete the software installation.
## **3.2** **Open the management page**
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, the software management page needs to be opened.
Using a modern browser (recommended Edge or Chrome), input [http://localhost:28901/](https://link.zhihu.com/?target=http%3A//localhost%3A28901/) To access the management page, as shown in the following figure:
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
## **3.3** **Software certification**
The software requires authentication to function properly (otherwise the software cannot collect data). The authentication operation is completed on the software's About page:
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
The authentication process is as follows:
1. Copy the machine code and provide it to the supplier.
2. Obtain certification documents from suppliers.
3. Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
## **4** **collection configuration**
## **4.1** **Driver Management**
The driver management page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3c/3c9ab0225a347d00.jpg)
You can download the corresponding device driver from the official website, upload it to the system, and it can be used by the device.
## **4.2** **Link configuration**
The link configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/30161216545c24a7.jpg)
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
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/35ac33f3fac06b17.jpg)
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
Similarly, for devices with different drivers, the information required to configure factors also varies. The two common attributes are described as follows: