<https://zhuanlan.zhihu.com/p/1987917430891239102>
Atlas air compressor Data Acquisition Gateway
1. Introduction
[DAQ-GP-AMmodbus](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=DAQ-GP-AMmodbus&zhida_source=entity) Gateway is used to connect Atlas（[Atlas](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=Atlas&zhida_source=entity)）MK2, MK4, MK5 computer controllers, and convert the data of these controllers into standards [ModbusRTU](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=ModbusRTU&zhida_source=entity) Protocol。 Through this Gateway, the operating status and parameters of the air compressor can be monitored, and the start, stop, loading, and unloading of the air compressor can also be controlled through serial communication. This Gateway can connect 5 devices simultaneously without additional configuration[Atlas air compressor](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=2&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Form an air compressor group control network. Upper computer or [PLC](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=PLC&zhida_source=entity) through [RS485](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=RS485&zhida_source=entity) Interface, using Modbus RTU Protocol, can interface with the network Real-time. The main parameters of DAQ-GP AMmodbus are as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/907d6e11dcbf8702.jpg)
DAQ-GP AMmodbus compatible AC
The air compressor panel is as follows:
As a professional provider of IoT, Data Acquisition, solution, and an expert (professional account) in the industrial Data Acquisition field, Daq IoT, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq - iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange
Model: DAQ-GP AMmodbus
Function: Atlas[screw air compressor](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=%E8%9E%BA%E6%9D%86%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Communication Gateway, the upper computer or PLC can monitor the air compressor through Modbus communication.
Interface: MKLAN -1-to-many connection with the air compressor controller;
A and B - Modbus (485)
Specification: 122 \* 84 \* 24 (mm)
Power supply: 220V AC, 60mA
Installation: Wall mounted fixed (user can configure according to the site)
Attachment: Power adapter, air compressor communication connector
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c00d777b34276452.jpg)
Support panel types
[AC air compressor](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=1&q=AC+%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)Form a "hand-in-hand" network and ultimately connect it to the MKLAN interface of DAQ-GP AMmodbus,[host computer](https://zhida.zhihu.com/search?content_id=268219929&content_type=Article&match_order=3&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)Or PLC can be connected through Modbus interface.
2. Wiring
Connect the DB9 plug to the controller's LAN plug; The upper computer is connected to the "AB" terminal through a Modbus (485) cable;
Set the addresses on the controller panel to 1-10, and the corresponding Modbus slave addresses are 1-10;
When accessing the upper computer, collect data according to Modbus slave addresses 1-10, and use the table in Part 3 for the address table.
One to many connections
3. Modbus Address Table
| Serial number | Name | Modbus address | visit | data type | Explanation |
| --- | --- | --- | --- | --- | --- |
| 1 | control command |  |  |  | 1: Start up; 2: Stop; 3: Loading; 4: Uninstall |
| 2 | Reset instruction |  |  |  | 1: Fault shutdown; 2: Start up malfunction |
|  |
| 3 | Exhaust pressure |  |  |  | Unit Bar, value \* 0.001 |
| 4 | Dp oil separator |  |  |  | Ditto. |
| 5 | oil pressure |  |  |  | Ditto. |
| 6 | Pressure of intercooler |  |  |  | Ditto. |
| 7 | exhaust gas temperature |  |  |  | Unit ℃, value \* 0.1 |
| 8 | 1 # rotor exhaust temperature |  |  |  | Ditto. |
| 9 | 2 # rotor inlet temperature |  |  |  | Ditto. |
| 10 | 2 # rotor exhaust temperature |  |  |  | Ditto. |
| 11 | Reserved |  |  |  | Ditto. |
| 12 | Reserved |  |  |  | Ditto. |
| 13 | Reserved |  |  |  | Ditto. |
| 14 | Oil temperature |  |  |  | Ditto. |
|  |
| 15 | Emergency stop input |  |  |  | 0: Emergency stop; 1: Normal |
| 16 | Remote start stop input |  |  |  | 0: Shutdown; 1: Start up |
| 17 | Remote loading and unloading input |  |  |  | 0: Uninstall; 1: Loading |
| 18 | Remote pressure control input |  |  |  | 0: On site; 1: Remote |
| 19 | Main motor overload |  |  |  | 0: Overload; 1: Normal |
| 20 | Fan motor overload |  |  |  | 0: Overload; 1: Normal |
| 21 | Motor operation feedback |  |  |  | 0: Stop; 1: Run |
|  |
| 22 | Operating status |  |  |  | 1: Operation; 0: Stop |
| 23 | Add/unload status |  |  |  | 1: Loading; 0: Uninstall |
| 24 | Integrated Alarm |  |  |  | 1: Alarm; 0: Normal |
| 25 | Comprehensive fault shutdown alarm |  |  |  | 1: Alarm; 0: Normal |
| 26 | Comprehensive fault shutdown |  |  |  | 1: Shutdown; 0: Normal |
| 27 | Maintenance Tips |  |  |  | 1: Maintenance; 0: Normal |
| 28 | Start up malfunction |  |  |  | 1: Fault; 0: Normal |
| 29 | Emergency shutdown |  |  |  | 1: Emergency stop; 0: Normal |
| 30 | Hand/Automatic Adjustment |  |  |  | 1: Automatic; 0: Manual |
| 31 | Local/remote control |  |  |  | 1: Remote; 0: On site |
|  |
| 32 | Low running time in bytes |  |  |  | Hour high character \* 65536+low character |
| High running time in bytes |  |  |  |
| 33 | Low loading time in bytes |  |  |  | Ditto. |
|  | loading time | high byte |  | R |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| 34 | Number of motor starts | low byte |  | R |  | High letters \* 65536+low letters |
| Number of motor starts | high byte |  | R |  |
| 35 | Module communication time | low byte |  | R |  | High letters \* 65536+low letters |
| Module communication time | high byte |  | R |  |
| 36 | Loading times | low byte |  | R |  | High letters \* 65536+low letters |
| Loading times | high byte |  | R |  |
|  |
| 37 | Pressure band selection |  |  |  |  | 1 or 2 |
| 38 | Load pressure band 1 |  |  |  |  | Unit Bar, value \* 0.001 |
| 39 | Unload pressure band 1 |  |  |  |  | Ditto. |
| 40 | Load pressure band 2 |  |  |  |  | Ditto. |
| 41 | Unload pressure band 2 |  |  |  |  | Ditto. |