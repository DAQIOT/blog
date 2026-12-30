<https://zhuanlan.zhihu.com/p/1913212312451516349>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/26fec47c118511ed.jpg)
Parameter Category Parameter Name Parameter Description Unit/Example Remarks Power Generation Parameters Total Power Generation Inverter Accumulated Power Generation kWh (kWh) Historical Accumulated Data Daily Power Generation Daily Accumulated Power Generation kWh Resettable Monthly Power Generation Monthly Accumulated Power Generation kWh a Annual Power Generation Annual Accumulated Power Generation kWh a Real-time Power Generation Current Instantaneous Power Generation kW or MW Dynamic Change Value Input Side Electrical Parameters DC Voltage PV DC Voltage V (volts) Input Multiple inputs Channel monitoring DC Current PV DC Current A (amperes) a Input DC Power (DC Power) Input side DC total power kW Voltage x Current MPPT Voltage/Current/Power [Maximum power point tracking](https://zhida.zhihu.com/search?content_id=258521548&content_type=Article&match_order=1&q=%E6%9C%80%E5%A4%A7%E5%8A%9F%E7%8E%87%E7%82%B9%E8%B7%9F%E8%B8%AA&zhida_source=entity)Voltage, current, and power in MPPT state V/A/kW Multi channel MPPT can independently monitor output side electrical parameters AC Voltage Inverter output AC voltage (single-phase/three-phase) V (volt) Supports phase monitoring (L1/L2/L3) AC Current Inverter output AC current A (ampere) a AC Power Inverter output Real-time AC power kW or MW Active power Main frequency The frequency of AC power output Hz (hertz) is usually 50/60Hz Power Factor Output power factor[apparent power](https://zhida.zhihu.com/search?content_id=258521548&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity)The ratio of 0.8 to 1.0 reflects the efficiency of power grid interaction and the conversion efficiency of performance parameters. The overall efficiency of DC to AC conversion is% (percentage) Real-time or the daily average efficiency MPPT efficiency. The maximum power point tracking efficiency is%, which reflects the optimization ability of the PV string. Equipment state parameters include the internal temperature of key components in the inverter (such as[IGBT](https://zhida.zhihu.com/search?content_id=258521548&content_type=Article&match_order=1&q=IGBT&zhida_source=entity)The temperature (℃) of the capacitor is used for over temperature warning. The temperature is monitored by the radiator temperature, radiator or cooling fan. The operating status of the inverter (standby, running, fault, shutdown, etc.) is listed as a value (such as 0- normal). The cumulative operating time of the inverter is hours (h). The maintenance cycle refers to the communication status and the communication connection status of the monitoring system or power grid. The version information text of the inverter control software is a, the environmental parameters are environmental temperature, and the temperature of the inverter installation environment may require externalSensor. The irradiance of the area where the PV board is located is W/m ², which indirectly reflects the power generation potential, humidity, and environmental humidity (affecting heat dissipation and insulation).% RH a Fault and protection parameter fault code: The specific fault type (such as overvoltage, overcurrent, etc.) when the inverter reports an error. Code (such as F01) corresponds to the specific fault description. Protection trigger record: Historical protection events (such as overheating protection, abnormal disconnection of the power grid, etc.) timestamp+event type a [Island effect](https://zhida.zhihu.com/search?content_id=258521548&content_type=Article&match_order=1&q=%E5%AD%A4%E5%B2%9B%E6%95%88%E5%BA%94&zhida_source=entity)Has status detection occurred[Island operation](https://zhida.zhihu.com/search?content_id=258521548&content_type=Article&match_order=1&q=%E5%AD%A4%E5%B2%9B%E8%BF%90%E8%A1%8C&zhida_source=entity)(Disconnected from the power grid but continuously powered) Yes/No Safety protection function Grid interaction parameters Grid voltage at the grid connection point Grid voltage V Monitoring Grid stability Grid frequency at the grid connection point Grid frequency Hz a Feed in grid electricity Total electricity transmitted to the grid kWh Bidirectional metering function
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | parameter category | parameter name | Parameter Description | Unit/Example | Remark |
| 1 | Power generation parameters | Total power generation | Accumulated total power generation of inverters | KWh (kilowatt hour) | Historical cumulative data |
| 2 | Daily power generation | Accumulated daily power generation | kWh | reconfigurable |
| 3 | Monthly electricity generation | Accumulated monthly power generation | kWh |  |
| 4 | Annual power generation | Accumulated power generation in that year | kWh |  |
| 5 | Real-time Power generation | Current instantaneous power generation | KW or MW | Dynamic change value |
| 6 | Input side electrical parameters | DC Voltage | PV string input DC voltage | V (volts) | Multiple inputs can be monitored in separate channels |
| 7 | Direct current (DC current) | PV string input DC current | A (Ampere) |  |
| 8 | DC Power | Total DC power on the input side | kW | Voltage x Current |
| 9 | MPPT voltage/current/power | Voltage, current, and power in maximum power point tracking (MPPT) state | V/A/kW | Multi channel MPPT can be independently monitored |
| 10 | Output side electrical parameters | AC Voltage | AC voltage output by inverter (single-phase/three-phase) | V (volts) | Support phase monitoring (L1/L2/L3) |
| 11 | AC Current | AC current output by inverter | A (Ampere) |  |
| 12 | AC Power | Real-time AC power output by inverter | KW or MW | Main active power |
| 13 | Frequency | Frequency of output AC power | Hz (Hertz) | Usually 50/60Hz |
| 14 | Power Factor | Output power factor (ratio of active power to apparent power) | 0.8~1.0 | Reflecting the efficiency of power grid interaction |
| 15 | Efficiency and performance parameters | conversion efficiency | Overall efficiency of DC to AC conversion | %(percentage) | Real-time or daily average efficiency |
| 16 | MPPT efficiency | Maximum power point tracking efficiency | % | Reflecting the optimization capability of PV string |
| 17 | Equipment status parameters | Internal temperature of inverter | Temperature of key components such as IGBT and capacitors | ℃ | Basis for over temperature warning |
| 18 | Temperature of radiator | Monitoring temperature of radiator or cooling fan | ℃ |  |
| 19 | Operating status | Inverter working status (standby, running, fault, shutdown, etc.) | Enumeration values (e.g. 0-normal) |  |
| 20 | Accumulated running time | Total working time of inverter | Hour (h) | Maintenance cycle reference |
| 21 | Communication status | Communication connection status with monitoring system or power grid | Normal/Interrupted |  |
| 22 | Firmware version | Version information of inverter control software | Text |  |
| 23 | environmental parameters | Ambient temperature | Temperature of inverter installation environment | ℃ | External Sensor may be required |
| 24 | illuminance | The irradiance in the area where thePVboard is located | W/m² | Indirectly reflecting the potential for power generation |
| 25 | Humidity | Environmental humidity (affecting heat dissipation and insulation) | %RH |  |
| 26 | Fault and protection parameters | Fault code | Specific fault types when the inverter reports an error (such as overvoltage, overcurrent, etc.) | Code (e.g. F01) | Corresponding specific fault description |
| 27 | Protect trigger records | Historical protection events (such as over temperature protection, abnormal disconnection of the power grid, etc.) | Timestamp+Event Type |  |
| 28 | Island effect state | Detect whether islanding operation has occurred (disconnected from the power grid but with continuous power supply) | Yes/No | Security protection function |
| 29 | Grid interaction parameters | grid voltage | Grid voltage at the grid connection point | V | Monitoring the stability of the power grid |
| 30 | grid frequency | Grid frequency at the grid connection point | Hz |  |
| 31 | Feed in electricity to the grid | The total amount of electricity transmitted to the power grid | kWh | Bidirectional metering function |
| Note:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) 1. This table is applicable to the universal PV inverter, and specific parameters may vary depending on the brand and model. 2. Communication method: Parameters can be transmitted to the monitoring platform through RS485, Wi Fi, 4G, or Ethernet. 3. Scalability: Some parameters (such as light intensity and wind speed) need to rely on external Sensor or meteorological station data. 4. Safety parameters: Insulation monitoring parameters such as insulation resistance and leakage current may be included in high-end inverters. |
Shanghai DAQ-IoTwebsite  
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | parameter category | parameter name | Parameter Description | Unit/Example | Remark |
| 1 | Power generation parameters | Total power generation | Accumulated total power generation of inverters | KWh (kilowatt hour) | Historical cumulative data |
| 2 | Daily power generation | Accumulated daily power generation | kWh | reconfigurable |
| 3 | Monthly electricity generation | Accumulated monthly power generation | kWh |  |
| 4 | Annual power generation | Accumulated power generation in that year | kWh |  |
| 5 | Real-time Power generation | Current instantaneous power generation | KW or MW | Dynamic change value |
| 6 | Input side electrical parameters | DC Voltage | PV string input DC voltage | V (volts) | Multiple inputs can be monitored in separate channels |
| 7 | Direct current (DC current) | PV string input DC current | A (Ampere) |  |
| 8 | DC Power | Total DC power on the input side | kW | Voltage x Current |
| 9 | MPPT voltage/current/power | Voltage, current, and power in maximum power point tracking (MPPT) state | V/A/kW | Multi channel MPPT can be independently monitored |
| 10 | Output side electrical parameters | AC Voltage | AC voltage output by inverter (single-phase/three-phase) | V (volts) | Support phase monitoring (L1/L2/L3) |
| 11 | AC Current | AC current output by inverter | A (Ampere) |  |
| 12 | AC Power | Real-time AC power output by inverter | KW or MW | Main active power |
| 13 | Frequency | Frequency of output AC power | Hz (Hertz) | Usually 50/60Hz |
| 14 | Power Factor | Output power factor (ratio of active power to apparent power) | 0.8~1.0 | Reflecting the efficiency of power grid interaction |
| 15 | Efficiency and performance parameters | conversion efficiency | Overall efficiency of DC to AC conversion | %(percentage) | Real-time or daily average efficiency |
| 16 | MPPT efficiency | Maximum power point tracking efficiency | % | Reflecting the optimization capability of PV string |
| 17 | Equipment status parameters | Internal temperature of inverter | Temperature of key components such as IGBT and capacitors | ℃ | Basis for over temperature warning |
| 18 | Temperature of radiator | Monitoring temperature of radiator or cooling fan | ℃ |  |
| 19 | Operating status | Inverter working status (standby, running, fault, shutdown, etc.) | Enumeration values (e.g. 0-normal) |  |
| 20 | Accumulated running time | Total working time of inverter | Hour (h) | Maintenance cycle reference |
| 21 | Communication status | Communication connection status with monitoring system or power grid | Normal/Interrupted |  |
| 22 | Firmware version | Version information of inverter control software | Text |  |
| 23 | environmental parameters | Ambient temperature | Temperature of inverter installation environment | ℃ | External Sensor may be required |
| 24 | illuminance | The irradiance in the area where thePVboard is located | W/m² | Indirectly reflecting the potential for power generation |
| 25 | Humidity | Environmental humidity (affecting heat dissipation and insulation) | %RH |  |
| 26 | Fault and protection parameters | Fault code | Specific fault types when the inverter reports an error (such as overvoltage, overcurrent, etc.) | Code (e.g. F01) | Corresponding specific fault description |
| 27 | Protect trigger records | Historical protection events (such as over temperature protection, abnormal disconnection of the power grid, etc.) | Timestamp+Event Type |  |
| 28 | Island effect state | Detect whether islanding operation has occurred (disconnected from the power grid but with continuous power supply) | Yes/No | Security protection function |
| 29 | Grid interaction parameters | grid voltage | Grid voltage at the grid connection point | V | Monitoring the stability of the power grid |
| 30 | grid frequency | Grid frequency at the grid connection point | Hz |  |
| 31 | Feed in electricity to the grid | The total amount of electricity transmitted to the power grid | kWh | Bidirectional metering function |
| Note:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) 1. This table is applicable to the universal PV inverter, and specific parameters may vary depending on the brand and model. 2. Communication method: Parameters can be transmitted to the monitoring platform through RS485, Wi Fi, 4G, or Ethernet. 3. Scalability: Some parameters (such as light intensity and wind speed) need to rely on external Sensor or meteorological station data. 4. Safety parameters: Insulation monitoring parameters such as insulation resistance and leakage current may be included in high-end inverters. |
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | parameter category | parameter name | Parameter Description | Unit/Example | Remark |
| 1 | Power generation parameters | Total power generation | Accumulated total power generation of inverters | KWh (kilowatt hour) | Historical cumulative data |
| 2 | Daily power generation | Accumulated daily power generation | kWh | reconfigurable |
| 3 | Monthly electricity generation | Accumulated monthly power generation | kWh |  |
| 4 | Annual power generation | Accumulated power generation in that year | kWh |  |
| 5 | Real-time Power generation | Current instantaneous power generation | KW or MW | Dynamic change value |
| 6 | Input side electrical parameters | DC Voltage | PV string input DC voltage | V (volts) | Multiple inputs can be monitored in separate channels |
| 7 | Direct current (DC current) | PV string input DC current | A (Ampere) |  |
| 8 | DC Power | Total DC power on the input side | kW | Voltage x Current |
| 9 | MPPT voltage/current/power | Voltage, current, and power in maximum power point tracking (MPPT) state | V/A/kW | Multi channel MPPT can be independently monitored |
| 10 | Output side electrical parameters | AC Voltage | AC voltage output by inverter (single-phase/three-phase) | V (volts) | Support phase monitoring (L1/L2/L3) |
| 11 | AC Current | AC current output by inverter | A (Ampere) |  |
| 12 | AC Power | Real-time AC power output by inverter | KW or MW | Main active power |
| 13 | Frequency | Frequency of output AC power | Hz (Hertz) | Usually 50/60Hz |
| 14 | Power Factor | Output power factor (ratio of active power to apparent power) | 0.8~1.0 | Reflecting the efficiency of power grid interaction |
| 15 | Efficiency and performance parameters | conversion efficiency | Overall efficiency of DC to AC conversion | %(percentage) | Real-time or daily average efficiency |
| 16 | MPPT efficiency | Maximum power point tracking efficiency | % | Reflecting the optimization capability of PV string |
| 17 | Equipment status parameters | Internal temperature of inverter | Temperature of key components such as IGBT and capacitors | ℃ | Basis for over temperature warning |
| 18 | Temperature of radiator | Monitoring temperature of radiator or cooling fan | ℃ |  |
| 19 | Operating status | Inverter working status (standby, running, fault, shutdown, etc.) | Enumeration values (e.g. 0-normal) |  |
| 20 | Accumulated running time | Total working time of inverter | Hour (h) | Maintenance cycle reference |
| 21 | Communication status | Communication connection status with monitoring system or power grid | Normal/Interrupted |  |
| 22 | Firmware version | Version information of inverter control software | Text |  |
| 23 | environmental parameters | Ambient temperature | Temperature of inverter installation environment | ℃ | External Sensor may be required |
| 24 | illuminance | The irradiance in the area where thePVboard is located | W/m² | Indirectly reflecting the potential for power generation |
| 25 | Humidity | Environmental humidity (affecting heat dissipation and insulation) | %RH |  |
| 26 | Fault and protection parameters | Fault code | Specific fault types when the inverter reports an error (such as overvoltage, overcurrent, etc.) | Code (e.g. F01) | Corresponding specific fault description |
| 27 | Protect trigger records | Historical protection events (such as over temperature protection, abnormal disconnection of the power grid, etc.) | Timestamp+Event Type |  |
| 28 | Island effect state | Detect whether islanding operation has occurred (disconnected from the power grid but with continuous power supply) | Yes/No | Security protection function |
| 29 | Grid interaction parameters | grid voltage | Grid voltage at the grid connection point | V | Monitoring the stability of the power grid |
| 30 | grid frequency | Grid frequency at the grid connection point | Hz |  |
| 31 | Feed in electricity to the grid | The total amount of electricity transmitted to the power grid | kWh | Bidirectional metering function |
| Note:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) 1. This table is applicable to the universal PV inverter, and specific parameters may vary depending on the brand and model. 2. Communication method: Parameters can be transmitted to the monitoring platform through RS485, Wi Fi, 4G, or Ethernet. 3. Scalability: Some parameters (such as light intensity and wind speed) need to rely on external Sensor or meteorological station data. 4. Safety parameters: Insulation monitoring parameters such as insulation resistance and leakage current may be included in high-end inverters. |
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | parameter category | parameter name | Parameter Description | Unit/Example | Remark |
| 1 | Power generation parameters | Total power generation | Accumulated total power generation of inverters | KWh (kilowatt hour) | Historical cumulative data |
| 2 | Daily power generation | Accumulated daily power generation | kWh | reconfigurable |
| 3 | Monthly electricity generation | Accumulated monthly power generation | kWh |  |
| 4 | Annual power generation | Accumulated power generation in that year | kWh |  |
| 5 | Real-time Power generation | Current instantaneous power generation | KW or MW | Dynamic change value |
| 6 | Input side electrical parameters | DC Voltage | PV string input DC voltage | V (volts) | Multiple inputs can be monitored in separate channels |
| 7 | Direct current (DC current) | PV string input DC current | A (Ampere) |  |
| 8 | DC Power | Total DC power on the input side | kW | Voltage x Current |
| 9 | MPPT voltage/current/power | Voltage, current, and power in maximum power point tracking (MPPT) state | V/A/kW | Multi channel MPPT can be independently monitored |
| 10 | Output side electrical parameters | AC Voltage | AC voltage output by inverter (single-phase/three-phase) | V (volts) | Support phase monitoring (L1/L2/L3) |
| 11 | AC Current | AC current output by inverter | A (Ampere) |  |
| 12 | AC Power | Real-time AC power output by inverter | KW or MW | Main active power |
| 13 | Frequency | Frequency of output AC power | Hz (Hertz) | Usually 50/60Hz |
| 14 | Power Factor | Output power factor (ratio of active power to apparent power) | 0.8~1.0 | Reflecting the efficiency of power grid interaction |
| 15 | Efficiency and performance parameters | conversion efficiency | Overall efficiency of DC to AC conversion | %(percentage) | Real-time or daily average efficiency |
| 16 | MPPT efficiency | Maximum power point tracking efficiency | % | Reflecting the optimization capability of PV string |
| 17 | Equipment status parameters | Internal temperature of inverter | Temperature of key components such as IGBT and capacitors | ℃ | Basis for over temperature warning |
| 18 | Temperature of radiator | Monitoring temperature of radiator or cooling fan | ℃ |  |
| 19 | Operating status | Inverter working status (standby, running, fault, shutdown, etc.) | Enumeration values (e.g. 0-normal) |  |
| 20 | Accumulated running time | Total working time of inverter | Hour (h) | Maintenance cycle reference |
| 21 | Communication status | Communication connection status with monitoring system or power grid | Normal/Interrupted |  |
| 22 | Firmware version | Version information of inverter control software | Text |  |
| 23 | environmental parameters | Ambient temperature | Temperature of inverter installation environment | ℃ | External Sensor may be required |
| 24 | illuminance | The irradiance in the area where thePVboard is located | W/m² | Indirectly reflecting the potential for power generation |
| 25 | Humidity | Environmental humidity (affecting heat dissipation and insulation) | %RH |  |
| 26 | Fault and protection parameters | Fault code | Specific fault types when the inverter reports an error (such as overvoltage, overcurrent, etc.) | Code (e.g. F01) | Corresponding specific fault description |
| 27 | Protect trigger records | Historical protection events (such as over temperature protection, abnormal disconnection of the power grid, etc.) | Timestamp+Event Type |  |
| 28 | Island effect state | Detect whether islanding operation has occurred (disconnected from the power grid but with continuous power supply) | Yes/No | Security protection function |
| 29 | Grid interaction parameters | grid voltage | Grid voltage at the grid connection point | V | Monitoring the stability of the power grid |
| 30 | grid frequency | Grid frequency at the grid connection point | Hz |  |
| 31 | Feed in electricity to the grid | The total amount of electricity transmitted to the power grid | kWh | Bidirectional metering function |
| Note:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) 1. This table is applicable to the universal PV inverter, and specific parameters may vary depending on the brand and model. 2. Communication method: Parameters can be transmitted to the monitoring platform through RS485, Wi Fi, 4G, or Ethernet. 3. Scalability: Some parameters (such as light intensity and wind speed) need to rely on external Sensor or meteorological station data. 4. Safety parameters: Insulation monitoring parameters such as insulation resistance and leakage current may be included in high-end inverters. |
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | parameter category | parameter name | Parameter Description | Unit/Example | Remark |
| 1 | Power generation parameters | Total power generation | Accumulated total power generation of inverters | KWh (kilowatt hour) | Historical cumulative data |
| 2 | Daily power generation | Accumulated daily power generation | kWh | reconfigurable |
| 3 | Monthly electricity generation | Accumulated monthly power generation | kWh |  |
| 4 | Annual power generation | Accumulated power generation in that year | kWh |  |
| 5 | Real-time Power generation | Current instantaneous power generation | KW or MW | Dynamic change value |
| 6 | Input side electrical parameters | DC Voltage | PV string input DC voltage | V (volts) | Multiple inputs can be monitored in separate channels |
| 7 | Direct current (DC current) | PV string input DC current | A (Ampere) |  |
| 8 | DC Power | Total DC power on the input side | kW | Voltage x Current |
| 9 | MPPT voltage/current/power | Voltage, current, and power in maximum power point tracking (MPPT) state | V/A/kW | Multi channel MPPT can be independently monitored |
| 10 | Output side electrical parameters | AC Voltage | AC voltage output by inverter (single-phase/three-phase) | V (volts) | Support phase monitoring (L1/L2/L3) |
| 11 | AC Current | AC current output by inverter | A (Ampere) |  |
| 12 | AC Power | Real-time AC power output by inverter | KW or MW | Main active power |
| 13 | Frequency | Frequency of output AC power | Hz (Hertz) | Usually 50/60Hz |
| 14 | Power Factor | Output power factor (ratio of active power to apparent power) | 0.8~1.0 | Reflecting the efficiency of power grid interaction |
| 15 | Efficiency and performance parameters | conversion efficiency | Overall efficiency of DC to AC conversion | %(percentage) | Real-time or daily average efficiency |
| 16 | MPPT efficiency | Maximum power point tracking efficiency | % | Reflecting the optimization capability of PV string |
| 17 | Equipment status parameters | Internal temperature of inverter | Temperature of key components such as IGBT and capacitors | ℃ | Basis for over temperature warning |
| 18 | Temperature of radiator | Monitoring temperature of radiator or cooling fan | ℃ |  |
| 19 | Operating status | Inverter working status (standby, running, fault, shutdown, etc.) | Enumeration values (e.g. 0-normal) |  |
| 20 | Accumulated running time | Total working time of inverter | Hour (h) | Maintenance cycle reference |
| 21 | Communication status | Communication connection status with monitoring system or power grid | Normal/Interrupted |  |
| 22 | Firmware version | Version information of inverter control software | Text |  |
| 23 | environmental parameters | Ambient temperature | Temperature of inverter installation environment | ℃ | External Sensor may be required |
| 24 | illuminance | The irradiance in the area where thePVboard is located | W/m² | Indirectly reflecting the potential for power generation |
| 25 | Humidity | Environmental humidity (affecting heat dissipation and insulation) | %RH |  |
| 26 | Fault and protection parameters | Fault code | Specific fault types when the inverter reports an error (such as overvoltage, overcurrent, etc.) | Code (e.g. F01) | Corresponding specific fault description |
| 27 | Protect trigger records | Historical protection events (such as over temperature protection, abnormal disconnection of the power grid, etc.) | Timestamp+Event Type |  |
| 28 | Island effect state | Detect whether islanding operation has occurred (disconnected from the power grid but with continuous power supply) | Yes/No | Security protection function |
| 29 | Grid interaction parameters | grid voltage | Grid voltage at the grid connection point | V | Monitoring the stability of the power grid |
| 30 | grid frequency | Grid frequency at the grid connection point | Hz |  |
| 31 | Feed in electricity to the grid | The total amount of electricity transmitted to the power grid | kWh | Bidirectional metering function |
| Note:[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) 1. This table is applicable to the universal PV inverter, and specific parameters may vary depending on the brand and model. 2. Communication method: Parameters can be transmitted to the monitoring platform through RS485, Wi Fi, 4G, or Ethernet. 3. Scalability: Some parameters (such as light intensity and wind speed) need to rely on external Sensor or meteorological station data. 4. Safety parameters: Insulation monitoring parameters such as insulation resistance and leakage current may be included in high-end inverters. |