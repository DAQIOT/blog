<https://zhuanlan.zhihu.com/p/2032833338902311569>
As a professional provider of IoT Data Acquisition solution, an expert (professional account) in the industrialIoTData Acquisitionindustry, daq iot, the editor of Shanghai DAQ-IoT Technology Company, would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas. Our company can handle the following common communication interfaces: CAN/RS485/Bus/4~20mA/Profibus/CC Link/HART/IO switch values and other industrialProtocol:
Modbus RTU TCP/HJ212/IEC104/DLT645/DLMS/IEC61850/MQTT, etc
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data [acquisition](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: [Modbus RTU](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
This software can collect and monitor data[Makino Machine Tool](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=%E7%89%A7%E9%87%8E%E6%9C%BA%E5%BA%8A&zhida_source=entity)The operational status data of Real-time, such as coordinate offset data, machine running time, etc., enables personnel to remotely view equipment status in the office without having to go to the workshop site. Operating environment requirements: Windows 10 operating system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/08/08a239302ec7f3bf.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/76/7633d468efe514aa.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/11/1184b051bf833fca.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dca62ad88c931900.jpg)
START
GetSelPrgNo dwRet:0,dwOno:2,dwNno:28[Makino](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=Makino&zhida_source=entity) EDM O2 :N88Makino EDM O0, O[block],Makino EDM O2, N88, 5085[BLK], JLM26LCFC001-02-DIE.NCEdmMelVersion Status:0,dwMajorVersion:0,dwMinorVersion:0EdmNcVersion Status:0,dwMajorVersion:1,dwMinorVersion:406GetMesInfo dwErrStatus:0,dwNcType:1
Function Module Button/Control Usage Description Usage/Parameter Description Common Usage
Connect the basic address/port to establish communication with the machine tool. Fill in the machine tool IP (such as 192.168.21.101) and port 5001 (default for Mitsubishi MC Protocol) for all operations
Connect/Disconnect: Establish/Disconnect TCP connection. After filling in the IP and port, click "Connect". The log shows ret: 1 and dwRet: 0, indicating successful communication control
Machine tool status RLMelfn can directly click to view the running/stopping status, emergency stop status, and mode of the machine tool by obtaining basic operating information
RLAImApi can obtain the current alarm information and directly click to troubleshoot machine tool alarm faults
ReqMode: To obtain the current working mode of the machine tool, simply click to confirm that the machine tool is in automatic/manual/MDI mode
Set Pos coordinate data to obtain the machine coordinate position. From the drop-down menu, select the coordinate type (EDM.POS-MACHINE mechanical coordinates/EDM.POS\_SWORK workpiece coordinates), and then click the button Real-time to monitor the X/Y/Z axis positions
The NC program PrgNo input box specifies the NC program number and inputs the program number (such as 1) that exists in the machine tool, which is used in conjunction with the program read and write function
RLPrgedApi reads the NC program list/content, enters the program number, and clicks to view the program content in the machine tool
RLPrgexeApi reads the currently executing program and directly clicks to monitor the running program number and line number
ReqSelPrgNo: Select the NC program to be executed, enter the program number, and click to switch to the program to be run
ReqNcStart: To start the NC program, the machine tool needs to be in "automatic+remote mode". The program has been selected for remote start machining
ReqNcStop Pause NC program. Click directly to urgently pause processing
ReqNcReset: Simply click to reset the NC program, and reset it when the program ends or encounters an exception
Tool compensation ToolOffSet specifies the tool compensation number and inputs the tool number (such as 1) to be used in conjunction with reading tool parameters
ToolVal specifies the tool parameter type and inputs the parameter type value (such as 6 for length compensation) to be used in conjunction with reading tool parameters
SetTool reads the tool compensation value, fills in ToolOffSet and ToolVal, and clicks to view the tool length/radius compensation
IO signal RLIoApi reads the status of machine IO signal and can be directly clicked to monitor signals such as limit, fixture, spindle, etc
Other RLCondApi can directly click to view spindle speed, feed rate, etc. to obtain machine condition information
RLMacroApi reading/executing macro variables requires specifying macro variable number to read macro program variable value
------------------------------------------------------------------------------------------
Log line: Explanation of meaning
, START communication/instruction session start flag
Get SelPrgNo dwRet: 0, dwOno: 2, dwNno: 28 Read the current selected program number and return success: - dwRet: 0=operation successful - dwOno: 2=current program number is O0002- dwNno: 28=current execution to the 28th line (N number) of the program
Makino EDM O2: N88 Machine Information Supplement: The current program is O0002, and the displayed line number is N88 (which is a different counting dimension from the 28 line number on the previous line and does not conflict)
Makino EDM O0, 0 [block], backup program/status information, O0 indicates no additional program
Makino EDM O2, N88, 5085[BLK], [JLM26LCFC001-02-DIE.NC](https://link.zhihu.com/?target=http%3A//JLM26LCFC001-02-DIE.NC) Detailed program information: - Current program O0002, executed to line N88-5085 [BLK]: Program block number/step number- [JLM26LCFC001-02-DIE.NC](https://link.zhihu.com/?target=http%3A//JLM26LCFC001-02-DIE.NC): Program file name
EdmMelVersion Status:0,dwMajorVersion:0,dwMinorVersion:0 MEL Interface version information, normal status, primary/secondary version number 0 (possibly fixed placeholder)
EdmNcVersion Status: 0, dwMajorVersion: 1, dwMinorVersion: 406 NC System Version Information: - Status: 0=Normal - Major: 1, Minor: 406=System Version Number
GetMesInfo dwErrStatus: 0, dwNcType: 1 Successfully obtained MES information: - dwErrStatus: 0=no alarm/error - dwNcType: 1=NC equipment type identification (corresponding to Makino EDM machine)
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
The DAQ for IIOT Universal Industrial Data Acquisition system is a device management software developed by Shanghai DAQ-IoT Network Technology Co., Ltd., which runs on Edge Computing machines, industrial Gateway machines, or ordinary computers. It is mainly used for managing various industrial instruments and equipment PLC、 The collection, control, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, and other equipment.
1.1 Supporting devices
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods such as serial port (232, 485), TCP client, TCP server, UDP, etc. TheData Acquisitionsystem supports a wide range of device communications, including Modbus, OPC-UA, and more.
1.2 Definition of Nouns
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner, the following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, a serial communication cable can be used, using RS232 or RS485 interfaces; Or use Ethernet RJ45 interface and TCP/IP communication Protocol. Support multiple devices to share a link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into the data format used by the collection system, and on the other hand, it parses the commands sent by the collection system to the device into the data format understood by the device.
1.1 Usage process
The software usage process is shown in the following figure:
4. Collection configuration
4.1 Driver Management
The driver management page is shown in the following figure:
Collection driver management
You can download the corresponding device driver from the official website, upload it to the system, and it can be used by the device.
4.2 Link Configuration
The link configuration page is shown in the following figure:
The currently supported links and the required configurations are shown in the table below:
4.3 Equipment Configuration
The device configuration page is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/39/3987c3ccf0ef8a96.jpg)
The device uses different drivers, and the configuration information may vary. But some information needs to be configured for all devices, as shown in the table below:
The device contains factors, and the factor configuration page is shown in the following figure:
Similarly, for devices with different drivers, the information required to configure factors also varies. The two common attributes are described as follows: Author:[DAQ-IOT](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=DAQ-IOT&zhida_source=entity)Data collection IoT [General Industrial Data Acquisition Management System Platform IoT Middle Platform](https://link.zhihu.com/?target=https%3A//www.bilibili.com/read/cv45251133/%3Fopus_fallback%3D1) Source: Bilibili  
1、 Collect Protocol driver
| Driver Name | Explanation |
| --- | --- |
| Modbus RTU | Standard Modbus RTU communication Protocol. |
| Modbus TCP | Standard Modbus TCP communication Protocol |
| DLMS | DLMS/COSEM energy meter communication Protocol, IEC62056 Protocol family. Do not switch serial ports, use HDLC communication at the link layer Protocol, use Logical Name, no user authentication |
| DLT645 （1997/2007） | DL/T645-2007 Multifunctional Energy Meter Communication Protocol. Only read data. |
| Mitsubishi FX Series Communication Protocol |  |
| OPC ua |  |
| Sumitomo injection molding machine | EVA-PC communication Protocol. SE-EV series, network port acquisition SE-EV-A、SE-EV-A-HD、SE-A-HB |
| Haitian/Zhenxiong injection molding machine |  |
| Mitsubishi MELSEC Communications Protocol (MC Protocol) |  |
| Siemens S7 Protocol Ethernet port | S7-200 series |
|  |  |
| Injection molding machine driver collection | Corresponding motherboard model |
| --- | --- |
| Haitian, Bole, Aike, Lijin, Fengtie Machinery Haixiong, Jiaming, Dayu | Hongxun AK668 Hongxun AK618 Hongxun TECH2 Hongxun TECH2H Hongxun TECH1H PILOT3 5530/5531 AK580 A380 |
| Haitian | Keqiang T6F3 Keqiang T6F5 |
| Zhen Xiong | JM128 |
2、 Supported storage databases
| Database Name | Explanation |
| --- | --- |
| mySQL |  |
| SQLlite |  |
| SQL Server |  |
|  |  |
3、 Upload Protocol driver
| Protocol Driver Name | Explanation |
| --- | --- |
| MQTT | JSON format |
| TCP | Default JSON format |
System type, brand interface, model, factory authorization, price, factory authorization instructions  
CNC Fanuc RJ45 0i-A/B/C, 16i, 18i, 21i, MXP-100i, MXP-200i, 0i-MF, 16i-M, 31i,32i 0i-TF, 0i-MD, 0i-TD 0 No system integration  
Mitsubishi RJ45 M70, M700, M80, M800 No System docking  
Siemens RJ45 808808d, 840dsl, 828d, 802dsl 8000 No system docking  
RJ45 810d, 840d, 840dp, 840dpl 5000 No system docking  
New generation RJ45 EZ series No No System docking  
Mazak RJ45 Mazak, matrix, smooth 9800 without system docking  
Hasse RJ45 No System Connection  
Guangshu RJ45 GSK986, GSK251, GSK series No System docking  
Rexroth RJ45 MTXL40 10000 is system docking  
Kandi RJ45 KV2000 or above No System docking  
Brother RJ45 C00: S300X1/S500X1/S700X1/S1000X1/M140X1/R450X1 No No System docking  
[HEIDENHAIN](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=%E6%B5%B7%E5%BE%B7%E6%B1%89&zhida_source=entity) RJ45 ITNC-530/630 8000 is system docking  
Okuma RJ45 OSP-2000M/3000M 8000 is system docking  
PLC Omron RJ45/RS232 CJ/CP No No System docking  
Mitsubishi RJ45&RS232 Serial&Ethernet No System docking  
Siemens RJ45/RS232 S7-200, S7-300, S7-400, S7-1200, S7-1500 No No System docking  
Huichuan RJ45/RS232 H1U/2U/3U No No System docking  
Hechuan RS232 HCA2, HCA8 No System Integration  
Panasonic RS232 FP0R, FPG series No System docking  
Shilin RS232 A1-30MR No No System docking  
Yonghong RS232 FBS-40MA, FBS-40MBR2-AC No No System docking  
ABB RJ45&RS232 ABB No No System Integration  
…. For more models of RJ45&RS232, please refer to the manual. Is there any system integration  
Industrial control standard Modbus RJ45/RS232 Modbus Rtu, Modbus TCP No System docking  
OPC RJ45&RS232 OPCUA, OPCDA No No System Integration  
SQL RJ45/RS232 SQL Server, MySQL, PostgreSQL, Oracle, SQLite No System Integration  
SCPI RJ45 ScpiTCP No System docking  
CSV RJ45 CSV standard parsing format No No System docking  
Timing library RJ45 inluxdb No No System docking  
ADS RJ45 Beifu ADS, etc. No System docking  
EM63 RJ45 EM63 No No System docking  
EIP RJ45 EIP No System docking  
Injection molding Haitian RJ45/RS232 5530/5531/TECH580/TECH1/TECH2/AK580/A380/AK668/CP6K/CP7K/PILOT3 1500-3000 No system integration  
Zhenxiong RJ45&RS232 Ai01/Ai02/Ai11/Ai12/CPC03/CPC06/CPC07/CPC09/MPC6/MPC7 3000 No system docking  
Sumitomo RJ45/RS232 EV50, SE50, etc. 6000 are system interfaces  
Rijing RJ45/RS232 NEX-III, PNX-III, FNX-III 10000 No system docking  
Keba RJ45 1075/CP051/CP052/CP053/CP054 3500 No system docking  
Toshiba RJ45 V7/V8/V9/TS1000 12000 No system docking  
Baojie Xin RJ45 PS860/PS660/PS560/MS300/MS500/MS700/ML200B/ML300B/ML600B/MK100/MK116/MK110/MK150/MK1030 No, no, system integration  
YiShiTong RJ45 IA621/A501/A701/A921/IV3100/IV3200/HTAO7Y No No System docking  
Mengli RJ45 9118 MX1 MK300/500/380/580 No System docking  
Fanuc RJ45 ROBOSHOTa iA (SPC only) 5000 No system docking  
Changfeiya RJ45 ccp621, etc. 3000 are system interfaces  
Power system IEC 101 RS485 standard Protocol No No System docking  
IEC 102 RS485 standard Protocol No No System docking  
IEC 103 RS485 standard Protocol No No System docking  
IEC 104 RJ45 standard Protocol No No System docking  
HJ212 RJ45/RS232 standardProtocolNo No System docking  
DLT645 RS485 standard Protocol No No System docking  
CJT188 RS485 standard Protocol No No System docking  
Robot EFORT RJ45 New/Old System No System Docking  
KUKA RJ45 Top Series No No System Integration  
Yaskawa RJ45 YRC1000, HighEthernet No No System docking  
ABB HTTP Web Server No System Integration  
Fanuc RJ45 universal controller No System docking  
[Eston](https://zhida.zhihu.com/search?content_id=274000396&content_type=Article&match_order=1&q=%E5%9F%83%E6%96%AF%E9%A1%BF&zhida_source=entity) RJ45 universal model (ER6/ER20) No No System docking  
Modern RJ45 full series No No System docking  
Yamaha RJ45 RCX series 6000 is system docking