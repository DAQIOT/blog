<https://zhuanlan.zhihu.com/p/720926781>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
[IOT getway](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=IOT+getway&zhida_source=entity) It is an industrial Protocol conversion Data Acquisition Gateway launched by Shanghai DAQ-IoT Network Technology Co., Ltd. support [Modbus](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=Modbus&zhida_source=entity) turn [MQTT](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)+JSON 。 Support MQTT/http/[IEC104](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=IEC104&zhida_source=entity)Connect to cloud servers through various methods, support interface configuration, and enable autonomous data collection 、 The data from Modbus meters, HJ212 devices, and DLT645 smart meters can be converted into JSON format and uploaded to cloud servers. It also supports as a regular transparent transmission[serial port server](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)And Modbus Gateway. Supports one or more Ethernet interfaces. RS232/485/422 three types of serial ports.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
**Overview of Built in Software**
built-in [DAQ for IIOT](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity) The general industrialData Acquisitionsystem is a set of systems that run onEdge Computingmachines, industrialGatewaymachines, or ordinary machines
The device management softwareData Acquisitionon a computer is mainly used for various industrial instruments and equipment PLC、 Injection molding machine, CNC machine tool
Collect, control, store, analyze, and upload data.
**1.3 Operating Environment**
**project**
**Requirement**
Operating system
Windows、Linux
Software infrastructure environment
[.NET5](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=.NET5&zhida_source=entity)
[Client browser](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity)
Edge、Chrome、Firefox、[Safari](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=Safari&zhida_source=entity)、 Opera and others
**1.4 Supporting Devices**
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods including serial ports (232, 485) and TCP
Client, TCP server, UDP, etc.[Data Acquisition system](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=3&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Supports a wide range of device communications Protocol, including Modbus
[OPC-UA](https://zhida.zhihu.com/search?content_id=248336328&content_type=Article&match_order=1&q=OPC-UA&zhida_source=entity)/CDT/EDMI/IEC62056, etc.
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
Share one link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into data collection
The data format used by the system, on the other hand, parses the commands sent by the collection system to the device into data grids understood by the device
Formula.
**1.6 Usage process**
The software usage process is shown in the following figure:
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, they need to be done
Open the software management page.
Using a modern browser (recommended Edge or Chrome), input http://localhost:28901/ , can access management
The page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/99/9933abef09d62e38.jpg)