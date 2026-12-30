<https://zhuanlan.zhihu.com/p/2027425632573822814>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Technology Company, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. Our company can handle the following common communication interfaces: CAN/RS485/Bus/4~20mA/Profibus/CC Link/HART/IO switch values and other industrialProtocol:
modbus RTU TCP/[HJ212](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=1&q=HJ212&zhida_source=entity)/IEC104/DLT645/[DLMS](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=1&q=DLMS&zhida_source=entity)/IEC61850/[MQTT](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)wait
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data [acquisition](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: [Modbus RTU](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
AGC150 Unit Communication Point Table
### AGC150 unit Data Acquisition and interaction
* **Multi dimensional signal acquisition**Collect three-phase electrical parameters through CT (current transformer) and PT (voltage transformer), support analog/digital input and output, and connect external devices such as engine Sensor, governor (GOV), and voltage regulator (AVR) (clearly labeled terminals in Figure 4).
* **human-computer interaction**High brightness button+LCD display screen, Real-time displays the voltage, frequency, power, current and other parameters of the unit/busbar, supporting alarm recording, parameter configuration, and historical data tracing.
* **Communication Expansion**Built in CAN, RS485, Ethernet interfaces, supporting Remote Monitoring and SCADA system integration, achieving unmanned operation of the power station.
## 3、 Typical application scenarios
1. **Data center/hospital/factory**As the core controller of the backup generator set, it automatically starts the unit and connects to the grid for power supply in case of mains power interruption, ensuring uninterrupted power supply for critical loads.
2. **Distributed PV/Energy Storage Power Station**The diesel generator serves as a backup power source and achieves linkage with the grid/energy storage system through AGC 150, enabling peak shaving and valley filling.
3. **Ship/Ocean Platform**Parallel control of marine generator sets to meet the stable power supply needs of ship power stations (DEIF products are widely used in the maritime field).
4. **Off grid/microgrid power station**Multiple diesel generators operate in parallel to build an independent microgrid, with AGC 150 as the power management core to ensure frequency/voltage stability of the grid.
5. **Grid connected electricity sales project**For example, in industrial and commercial distributed power plants, the units are connected to the grid to sell electricity, and the controller realizes grid compliance control and power regulation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/28/282d1e8aeb9411f5.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1b/1ba9308c9b5c9697.jpg)
Number Function Code Register Address Data Type Symbol Bit Number Function Description Annotation Unit
1 04 501 Int16s generator line voltage UL1\_L2 V
2 04 502 Int16s generator line voltage UL2-L3 V
3 04 503 Int16s generator line voltage UL3\_L1 V
04 504 Int16s Generator Phase Voltage UL1 V
5 04 505 Int16s generator phase voltage UL2 V
6 04 506 Int16s generator phase voltage UL3 V
7 04 507 Int16s generator frequency divided by 100 Hz
8 04 513 Int16s generator current L1 A
9 04 514 Int16s generator current L2 A
10 04 515 Int16s generator current L3 A
11 04 516 Int16s active power L1 kW
12 04 517 Int16s active power L2 kW
13 04 518 Int16s active power L3 kW
14 04 519 Int16s active total power kW
15 04 520 Int16s reactive power L1 kVar
16 04 521 Int16s reactive power L2 kVar
17 04 522 Int16s reactive power L3 kVar
18 04 523 Int16s reactive power total kVar
19 04 524 Int16s [apparent power](https://zhida.zhihu.com/search?content_id=273090230&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity)L1 kVA
20 04 525 Int16s apparent power L2 kVA
21 04 526 Int16s apparent power L3 kVA
22 04 527 Int16s apparent total power kVA
23 04 538 Int16s power factor divided by 100
24 04 536 Uint16 active total electricity Hi kWh
25 04 537 Uint16 active total electrical energy Lo kWh
26 04 539 Int16s bus line voltage UL1\_L2 V
27 04 540 Int16s bus line voltage UL2-L3 V
28 04 541 Int16s bus line voltage UL3\_L1 V
29 04 545 Int16s bus frequency divided by 100 Hz
30 04 554 Uint16 unit operating time Hi hours
31 04 555 Uint16 unit operating time Lo hours
32 04 567 Int16s battery voltage divided by 10 V
33 04 558 Int16s alarm quantity
34 04 593 Int16s engine speed (read from ECU) rpm
35 04 594 Int16s cooling water temperature (read from ECU) divided by 10 ℃
36 04 595 Int16s oil pressure (read from ECU) divided by 100 bar
37 04 602 Int16s fuel consumption rate (read from ECU) divided by 10 L/h
38 04 904 Uint16 Total fuel consumption Hi (read from ECU) divided by 10 L
39 04 905 Uint16 Total fuel consumption Hi (read from ECU) divided by 10 L
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2e/2e7ae971432e96d7.jpg)
Alarm information
44 04 1000-0 Boolean unit reverse power 1 alarm, 1: alarm; 0: Normal
45 04 1000-1 Boolean unit reverse power 2 alarm, 1: alarm; 0: Normal
46 04 1000-3 Boolean Unit Overcurrent 1 Alarm, 1: Alarm; 0: Normal
47 04 1000-4 Boolean unit overcurrent 2 alarm, 1: alarm; 0: Normal
48 04 1000-5 Boolean unit overcurrent 3 alarm, 1: alarm; 0: Normal
49 04 1000-6 Boolean unit overcurrent 4 alarm, 1: alarm; 0: Normal
50 04 1000-9 Boolean quick break current 1 alarm, 1: alarm; 0: Normal
51 04 1000-10 Boolean quick break current 2 alarm, 1: alarm; 0: Normal
52 04 1000-11 Boolean Unit Overvoltage 1 Alarm, 1: Alarm; 0: Normal
53 04 1000-12 Boolean Unit Overvoltage 2 Alarm, 1: Alarm; 0: Normal
54 04 1000-13 Boolean unit undervoltage 1 alarm, 1: alarm; 0: Normal
55 04 1000-14 Boolean unit undervoltage 2 alarm, 1: alarm; 0: Normal
56 04 1000-15 Boolean unit undervoltage 3 alarm, 1: alarm; 0: Normal
57 04 1001-0 Boolean Unit Overfrequency 1 Alarm, 1: Alarm; 0: Normal
58 04 1001-1 Boolean Unit Overfrequency 2 Alarm, 1: Alarm; 0: Normal
59 04 1001-2 Boolean Unit Overfrequency 3 Alarm, 1: Alarm; 0: Normal
60 04 1001-3 Boolean Unit Underfrequency 1 Alarm, 1: Alarm; 0: Normal
61 04 1001-4 Boolean Unit Underfrequency 2 Alarm, 1: Alarm; 0: Normal
62 04 1001-5 Boolean Unit Underfrequency 3 Alarm, 1: Alarm; 0: Normal
63 04 1002-7 Boolean Unit Overload 1 Alarm, 1: Alarm; 0: Normal
64 04 1002-8 Boolean Unit Overload 2 Alarm, 1: Alarm; 0: Normal
65 04 1002-9 Boolean Unit Overload 3 Alarm, 1: Alarm; 0: Normal
66 04 1002-10 Boolean Unit Overload 4 Alarm, 1: Alarm; 0: Normal
67 04 1002-11 Boolean Unit Overload 5 Alarm, 1: Alarm; 0: Normal
68 04 1002-14 Boolean Unit Underexcitation Alarm, 1: Alarm; 0: Normal
69 04 1002-15 Boolean Unit Overexcitation Alarm, 1: Alarm; 0: Normal
70 04 1005-1 Boolean GB synchronization failure alarm, 1: Alarm; 0: Normal
71 04 1005-3 Boolean Unit Phase Sequence Error Alarm, 1: Alarm; 0: Normal
72 04 1005-4 Boolean Unit Failure to Open Alarm, 1: Alarm; 0: Normal
73 04 1005-5 Boolean Unit Closing Failure Alarm, 1: Alarm; 0: Normal
74 04 1005-6 Boolean Unit Switch Position Fault Alarm, 1: Alarm; 0: Normal
75 04 1006-0 Boolean speed control failure alarm, 1: alarm; 0: Normal
76 04 1006-1 Boolean column splitting failure alarm, 1: alarm; 0: Normal
77 04 1006-2 Boolean voltage regulation failure alarm, 1: alarm; 0: Normal
78 04 1010-12 Boolean emergency stop alarm, 1: alarm; 0: Normal
79 04 1013-12 Boolean operation feedback error alarm, 1: alarm; 0: Normal
80 04 1013-14 Boolean Unit Frequency/Voltage Fault Alarm, 1: Alarm; 0: Normal
81 04 1013-15 Boolean startup failure alarm, 1: alarm; 0: Normal
82 04 1014-0 Boolean shutdown failure alarm, 1: alarm; 0: Normal
83 04 1014-1 Boolean low battery voltage alarm, 1: alarm; 0: Normal
84 04 1014-2 Boolean battery voltage high alarm, 1: alarm; 0: Normal
85 04 1024-8 Boolean ECU yellow light alarm, 1: alarm; 0: Normal
86 04 1023-0 Boolean ECU red light alarm, 1: alarm; 0: Normal
87 04 1020-6 Boolean low oil pressure alarm, 1: alarm; 0: Normal
88 04 1020-7 Boolean low oil pressure shutdown alarm, 1: alarm; 0: Normal
89 04 1020-4 Boolean high water temperature alarm, 1: alarm; 0: Normal
90 04 1020-5 Boolean high water temperature shutdown alarm, 1: alarm; 0: Normal
91 04 1109-9 Boolean low coolant level alarm, 1: alarm; 0: Normal
92 04 1020-3 Boolean overspeed alarm, 1: alarm; 0: Normal
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dd/dda268d0dc73c9ab.jpg)
status information
114 04 1018-4 Boolean unit circuit breaker closed status, 1: closed; 0: Open the switch
115 04 1018-11 Boolean Unit Circuit Breaker Open Status, 1: Yes; 0: No
116 04 1018-6 Boolean engine operating status, 1: Yes; 0: No
117 04 1019-3 Boolean Parallel Controller Automatic Mode Status, 1: Yes; 0: No
118 04 1019-1 Boolean Parallel Controller Manual Mode Status, 1: Yes; 0: No
119 04 1019-2 Boolean parallel controller semi-automatic mode status, 1: Yes; 0: No
remote control
122 15 0 Remote start (semi-automatic/manual effective) 1: Trigger
123 15 3 Remote stop (semi-automatic/manual effective) 1: Trigger
124 15 28 Semi automatic mode 1: Triggered
125 15 29 Automatic Mode 1: Triggered
126 15 27 Manual Mode 1: Triggered
127 15 1 Closing (semi-automatic effective) 1: Trigger
128 15 2 opening (semi-automatic effective) 1: trigger
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bb/bb3b835622f613f2.jpg)
Display content and corresponding points  
All analog parameters are labeled with "parameter name, Real-time value, unit, register address" in clear font. Normal status is black, abnormal status is red (exceeding the preset threshold), and Real-time is refreshed (refresh cycle of 1 second).  
1. Generator parameter area (8 parameters):  
 -Generator line voltage: UL1\_L2 (501), UL\_2L3 (502), UL3\_L1 (503), in volts;  
 -Generator phase voltage: UL1 (504), UL2 (505), UL3 (506), in volts;  
 -Generator frequency (507): unit Hz, displayed value converted (÷ 100);  
 -Power factor (538): No unit, displayed value has been converted (÷ 100).  
