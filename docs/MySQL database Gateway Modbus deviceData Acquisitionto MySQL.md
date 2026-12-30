<https://zhuanlan.zhihu.com/p/1898707448111568770>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=256898200&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
The DAQ for IIOT Universal Industrial Data Acquisition system is a device management software that runs on Edge Computing machines, industrial Gateway machines, or ordinary computers. It is mainly used to manage various industrial instruments and equipment PLC、 The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
## **1.1** **Supported Devices**
[Data Acquisition system](https://zhida.zhihu.com/search?content_id=256898200&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Collecting data through device connection, supported connection methods include serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus[OPC-UA](https://zhida.zhihu.com/search?content_id=256898200&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity)Wait.
## **1.2** **Noun explanation**
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use Ethernet RJ45 interface, use[TCP/IP communication Protocol](https://zhida.zhihu.com/search?content_id=256898200&content_type=Article&match_order=1&q=TCP%2FIP%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity)Support multiple devices to share a link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
## **1.1** **Usage process**
The software usage process is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c1/c114b6ee6a9b7f33.jpg)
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
Before installing the software, please ensure that[.NET5](https://zhida.zhihu.com/search?content_id=256898200&content_type=Article&match_order=1&q=.NET5&zhida_source=entity)The runtime has been successfully installed. You can download and install it from Microsoft's official website（[https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe）。](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe)
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure: