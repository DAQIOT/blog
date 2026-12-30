<https://zhuanlan.zhihu.com/p/1930997141628777728>
As an industrial expert, professional provider, and data acquisition editor ofIoT, daq iot would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the data acquisition and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/26fec47c118511ed.jpg)
telemetry [teleindication](https://zhida.zhihu.com/search?content_id=260676538&content_type=Article&match_order=1&q=%E9%81%A5%E4%BF%A1&zhida_source=entity) Signal Name CN Status Remote Control Signal Name CN Command Remote Adjustment Equipment Model
Number Signal Name Unit Number Signal Name Status Number Signal Name Command Number Signal Name Unit Accuracy SmartLogger1000
1 DC input total current A 1 System lockout status 0: lockout 1: non lockout 1 Full network startup control 0: startup 1: invalid 1 Active power regulation (actual value) kW 0.1kW SmartLogger1000A
2 DC input total power kW 2 DI1 status 0: Open 1: Close 2 Full Gateway machine control 0: Shutdown 1: Invalid 2 Reactive power regulation (actual value) kVar 0.1kVar SmartLogger2000
3. Phase A current of the power grid A 3 DI2 status 0: disconnected 1: closed 3. Full network power on/off control 0: shutdown 1: startup 3. Active power regulation (percentage)% 0.1%
4 Power grid B-phase current A 4 DI3 status 0: open 1: closed 4 Reactive power regulation (power factor) 0.001
5 Power grid C-phase current A 5 DI4 status 0: open 1: closed
6 output total active power kW 6 DI5 status 0: open 1: closed
7 output total reactive power kVar 7 DI6 status 0: open 1: closed
8 power factor/8 DI7 status 0: open 1: closed
9-day power generation kWh 9 DI8 status 0: disconnected 1: closed
10 cumulative power generation kWh 10 active dispatch command abnormal 1 0: normal 1: fault
11 Inverter Efficiency% 11 Active Dispatch Instruction Exception 2 0: Normal 1: Fault
12 Total CO2 emission reduction kg 12 Active dispatch instruction abnormal 3 0: Normal 1: Fault
13 Active power regulation feedback kW 13 Active dispatch command abnormal 4 0: Normal 1: Fault
14 Reactive Power Adjustment Feedback kVar/14 Reactive Power Dispatch Instruction Exception 1 0: Normal 1: Fault<- Explanation: "When adjusting the actual value, the feedback reactive power is in kVar; Feedback power factor during power factor adjustment, without units
"
15 active power regulation upper limit kW 15 reactive power dispatch command abnormal 2 0: normal 1: fault
16 reactive power regulation upper limit kVar 16 reactive power dispatch command abnormal 3 0: normal 1: fault
17 reactive power regulation lower limit kVar 17 reactive power dispatch command abnormal 4 0: normal 1: fault
18 week power generation kWh 18 meter data feedback abnormal 0: normal 1: fault
19 month power generation kWh 19 main circuit breaker disconnected 0: normal 1: fault
20-year power generation kWh 20 cubes abnormal 0: normal 1: fault
21 day power generation duration hour 21 equipment address conflict 0: normal 1: fault
22 rated capacity kW 22 lightning arrester fault 0: normal 1: fault<- Description: "Only supported by SmartLogger2000; Custom alarms can be configured with alarm names on the interface
"
23 Matrix Inverter Status (Xinjiang)/23 Custom Alarm 1 0: Normal 1: Fault
24 Matrix Inverter Status (Ningxia)/24 Custom Alarm 2 0: Normal 1: Fault
25 Grid AB Line Voltage V 25 Custom Alarm 3 0: Normal 1: Fault
26 grid BC line voltage V 26 custom alarm 4 0: normal 1: fault
27 grid BC line voltage V 27 custom alarm 5 0: normal 1: fault
28 Matrix Inverter Status (Qinghai)/28 Custom Alarm 6 0: Normal 1: Fault
29 Custom Alarm 7 0: Normal 1: Fault
30 custom alarms 8 0: normal 1: fault
31 array inverters start 0: not started 1: started<- Explanation: When one inverter starts, the array starts, and when all inverters stop, the array stops
32 Matrix Inverter Shutdown 0: Not Shutdown 1: Shutdown
33 24V power supply fault 0: Normal 1: Fault<- Description: Only supported by SmartLogger2000
33 License Expired 0: Not Expired 1: Expired
Matrix inverter status (Xinjiang)
0: Standby mode
1: Power generation
2: Self rated power generation
3: Power rationing and reduced power generation
4: Planned shutdown
5: Power rationing and shutdown
6: Fault shutdown
7: Communication interruption
Matrix inverter status (Ningxia)
1: Run
2: Shutdown
3: Maintenance/communication interruption
4: Standby mode
Matrix inverter status (Qinghai)
1: Unrestricted operation
2: Restricted operation
3: Standby mode
4: Shutdown (malfunction or maintenance)
5: Communication disconnection
1. On the data collection website[IEC104](https://zhida.zhihu.com/search?content_id=260676538&content_type=Article&match_order=1&q=IEC104&zhida_source=entity)Configure the above parameters on the forwarding parameter configuration page. Configure the relative positions of telemetry, remote signaling, remote control, and remote adjustment for each forwarding device in the IEC104 forwarding queue separately.
Sort the internal relative positions of each device according to other table descriptions. The data of Huawei's self-developed equipment and supported devices such as electricity meters and environmental monitoring instruments are provided uniformly by this interface description; If third-party devices are connected in the form of custom devices, they will be provided by the on-site SmartLogger Custom Device Configuration Table.
2. When there is no configuration, only the data of the Logger array is forwarded by default. Remote signaling 1-50, telemetry 1-50, remote control 1-10, remote adjustment 1-10
All parameters of other devices default to 0~0
3. By default configuration, automatic allocation is based on the slave address. The default Logger is the same as above, while other devices default to 50 remote signaling, 50 telemetry, 5 remote control, and 5 remote adjustment. Devices with addresses exceeding 80 will no longer be assigned.
4. Calculation method for information point address:
Remote signaling: (0x0001-1)+(Starting address of remote signaling point -1)+Remote signaling serial number
Telemetry: (0x4001-1)+(telemetry point number start address -1)+telemetry serial number
Remote Control: (0x6001-1)+(Remote Control Point Starting Address -1)+Remote Control Serial Number
Remote adjustment: (0x6201-1)+(Remote adjustment point start address -1)+Remote adjustment serial number
5. The remote control command is divided into two steps, pre-set first and then executed.
6. By default, data collection supports data from 81 devices (including data collection itself). When the number of devices exceeds 81, the number of point numbers for all or part of the devices needs to be reduced to ensure that the total number of point numbers is ≤ 4096. When the device address exceeds 80, manual configuration is required.
7. When the number of inverter remote signaling or telemetry information points is greater than 50, if the data acquisition default configuration forwarding table needs to be used, the remote signaling default segment interval or telemetry default segment interval needs to be modified to include the number of inverter remote signaling or telemetry information points in the remote signaling or telemetry default interval.
8. When the remote signaling status is "grid connected", if the inverter is in "inspection" or "IV scanning", the response time when receiving grid dispatch will be delayed compared to the normal grid connected state. Remote telemetry, remote signaling, remote control, and remote adjustment
1. DC input total current system lockout state, full network startup control, active power regulation (actual value)
2 DC input total power DI1 status full Gateway machine control reactive power regulation (actual value)
3. Power grid A-phase current DI2 status full network power on/off control active power regulation (percentage)
4 Power grid B-phase current DI3 state standby reactive power regulation (power factor)
5. Power grid C-phase current DI4 status standby "remote signaling point: 1-70
Telemetry points: 1-70
Remote control point:[Data Acquisition Device](https://zhida.zhihu.com/search?content_id=260676538&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%99%A8&zhida_source=entity)1-10
Box Transformer Measurement and Control 11-15
The first inverter is 16-20 (and so on for the rest)
Remote adjustment points: 1-10 (only data acquisition has remote adjustment function)“
6 output total active power DI5 state standby
7 output total reactive power DI6 status standby
8 power factor DI7 state standby
9th day power generation DI8 status standby
10 cumulative active power generation, abnormal dispatch command, 1 standby
11 [Inverter efficiency](https://zhida.zhihu.com/search?content_id=260676538&content_type=Article&match_order=2&q=%E9%80%86%E5%8F%98%E5%99%A8%E6%95%88%E7%8E%87&zhida_source=entity) Active dispatch instruction exception 2 standby
12 total CO2 emission reduction active dispatch instruction abnormal 3 standby
13 Active power regulation feedback active scheduling instruction abnormality 4 Backup
14 Reactive Power Adjustment Feedback Reactive Power Dispatch Instruction Exception 1 Backup
15 active power regulation upper limit reactive power dispatch instruction abnormal 2 standby
16 Reactive power regulation upper limit Reactive power dispatch instruction abnormal 3 Power on control
17 Reactive power regulation lower limit reactive power dispatch instruction abnormality 4 Shutdown control
Abnormal startup/shutdown control of power meter data feedback for 18 weeks of electricity generation
The main circuit breaker for power generation in 2019 was disconnected for backup
20-year power generation cube abnormal reserve
21 day power generation duration equipment address conflict
22 array rated capacity lightning arrester failure
23 Matrix Inverter Status (Xinjiang) Custom Alarm 1
24 Matrix Inverter Status (Ningxia) Custom Alarm 2
25 Grid AB Line Voltage Custom Alarm 3
26 Grid BC Line Voltage Custom Alarm 4
27 Power Grid BC Line Voltage Custom Alarm 5
28 Backup Custom Alarm 6
29 Backup Custom Alarm 7
30 backup custom alarms 8
31 Backup Array Inverter Startup
32 standby array inverter shutdown
33 Backup 24V Power Supply Failure
34 Backup License Expires
35 backup
36 spare and backup
37 backup
38 backup
39 backup
40 spare and backup
41 backup
42 backup
43 backup
44 backup
45 backup
46 backup
47 backup
48 spare backup
49 backup
50 spare and backup
51 backup
52 backup
53 backup
54 backup
55 backup
56 backup
57 backup
58 backup
59 backup
60 backup
61 backup
62 backup
63 backup
64 spare backup
65 standby
66 backup
67 backup
68 backup
69 backup
70 spare and backup
71 PV1 input voltage communication fault
72 PV2 input voltage locked state
73 PV3 input voltage inverter switch status
74 PV4 input voltage string voltage high
75 PV5 input voltage DC arc fault
76 PV6 input voltage series reverse connection
77 PV7 input voltage string backflow
78 PV8 input voltage string power abnormality
79 PV9 input voltage AFCI self-test failed
80 PV10 input voltage grid phase line short circuit to PE
81 PV11 input voltage power grid failure
82 PV12 input voltage grid undervoltage
83 PV13 input voltage grid overvoltage
84 PV14 input voltage grid voltage imbalance
85 PV1 input current grid overclocking
86 PV2 input current grid underfrequency
87 PV3 input current, unstable grid frequency
88 PV4 input current output overcurrent
89 PV5 input current, output current, DC component too large
90 PV6 input current residual current abnormality
91 PV7 input current system grounding abnormality
92 PV8 input current insulation impedance low
93 PV9 input current temperature too high
94 PV10 input current device abnormal
95 PV11 input current upgrade failed
96 PV12 input current license expires
97 PV13 input current monitoring unit fault
98 PV14 input current power collector fault
Abnormal voltage energy storage of AB line in 99 power grid
100 grid BC line voltage active islanding
Passive islanding of CA line voltage in 101 power grid
102 power grid A-phase voltage instantaneous AC overvoltage
103 power grid B-phase voltage external equipment port short circuit
104 grid C-phase voltage off grid output overload
Abnormal configuration of A-phase current battery board in 105 power grid
106 power grid B-phase current standby
107 grid C-phase current grid connection
108 grid frequency is connected to the grid normally
109 active power rationing and grid connection reduction
110 reactive power self rated grid connection
111 power factor normal shutdown
112 DC input total power fault
113 internal temperature limit power shutdown
114 inverter efficiency shutdown
115 day power generation inspection
116 total power generation optimizer malfunction
117 CO2 emission reduction built-in PID working abnormally
118 inverter operating status input string high ground voltage
119 Inverter startup time, external fan abnormal
120 inverter shutdown time energy storage reverse connection
Abnormal power generation and off grid controller in December
122 year power generation string loss
123 inverter operating status standby