2. Busbar parameter area (2 parameters):  
 -Bus line voltage: UL1\_L2 (539), UL\_2L3 (540), UL3\_L1 (541), in volts;  
 -Bus frequency (545): Unit Hz, displayed value has been converted (÷ 100).  
3. Engine parameter area (5 parameters):  
 -Engine speed (593): unit rpm;  
 -Cooling water temperature (594): unit ℃, displayed value has been converted (÷ 10);  
 -Oil pressure (595): unit bar, displayed value converted (÷ 100);  
 -Fuel consumption rate (602): unit L/h, displayed value converted (÷ 10);  
 -Battery voltage (567): Unit V, displayed value has been converted (÷ 10).  
4. Electric energy and other parameter areas (5 parameters):  
 -Generator current: L1 (513), L2 (514), L3 (515), unit A;  
 -The total active power (519), total reactive power (523), and apparent total power (527) are measured in kW, kVar, and kVA, respectively;  
 -Active total energy: Hi (536)+Lo (537), in kWh (combined display of total energy value);  
 -Total fuel consumption: Hi (904)+Lo (905), unit L (consolidated display of total consumption value, converted ÷ 10);  
 -Unit operating time: Hi (554)+Lo (555), in hours (combined display of total operating time);  
 -Number of alarms (558): No units.
