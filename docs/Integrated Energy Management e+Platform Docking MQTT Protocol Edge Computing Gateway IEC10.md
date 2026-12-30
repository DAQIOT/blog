<https://zhuanlan.zhihu.com/p/28332749846>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f8358812b8503d6f.jpg)
Gatewaysupports functions such as remote signaling, telemetry, remote control, remote adjustment, and remote pulse control.
Single uplink 104 Protocol, supported;
Upward is energy e+[MQTT](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)(4G private network) including active uplink and control response (passive response)
Downward acquisition support [Modbus](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)Collect data such asProtocolusing 485, compatible with communication protocols and protocols of major manufacturers' smart energy meters for water, electricity, gas, heat, and cooling.
[Communication management machine](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=%E9%80%9A%E8%AE%AF%E7%AE%A1%E7%90%86%E6%9C%BA&zhida_source=entity)Supports 9-48V DC power supply and rail installation. The configuration ofHardwareis as follows:
4 RS485 interfaces, 2 RJ45 network ports, 1 4G or WiFi interface.Shanghai DAQ-IoTNetwork Technology Co., Ltd
4
**1.2 Overview of Built in Software**
built-in [DAQ for IIOT](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity) The general industrialData Acquisitionsystem is a set of systems that run onEdge Computingmachines, industrialGatewaymachines, or ordinary machines
The device management softwareData Acquisitionon a computer is mainly used for various industrial instruments and equipment PLC、 Injection molding machine, CNC machine tool
Collect, control, store, analyze, and upload data.
**1.3 Operating Environment**
**project**
**Requirement**
Operating system
Windows、Linux
Software infrastructure environment
.NET5
[Client browser](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity)
Edge、Chrome、Firefox、[Safari](https://zhida.zhihu.com/search?content_id=254689017&content_type=Article&match_order=1&q=Safari&zhida_source=entity)、 Opera and others**Supported Devices**
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods including serial ports (232, 485) and TCP
Client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus
OPC-UA, etc.
**1.5 Noun Explanation**
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication
Letter. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner,
The following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, it could be using a serial communication cable,
Use RS232 or RS485 interface; Or use Ethernet RJ45 interface and TCP/IP communication Protocol. Supporting multiple devices Shanghai DAQ-IoT Network Technology Co., Ltd
5
Share one link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into data collection
The data format used by the system, on the other hand, parses the commands sent by the collection system to the device into data grids understood by the device
Formula.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/41/4189cd17d0169312.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/48/48c6b5259d74ae0f.jpg)