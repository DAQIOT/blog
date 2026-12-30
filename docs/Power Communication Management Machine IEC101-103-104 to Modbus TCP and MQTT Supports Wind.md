<https://zhuanlan.zhihu.com/p/1897980377689220955>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
Electric power communication management machine: the intelligent center of new energy generation
Power communication management unit, also known as DPU (Data Processing Unit), is a key device that integrates high-performance embedded computing platform andReal-timedatabase system. In the scenarios of wind power and new energy generation,PVis like an intelligent hub, shouldering multiple missions such as data processing, communication management, and control. ​
In new energy power plants, various types of equipment are complex and frequent data exchange occurs. The power communication management machine, with its powerfulData Acquisitionand aggregation capabilities, connects and collects communication data from all intelligent monitoring and protection devices in the power plant through multiple downlink communication interfaces, like octopus tentacles. After these data are organized and summarized, they can be quickly and efficiently transmitted to the higher-level master station system through the upstream network interface, enabling management personnel to have a clear understanding of the operating status of the power station through remote signaling and telemetry functions. ​
[IEC101](https://zhida.zhihu.com/search?content_id=256788943&content_type=Article&match_order=1&q=IEC101&zhida_source=entity)/103/104 Protocol: The Traditional Link of the Power System
IEC101、[IEC103](https://zhida.zhihu.com/search?content_id=256788943&content_type=Article&match_order=1&q=IEC103&zhida_source=entity) and [IEC104](https://zhida.zhihu.com/search?content_id=256788943&content_type=Article&match_order=1&q=IEC104&zhida_source=entity) Protocol， It can be considered a classic in the field of power systems. IEC101 Protocol is mainly used to achieve communication between the main station and remote terminal devices, and is suitable for low-speed data transmission scenarios; IEC103 Protocol focuses on the communication of relay protection and interval level equipment, providing protection for the safe and stable operation of the power system; IEC104 Protocol is based on TCP/IP network and has efficient and reliable data transmission performance, which is widely used in modern power systems. In traditional new energy power generation projects, these Protocol have built bridges for data exchange between equipment, ensuring the basic operation of the power generation system. ​
[ModbusTCP](https://zhida.zhihu.com/search?content_id=256788943&content_type=Article&match_order=1&q=ModbusTCP&zhida_source=entity) MQTT Protocol: Opening the Door to Intelligent New Energy
ModbusTCP Protocol， With its wide compatibility in the field of industrial automation, it can easily achieve data exchange between devices from different manufacturers. MQTT Protocol, as a lightweight message transmission Protocol, has the characteristics of low bandwidth and high reliability, especially suitable for complex network conditions[New energy power station](https://zhida.zhihu.com/search?content_id=256788943&content_type=Article&match_order=2&q=%E6%96%B0%E8%83%BD%E6%BA%90%E5%8F%91%E7%94%B5%E7%AB%99&zhida_source=entity)In the scenario, achieve data transmission between devices and the cloud. ​
When the power communication management machine converts IEC101/103/104 Protocol into Modbus TCP and MQTT Protocol, the new energy power station has ushered in a leap of intelligence. On the one hand, the equipment in the power station can seamlessly integrate with more devices that comply with the Modbus TCP standard, achieving wider data sharing and collaborative work; On the other hand, through MQTT Protocol, data from power plants can be efficiently uploaded to cloud platforms, providing a solid data foundation for Remote Monitoring, Data Analytics, and intelligent decision-making. ​
Practical application scenarios and significant advantages
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d21fd91d0f91fda.jpg)
In actual wind power and PV new energy generation projects, this conversion technology has brought many significant advantages. Through the conversion ofProtocol, the power station can achieve simultaneous local and cloud control ofRemote Monitoring. Management personnel can also keep track of the operating status of equipment, such as key data such as current, voltage, temperature, and power generation, even from thousands of miles away. Once there is an abnormal situation with the device, the system can automatically alert and promptly notify the management personnel through WeChat, email, and other means. Engineers can also use remote maintenance systems to perform remote maintenance on equipment, greatly reducing equipment failure handling time, lowering O&M costs, and improving equipment reliability and service life. ​
In addition, the power communication management machine has a fully industrial grade design and can operate stably in harsh environmental conditions such as high temperature, severe cold, and heavy snow, ensuring continuous monitoring of new energy generation components. Its rich interfaces, multiple networking access methods, and powerful data processing capabilities provide comprehensive guarantees for the efficient and stable operation of new energy power plants. ​
In the journey towards digitalization and intelligence in the new energy generation industry, the power communication management machine IEC101/103/104 to Modbus TCP and MQTT technology is undoubtedly a powerful support. Choosing this technology means choosing a more efficient, intelligent, and reliable future for new energy generation.
## 1. Typical MQTT Protocol **Data (telemetry, remote signaling) format**
{  
 "pack": {  
 "gwuid": "020023100117", *//Upload Gateway number*
"type": "datas"
},  
 "devices": [ *//Equipment Data List*  
 {  
 "deviceId": "DEV202404070090-02-001", *//Send device identification (generated uniformly by the platform)*  
 "services": [  
 {  
 "serviceId": "timed\_upload", *//Service name for device upload (timed upload: timed\_upload)*  
 "eventTime": 1713423506, *//Timestamp*  
 "data": { *//The device data is based on the variables defined by the model*  
 "key": "value",  
 *//Example*  
 "standby": 0, *//Standby mode*  
 "shutdown": 0, *//Shutdown*  
 "working": 1, *//Run*
*...........*  
 "totalPowerGeneration": 40381.5, *//Total power generation*  
 "monthlyPowerGeneration": 4449.3, *//Monthly electricity generation*  
 "dailyPowerGeneration": 333.3, *//Daily electricity generation*
*...........*  
 }  
 }  
 ]  
 }  
 ]  
}
## 2. **Sudden data (remote signaling) format**
{  
 "pack": {  
 "gwuid": "020023100117", *//Upload Gateway number*  
 "type": "event"  
 },  
 "devices": [ *//Equipment Data List*  
 {  
 "deviceId": "DEV202404070090-02-001", *//Send device identification (generated uniformly by the platform)*  
 "services": [  
 {  
 "serviceId": "event\_report", *//Service name of the sending device (sudden sending: event\_deport)*  
 "eventTime": 1713423506, *//Timestamp*  
 "data": { *//The device data is based on the variables defined by the model*  
 *//Example*  
 "shutdown": 1,  
 ........  
 }  
 }  
 ]  
 }  
 ]  
}
## 3. **data item**
1. Inverter
|  |  |
| --- | --- |
| parameter name | Description |
| gwuid | GatewayUID |
| type | data type |
| device\_id | Device ID |
| service\_id | Service ID |
| event\_time | Event time |
| total\_active\_power | active power |
| total\_dc\_power | Total DC input power |
| total\_power\_generation | Total power generation |
| monthly\_power\_generation | Monthly electricity generation |
| lastmonthly\_power\_generation | Last month's power generation |
| daily\_power\_generation | Daily power generation |
| yestoday\_power\_generation | Yesterday's electricity generation |
| year\_power\_generation | Electricity generation this year |
| last\_year\_power\_generation | Last year's power generation |
| voltage\_dc1 | DC voltage A |
| current\_dc1 | Direct current A |
| voltage\_dc2 | DC voltage B |
| current\_dc2 | Direct current B |
| voltage\_dc3 | DC voltage C |
| current\_dc3 | DC current C |
| voltage\_dc4 | DC voltage N |
| current\_dc4 | DC current N |
| bus\_voltage | DC Bus Voltage |
| ab\_phase\_voltage | Grid voltage (UV) |
| bc\_phase\_voltage | Grid voltage (VW) |
| ca\_phase\_voltage | Grid voltage (WU) |
| a\_phase\_current | Grid current (U) |
| b\_phase\_current | Grid current (V) |
| c\_phase\_current | Grid current (W) |
| grid\_frequency | grid frequency |
| ivt\_module\_temp | Inverter module temperature |
| ivt\_status | Current status of inverter |
| rated\_active\_power | Limit active power to regulate rated power output value |
| rated\_reactive\_power | Limit reactive power regulation and rated power output value |
| ivt\_ctr | Inverter control word |
| active\_power\_reg\_value | Actual power limit value |
| power\_factor\_setting\_value | Actual adjustment value of power factor |
| reactive\_power\_reg\_value | Limit reactive power value |
| total\_reactive\_power | reactive power |
| total\_apparent\_power | apparent power |
| total\_power\_factor | Real-time Power factor |
| internal\_temperature | cabin temperature |
| rated\_power | rated power |
| max\_apparent\_power | Maximum apparent power (scheduling upper limit) |
| max\_active\_power | Maximum active power (scheduling upper limit) |
| max\_reactive\_power1 | Maximum reactive power (Qmax fed into the grid) |
| max\_reactive\_power2 | Maximum reactive power (Qmax absorbed from the grid) |
| a\_phase\_voltage | Grid voltage (U) |
| b\_phase\_voltage | Grid voltage (V) |
| c\_phase\_voltage | Grid voltage (W) |
| insulation\_impedance | insulation resistance |
| inverter\_efficiency | efficiency |
| daily\_grid\_running\_time | Daily grid connection operation time |
| total\_grid\_running\_time | Total grid connected operation time |
| voltage\_mppt1 | MPPT1 voltage |
| voltage\_mppt2 | MPPT2 voltage |
| voltage\_mppt3 | MPPT3 voltage |
| voltage\_mppt4 | MPPT4 voltage |
| voltage\_mppt5 | MPPT5 voltage |
| voltage\_mppt6 | MPPT6 voltage |
| voltage\_mppt7 | MPPT7 voltage |
| voltage\_mppt8 | MPPT8 voltage |
| voltage\_mppt9 | MPPT9 voltage |
| voltage\_mppt10 | MPPT10 voltage |
| voltage\_mppt11 | MPPT11 voltage |
| voltage\_mppt12 | MPPT12 voltage |
| voltage\_mppt13 | MPPT13 voltage |
| voltage\_mppt14 | MPPT14 voltage |
| voltage\_mppt15 | MPPT15 voltage |
| voltage\_mppt16 | MPPT16 voltage |
| current\_mppt1 | MPPT1 current |
| current\_mppt2 | MPPT2 current |
| current\_mppt3 | MPPT3 current |
| current\_mppt4 | MPPT4 current |
| current\_mppt5 | MPPT5 current |
| current\_mppt6 | MPPT6 current |
| current\_mppt7 | MPPT7 current |
| current\_mppt8 | MPPT8 current |
| current\_mppt9 | MPPT9 current |
| current\_mppt10 | MPPT10 current |
| current\_mppt11 | MPPT11 current |
| current\_mppt12 | MPPT12 current |
| current\_mppt13 | MPPT13 current |
| current\_mppt14 | MPPT14 current |
| current\_mppt15 | MPPT15 current |
| current\_mppt16 | MPPT16 current |
| voltage\_pv1 | PV branch 1 voltage |
| current\_pv1 | PV branch 1 current |
| voltage\_pv2 | PV branch 2 voltage |
| current\_pv2 | PV branch 2 current |
| voltage\_pv3 | PV branch 3 voltage |
| current\_pv3 | PV branch 3 current |
| voltage\_pv4 | PV branch 4 voltage |
| current\_pv4 | PV branch 4 current |
| voltage\_pv5 | PV branch 5 voltage |
| current\_pv5 | PV branch 5 current |
| voltage\_pv6 | PV branch 6 voltage |
| current\_pv6 | PV branch 6 current |
| voltage\_pv7 | PV branch 7 voltage |
| current\_pv7 | PV branch 7 current |
| voltage\_pv8 | PV branch 8 voltage |
| current\_pv8 | PV branch 8 current |
| voltage\_pv9 | PV branch 9 voltage |
| current\_pv9 | PV branch 9 current |
| voltage\_pv10 | PV branch 10 voltage |
| current\_pv10 | PV branch 10 current |
| voltage\_pv11 | PV branch 11 voltage |
| current\_pv11 | PV branch 11 current |
| voltage\_pv12 | PV branch 12 voltage |
| current\_pv12 | PV branch 12 current |
| voltage\_pv13 | PV branch 13 voltage |
| current\_pv13 | PV branch 13 current |
| voltage\_pv14 | PV branch 14 voltage |
| current\_pv14 | PV branch 14 current |
| voltage\_pv15 | PV branch 15 voltage |
| current\_pv15 | PV branch 15 current |
| voltage\_pv16 | PV branch 16 voltage |
| current\_pv16 | PV branch 16 current |
| voltage\_pv17 | PV branch 17 voltage |
| current\_pv17 | PV branch 17 current |
| voltage\_pv18 | PV branch 18 voltage |
| current\_pv18 | PV branch 18 current |
| voltage\_pv19 | PV branch 19 voltage |
| current\_pv19 | PV branch 19 current |
| voltage\_pv20 | PV branch 20 voltage |
| current\_pv20 | PV branch 20 current |
| voltage\_pv21 | PV branch 21 voltage |
| current\_pv21 | PV branch 21 current |
| voltage\_pv22 | PV branch 22 voltage |
| current\_pv22 | PV branch 22 current |
| voltage\_pv23 | PV branch 23 voltage |
| current\_pv23 | PV branch 23 current |
| voltage\_pv24 | PV branch 24 voltage |
| current\_pv24 | PV branch 24 current |
| voltage\_pv25 | PV branch 25 voltage |
| current\_pv25 | PV branch 25 current |
| voltage\_pv26 | PV branch 26 voltage |
| current\_pv26 | PV branch 26 current |
| voltage\_pv27 | PV branch 27 voltage |
| current\_pv27 | PV branch 27 current |
| voltage\_pv28 | PV branch 28 voltage |
| current\_pv28 | PV branch 28 current |
| voltage\_pv29 | PV branch 29 voltage |
| current\_pv29 | PV branch 29 current |
| voltage\_pv30 | PV branch 30 voltage |
| current\_pv30 | PV branch 30 current |
| voltage\_pv31 | PV branch 31 voltage |
| current\_pv31 | PV branch 31 current |
| voltage\_pv32 | PV branch 32 voltage |
| current\_pv32 | PV branch 32 current |
| standby | standby |
| starting | Soft start operation (in progress) |
| grid\_surge | Grid surge (warning message) |
| fan\_fault\_in | Fan malfunction (warning message internal fan) |
| grid\_lgt\_prot\_abn | Abnormal lightning protection in the power grid |
| dclgt\_prot\_abn | Abnormal DC lightning protection |
| fan\_fault\_out | Fan malfunction (warning message external fan) |
| fuse\_abn | Abnormal fuse (warning message) |
| grid\_overvoltage | Overvoltage in the power grid |
| grid\_undervoltage | Under voltage in the power grid |
| grid\_overfrequency | Overfrequency of power grid |
| grid\_underfrequency | Underfrequency of power grid |
| grid\_reverse | Power grid backflow |
| grid\_losspower | Power grid failure (no power grid) |
| grid\_voltage\_unbalance | Voltage imbalance in the power grid |
| grid\_over\_current | Overcurrent in the power grid |
| grid\_current\_trk\_fault | Power grid current tracking fault |
| grid\_phase\_abn | Abnormal phase of power grid |
| a\_net\_com\_fault | A network communication failure |
| over\_current\_screening\_fault | Overcurrent screening fault |
| dc\_over\_voltage | DC overvoltage |
| dc\_bus\_over\_voltage | DC bus overvoltage |
| dc\_bus\_voltage\_imb | DC bus uneven voltage |
| dc\_under\_voltage | DC bus undervoltage |
| dc\_bus\_over\_voltage\_2 | DC bus uneven voltage 2 |
| dc\_over\_current\_a | DC A overcurrent |
| dc\_over\_current\_b | DC B overcurrent |
| dc\_input\_imb | DC input disturbance |
| drc\_fault | DC reverse fault |
| pv\_ng\_fault | PV midpoint grounding fault |
| bus\_vol\_incon | Inconsistent bus voltage |
| grid\_disturb | Power grid disturbance |
| dsp\_init\_prot | DSP initialization protection |
| temp\_over\_prot | over-temperature protection |
| pv\_ins\_fault | PV insulation fault |
| lc\_prot | Leakage current protection |
| relay\_det\_prot | Relay detection and protection |
| dsp\_b\_error | Dspub exception |
| excessive\_dc | Excessive DC component |
| uvp12v | 12V undervoltage protection |
| lc\_self\_test\_prot | Leakage current self check protection |
| temp\_under\_prot | Undertemperature protection |
| working | run |
| communication\_failure | communication failure |
| plg\_alarm | Phase line grounding alarm |
| phase\_ground\_alarm | Phase line grounding alarm |
| ntc\_temp\_over\_prot | NTC over temperature protection |
| arcself\_test\_prot | Arc self check protection |
| arc\_prot | Arc protection |
| grid\_disturb\_02 | Power grid disturbance 02 |
| grid\_cur\_samp\_err | Abnormal current sampling in the power grid |
| grid\_side\_inst\_over\_cur | Instantaneous overcurrent of grid side current |
| bat\_over\_vol\_hard\_fault\_sm | Battery overvoltage Hardware fault (energy storage machine) DC bus Hardware overvoltage |
| llc\_hard\_over\_cur | LLC Hardware overcurrent |
| sf\_backflow | String current backflow |
| sf\_power\_abn | Abnormal string power |
| bp\_over\_vol\_fault | Bypass overvoltage fault |
| bp\_overload\_fault | Bypass overload fault |
| dsp\_self\_test\_err | DSP self-test abnormality |
| vg\_samp\_err | VG sampling exception |
| dsp\_hard\_mismatch | DSP Hardware does not match |
| dsp\_bat\_over\_cur\_det | DSP detects battery overcurrent |
| fail\_safe | fail safe |
| meter\_comm\_fault | Electricity meter communication malfunction |
| bat\_uv\_det | Battery communication failure |
| dsp\_comm\_fault | DSP communication failure |
| bms\_warn\_fault01 | BMS warning fault 01 |
| bat\_sel\_incon | Inconsistent battery selection |
| bms\_warn\_fault02 | BMS warning fault 02 |
| drm\_conn\_fail | DRM connection failed |
| meter\_sel\_err | Abnormal selection of electricity meter |
| lab\_high\_temp | Lead acid batteries in high temperature environments |
| lab\_low\_temp | Low temperature environment for lead-acid batteries |
| backup\_ovl | Grid backup overload |
| grid\_conn | grid connection |
| grid\_conn\_limit | Power rationing and grid connection reduction |
| shutdown | Shut down |
| nor\_stop | Normal shutdown |
| fault\_stop | Fault shutdown |
| ration\_stop | Power rationing and shutdown |
| powe\_clc\_fault | Power collector malfunction |
| active\_island | Active island |
| rective\_island | Passive island |
| inpu\_sf\_volt\_high | High string voltage |
| dc\_arc\_fault | DC arc fault |
| sf\_reverse | Reverse string connection |
| afci\_sc\_failed | AFCI self-test failed |
| phase\_line\_to\_pe\_short | Short circuit of power grid phase line to PE |
| power\_grid\_frequency\_instability | Unstable power grid frequency |
| output\_overcurr | Output overcurrent |
| res\_curr\_abn | Abnormal residual current |
| sys\_ground\_abn | System grounding abnormality |
| low\_insulation\_impedance | Low insulation impedance |
| over\_temp | Temperature too high |
| device\_abn | Abnormal equipment |
| upgrade\_failed | Upgrade failed |
| license\_expired | License expiration |
| monitor\_unit\_failure | Monitoring unit malfunction |
| energy\_storage\_abn | Abnormal energy storage |
| instantaneous\_ac\_overvolt | Instantaneous AC overvoltage |
| out\_dev\_port\_short | External device port short circuit |
| battery\_panel\_conf\_abn | Abnormal configuration of battery board |
| grid\_conn\_ctr\_abn | Off grid controller abnormality |
| sf\_loss | String loss |
| epm\_hard\_limit\_prot | EPM hard limit protection |
| stop | Shutdown |
| emergency\_stop | Emergency shutdown |
| starting\_up | Starting up |
| over\_leakage | Abnormal leakage current |
| alarm\_operation | alert |
| press\_shutdown | Press the button to shut down |
| initial\_standby | Initial standby mode |
| derated\_operation | Derated operation |
| scheduling\_operation | dispatch operation |
| grid\_abnormal | Abnormal power grid |
| over\_temperature | The ambient temperature is too high |
| pv\_reverse\_fault1 | PV1 polarity reversed connection |
| pv\_reverse\_fault2 | PV2 polarity reversed connection |
| pv\_reverse\_fault3 | PV3 polarity reversed connection |
| pv\_reverse\_fault4 | PV4 polarity reversed connection |
| pv\_reverse\_fault5 | PV5 polarity reversed connection |
| pv\_reverse\_fault6 | PV6 polarity reversed connection |
| pv\_reverse\_fault7 | PV7 polarity reversed connection |
| pv\_reverse\_fault8 | PV8 polarity reversed connection |
| pv\_reverse\_fault9 | PV9 polarity reversed connection |
| pv\_reverse\_fault10 | PV10 polarity reversed connection |
| pv\_reverse\_fault11 | PV11 polarity reversed connection |
| pv\_reverse\_fault12 | PV12 polarity reversed connection |
| pv\_reverse\_fault13 | PV13 polarity reversed connection |
| pv\_reverse\_fault14 | PV14 polarity reversed connection |
| pv\_reverse\_fault15 | PV15 polarity reversed connection |
| pv\_reverse\_fault16 | P16 polarity reversal |
| pv\_reverse\_fault17 | PV17 polarity reversed connection |
| pv\_reverse\_fault18 | PV18 polarity reversed connection |
| pv\_reverse\_fault19 | PV19 polarity reversed connection |
| pv\_reverse\_fault20 | PV20 polarity reversed connection |
| pv\_reverse\_fault21 | PV21 polarity reversed connection |
| pv\_reverse\_fault22 | PV22 polarity reversed connection |
| pv\_reverse\_fault23 | PV23 polarity reversed connection |
| pv\_reverse\_fault24 | PV24 polarity reversed connection |
| pv\_reverse\_fault25 | PV25 polarity reversed connection |
| pv\_reverse\_fault26 | PV26 polarity reversed connection |
| pv\_reverse\_fault27 | PV27 polarity reversed connection |
| pv\_reverse\_fault28 | PV28 polarity reversed connection |
| pv\_reverse\_fault29 | PV29 polarity reversed connection |
| pv\_reverse\_fault30 | PV30 polarity reversed connection |
| pv\_reverse\_fault31 | PV31 polarity reversed connection |
| pv\_reverse\_fault32 | PV32 polarity reversed connection |
| error | Error |
| grid\_overvoltage\_1 | Grid overvoltage flag 1 |
| grid\_overvoltage\_4 | Grid overvoltage flag 4 |
| grid\_overvoltage\_2 | Grid overvoltage flag bit 2 |
| grid\_overvoltage\_3 | Grid overvoltage flag 3 |
| grid\_undervoltage\_2 | Grid undervoltage flag bit 2 |
| grid\_undervoltage\_1 | Grid undervoltage flag 1 |
| acl\_gt\_prot\_abn | Abnormal lightning arrester (AC) |
| bus\_volt\_high | High bus voltage |
| bus\_volt\_low | Low bus voltage |
| falt | fault |
| falt\_wait\_recover | Fault (waiting for fault recovery) |
| fan\_a\_lock | Fan A has low speed |
| fan\_b\_lock | Fan B has low speed |
| fan\_c\_lock | Fan C has low speed |
| grid\_back\_overload | Overload of grid connected backup |
| grid\_freq\_abn | Abnormal power grid frequency |
| grid\_frequency\_high | High mains frequency |
| grid\_frequency\_low | Low mains frequency |
| grid\_volt\_high | High mains voltage |
| grid\_volt\_low | Low mains voltage |
| insulation\_impedance\_abn | Abnormal insulation impedance |
| ivt\_over\_current | Inverter current overcurrent |
| lc\_abn | Abnormal leakage current |
| lightning\_warning | Lightning protection alarm |
| pv\_loss\_fault | PV input voltage low |
| pv\_parallel\_open | PV parallel disconnection |
| radiator\_ov\_temp | Overheating of radiator |
| relay\_fault\_ac | Abnormal communication relay |
| internal\_abn | Internal exception |
2. Anti islanding measures
|  |  |
| --- | --- |
| parameter name | Description |
| gwuid | GatewayUID |
| type | data type |
| device\_id | Device ID |
| service\_id | Service ID |
| event\_time | Event time |
| ia | IA |
| ib | IB |
| ic | IC |
| i0 | I0 |
| u0 | U0 |
| ua | UA |
| ub | UB |
| uc | UC |
| uab | UAB |
| ubc | UBC |
| uca | UCA |
| cos | COS |
| f | FRE (frequency) |
| pa | PA |
| pb | PB |
| pc | PC |
| qa | QA |
| qb | QB |
| qc | QC |
| ipa | Ipa |
| ipb | Ipb |
| ipc | Ipc |
| forward\_active\_energy\_total | Positive active energy |
| forward\_reactive\_energy\_total | Positive reactive power |
| reverse\_active\_energy\_total | Reverse active energy |
| reverse\_reactive\_energy\_total | Reverse reactive power |
| p | P |
| q | Q |
| closing | close the circuit |
| opening | trip |
| openinto3 | Enter 3 |
| openinto4 | Enter 4 |
| openinto5 | Enter 5 |
| openinto6 | Entering 6 |
| openinto7 | Entering 7 |
| openinto8 | Entering 8 |
| overcurr\_sec1 | Overflowing a section |
| overcurr\_sec2 | Overcurrent section 2 |
| overcurr\_sec3 | Passing through three sections |
| overvoltage\_sec1 | Overvoltage for a section |
| overvoltage\_sec2 | Overvoltage Section 2 |
| undervoltage\_sec1 | Low voltage section |
| undervoltage\_sec2 | Low voltage section 2 |
| highfre\_sec1 | Overfrequency for a period of time |
| highfre\_sec2 | Over frequency second segment |
| lowfre\_sec1 | Low frequency range |
| lowfre\_sec2 | Low frequency second band |
| reversefre\_sec1 | Reverse power section |
| reversefre\_sec2 | Reverse power stage two |
| protection\_action | protective action |
| notelec1\_trip | Non electric quantity 1 tripped |
| notelec2\_trip | Non electric 2 trips |
| fremutation | Frequency mutation alarm |
| income\_close | Call closing alarm |
| notelec1\_alarm | Non electricity level 1 alarm |
| notelec2\_alarm | Non electricity level 2 alarm |
| overload | Overload alarm |
| anetcom\_fault | Communication exception |
| com\_abn | Communication exception |
| protection\_alarm | Protection alert |
| accident\_action | Accident action |
| openinto1 | Entering 1 |
| openinto2 | Enter 2 |
| protection\_action1 | Protection Action 1 |
| protection\_action2 | Protection Action 2 |
| protection\_action3 | Protection Action 3 |
| protection\_action4 | Protection Action 4 |
| protection\_action5 | Protection Action 5 |
| protection\_action6 | Protection Action 6 |
| protection\_action7 | Protective Action 7 |
| protection\_action8 | Protection Action 8 |
| protection\_action9 | Protection Action 9 |
| protection\_alarm1 | Protection alarm 1 |
| protection\_alarm2 | Protection alarm 2 |
| protection\_alarm3 | Protection alarm 3 |
| protection\_alarm4 | Protection alarm 4 |
| protection\_alarm5 | Protection alarm 5 |
| protection\_alarm6 | Protection alarm 6 |
| protection\_alarm7 | Protection alarm 7 |
| protection\_alarm8 | Protection alarm 8 |
| protection\_alarm9 | Protection alarm 9 |
| surge\_blocking | Locking and closing |
| reclosing | Lock and close the switch again |
3. Infrared meter reading
|  |  |
| --- | --- |
| parameter name | Description |
| gwuid | GatewayUID |
| type | data type |
| device\_id | Device ID |
| service\_id | Service ID |
| event\_time | Event time |
| forward\_active\_energy\_sharp | Positive tip |
| forward\_active\_energy\_peak | Positive peak |
| forward\_active\_energy\_flat | Positive flat |
| forward\_active\_energy\_valley | Positive Valley |
| forward\_active\_energy\_total | Positive overall |
| reverse\_active\_energy\_total | Reverse total |
| reverse\_active\_energy\_sharp | Reverse tip |
| reverse\_active\_energy\_peak | Reverse peak |
| reverse\_active\_energy\_flat | Reverse flat |
| reverse\_active\_energy\_valley | Reverse Valley |
4. Multi functional electric meter
|  |  |
| --- | --- |
| parameter name | Description |
| gwuid | GatewayUID |
| type | data type |
| device\_id | Device ID |
| service\_id | Service ID |
| event\_time | Event time |
| forward\_active\_energy\_total | Positive active energy |
| forward\_reactive\_energy\_total | Positive reactive power |
| reverse\_active\_energy\_total | Reverse active energy |
| reverse\_reactive\_energy\_total | Reverse reactive power |