<https://zhuanlan.zhihu.com/p/946884920>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
1) Machine tool status monitoring
Can Real-time monitor the operating status of the machine tool. The system divides the machine tool status into four modes: shutdown (power off), idle (power on without processing), running (processing), and alarm. At the same time, Real-time displays the duration of each state, allowing the monitor to quickly understand the overall working condition of the machine tool.
2) Machine tool information monitoring
Can Real-time monitor the basic information of the machine tool:
\*Working mode
\*Cycle start[feed hold](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=%E8%BF%9B%E7%BB%99%E4%BF%9D%E6%8C%81&zhida_source=entity)state
\*Emergency stop status
\*Alarm status
\*Feed axis coordinates（[absolute coordinates](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=%E7%BB%9D%E5%AF%B9%E5%9D%90%E6%A0%87&zhida_source=entity)Relative coordinates[mechanical coordinates](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=%E6%9C%BA%E6%A2%B0%E5%9D%90%E6%A0%87&zhida_source=entity)Remaining amount of movement
\*Actual feed axis speed, set speed, Real-time magnification, load
\*Actual spindle speed, set speed, Real-time magnification, load
\*Alarm category, number, information
\*Current running complete program, current running program name, program number, current line program, next line program
\*Current knife number
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a device management software that runs onEdge Computingmachines, industrialGatewaymachines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment PLC、 Injection molding machine[CNC machine tool](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A&zhida_source=entity)Collect, control, store, analyze, and upload data.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b8/b85d2888b0fa4b4f.jpg)
1.3 Supporting devices
[Data Acquisition system](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Collecting data through device connection, supported connection methods include serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, includingProtocol[Modbus](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)、 OPC-UA, etc.
1.4 Definition of Nouns
**Equipment (collected device)**
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
**factor**
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
**link**
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use a network cable[RJ45 port](https://zhida.zhihu.com/search?content_id=249133213&content_type=Article&match_order=1&q=RJ45%E6%8E%A5%E5%8F%A3&zhida_source=entity), using TCP/IP communication Protocol. Support multiple devices to share a link.
**drive**
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.