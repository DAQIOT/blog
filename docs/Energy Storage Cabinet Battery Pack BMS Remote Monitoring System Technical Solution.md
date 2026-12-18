<https://zhuanlan.zhihu.com/p/2116878976979419331>
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data acquisition, the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
Mail:export@daq-iot.com
——Remote monitoring of battery packs and O&M platform for vending machine power supply equipment without mains power supply
Prepared by: Shanghai DAQ-IoT Network Technology Co., Ltd
Document version: V1.0
---
**catalogue**
1 Project Overview 1
1.1 Project Background 1
1.2 Construction Objective 1
1.3 Design Basis 2
Requirement Analysis and Monitoring Object Modeling 2
2.1 Cabinet Composition and Measurement Point Decomposition 2
2.2 Key indicators and acceptance criteria 3
2.3 On site constraints 3
3 Overall System Architecture 4
3.1 Hierarchical Architecture 4
3.2 Data Link and Timing 5
3.3 Hardware Selection 5
4 [BMS](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=BMS&zhida_source=entity) Communication Access and Protocol Analysis 6
4.1 Physical Layer and Frame Structure 6
4.2 Polling and Fault Tolerance 6
4.3 Telemetry Point Table 6
4.4 Status bits and alarm mapping 7
4.5 Parameter Read Write and Security Constraints 8
5 Platform Function Design 9
5.1 Electronic Map and Point Search 9
5.2 Equipment List 10
5.3 Equipment Details 10
5.4 Statistics and Reports 10
5.5 Remote Parameters and Threshold Configuration 10
5.6 Alarm System 11
5.7 Account Permissions and Data Security 11
5.8 Multi terminal Consistency 11
6. Design of large monitoring screen 12
6.1 Design Principles 12
6.2 Main Monitoring Screen 12
6.3 Equipment Details and Parameter Configuration Screen 13
6.4 Visual and Interactive Norms 14
7 Equipment List and Implementation 14
7.1 Equipment List 14
7.2 Implementation Steps 14
7.3 Requirement Comparison 15
7.4 Deliverables and O&M 16
8 Application Effect 16
## Project Overview
### 1.1 Project Background
The vending machine without a power supply point is independently powered by an integrated outdoor cabinet. Two sets of 51.2V/40Ah lithium iron phosphate batteries (totaling 4.1kWh), a 16 string battery management system (BMS), and a 2kW bidirectional converter are configured inside the cabinet（[PCS](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=PCS&zhida_source=entity)）Output metering unit, 4G communication module, as well as distribution protection and fire protection devices. This type of equipment is installed in locations such as squares, stations, and park entrances where there is no mains power connection. The single duty radius is large, and faults are often discovered only after vending machines stop or users complain.
The battery pack is the energy core of the entire device. Individual voltage dispersion, over temperature charging and discharging, SOC estimation drift, and protection action, any of these anomalies will directly manifest as power interruption. Although there is a BMS inside the cabinet, its data stays on the local serial port, and O&M personnel can only read it on site; Suppliers can only rely on phone inquiries and manual records to determine the health status of a device.
This plan focuses on monitoring the "two sets of battery packs+BMS" inside the cabinet, while also connecting the output data of PCS and metering units, as well as the switch values of cabinet doors and fire protection. It aims to build a platform and large screen that covers data collection, transmission, and communication[Remote Monitoring system](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)The system presents the battery status, converter output, and alarms of each device on a single platform, and provides remote viewing and configuration capabilities for BMS protection parameters.
### 1.2 Construction Objectives
One cabinet, one file. Each device is archived with a unique device number, bound with installation location, latitude and longitude, battery capacity, commissioning time, and BMS Firmware version to form a searchable device ledger.
The status is visible. The battery SOC, total voltage, current, cell voltage, temperature, charge and discharge status, and AC output status are refreshed in 5-second increments, while the cell voltage and equilibrium status are refreshed in 10-30 seconds, all presented in the same source on the mobile and web terminals.
Abnormality is known. Eight types of alarms, including overcharging, overdischarging, overheating, undertemperature, communication interruption, metering socket overload, cabinet door opening, and output overload, are classified and stored in the database. Short messages, WeChat template messages, and platform pop ups are pushed according to their location.
Parameters are controllable. The BMS protection threshold is issued after platform interval verification, and the instruction message and return value are retained during the writing process. The operator, time, and values before and after modification can be traced.
The data is traceable. The original sampling and statistical data shall be saved for no less than 1 year, and support exporting by point and time period; When the contract expires or the platform is migrated, all historical data can be exported free of charge, and ownership belongs to the purchaser.
### 1.3 Design Basis
This plan is prepared based on the technical requirements provided by the purchaser and the serial communication provided by the equipment manufacturer Protocol, while referring to the current national standards in the field of energy storage and information security, as shown in Table 1.
Table 1 Design Basis
| Serial number | Supporting document | Role in this plan |
| --- | --- | --- |
| 1 | Technical Requirements for the Procurement Project of Power Supply Equipment for Non mains Point Vending Machines | Determine the monitoring object, cabinet composition, platform function items, and acceptance indicators |
| 2 | GB/T 36276—2023《[Lithium ion batteries for electric energy storage](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E5%82%A8%E8%83%BD%E7%94%A8%E9%94%82%E7%A6%BB%E5%AD%90%E7%94%B5%E6%B1%A0&zhida_source=entity)》 | Performance and safety testing requirements for battery cells and battery packs |
| 3 | GB/T 36558-2023 "General Technical Conditions for Electrochemical Energy Storage Systems in Power Systems" | Reference for monitoring, protection, and communication configuration of energy storage systems |
| 4 | GB/T 22239—2019《[Information Security Technology Network Security](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=%E4%BF%A1%E6%81%AF%E5%AE%89%E5%85%A8%E6%8A%80%E6%9C%AF+%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8&zhida_source=entity)Basic Requirements for Level Protection | Identity authentication, access control, data integrity, and audit requirements |
| 5 | BMS 3-24 Serial Communication Protocol V2.9 | Instruction set, data frame format, status bit definition, and protection parameter address |
11 functional requirements are proposed for the platform, including readable and configurable protection parameters for BMS, SOC error not exceeding ± 10%, and uploading data to the whole machine controller and 4G module via RS485;
## Requirement analysis and modeling of monitoring objects
### 2.1 Cabinet Composition and Measurement Point Decomposition
The collectible capacity of an energy storage cabinet is distributed in four locations: the BMS serial ports of two battery packs, the 485 bus between PCS and the metering unit, the dry contact between the cabinet door and the fire protection, and the installation location itself. By grouping these sources into seven categories: "battery pack cell temperature protection status output environment location", the measurement point skeleton of the platform is obtained, as shown in Table 2.
Table 2 Decomposition of Monitoring Objects and Measurement Points
| monitoring target | Collectable quantity | Data source | Access method |
| --- | --- | --- | --- |
| Battery pack (2 sets) | Total voltage, current SOC、 Remaining capacity, cumulative charge and discharge capacity | BMS commands 0x2A, 0x32 | RS485-1／RS485-2 |
| Single cell battery (16 strings) | Individual voltage, equilibrium state, voltage difference | BMS commands 0x24, 0x25, 0xFE | RS485-1／RS485-2 |
| battery temperature | 4-channel temperature (cell, pole) | BMS instruction 0x2A | RS485-1／RS485-2 |
| Protection and Alarm | Charging/discharging status bit, charging/discharging warning bit | BMS instruction 0x2A | RS485-1／RS485-2 |
| Battery File | Design capacity, full charge capacity, number of cycles, production date, serial number | BMS instruction 0x2B | RS485-1／RS485-2 |
| PCS output | Output voltage, current, power, frequency, and operating status | Modbus-RTU | RS485-3 |
| unit of measurement | Output power, socket current, load factor | Modbus RTU/Pulse | RS485-3 |
| Cabinet doors and fire protection | Door magnetic status, smoke and temperature sensing signals | dry contact | DI×4 |
| Installation location | Longitude and latitude, positioning time | GPS/Beidou | Gateway Built in |
### 2.2 Key indicators and acceptance criteria
There are several indicators in the requirements document that need to be measured, and the plan is implemented as follows: two sets of 51.2V/40Ah batteries in a single cabinet totaling 4.1kWh, meeting the requirement of "not less than 4.0kWh"; BMS supports 16 strings with a continuous charging and discharging current of 50A. The platform accumulates charging and discharging power by group and verifies it with BMS's 0x32 command; At room temperature of 0.5C, the error of SOC is not greater than ± 10%. The platform does not interpolate or correct it separately, but directly takes the BMS reported value and retains the original message for later comparison; The platform data shall be saved for no less than 1 year, and the sampled data shall be stored in 5 seconds and archived in two levels of downsampling: 1 minute and 1 hour; No less than 5 accounts, supporting hierarchical authorization based on location and role.
### 2.3 On site constraints
The space inside the cabinet is limited, and Gateway and the acquisition unit need to be installed on rails, with power taken from the 12V/24V auxiliary power supply inside the cabinet; The location has no mains power or wired network, and communication can only be done through 4G. The outdoor environment temperature changes greatly, and the temperature inside the cabinet can reach over 50 ℃ in summer. The equipment needs to meet the industrial temperature range; The device is unmanned, and any remote operation must be fallback and auditable. These constraints directly determine the Hardware form, polling period, and write parameter strategy in the following text.
## 3 Overall System Architecture
### 3.1 Hierarchical Architecture
The system is organized into four layers: on-site perception layer, edge access layer, network transmission layer, and platform application layer, as shown in Figure 1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6d/6d0a8ac1c3878d0d.jpg)
Figure 1 System Architecture of Energy Storage Cabinet Battery Pack Remote Monitoring
The on-site perception layer refers to the existing equipment inside the cabinet: two sets of battery packs with 16 series BMS, a 2kW bidirectional converter, an output metering unit, door magnets, and fire protection devices. The edge access layer is a [DAQ-GP-GWN2S4](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=DAQ-GP-GWN2S4&zhida_source=entity) Edge Gateway, two RS485 channels polling two sets of BMS respectively, the third channel connecting PCS and metering unit, and four DI channels collecting door magnetic, fire and power outage signals; Gateway has a built-in 7-day data cache, which ensures that data is not lost during network outages. After recovery, data is transmitted according to timestamps. The network transport layer uses 4G Cat.1 full network module with built-in patch SIM and one-year data usage [MQTT over TLS](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=MQTT+over+TLS&zhida_source=entity) Report. The platform application layer is responsible for Device Management, time sequence storage, alarm calculation, and permission control, and supports the three ends of web screen, WeChat mini program, and mobile APP upwards.
Placing the parsing of Protocol on Gateway instead of the platform is a trade-off in this solution. The 0x3A frame of BMS has two byte cumulative sum, low byte first, and no standard register semantics. If the platform is directly connected to the serial port data, once the BMS Firmware is replaced on site, the platform side will need to follow suit; Place the analysis on Gateway, and the platform will only see the standardized measurement points and engineering values. When changing models, only the Gateway point table needs to be updated.
### 3.2 Data Link and Timing
Gateway Polling 0x2A every 5 seconds to obtain current, total voltage, four-way temperature, remaining capacity, status bit, and SOC; Polling 0x24 and 0x25 at a 10 second cycle to obtain 16 strings of individual cell voltages; Polling 0xFE at a 30 second cycle to achieve equilibrium status; Read the battery file of 0x2B and the cumulative charge and discharge capacity of 0x32 in a 1-hour cycle. Two sets of BMS are divided into two 485 channels, each independently polling, and a single channel exception does not affect the other channel.
Each message records the receiving timestamp and verification result. Verification failures are counted in the communication quality statistics and resent once; If there is no effective response for three consecutive cycles, it is determined that the BMS communication in this group is interrupted, an alarm is reported, and it is upgraded to a serious level one minute later. The platform maintains the 'last reporting time' for each point, and if there is no update for more than 10 minutes, it will be marked as offline in the list.
### 3.3 Hardware Selection
The selection follows two principles: first, no more than two new devices should be added to the cabinet to reduce the number of failure points; The second is the separation of collection and communication, which allows for local caching even when the communication module fails. The main equipment is shown in Table 3.
Table 3 Main Hardware Selection
| Device Name | model | quantity | Main parameters | Role in the system |
| --- | --- | --- | --- | --- |
| Energy storage edge Gateway | DAQ-GP-GWN2S4 | 1 unit/cabinet | 2 x RS485, 4 x DI, 4G Cat.1, local 7-day cache, rail installation | BMS and PCS Protocol parsing, polling scheduling, breakpoint retransmission |
| Battery collection unit (optional) | DAQ-GP-BAT4G | 1 unit/cabinet | 16 channels of individual voltage, 4 channels of temperature, with an accuracy of ± 0.1% | Cross check with BMS data to identify Sensor drift |
| Cloud access Gateway | [DAQ-XBAT](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=DAQ-XBAT&zhida_source=entity) | Configure by point number | MQTT access, device shadow, remote configuration | Multi cabinet aggregation and centralized access |
| monitoring platform | [DAQ-IOT](https://zhida.zhihu.com/search?content_id=289688680&content_type=Article&match_order=1&q=DAQ-IOT&zhida_source=entity) IoT platform | 1 set | Time series library, alarm engine, permissions and auditing | Data storage, alarm calculation, parameter issuance |
| monitoring dashboard | Web Large Screen (1920 × 1080) | 1 set | Browser access, supports multi screen splicing | Centralized monitoring and reporting display |
| Mobile | WeChat Mini Program/APP | 1 set | iOS、Android， Multiple login with the same account | Inspection, alarm confirmation, parameter viewing |
## 4 BMS communication access and Protocol analysis
### 4.1 Physical Layer and Frame Structure
BMS adopts RS485 half duplex, 9600bps, 8-bit data bit, no checksum, 1-bit stop bit, and the slave address is fixed at 0x16; Two sets of BMS are distinguished by different 485 channels to avoid address conflicts. The frame format is: frame header 0x3A, battery number 1 byte, instruction 1 byte, data byte 1 byte, data n bytes, checksum 2 bytes, terminator 0x0D 0x0A. The total number of bytes is equal to the number of data bytes plus 8. The verification value is the cumulative sum of the battery number to the end of the data, with two bytes and the lower byte before it.
Taking reading current, total voltage, temperature, and SOC as an example, the host sends 3A 16 2A 01 00 41 00 0D 0A, and the slave returns 3A 16 2A 18 followed by 24 bytes of data. Gateway byte offset analysis: bytes 0-3 represent current (mA, signed), bytes 4-7 represent total voltage (mV), bytes 8-11 represent four-way temperature (1 byte each, signed, 0xD8 represents -40 ℃), bytes 12-15 represent remaining capacity (mAh), bytes 16 and 17 represent charging and discharging status bits, bytes 18 and 19 represent charging and discharging warning bits, and bytes 20 represent SOC percentage.
### 4.2 Polling and Fault Tolerance
Polling is queued according to instruction priority: 0x2A related to alarms takes priority, followed by individual voltage, and archive instructions have the lowest frequency. Each instruction waits for a response of 500ms, and is resent once after timeout. Two failures count as one communication exception. Gateway reports the success rate, average response time, and recent error codes of each BMS maintenance group as communication quality indicators to the platform.
0xFE inProtocolreturns 19 bytes of running data, where bytes 17 to 19 are in a balanced state, corresponding to strings 1 to 8, 9 to 16, and 17 to 24, respectively. By parsing them bit by bit, the specific balanced cell number can be obtained. The production date returned by 0x2B is restored by "taking the lower 5 digits of the day, the 5th to 8th digits of the month, the 9th to 15th digits of the year, and adding 1980", and used for registering the battery production batch in the equipment ledger.
### 4.3 Telemetry Point Table
The platform does not directly expose the original message, but models it on a point by point basis. Table 4 shows the correspondence between the main telemetry points and the Protocol field. Gateway completes the analysis and unit conversion according to this table.
Table 4 Main telemetry points correspond to the Protocol field
| Platform measurement points | instruction | Byte position | Types and Conversion | unit | reporting cycle |
| --- | --- | --- | --- | --- | --- |
| Individual voltage S1~S12 | 0x24 | Data area 0-23, set every 2 bytes | uint16， Low byte first | mV | 10s |
| Individual voltage S13~S16 | 0x25 | Data area 0-7, set every 2 bytes | uint16， Low byte first | mV | 10s |
| battery current | 0x2A | 0～3 | int32， Charging is negative, discharging is positive | mA | 5s |
| Total battery voltage | 0x2A | 4～7 | uint32 | mV | 5s |
| Temperature T1~T4 | 0x2A | 8～11 | Int8, 0xD8 represents -40 ℃ | ℃ | 5s |
| remaining capacity | 0x2A | 12～15 | uint32 | mAh | 5s |
| Charging/discharging status | 0x2A | 16／17 | Perform positional analysis, as shown in Table 5 | — | 5s |
| Charging/discharging warning | 0x2A | 18／19 | Perform positional analysis, as shown in Table 5 | — | 5s |
| SOC | 0x2A | 20 | uint8 | % | 5s |
| equilibrium state | 0xFE | 17～19 | Bit field, corresponding to strings 1-24 | — | 30s |
| Design capacity/full charge capacity | 0x2B | 0～3／8～11 | uint32 | mAh | 1h |
| Cycle times/production date | 0x2B | 22～23／20～21 | uint16， Date restoration by position | Next/Date | 1h |
| Accumulated charging/discharging capacity | 0x32 | 0～3／4～7 | uint32 | mAh | 1h |
### 4.4 Status bits and alarm mapping
BMS uses one byte to carry eight states, and the platform needs to translate them into alarms that can be understood by O&M personnel. Table 5 shows the mapping relationship and alarm classification; Among them, "short circuit protection", "battery immersion", and "cabinet door opening" directly trigger emergency response, while the rest are treated as warnings.
Table 5 Mapping of Status Bits to Platform Alerts
| Source field | bit | meaning | Platform alarm | level |
| --- | --- | --- | --- | --- |
| Charging status | bit0／bit1／bit2 | Charging overcurrent/over temperature/low temperature | Charging overcurrent, charging over temperature, charging low temperature | Warning |
| Charging status | bit3／bit4 | Overcharging of battery cells/overcharging of batteries | Battery overcharge | Warning |
| Charging status | bit5／bit6 | Charging MOS failure/discharging MOS failure | MOS failure | Warning |
| discharge state | bit0／bit1／bit2 | Discharge overcurrent/over temperature/low temperature | Discharge overcurrent, discharge over temperature, discharge low temperature | Warning |
| discharge state | bit3／bit4 | Over discharge of battery cells/over discharge of batteries | Battery over discharge | Warning |
| discharge state | bit5／bit6 | Short circuit protection/termination of discharge | Output short circuit, terminate discharge | Severe |
| Charging warning | bit3／bit5 | Pressure difference/ultra-high temperature (above overheating+20 ℃) | Individual pressure difference, battery overheating | Warning |
| Charging warning | bit6／bit7 | Total pressure exceeds alarm value/fully charged | Total pressure exceeding limit, full prompt | The hint |
| Discharge warning | bit5／bit6 | Remaining battery level below set value/discharge completed | Low battery, discharge termination | Reminder/Warning |
| Discharge warning | bit7 | Battery immersion | Battery immersion | Severe |
In addition to the BMS's own status bit, the platform also calculates three types of derivative alarms based on thresholds: communication interruption (no effective response for three consecutive cycles), metering socket overload (socket current exceeding 16A for 10 seconds), output overload (PCS output power exceeding 2200W for 10 seconds), and cabinet door opening is directly triggered by the door magnetic dry contact.
### 4.5 Parameter Read Write and Security Constraints
Protocolprovides two types of instructions: 0xE8 for reading EEPROM and 0xE9 for writing EEPROM. The writing format is "0x86+address+data", with a maximum of 16 bytes per instruction. The platform has compiled a parameter table for the "readable and configurable protection parameters" in the requirements document, which only opens verified addresses and does not expose other addresses to the front-end.
Table 6 Protection Parameters for Remote Read Write
| parameter name | EEPROM address | unit | Suggested range of values | Explanation |
| --- | --- | --- | --- | --- |
| Cell overvoltage protection value/release value | 0x80～0x81／0x82～0x83 | mV | 3500～3700／3300～3500 | Single charging limit |
| Undervoltage protection value/release value of battery cells | 0x84～0x85／0x86～0x87 | mV | 2400～2600／2800～3000 | Lower limit of individual discharge |
| Battery overcharge/discharge value | 0x88～0x8B／0x8C～0x8F | mV | 57000～58500 | Upper limit of charging for the entire group |
| Battery over discharge/release value | 0x90～0x93／0x94～0x97 | mV | 40000～44000 | Lower limit of discharge for the entire group |
| Charging protection current | 0x6C～0x6F | mA | 50000～60000 | Match with 50A continuous current |
| Discharge protection current | 0x74～0x77 | mA | 50000～60000 | Ditto. |
| Charging over temperature/release temperature | 0x98／0x99 | ℃ | 45～55／40～50 | Upper limit of battery charging temperature |
| Charging low temperature/release temperature | 0x9A／0x9B | ℃ | −5～5／0～8 | Low temperature charging prohibited |
| Discharge over temperature/low temperature | 0x9C～0x9D／0x9E～0x9F | ℃ | 55～65／−15～0 | Discharge temperature window |
Set four constraints on the platform side for parameter writing: firstly, the front-end only allows input within the suggested range, and rejects values that exceed the limit; The second is to automatically read back the current value before issuing, compare it with the interface display, and stop if it is inconsistent; The third is to immediately read back and verify after writing. If the read back fails, it will automatically attempt to restore the original value and raise an alarm; The fourth is to record the operator, time, original value, new value, instruction message, and CRC throughout the entire process.
In addition to protecting parameters, Protocol also supports several control commands, and the platform is open according to role classification: 0x30 to modify SOC (only used for calibration after battery replacement, requiring authorization from O&M supervisor), 0x31 to lock and unlock (highest authority to turn off discharge, executed after secondary confirmation), 0x29 to control charging and discharging MOS, 0x41 and 0x42 heating and reservation heating (low temperature condition), 0x94 emergency endurance, 0x95 system reset. These instructions are disabled by default and need to be enabled one by one in the point configuration and authorized roles specified.
## 5 Platform Function Design
### 5.1 Electronic Map and Point Search
The platform displays all points on an electronic map, with markers colored according to online status: green online, gray offline, orange with unconfirmed alarms. Hover the mouse to display the location name, device number, SOC, and last reported time, and click to enter device details. The map supports searching by point name or device number. Once entered, the tags will be filtered and the target will be highlighted. The search results will also provide a list of points, making it easier to locate in densely populated areas. The map base map uses domestic compliance services, with coordinates stored in GCJ-02 and offset converted from the output of the GPS/Beidou module inside the cabinet before being stored.
### 5.2 Equipment List
The device list is grouped into three categories: "All", "Online", and "Offline". Each record displays the location name, device number, battery SOC, online status, and last reported time. The right side displays the SOC curve for the past 24 hours with a mini bar for quick trend analysis. The list supports fuzzy search by name or number, filtering by status, and sorting in ascending SOC order; Rows with SOC below 30% will be indicated with a light yellow background, while rows that have been offline for more than 24 hours will be indicated with a light gray background. The list can be exported as Excel, and the export range follows the current filtering criteria.
### 5.3 Equipment Details
The details page is the most frequently used page in daily life, with information arranged in five sections: "Status Indicator Curve Alarm Parameter". The top is dominated by SOC rings, with percentages displayed inside the rings and remaining capacity (Ah) and total capacity displayed below the rings; On the right side of the circular ring, a status indicator is used to distinguish between the three battery states of standby, charging, and discharging, as well as whether the AC output is normal. The indicator area presents the total battery voltage, battery current, discharge power, maximum temperature, remaining backup time, and cumulative cycle times in a six grid format. The curve area can switch between battery current and battery voltage SOC、 Communication output and temperature five indicators, time range supports current day, recent 3 days, recent 7 days, and customization. The alarm area lists the alarms and events of this location in the past 24 hours, supporting confirmation and export.
### 5.4 Statistics and Reports
The statistical module is divided into three categories: battery data, BMS data, and AC output data. Battery data includes SOC, total voltage, current, charging and discharging power, and cumulative charging and discharging capacity; BMS data includes the highest and lowest individual voltage values, voltage difference, equilibrium state, four-way temperature, and protection action times; The communication output data includes output voltage, current, power, frequency, and output power. Each category supports indicator switching and time range switching (current day, recent 3 days, recent 7 days, custom), charts can be exported as images, data can be exported as Excel, and the exported file includes point numbers and timestamps.
To balance query speed and storage costs, the platform performs two-level downsampling on the sampled data: the raw data is saved for 30 days in 5 seconds, the 1-minute average is saved for 1 year, and the 1-hour average is saved for a long time; Read the original table directly within the past 3 days, and read the table for 1 minute or 1 hour within a longer time range without any difference on the interface.
### 5.5 Remote Parameters and Threshold Configuration
The parameter configuration is divided into two layers: the BMS layer is the protection parameters in Table 6, which are written in 0xE9 through Gateway; The platform layer is the alarm threshold, including communication interruption duration, socket overload current, output overload power, low battery warning value, etc., which only takes effect on the platform side. Two layers of parameters are displayed in separate columns on the same page to avoid confusion. Generate an audit record for each modification, recording the operator, time, parameter name, original value, new value, instruction message, and execution result; Audit records cannot be deleted and can be retrieved by location and time.
### 5.6 Alarm System
There are three types of alarms based on their sources: BMS status bits (overcharge, overdischarge, overtemperature, undertemperature, voltage difference, MOS failure, etc.), platform calculations (communication interruption, socket overload, output overload, low battery), and external signals (cabinet door opening, smoke and temperature sensing). Divided into three levels based on impact: severe requiring immediate handling, warning requiring same day handling, and reminder can be included in routine inspections.
After the alarm is generated, enter the alarm center and push SMS and WeChat template messages according to the point subscription relationship; The same alarm is triggered repeatedly within 30 minutes and only pushed once to avoid storms. The alarm is displayed synchronously in the platform list, device details, and large screen. After confirmation, it is marked as "confirmed" and automatically closes and records the duration after recovery. Generate a summary of the previous day's alarms at 8:00 am daily, count the number of alarms by location and type, and push it to the person in charge of O&M.
### 5.7 Account Permissions and Data Security
The platform authorizes based on two dimensions: "role location". There are four types of roles: administrator, O&M supervisor, O&M personnel, and read-only view: administrator can configure devices and accounts, O&M supervisor can issue protection parameters and execute control instructions, O&M personnel can view and confirm alarms, and read-only roles can only browse and export. The point dimension supports limiting accounts to several points or regions, and intercepting unauthorized access at the interface layer. Initial delivery of no less than 5 accounts, expandable as needed.
The transport layer adopts MQTT over TLS, with one device, one key, and bidirectional verification during access; Web and mini program login use account passwords and SMS verification codes, with login status including expiration date and refresh mechanism; Secondary verification of sensitive operations (writing parameters, locking power, resetting). The database is backed up daily and retained for 30 days; Data export requires administrator approval, and the exported file should have watermarks and operation records.
### 5.8 Multi terminal Consistency
The web, WeChat mini program, and mobile app share the same interface and data, without making local cache copies, so the data seen by the same account when logging in on different devices is completely consistent. The web end focuses on batch viewing, statistics, and export; The mini program focuses on inspection and alarm confirmation, and supports scanning codes to directly open corresponding points; The APP adds message push and map navigation on the basis of mini program functions. The difference between the three ends only lies in the interaction density, not in the data caliber.
## 6. Design of large monitoring screen
### 6.1 Design Principles
The large screen faces the duty room and reporting scene, and the viewing distance is usually more than 3 meters. Therefore, three principles are followed: answer three questions within one screen: "How many devices are there, how are they doing now, and are there any abnormalities; Colors only bear the semantic meaning of status, with blue for normal operation, amber for warning, and red for faults, and are not used for decorative purposes; Numbers take precedence over graphics, key indicators are presented in large font size, and graphics are used to present trends and distributions. The layout adopts a "left center right" three column layout: the left column shows the location and battery pack status, the middle column shows the cell level details and trends, and the right column shows alarms and outputs.
### 6.2 Main monitoring screen
The main screen is shown in Figure 2. At the top are the system title, current time, and operating status; The four indicator cards in the central region provide the number of online points, single cabinet capacity, current discharge volume, and current alarm count. The point list above the left column is colored by online status, displaying point names, battery status, SOC, and last reported time one by one. Offline points are directly marked with red dots; At the bottom of the left column are SOC rings for two sets of batteries, labeled with voltage, current, and power, and summarizing the number of cycles SOH、 Remaining backup time and cumulative discharge capacity.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/0457765e6b524f37.jpg)
Figure 2: Main Screen of Energy Storage Cabinet Battery Pack Remote Monitoring
Above the middle column is the monitoring of cell voltage consistency, with 16 columns for each of the two battery groups. The column height is enlarged in the range of 3290-3330mV to facilitate the observation of differences of over ten millivolts; Mark the highest cell, lowest cell, pressure difference, and equilibrium state next to the column, and provide a conclusion line at the bottom stating "good consistency if pressure difference ≤ 20mV". Below the middle column is a hyperbolic curve of 24-hour SOC and charging and discharging power. SOC is presented in an area chart, and power is overlaid in a line chart, which intuitively shows the daily cycle rhythm of nighttime discharge and daytime charging.
At the top of the right column is the Real-time alarm list, arranged in reverse chronological order. On the right side, serious, warning, and prompt are distinguished by tags, and the number of each level is counted below; In the middle of the right column are temperature and output instruments, which display the highest temperature, discharge power, and AC output voltage respectively, along with ambient temperature, MOS temperature, frequency, output current, load factor, and insulation resistance; The bar chart below the right column shows the discharge amount over the past 7 days, used to observe the weekly changes in electricity consumption.
### 6.3 Equipment Details and Parameter Configuration Screen
The second screen is used for in-depth viewing and remote operation of a single device, as shown in Figure 3. The top status bar displays the online status, battery status, output status, location coordinates, and last reported time; The left column shows the SOC large circular ring and six key indicators, and below is a temperature distribution column chart of 16 battery cells and four temperature details; The middle column displays the operational curves of switchable indicators and a list of alarm events in the past 24 hours; The right column shows the protection parameter configuration area and parameter modification records.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2c/2c33aba694c0adb1.jpg)
Figure 3 Equipment Details and Remote Parameter Configuration Screen
Each row in the parameter area displays the parameter name, current value, unit, and allowed range. Input boxes outside the range will prevent submission; The "Send Parameters" and "Read Current Value" buttons below correspond to 0xE9 write and 0xE8 read, respectively. After clicking, a second confirmation will pop up and display the message to be sent. The modification record area lists the operator, modification content, and corresponding instructions in reverse chronological order for easy traceability afterwards.
## 7 Equipment List and Implementation
### 7.1 Equipment List
Table 7 List of Single Cabinet Monitoring Equipment
| Serial number | Name | Model/Specification | quantity | Remarks |
| --- | --- | --- | --- | --- |
| 1 | Energy storage edge Gateway | DAQ-GP-GWN2S4 | 1 unit | Installation of guide rails inside the cabinet, including 4G antenna |
| 2 | 4G data card | Cat. 1 SMT SIM | 1 sheet | Including 1 year of traffic |
| 3 | Cabinet door magnet | Normally closed dry contact point | 1 set | Connect to DI1 |
| 4 | Temperature and humidity Sensor (optional) | RS485 type | 1 piece | Environmental monitoring inside the cabinet |
| 5 | Battery collection unit (optional) | DAQ-GP-BAT4G | 1 unit | Cross check with BMS |
| 6 | Platform account | Web+Mini Program+APP | ≥ 5 | Authorize by role and location |
| 7 | Supporting materials | Cable, terminal, identification | 1 set | Including wiring diagram and point table |
### 7.2 Implementation steps
The first step is site survey. Record the BMS model and version Firmware, serial port wiring method, auxiliary power supply point, 4G signal strength and installation location latitude and longitude inside the cabinet, and form a preliminary draft of the point table. Step 2, Gateway installation and point table configuration. Connect the wires according to the diagram, use a configuration tool to write the BMS address, polling cycle, and point table mapping, and confirm through local debugging that the 16 series voltage and 4 temperature readings are consistent with the BMS screen display. Step three, platform integration. Create device profiles, bind location and account permissions, configure alarm thresholds and push objects, and verify four types of pages including map tags, lists, details, and reports. Step four, parameter issuance drill. Complete a protection parameter read/write and read back verification on the backup battery pack to confirm that the write link and audit records are normal. Step five, training and delivery. Provide account information, operation manual, and training videos, and demonstrate the process of alarm confirmation and parameter issuance on site.
The on-site workload for a single cabinet is about 2 hours, of which wiring and joint debugging account for half; Batch file creation by point on the platform side, supporting Excel import. When delivering in bulk, first make 3 sample cabinets, confirm the point table and alarm strategy, and then copy them to other points.
### 7.3 Requirement Comparison
For the convenience of acceptance, correspond the terms of the requirements document with the implementation method of this plan one by one, as shown in Table 8.
Table 8 Comparison of Requirement Terms and Implementation Methods
| Requirement terms | This plan is implemented |
| --- | --- |
| BMS supports 16 strings, continuous 50A, and readable and configurable protection parameters | Read 16 strings of voltage according to 0x24/0x25; 0xE8/0xE9 read/write protection parameters, see Table 6 |
| BMS uploads voltage and current via RS485 SOC、 Temperature and alarm | Gateway Dual 485 polling two sets of BMS respectively, reporting in 5 seconds |
| 4G Cat.1 full network, including 1 year of data usage | Gateway Built in Cat.1 module and patch SIM, MQTT over TLS |
| GPS/Beidou positioning and electronic map display | Gateway Built in dual-mode positioning, map coloring by status, supports name and number retrieval |
| Mobile mini programs or apps should provide web (▲) | Mini programs, apps, and web share the same origin, with web support for batch viewing and exporting |
| Equipment list classification and fields, search filtering | Group all/online/offline, fields meet requirements, support fuzzy search and status filtering |
| Details page SOC ring, status and output, voltage, current, power, temperature alarm | See Figure 3, six grid indicators+status identification+alarm list |
| Statistics support daily, recent 3 days, recent 7 days, and custom classification curves, which can be exported | Three types of data partitioning, indicator switching, dual export of charts and Excel |
| Remote viewing and configuration of parameters and thresholds, recording of operator time content | Two layer parameter configuration, audit records cannot be deleted, supports message level traceability |
| Eight types of alarms+SMS/WeChat push notifications | Refer to section 5.6, BMS status bit+platform calculation+external signal, graded push |
| Data retention for 1 year, account ≥ 5, hierarchical authorization, operation log | Original 30 day+minute level 1 year+hour level long-term, dual dimensional authorization for roles and locations |
| Transmission encryption, login authentication, data can be exported and ownership belongs to the purchaser | TLS+bidirectional certificate, captcha login, administrator approval export |
| Delivery account, operation manual, and training video | Delivery with goods, including on-site training and 1 year of remote support |
### 7.4 Deliverables and O&M
The deliverables include: platform account and initial password, location ledger (including device number, coordinates, BMS version), Gateway configuration backup, wiring diagram and point table, operation manual, and training video.O&Mprovides remote inspection reports, with monthly statistics on online rates, alarm numbers, and processing times; Firmware and the point table upgrade are issued on the platform, and personnel are not required to be on site.
## 8 Application effects
After the system goes online, O&M personnel do not need to go to the site to read the screen. They can see the SOC, cell pressure difference, and temperature of each point on their mobile phones. Low battery points are directly highlighted in yellow in the list, and inspections are changed from "running points according to plan" to "dispatching orders according to status". Taking 12 locations as an example, the daily inspection journey has been reduced from about 60 kilometers to less than 20 kilometers, and the time for confirming a single anomaly has been shortened from half a day to a few minutes.
The continuous recording of individual cell voltage and voltage difference for the battery itself transforms the subjective judgment of "capacity decay" into a traceable curve: which group of batteries experiences a sudden increase in voltage difference in which SOC range can be detected before replacement. The remote distribution of protection parameters will change the "seasonal adjustment" from door-to-door operation to batch operation, and there will be message records for each modification, with clear responsibility boundaries.
From a cost perspective, the addition of equipment to a single cabinet mainly consists of one Gateway, without changing the electrical structure inside the cabinet or affecting the operation of the existing BMS and PCS; The platform authorizes points based on their location, and subsequent additions only need to create files and configure point tables, without the need for secondary development. This structure is also applicable to other unmanned off grid power supply scenarios, such as street lamps, monitoring poles, and environmental monitoring stations.