<https://zhuanlan.zhihu.com/p/1602500858>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/777572b88d504bbb.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/863e6631a6499094.jpg)
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a device management software that runs onEdge Computingmachines, industrialGatewaymachines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment[PLC](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=PLC&zhida_source=entity)Injection molding machine[CNC machine tool](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A&zhida_source=entity)Collect, control, store, analyze, and upload data.
1.2 Operating Environment
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7d/7dd939bc9174a585.jpg)
DAQ for IIOT Operating Environment
1.3 Supporting devices
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods including serial ports (232, 485), TCP clients TCP[server side](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=%E6%9C%8D%E5%8A%A1%E7%AB%AF&zhida_source=entity)、 UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus[OPC-UA](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity)Wait.
1.4 Definition of Nouns
**Equipment (collected device)**
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
**factor**
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
**link**
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use a network cable[RJ45 port](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=RJ45%E6%8E%A5%E5%8F%A3&zhida_source=entity), using TCP/IP communication Protocol. Support multiple devices to share a link.
**drive**
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
1.5 Usage Process
The software usage process is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d3/d31e5beb1bf7b31d.jpg)
(1) The software first needs to be installed and authenticated.
(2) Before Data Acquisition, the system needs to be configured.
(3) After the configuration is completed, it enters daily use, usually for monitoring and data collection start stop.
## 2 **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!
## 3 **Software installation and certification**
3.1 Software Installation
Before installing the software, please ensure that[. NET5 runtime](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=.NET5%E8%BF%90%E8%A1%8C%E6%97%B6&zhida_source=entity)Successfully installed. Can be reached[Microsoft](https://zhida.zhihu.com/search?content_id=249342681&content_type=Article&match_order=1&q=%E5%BE%AE%E8%BD%AF&zhida_source=entity)Official website download and installation（[https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe)）。
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2f/2f7f074d947a1dfa.jpg)
Select the installation directory, agree to the user license Protocol, and click the start installation button to complete the software installation.
3.2 Open the management page
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, the software management page needs to be opened.
Using a modern browser (recommended Edge or Chrome), input http://localhost:28901/ To access the management page, as shown in the following figure: