<https://zhuanlan.zhihu.com/p/674815051>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a105b0827da15ad.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c96244ff44020d82.jpg)
A a a a a a a configuration parameter serial number register name register address command note 1 MODBUS communication address 0xF000 0x03/0x06 default 1255 is broadcast address 2 module communication mode 0xF001 0x03/0x06 0: MODBUS mode, 1: transparent mode, 2: listening mode 3 module acquisition mode 0xF002 0x03/0x06 0: cyclic meter reading, 1: read Real-time according to the command single, 2: idle cyclic meter reading 4 module acquisition interval time 0xF003/0x06 cyclic meter reading, cyclic meter reading interval time 1S-60000S 5 4851 port (MODBUS) communication baud rate 0xF004 0x03/0x06 0:1200, 1:2400,2: 4800, 3:9600,4:14400, 5:19200, 6:38400, 7:56000, 8:57600, 9:115200 6 4851 port (MODBUS) verification method 0xF005 0x03/0x06 0: no verification, 1: even verification, 3. odd verification 7 4852 port or infrared port (DLT645) communication baud rate 0 XF006 0x03/0x06 485 to 485 module: 0:1200, 1:2400, 2:4800, 3:9600, 4:14400, 5:19200, 6:38400, 7:56000, 8:57600, 9:115200
|  |
| --- |
| [DAQ-IR485](https://zhida.zhihu.com/search?content_id=238088747&content_type=Article&match_order=1&q=DAQ-IR485&zhida_source=entity)configuration parameters |
| Serial number | Register Name | register address | command | Remark |
| 1 | MODBUS communication address | 0xF000 | 0x03/0x06 | Default 1255 is the broadcast address |
| 2 | Module communication mode | 0xF001 | 0x03/0x06 | 0: MODBUS mode, 1: transparent transmission mode, 2: monitoring mode |
| 3 | Module acquisition mode | 0xF002 | 0x03/0x06 | 0: Loop meter reading, 1: Perform Real-time meter reading according to the command sheet, 2: Idle loop collection |
| 4 | Module collection interval time | 0xF003 | 0x03/0x06 | Circular meter reading, with an interval of 1S-60000S between readings |
| 5 | RS485 1 port (MODBUS) communication baud rate | 0xF004 | 0x03/0x06 | 0:1200,1:2400,2:4800,3:9600,4:14400,5:19200,6:38400,7:56000,8:57600,9:115200 |
| 6 | RS485 1 port (MODBUS) verification method | 0xF005 | 0x03/0x06 | 0: No verification, 1: Even verification, 3. Odd verification |
| 7 | RS485 2-port or infrared port (DLT645) communication baud rate | 0xF006 | 0x03/0x06 | 485 to 485 module: 0:1200, 1:2400, 2:4800, 3:9600, 4:14400, 5:19200, 6:38400, 7:56000, 8:57600, 9:115200  Infrared to 485 module: 0:1200, 1:2400 |
| 8 | RS485 2-port (DLT645) verification method | 0xF007 | 0x03/0x06 | 0: No verification, 1: Even verification, 3. Odd verification |
|  | Cycle meter reading countdown | 0xF008 | 0x03 |  |
|  |  |  |  |  |
| Special Command |
| Serial number | Register Name | register address | command | Remark |
| 1 | Default sampling points for initialization module | 0xFF01 | 0x06 | 0:645-07 Protocol, 1:645-97, 2:698.45 (reserved) Device initializes default sampling points based on this option |
| 2 | Clear module memory command | 0xFF02 | 0x06 | Cleared are sampling points in memory, not FLASH storage |
| 3 | Storage command | 0xFF03 | 0x06 | Write the sampling configuration information from memory to FLASH |
| 4 | Module initialization | 0xFF04 | 0x06 |  |
| 6 | Module Type | 0xFF0D | 0x06 |  |
| 7 | Module software version number | 0xFF0E | 0x06 |  |
| 8 | Module Hardware Version Number | 0xFF0F | 0x06 |  |
|  |  |  |  |  |
| DLT645-07 Protocol Meter default Data Acquisition point |
| Serial number | Register Name | register address | command | Remark |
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
| 12 | Current reverse active power rate 1 electricity (sharp) | 1022 | 0x03 | Floating point type, with high address first |
| 13 | Current reverse active power rate 2 electricity (peak) | 1024 | 0x03 | Floating point type, with high address first |
| 14 | Current reverse active power rate 3 electricity (per square meter) | 1026 | 0x03 | Floating point type, with high address first |
| 15 | Current reverse active power rate 4 electricity (valley) | 1028 | 0x03 | Floating point type, with high address first |
| 16 | Combined reactive power 1 total electrical energy (positive) | 1030 | 0x03 | Floating point type, with high address first |
| 17 | Combination reactive power 1 pointed electric energy (positive) | 1032 | 0x03 | Floating point type, with high address first |
| 18 | Combined reactive power peak energy (positive) | 1034 | 0x03 | Floating point type, with high address first |
| 19 | Combination reactive power 1 level of electrical energy (positive) | 1036 | 0x03 | Floating point type, with high address first |
| 20 | Combined reactive power 1 valley electric energy (positive) | 1038 | 0x03 | Floating point type, with high address first |
| 21 | Combined reactive power 2 total electrical energy (reverse) | 1040 | 0x03 | Floating point type, with high address first |
| 22 | Combination reactive power 2-point electric energy (reverse) | 1042 | 0x03 | Floating point type, with high address first |
| 23 | Combination reactive power 2 peak energy (reverse) | 1044 | 0x03 | Floating point type, with high address first |
| 24 | Combination reactive power 2 level electric energy (reverse) | 1046 | 0x03 | Floating point type, with high address first |
| 25 | Combination reactive power 2 valley electric energy (reverse) | 1048 | 0x03 | Floating point type, with high address first |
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
| 37 | On the previous settlement day, the reverse active power rate was 1 electricity (sharp) | 1072 | 0x03 | Floating point type, with high address first |
| 38 | On the previous settlement day, the reverse active power rate was 2 electricity (peak) | 1074 | 0x03 | Floating point type, with high address first |
| 39 | On the previous settlement day, the reverse active power rate was 3 units of electricity per square meter | 1076 | 0x03 | Floating point type, with high address first |
| 40 | On the previous settlement day, the reverse active power rate was 4 for electricity (valley) | 1078 | 0x03 | Floating point type, with high address first |
| 41 | On the previous settlement day, the combined reactive power and total electrical energy (positive) | 1080 | 0x03 | Floating point type, with high address first |
| 42 | On the previous settlement day, the combination of reactive power and 1 peak electric energy (positive) | 1082 | 0x03 | Floating point type, with high address first |
| 43 | On the previous settlement day, the combined reactive power peak energy (positive) | 1084 | 0x03 | Floating point type, with high address first |
| 44 | On the previous settlement day, the combined reactive power was 1 level of electricity (positive) | 1086 | 0x03 | Floating point type, with high address first |
| 45 | On the previous settlement day, the combination of reactive power and valley electricity (positive) | 1088 | 0x03 | Floating point type, with high address first |
| 46 | On the previous settlement day, the combined reactive power and total electrical energy (reverse) | 1090 | 0x03 | Floating point type, with high address first |
| 47 | On the previous settlement day, the combination of reactive power and pointed electric energy (reverse) | 1092 | 0x03 | Floating point type, with high address first |
| 48 | On the previous settlement day, the combination of reactive power and peak energy (reverse) | 1094 | 0x03 | Floating point type, with high address first |
| 49 | On the previous settlement day, the combination of reactive power and 2 square meters of electricity (reverse) | 1096 | 0x03 | Floating point type, with high address first |
| 50 | On the previous settlement day, the combination of reactive power and valley electricity (reverse) | 1098 | 0x03 | Floating point type, with high address first |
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
| 74 | Current active demand | 1146 | 0x03 | Floating point type, with high address first |
| 75 | Current reactive power demand | 1148 | 0x03 | Floating point type, with high address first |
|  |  |  |  |  |
| DLT645-1997 Protocol default collection point for meter data |
| Serial number | Register Name | register address | command | Remark |
| 1 | Current positive active total electrical energy | 1000 | 0x03 | Floating point type, with high address first |
| 2 | Current positive active peak energy | 1002 | 0x03 | Floating point type, with high address first |
| 3 | Current positive peak active energy | 1004 | 0x03 | Floating point type, with high address first |
| 4 | Current positive active power level | 1006 | 0x03 | Floating point type, with high address first |
| 5 | Current positive active valley electricity | 1008 | 0x03 | Floating point type, with high address first |
| 6 | Current reverse active total electrical energy | 1010 | 0x03 | Floating point type, with high address first |
| 7 | Current reverse active power rate 1 electricity (sharp) | 1012 | 0x03 | Floating point type, with high address first |
| 8 | Current reverse active power rate 2 electricity (peak) | 1014 | 0x03 | Floating point type, with high address first |
| 9 | Current reverse active power rate 3 electricity (per square meter) | 1016 | 0x03 | Floating point type, with high address first |
| 10 | Current reverse active power rate 4 electricity (valley) | 1018 | 0x03 | Floating point type, with high address first |
| 11 | Current positive reactive total electrical energy | 1020 | 0x03 | Floating point type, with high address first |
| 12 | Current positive reactive power peak energy | 1022 | 0x03 | Floating point type, with high address first |
| 13 | Current positive reactive peak energy | 1024 | 0x03 | Floating point type, with high address first |
| 14 | Current positive reactive power level | 1026 | 0x03 | Floating point type, with high address first |
| 15 | Current positive reactive valley electricity | 1028 | 0x03 | Floating point type, with high address first |
| 16 | Current total reactive power in reverse direction | 1030 | 0x03 | Floating point type, with high address first |
| 17 | Current Reverse Reactive Power Rate 1 Electric Energy (Sharp) | 1032 | 0x03 | Floating point type, with high address first |
| 18 | Current reverse reactive power rate 2 electricity (peak) | 1034 | 0x03 | Floating point type, with high address first |
| 19 | Current reverse reactive power rate of 3 electric energy (per square meter) | 1036 | 0x03 | Floating point type, with high address first |
| 20 | Current reverse reactive power rate 4 electricity (valley) | 1038 | 0x03 | Floating point type, with high address first |
| 21 | Positive total active energy on the previous settlement date | 1040 | 0x03 | Floating point type, with high address first |
| 22 | Positive active peak power on the previous settlement day | 1042 | 0x03 | Floating point type, with high address first |
| 23 | Positive peak active energy on the previous settlement day | 1044 | 0x03 | Floating point type, with high address first |
| 24 | Positive active and average electricity on the previous settlement date | 1046 | 0x03 | Floating point type, with high address first |
| 25 | Positive active valley electricity on the previous settlement day | 1048 | 0x03 | Floating point type, with high address first |
| 26 | Reverse active total electricity on the previous settlement date | 1050 | 0x03 | Floating point type, with high address first |
| 27 | On the previous settlement day, the reverse active power rate was 1 electricity | 1052 | 0x03 | Floating point type, with high address first |
| 28 | On the previous settlement day, the reverse active power rate was 2 for electricity | 1054 | 0x03 | Floating point type, with high address first |
| 29 | On the previous settlement day, the reverse active power rate was 3% for electricity | 1056 | 0x03 | Floating point type, with high address first |
| 30 | On the previous settlement day, the reverse active power rate was 4% for electricity | 1058 | 0x03 | Floating point type, with high address first |
| 31 | Positive reactive power total energy on the previous settlement date | 1060 | 0x03 | Floating point type, with high address first |
| 32 | Positive reactive power peak energy on the previous settlement date | 1062 | 0x03 | Floating point type, with high address first |
| 33 | Positive reactive peak energy on the previous settlement day | 1064 | 0x03 | Floating point type, with high address first |
| 34 | Positive reactive power level on the previous settlement date | 1066 | 0x03 | Floating point type, with high address first |
| 35 | Positive reactive valley electricity on the previous settlement day | 1068 | 0x03 | Floating point type, with high address first |
| 36 | Reverse reactive power total energy on the previous settlement date | 1070 | 0x03 | Floating point type, with high address first |
| 37 | On the previous settlement day, the reverse reactive power rate was 1% for electricity | 1072 | 0x03 | Floating point type, with high address first |
| 38 | On the previous settlement day, the reverse reactive power rate was 2 for electricity | 1074 | 0x03 | Floating point type, with high address first |
| 39 | On the previous settlement day, the reverse reactive power rate was 3% for electricity | 1076 | 0x03 | Floating point type, with high address first |
| 40 | On the previous settlement day, the reverse reactive power rate was 4 for electricity | 1078 | 0x03 | Floating point type, with high address first |
| 41 | Phase A voltage | 1080 | 0x03 | Floating point type, with high address first |
| 42 | B-phase voltage | 1082 | 0x03 | Floating point type, with high address first |
| 43 | C-phase voltage | 1084 | 0x03 | Floating point type, with high address first |
| 44 | Phase A current | 1086 | 0x03 | Floating point type, with high address first |
| 45 | Phase B current | 1088 | 0x03 | Floating point type, with high address first |
| 46 | C-phase current | 1090 | 0x03 | Floating point type, with high address first |
| 47 | Instantaneous total active power | 1092 | 0x03 | Floating point type, with high address first |
| 48 | Instantaneous A-phase active power | 1094 | 0x03 | Floating point type, with high address first |
| 49 | Instantaneous B-phase active power | 1096 | 0x03 | Floating point type, with high address first |
| 50 | Instantaneous C-phase active power | 1098 | 0x03 | Floating point type, with high address first |
| 51 | Instantaneous total reactive power | 1100 | 0x03 | Floating point type, with high address first |
| 52 | Instantaneous A-phase reactive power | 1102 | 0x03 | Floating point type, with high address first |
| 53 | Instantaneous B-phase reactive power | 1104 | 0x03 | Floating point type, with high address first |
| 54 | Instantaneous C-phase reactive power | 1106 | 0x03 | Floating point type, with high address first |
| 55 | Instantaneous total power factor | 1108 | 0x03 | Floating point type, with high address first |
| 56 | Instantaneous A-phase power factor | 1110 | 0x03 | Floating point type, with high address first |
| 57 | Instantaneous B-phase power factor | 1112 | 0x03 | Floating point type, with high address first |
| 58 | Instantaneous C-phase power factor | 1114 | 0x03 | Floating point type, with high address first |
|  |  |  |  |  |
| DLT698.45-201X Protocol Meter default Data Acquisition point |
| Serial number | Register Name | register address | command | Remark |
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
| 12 | Current reverse active power rate 1 electricity (sharp) | 1022 | 0x03 | Floating point type, with high address first |
| 13 | Current reverse active power rate 2 electricity (peak) | 1024 | 0x03 | Floating point type, with high address first |
| 14 | Current reverse active power rate 3 electricity (per square meter) | 1026 | 0x03 | Floating point type, with high address first |
| 15 | Current reverse active power rate 4 electricity (valley) | 1028 | 0x03 | Floating point type, with high address first |
| 16 | Combined reactive power 1 total electrical energy (positive) | 1030 | 0x03 | Floating point type, with high address first |
| 17 | Combination reactive power 1 pointed electric energy (positive) | 1032 | 0x03 | Floating point type, with high address first |
| 18 | Combined reactive power peak energy (positive) | 1034 | 0x03 | Floating point type, with high address first |
| 19 | Combination reactive power 1 level of electrical energy (positive) | 1036 | 0x03 | Floating point type, with high address first |
| 20 | Combined reactive power 1 valley electric energy (positive) | 1038 | 0x03 | Floating point type, with high address first |
| 21 | Combined reactive power 2 total electrical energy (reverse) | 1040 | 0x03 | Floating point type, with high address first |
| 22 | Combination reactive power 2-point electric energy (reverse) | 1042 | 0x03 | Floating point type, with high address first |
| 23 | Combination reactive power 2 peak energy (reverse) | 1044 | 0x03 | Floating point type, with high address first |
| 24 | Combination reactive power 2 level electric energy (reverse) | 1046 | 0x03 | Floating point type, with high address first |
| 25 | Combination reactive power 2 valley electric energy (reverse) | 1048 | 0x03 | Floating point type, with high address first |
| 26 | Total electrical energy in the first quadrant of reactive power | 1050 | 0x03 | Floating point type, with high address first |
| 27 | Total electrical energy in the second quadrant of reactive power | 1052 | 0x03 | Floating point type, with high address first |
| 28 | Total electrical energy in the third quadrant of reactive power | 1054 | 0x03 | Floating point type, with high address first |
| 29 | Total electrical energy in the fourth quadrant of reactive power | 1056 | 0x03 | Floating point type, with high address first |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)