Remote control screen  
3.5.1 Screen Layout  
Top of the screen: Navigation bar+screen title "Remote Control Operation" (centered, font size 16, bold);  
Central part of the screen: Control button area (divided into 3 groups according to "start stop, mode switching, closing and opening", with each group of buttons arranged in a centralized manner, with moderate button size for easy touch);  
At the bottom of the screen: operation prompt (marked as "only valid for start/stop/close/disconnect in semi-automatic/manual mode; partial control failure in automatic mode")+operation feedback prompt (such as "start successful" and "disconnect failed").  
3.5.2 Control content and corresponding points  
All control buttons are labeled with "control name, corresponding point, trigger description". The button colors are distinguished (normal state: gray; trigger state: green; failure state: light gray). After triggering, the corresponding point (function code 15) sends a control signal (1: trigger) and displays operation feedback. The corresponding points are as follows:  
1. Start stop group (2 buttons):  
 -Remote start (point 122, register 0): Text "Remote start (semi-automatic/manual effective)", click the button to turn green, feedback "Start trigger", trigger signal 1;  
 -Remote stop (point 123, register 3): Text "Remote stop (semi-automatic/manual effective)", click the button to turn green, feedback "stop trigger", trigger signal 1;  
2. Mode switching group (3 buttons):  
 -Semi automatic mode (point 124, register 28): The text "Semi automatic mode", when clicked, the button turns green and feedback "Semi automatic mode triggered", triggering signal 1;  
 -Automatic mode (point 125, register 29): The text "Automatic mode", when clicked, the button turns green and provides feedback that "Automatic mode has been triggered", triggering signal 1;  
 -Manual mode (point 126, register 27): The text "Manual mode", when clicked, the button turns green and feedback "Manual mode triggered", triggering signal 1;  
3. Closing and opening group (2 buttons):  
 -Closing (point 127, register 1): Text "Closing (semi-automatic effective)", click the button to turn green, feedback "Closing trigger", trigger signal 1;  
 -Opening (point 128, register 2): The text "Opening (semi-automatic effective)", when clicked, the button turns green and provides feedback "Opening trigger", triggering signal 1;  
Note: The mode switching buttons are mutually exclusive (only one mode can be triggered at a time). After triggering one mode, the other two mode buttons automatically become inactive (light gray); After the control button is triggered, it automatically returns to the normal gray state within 3 seconds, and the operation feedback synchronously displays for 3 seconds before disappearing.
This scheme is based on the AGC150 unit communication point table, covering all analog, switch, and control points comprehensively. It adopts a hierarchical architecture of "main menu+sub screen" and designs 6 core screens to achieve monitoring of unit parameters Real-time, centralized management of alarm information, visualization of equipment status, and remote control operations. The screen layout is clear, intuitive and practical, with convenient interaction, safety and reliability, which meets the operating habits and monitoring needs of on-site operators. It can effectively improve the monitoring efficiency and safety of AGC150 unit operation, providing guarantee for stable operation of the unit.