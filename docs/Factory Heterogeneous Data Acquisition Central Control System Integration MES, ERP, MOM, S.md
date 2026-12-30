<https://zhuanlan.zhihu.com/p/1583420715>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
Main functions
(1) Upward integration with MES, ERP[MOM](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=MOM&zhida_source=entity)、 SCADA， Connect various equipment in the laser production line downwards; (2) Receive order information issued by the upper level MES system and schedule equipment for production;
(3) Having order management, task managementDevice Management、 Functions such as permission management, reporting, and logging;
(4) Capable of managing[nesting software](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=%E5%A5%97%E6%96%99%E8%BD%AF%E4%BB%B6&zhida_source=entity)Generate nesting files and automatically distribute them to the equipment according to the schedule;
(5) Support line multi station and multi workstation control:
(6) Support viewing of electronic flow records throughout the entire process of the production line;
(7) Support automatic and manual job reporting;
(8) Support various data report displays and data file exports;
(9) Support[system log](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E6%97%A5%E5%BF%97&zhida_source=entity)see;
(10) Intelligent kanban: an electronic kanban displayed on the software interface;
(11) Support communication Protocol interface routine[OPCUA](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=OPCUA&zhida_source=entity)、ADS、[Modbus TCP](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=Modbus+TCP&zhida_source=entity)、 HTTP, etc;
(12) Operation process: The pre written program (nesting program) is manually stored in the shared disk (or issued by MES), and the central control establishes orders while setting various equipment parameters. The equipment is manually started and the order information is received. The central control automatically distributes orders to various equipment. The manual loading (placing the boards on the high and low loading carts) is fully automated production and processing. The central control captures data from various equipment to generate reports.
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)The general industrialData Acquisitionsystem is a device management software that runs onEdge Computingmachines, industrialGatewaymachines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment PLC、 The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
1.2 Operating Environment
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7d/7dd939bc9174a585.jpg)
DAQ for IIOT Operating Environment
1.3 Supporting devices
[Data Acquisition system](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Collecting data through device connection, supported connection methods include serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus, OPC-UA, and more.
1.4 Definition of Nouns
**Equipment (collected device)**
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
**factor**
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
**link**
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use a network cable[RJ45 port](https://zhida.zhihu.com/search?content_id=249338816&content_type=Article&match_order=1&q=RJ45%E6%8E%A5%E5%8F%A3&zhida_source=entity), using TCP/IP communication Protocol. Support multiple devices to share a link.
**drive**
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.