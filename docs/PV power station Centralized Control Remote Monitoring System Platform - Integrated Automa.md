<https://zhuanlan.zhihu.com/p/1934211259496108092>
Constructing an unmanned Remote Monitoring system, which will[PV power station](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E7%94%B5%E7%AB%99&zhida_source=entity)All information is uploaded via fiber optic to the output IoT Smart Energy Co., Ltd[Centralized Control Center](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E9%9B%86%E6%8E%A7%E4%B8%AD%E5%BF%83&zhida_source=entity)Each site must be equipped with sufficientData Acquisitiondevices, and the data provided to the remote control system includes but is not limited to:[Integrated Automation System](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E7%BB%BC%E8%87%AA%E7%B3%BB%E7%BB%9F&zhida_source=entity)Inverter[box-type substation measurement and control](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E7%AE%B1%E5%8F%98%E6%B5%8B%E6%8E%A7&zhida_source=entity)Collect equipment information such as electric energy meters to achieve data aggregation. Collection device support[ModbusRTU/TCP](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=ModbusRTU%2FTCP&zhida_source=entity)、CDT、[IEC101/102/103/104](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=IEC101%2F102%2F103%2F104&zhida_source=entity)、 DLT645 and other communication Protocol, as well as providing RS485, Ethernet and other related communication interfaces. The station Data Acquisition forwarding device should be configured separately[Communication management device](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E9%80%9A%E8%AE%AF%E7%AE%A1%E7%90%86%E6%9C%BA%E8%A3%85%E7%BD%AE&zhida_source=entity)， TheData Acquisitionforwarding device provides wireless communication such as 4G/5G and WIFI, as well as Ethernet and RS485 interfaces, which can provide data interfaces for remote control systems and support Modbus TCP[IEC104](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=IEC104&zhida_source=entity)Wait for Protocol or call the Real-time historical database API interface to interface with the remote centralized control side collection device or database, to achieve data upload or writing to the Real-time historical database. Equipped with remote start stop control for inverters, supporting[active power](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E6%9C%89%E5%8A%9F%E5%8A%9F%E7%8E%87&zhida_source=entity)Remote adjustment of reactive power.
All communication network equipment involved shall be selected from domestic devices, and the operating system must be selected from domestic operating systems such as UNIX, and the system shall be implemented[Vulnerability patch](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E6%BC%8F%E6%B4%9E%E8%A1%A5%E4%B8%81&zhida_source=entity)And reinforce the system and provide a reinforcement report. Configure electromagnetic protection cabinets and construct redundant communication channels.[Power monitoring system](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)Safety protection work should be implemented by the state[Information security level protection](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E4%BF%A1%E6%81%AF%E5%AE%89%E5%85%A8%E7%AD%89%E7%BA%A7%E4%BF%9D%E6%8A%A4&zhida_source=entity)According to the relevant requirements of national information security level protection, the system adheres to "security zoning, network dedicated, horizontal isolation[Vertical authentication](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E7%BA%B5%E5%90%91%E8%AE%A4%E8%AF%81&zhida_source=entity)”The principle is to ensure the safety of the power monitoring system and pass the evaluation of relevant qualified units. power grid dispatching[Data Network](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E7%BD%91&zhida_source=entity)The comprehensive management network and communication system equipment, as well as installation and deployment, must be carried out in accordance with the relevant requirements of the local power grid.
AGC、AVC、 Some configuration requirements for data network communication equipment shall be approved by the power grid company for system access (plan)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/26fec47c118511ed.jpg)
PV Platform demo account:[http://energy.daq-iot.com/peaks/charts](https://link.zhihu.com/?target=http%3A//energy.daq-iot.com/peaks/charts) Account: shucai
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/10/10ffdc05171ba1ab.jpg)
Remote telemetry, remote signaling, remote control, and remote adjustment
Power on time system lockout status, full network power on control, active power regulation (actual value)
Shutdown time inverter on/off status full Gateway machine control reactive power regulation (actual value)
PV input voltage DI status full network power on/off control active power regulation (percentage)
PV input current active scheduling command abnormal PV shutdown reactive power regulation (power factor)
Abnormal DC input power reactive power dispatch command PV startup
Voltage and power regulation mode of power grid AB line
Active voltage regulation status of power grid BC line
Voltage and reactive power regulation status of power grid CA line
Active power control method for phase A voltage in the power grid
Identification of phase B voltage fault in the power grid
Abnormal identification of phase C voltage in the power grid
Abnormal cube of phase A current in the power grid
Address conflict of phase B current equipment in the power grid
Phase C current of the power grid [surge arrester](https://zhida.zhihu.com/search?content_id=261053650&content_type=Article&match_order=1&q=%E9%98%B2%E9%9B%B7%E5%99%A8&zhida_source=entity)fault
Active power supply failure
Reactive power communication failure
Power factor license expires
Rated power main circuit breaker disconnected
Number of power grid frequency alarms
Inverter efficiency with high string voltage
Internal temperature DC arc fault
Accumulated power generation in reverse series connection
DC input total power group backflow
The current power generation statistics time string shows abnormal power
Current hourly power generation AFCI self-test failed
Short circuit of power grid phase line to PE for daily electricity generation
The power generation for the week was affected by a power outage in the grid
Undervoltage of power generation in the current month's power grid
Overvoltage of the power generation grid in the past
The previous day's electricity statistics showed that the grid voltage was unbalanced
The previous day's power generation exceeded the frequency limit of the power grid
The previous week's electricity statistics showed that the power grid was under frequency
The power generation in the previous week resulted in unstable grid frequency
The previous month's electricity statistics time output overcurrent
The DC component of the output current of the previous month's generated electricity was too large
Abnormal residual current in the previous year's electricity statistics time
Abnormal grounding of the power generation system in the previous year
Low insulation impedance for carbon dioxide emission reduction
The total voltage temperature of the busbar is too high
The maximum value of PV voltage is abnormal for the equipment
Upgrade of minimum PV voltage failed
PV negative to ground voltage average monitoring unit fault
PV ground voltage maximum value power collector fault
PV negative to ground voltage minimum value active islanding
Passive islanding with maximum active power regulation
Minimum instantaneous AC overvoltage for active power regulation
Maximum reactive power regulation, external device port short circuit
Reactive power regulation minimum value off grid output overload
Abnormal configuration of insulation impedance value battery board
Device SN standby
grid connection
Normal grid connection
Power rationing and grid connection reduction
Self rated grid connection
Normal shutdown
Power restriction shutdown
Inspection
Optimizer malfunction
The built-in PID is working abnormally
Input string to ground voltage high
Abnormal external fan
Off grid controller abnormality
String loss