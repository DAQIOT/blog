<https://zhuanlan.zhihu.com/p/23056391184>
## 1 Product Overview
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aa33620e16fb5098.jpg)
DAQ-GP-IRMODBUSRTU[Infrared meter reading terminal](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=%E7%BA%A2%E5%A4%96%E6%8A%84%E8%A1%A8%E7%BB%88%E7%AB%AF&zhida_source=entity)Protocolis a device launched byShanghai DAQ-IoTTechnology Co., Ltd., which can convert national grid electricity meters such as DLT645/698 into ModBus communication. It can collect electricity data, voltage, current, power factor and other electrical parameter data of national grid electricity meters.
Introduction to Infrared Meter Reading Principle: The infrared photoelectric probe reads the parameter information of the smart meter through the infrared optical port at regular intervals and uploads it. The infrared meter reader has the function of infrared signal modulation and demodulation, which modulates binary digital signals into a pulse sequence with a frequency of 38KHz and drives the infrared emitting diode to send them out in the form of infrared light pulses; The transceiver converts the received optical pulse into an electrical signal, which is then amplified, filtered, and processed before being sent to the demodulation circuit for demodulation, restoring it to a binary digital signal. After message parsing, it is converted to ModBus Protocol, which can be read by other upper computer software.
This terminal supports various meter reading scenarios for electric meters, gas meters, and other instruments with infrared communication interfaces, suitable for electric energy meters Data Acquisition, Smart City Data Acquisition, power monitoring Data Acquisition, energy-saving and emission reduction data monitoring system Data Acquisition[Energy consumption monitoring system](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=%E8%83%BD%E8%80%97%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)Data Acquisition, PV system Data Acquisition, intelligent monitoring Data Acquisition, robot Data Acquisition, intelligent security system Data Acquisition, cloud platform system Data Acquisition;[Calibration of electric energy meter](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%A1%A8%E6%A0%A1%E9%AA%8C&zhida_source=entity)Inspection and testing platform; Specially suitable for meter reading in PV power generation systems and for meter reading in situations where the lead seal of the State Grid electricity meter is completely sealed and cannot be opened.
## 2 Service Philosophy
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## 3 Execution standards
《[Q/GDW1365—2013](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=Q%2FGDW1365%E2%80%942013&zhida_source=entity)Technical Specification for Information Exchange Security Certification of Intelligent Energy Meters "State Grid Standard
《[Multi functional energy meter communication Protocol](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=%E5%A4%9A%E5%8A%9F%E8%83%BD%E7%94%B5%E8%83%BD%E8%A1%A8%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity)DLT645-2007 "State Grid Standard
Three phase Intelligent Energy Meter Type Specification Q/GDW1356-2013 "State Grid Standard
## 4 Product characteristic parameters
### Collection characteristics
* Infrared carrier frequency: 38kHz
* Communication baud rate: 1200~115200bps, adaptive according to the communication parameters of the energy meter
* Infrared communication distance: ≤ 10 meters
* Communication angle: ≤ 15 degrees
Infrared communication Protocol: compliant[IEC62056-21](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=IEC62056-21&zhida_source=entity)(IEC1107) and DL/T-6451997 and 2007 standards, supporting modbusProtocol.
### Electrical Characteristics
* Power supply mode: 5-24V DC power supply
* Working power consumption: less than 5W
### Working environment
* Temperature -30 ° C~75 ° C, humidity 0~95%
## 5 Communication Protocol
### 5.1 Module Configuration Instructions
MODBUS commands: 0x03: Read data command, 0x06: Single register write command, 0x10: Batch write command.
| configuration parameters |
| --- |
| Serial number | Register Name | register address | command | Remark |
| 1 | address | 0xF000 | 0x03/0x06 | Default 1255 is the broadcast address |
| 2 | 645 Address | 0xF001 | 0x03/0x06 | 645 Address 1234 |
| 3 | 645 Address | 0xF002 | 0x03/0x06 | 645 Address 5678 |
| 4 | 645 Address | 0xF002 | 0x03/0x06 | 645 Address 9ABC |
| 5 | Electricity meter communication Protocol | 0xF004 | 0x03/0x06 | 0：645-07Protocol，1:645-97 |
| 6 | Module communication mode | 0xF005 | 0x03/0x06 | 0: MODBUS mode, 1:[Transparent transmission mode](https://zhida.zhihu.com/search?content_id=253633517&content_type=Article&match_order=1&q=%E9%80%8F%E4%BC%A0%E6%A8%A1%E5%BC%8F&zhida_source=entity) |
| 7 | Module acquisition mode | 0xF006 | 0x03/0x06 | 0: Loop meter reading, 1: Perform Real-time meter reading according to the command sheet |
| 8 | Module collection interval time | 0xF007 | 0x03/0x06 | Circular meter reading, with an interval of 1S-60000S between readings |
| 9 | 4851 port (MODBUS) communication baud rate | 0xF008 | 0x03/0x06 | 0:1200,1:2400,2:4800,3:9600,4:14400,5:19200,6:38400,7:56000,8:57600,9:115200 |
| 10 | 4851 port (MODBUS) verification method | 0xF009 | 0x03/0x06 | 0: No verification, 1: Even verification, 3. Odd verification |
| 11 | 4852 port (DLT645) communication baud rate | 0xF00A | 0x03/0x06 | 0:1200,1:2400,2:4800,3:9600,4:14400,5:19200,6:38400,7:56000,8:57600,9:115200 |
| 12 | 4852 port (DLT645) verification method | 0xF00B | 0x03/0x06 | 0: No verification, 1: Even verification, 3. Odd verification |
### 5.2 Modbus default reading point table
| Serial number | Register Name | register address | command | Remark |
| --- | --- | --- | --- | --- |
| 1 | Combined positive active total electrical energy | 1000 | 0x03 | Floating point type, with high address first |
| 2 | Combination of positive active peak electrical energy | 1002 | 0x03 | Floating point type, with high address first |
| 3 | Combination of positive active peak energy | 1004 | 0x03 | Floating point type, with high address first |
| 4 | Combination of positive active and flat electrical energy | 1006 | 0x03 | Floating point type, with high address first |
| 5 | Combining positive active valley energy | 1008 | 0x03 | Floating point type, with high address first |
| 6 | Current positive active total electrical energy | 1010 | 0x03 | Floating point type, with high address first |
| 7 | Current positive active peak energy | 1012 | 0x03 | Floating point type, with high address first |
| 8 | Current positive peak active energy | 1014 | 0x03 | Floating point type, with high address first |
| 9 | Current positive active power level | 1016 | 0x03 | Floating point type, with high address first |
| 10 | Current positive active valley electricity | 1018 | 0x03 | Floating point type, with high address first |
| 11 | Current reverse active total electrical energy | 1020 | 0x03 | Floating point type, with high address first |
| 12 | Current reverse active power rate 1 electricity | 1022 | 0x03 | Floating point type, with high address first |
| 13 | Current reverse active power rate 2 electricity | 1024 | 0x03 | Floating point type, with high address first |
| 14 | Current reverse active power rate 3 electricity | 1026 | 0x03 | Floating point type, with high address first |
| 15 | Current reverse active power rate of 4 electric energy | 1028 | 0x03 | Floating point type, with high address first |
| 16 | Combined reactive power 1 total electrical energy | 1030 | 0x03 | Floating point type, with high address first |
| 17 | Combination reactive power 1 pointed electric energy | 1032 | 0x03 | Floating point type, with high address first |
| 18 | Combined reactive power peak energy | 1034 | 0x03 | Floating point type, with high address first |
| 19 | Combination reactive power 1 level of electrical energy | 1036 | 0x03 | Floating point type, with high address first |
| 20 | Combined reactive power and valley electricity | 1038 | 0x03 | Floating point type, with high address first |
| 21 | Combined reactive power 2 total electrical energy | 1040 | 0x03 | Floating point type, with high address first |
| 22 | Combination reactive power 2 pointed electric energy | 1042 | 0x03 | Floating point type, with high address first |
| 23 | Combination reactive power 2 peak electric energy | 1044 | 0x03 | Floating point type, with high address first |
| 24 | Combination reactive power of 2 levels of electrical energy | 1046 | 0x03 | Floating point type, with high address first |
| 25 | Combined reactive power and valley electricity | 1048 | 0x03 | Floating point type, with high address first |
| 26 | On the previous settlement day, the total active energy of the combination was | 1050 | 0x03 | Floating point type, with high address first |
| 27 | On the previous settlement day, the combination of active power and peak energy | 1052 | 0x03 | Floating point type, with high address first |
| 28 | Combination of active peak energy on the previous settlement day | 1054 | 0x03 | Floating point type, with high address first |
| 29 | On the previous settlement day, the combination of active and average electricity | 1056 | 0x03 | Floating point type, with high address first |
| 30 | Combination of active valley electricity on the previous settlement day | 1058 | 0x03 | Floating point type, with high address first |
| 31 | Positive total active energy on the previous settlement date | 1060 | 0x03 | Floating point type, with high address first |
| 32 | Positive active peak power on the previous settlement day | 1062 | 0x03 | Floating point type, with high address first |
| 33 | Positive peak active energy on the previous settlement day | 1064 | 0x03 | Floating point type, with high address first |
| 34 | Positive active and average electricity on the previous settlement date | 1066 | 0x03 | Floating point type, with high address first |
| 35 | Positive active valley electricity on the previous settlement day | 1068 | 0x03 | Floating point type, with high address first |
| 36 | Reverse active total electricity on the previous settlement date | 1070 | 0x03 | Floating point type, with high address first |
| 37 | On the previous settlement day, the reverse active power rate was 1 electricity | 1072 | 0x03 | Floating point type, with high address first |
| 38 | On the previous settlement day, the reverse active power rate was 2 for electricity | 1074 | 0x03 | Floating point type, with high address first |
| 39 | On the previous settlement day, the reverse active power rate was 3% for electricity | 1076 | 0x03 | Floating point type, with high address first |
| 40 | On the previous settlement day, the reverse active power rate was 4% for electricity | 1078 | 0x03 | Floating point type, with high address first |
| 41 | On the previous settlement day, the combined reactive power and total electrical energy were 1 | 1080 | 0x03 | Floating point type, with high address first |
| 42 | On the previous settlement day, the combination of reactive power and 1 peak electric energy | 1082 | 0x03 | Floating point type, with high address first |
| 43 | Combination reactive power peak energy on the previous settlement day | 1084 | 0x03 | Floating point type, with high address first |
| 44 | On the previous settlement day, the combined reactive power was 1 level of electricity | 1086 | 0x03 | Floating point type, with high address first |
| 45 | On the previous settlement day, the combination of reactive power and valley electricity | 1088 | 0x03 | Floating point type, with high address first |
| 46 | On the previous settlement day, the combined reactive power and total electrical energy were 2 | 1090 | 0x03 | Floating point type, with high address first |
| 47 | On the previous settlement day, the combination of reactive power and pointed electric energy | 1092 | 0x03 | Floating point type, with high address first |
| 48 | On the previous settlement day, the combined reactive power and peak electricity were 2 | 1094 | 0x03 | Floating point type, with high address first |
| 49 | On the previous settlement day, the combination of reactive power and electricity was 2 square meters | 1096 | 0x03 | Floating point type, with high address first |
| 50 | On the previous settlement day, the combination of reactive power and valley electricity | 1098 | 0x03 | Floating point type, with high address first |
| 51 | Phase A voltage | 1100 | 0x03 | Floating point type, with high address first |
| 52 | B-phase voltage | 1102 | 0x03 | Floating point type, with high address first |
| 53 | C-phase voltage | 1104 | 0x03 | Floating point type, with high address first |
| 54 | Phase A current | 1106 | 0x03 | Floating point type, with high address first |
| 55 | Phase B current | 1108 | 0x03 | Floating point type, with high address first |
| 56 | C-phase current | 1110 | 0x03 | Floating point type, with high address first |
| 57 | Instantaneous total active power | 1112 | 0x03 | Floating point type, with high address first |
| 58 | Instantaneous A-phase active power | 1114 | 0x03 | Floating point type, with high address first |
| 59 | Instantaneous B-phase active power | 1116 | 0x03 | Floating point type, with high address first |
| 60 | Instantaneous C-phase active power | 1118 | 0x03 | Floating point type, with high address first |
| 61 | Instantaneous total reactive power | 1120 | 0x03 | Floating point type, with high address first |
| 62 | Instantaneous A-phase reactive power | 1122 | 0x03 | Floating point type, with high address first |
| 63 | Instantaneous B-phase reactive power | 1124 | 0x03 | Floating point type, with high address first |
| 64 | Instantaneous C-phase reactive power | 1126 | 0x03 | Floating point type, with high address first |
| 65 | Instantaneous total apparent power | 1128 | 0x03 | Floating point type, with high address first |
| 66 | Instantaneous A-phase apparent power | 1130 | 0x03 | Floating point type, with high address first |
| 67 | Instantaneous B-phase apparent power | 1132 | 0x03 | Floating point type, with high address first |
| 68 | Instantaneous C-phase apparent power | 1134 | 0x03 | Floating point type, with high address first |
| 69 | Instantaneous total power factor | 1136 | 0x03 | Floating point type, with high address first |
| 70 | Instantaneous A-phase power factor | 1138 | 0x03 | Floating point type, with high address first |
| 71 | Instantaneous B-phase power factor | 1140 | 0x03 | Floating point type, with high address first |
| 72 | Instantaneous C-phase power factor | 1142 | 0x03 | Floating point type, with high address first |
| 73 | grid frequency | 1144 | 0x03 | Floating point type, with high address first |