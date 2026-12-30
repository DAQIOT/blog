<https://zhuanlan.zhihu.com/p/660335582>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e4/e4205d4c03a2a3fa.jpg)
（1） System Overview
The intelligent control system for building IoT mainly includes the following parts: power management, campus greening sprinkler, water supply and drainage system, and public lighting system.
2. Considering that the air conditioning system is the main energy consuming component of the entire building's self-control system, it is recommended that the school incorporate the air conditioning systems of the main air conditioning usage areas, such as the comprehensive building and college building, into the building's intelligent control and automatic management control system, and automatically monitor some book rooms and laboratories that require high indoor temperature and pressure, in order to provide an efficient, energy-saving, comfortable, high control accuracy, warm and safe environment for all teachers and students in the school. The building area involved in this system is relatively large, so Ethernet transmission is used between the management center and each DDC controller. The network configuration of the system follows the basic principles of decentralized control, centralized monitoring, resource and information sharing, and is an industrial standard[Distributed Control System](https://zhida.zhihu.com/search?content_id=234869329&content_type=Article&match_order=1&q=%E9%9B%86%E6%95%A3%E5%9E%8B%E6%8E%A7%E5%88%B6%E7%B3%BB%E7%BB%9F&zhida_source=entity)。
（2） Requirement analysis
1. Power management section
(1) Monitoring content
① Switch control of power (elevator, lighting) circuits.
② The switch status and manual/automatic status of the power circuit.
(2) Design requirements
This section mainly considers the centralized management of public lighting and public equipment, which can be controlled by software in different time periods or linked through software. The linkage in this section mainly considers the lighting part. By setting the illuminance Sensor, it is possible to schedule according to holidays and workdays, and automatically control the on/off of indoor lighting and outdoor floodlighting power by referencing the outdoor illuminance.
2. Green sprinkler system
(1) Monitoring content
① Control the opening and closing of valves on the green sprinkler water supply pipe.
② The on/off status and manual/automatic status of the valve.
(2) Design requirements
By using software to control in different time periods, it is possible to schedule different seasons of the year and automatically control the opening and closing of the indoor sprinkler valve based on the outdoor light intensity.
3. Water supply and drainage system
(1) Monitoring content:
① Monitor the ultra-high water level, high water level, and ultra-low water level of the water tank.
② Operating status, fault status, switching status, start stop control.
③ Monitor the high and low water levels of the collection pit.
(2) Design requirements
Monitor the ultra-high and ultra-low water level status of the domestic water tank, and simultaneously issue ultra-high and ultra-low liquid level alarms. When the water tank alarms at a low level, start the water replenishment pump to replenish water; When the ultra-high liquid level alarm of the monitoring collection pit is triggered, turn on the drainage pump and carry out drainage at the same time.
4. Air conditioning system (air conditioning unit, air conditioning hot and cold water system)
(1) Monitoring content of air conditioning unit
① Return air temperature/indoor temperature.
② Return air humidity/indoor humidity (considering humidity monitoring according to actual needs).
③ Preheating control: When the unit starts, the fresh air valve is closed for pre cooling/preheating.
④ Filter clogging alarm, automatic alarm when overpressure occurs.
⑤ Monitoring fan parameters includes: operating status, fault status, manual/automatic status, frequency control, and switch control.
⑥ New air valve switch control.
⑦ Supply air pressure detection.
⑧ Humidity control: PID control of humidifier electric valve based on indoor relative humidity.
⑨ Interlocking control: The fresh air valve is interlocked with the fan and water valve. When the fan is stopped, the fresh air valve and water valve are automatically closed. Before the fan is started, the air valve is automatically opened after a delay.
⑩ The central government monitors and sets the temperature of the controlled spaces of each device in the system.
⑪ The central government monitors and sets the temperature of the controlled spaces of each device in the system.
⑫ Monitoring of operating and fault status, start stop control. Monitor the manual/automatic status of the equipment.
⑬ Develop a time program to automatically control the start and stop of the fan, and accumulate the running time
⑭ Hot and cold water[Electric two-way valve](https://zhida.zhihu.com/search?content_id=234869329&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%A8%E4%BA%8C%E9%80%9A%E9%98%80&zhida_source=entity)Control: PID adjust the opening of the cold/hot valve based on the difference between the return air temperature/room temperature and the set temperature, in order to control the return air temperature or room temperature. During summer working conditions, when the return air temperature rises, adjust the water valve to open wider; When the return air temperature/room temperature decreases, adjust the opening of the water valve. During winter working conditions, when the return air temperature rises, the regulating water valve should be turned down; When the return air temperature/room temperature decreases, adjust the opening of the water valve. Keep the return air temperature/room temperature within the manufacturing set value range. The system will collect typical outdoor temperature and humidity parameters for optimal start stop control, enthalpy control, and other energy-saving controls. The parameter settings of each air conditioning unit are set by the central station and automatically controlled by DDC.
(2) Monitoring content of air conditioning hot and cold water:
① Slow start stop control, operating status, fault status, and manual/automatic status of the heat pump machine.
② The inlet and outlet water temperature and water flow status of the evaporator condenser.
③ The start stop control, operating status, fault status, and manual/automatic status of the circulating water pump.
④[Electric Butterfly Valve](https://zhida.zhihu.com/search?content_id=234869329&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%A8%E8%9D%B6%E9%98%80&zhida_source=entity)Switch control, status monitoring.
⑤ The pressure difference between the separator and the water collector.
⑥ Total flow rate of hot and cold water supply pipes.