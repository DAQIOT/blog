<https://zhuanlan.zhihu.com/p/2037956158347027241>
1. Dry coating [Dry coating machine](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=%E5%B9%B2%E6%B6%82%E6%9C%BA&zhida_source=entity) D04 1 PLC Yaskawa None 1. Equipment operation status and meter counter "1. Install Data Acquisition terminal, using instrument data
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, we will use the method of increasing the meter count Sensor to obtain the equipment operating status and station crossing meters, and indirectly obtain the unit processing efficiency through edge computing." 1. Equipment operating status (startup, running, pause)
![图片](https://picx.zhimg.com/v2-17cab0a9091688fbe75a5b76fd74e8fd_1440w.jpg)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Drying oven temperature
2. Fit wheel pressure
3. Coating wheel pressure
4. Heating wheel temperature
5. Adhesive viscosity
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/37/37fa5a9fff207d76.jpg)
6. Tension "1. Drying oven temperature (mechanical instrument)
2. Fit wheel pressure (mechanical instrument)
3. Coating wheel pressure (mechanical instrument)
4. Heating wheel temperature (mechanical instrument)
5. Adhesive viscosity (manually tested)
6. Tension (mechanical instrument) "" 1. The mechanical instrument cannot collect data without an interface
2. Manual testing projects cannot be automatically collected“
2. Apply glue [glue applicator](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=%E6%B6%82%E8%83%B6%E6%9C%BA&zhida_source=entity) E04 1 PLC Mitsubishi PLC (MITSUBISHI) Q04 None 1. Equipment operation status with meter counter "1. Install Data Acquisition terminal, using instrument data
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, we will use the method of increasing the meter count Sensor to obtain the equipment operating status and station crossing meters, and indirectly obtain the unit processing efficiency through edge computing." 1. Equipment operating status (startup, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Resin temperature
2. Heating section temperature
3. Mold head temperature
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bd/bd078b168266057d.jpg)
4. Pressure (AC wheel, pressure wheel, winding)
5. Tension
6. Corona
7. Oven temperature "1. Resin temperature (computer)
2. Heating section temperature (computer)
3. Mold head temperature (computer)
4. Pressure (AC wheel, pressure wheel, winding) (computer)
5. Tension (computer)
6. Corona (computer)
7. Oven temperature (computer) "" 1. The industrial computer has a network port
2. Party A is required to provide equipment collection Protocol or interface, under which expected parameters can be collected“
3 Glue coating machine E02 1 None None None 1. Equipment operating status with meter counter "1. Install Data Acquisition terminal, using instrument data
2. It is necessary to prepare the factory network and IP allocation in advance. "The device controller itself does not have an interface, the supplier cannot support it, and the register points cannot be obtained. After customer confirmation, the method of increasing the meter count Sensor will be used to obtain the device operating status and station crossing meters, and the unit processing efficiency can be indirectly obtained through edge computing." 1. Equipment operating status (startup, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Resin temperature
2. Heating section temperature
3. Mold head temperature
4. Pressure (AC wheel, pressure wheel, winding)
5. Tension
6. Corona
7. Oven temperature "1. Resin temperature (computer)
2. Heating section temperature (computer)
3. Mold head temperature (computer)
4. Pressure (AC wheel, pressure wheel, winding) (computer)
5. Tension (computer)
6. Corona (computer)
7. Oven temperature (computer) "" 1. Industrial control computer, equipment too old without network port, unable to collect expected parameters
"
4 Printing [Printing machine](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=%E9%87%8C%E5%8D%B0%E6%9C%BA&zhida_source=entity) P07 1 PLC Mitsubishi PLC Q03 RJ45 (Ethernet) Hub 3. Contact the manufacturer for equipment operation status and process parameters. If there is no response within a week, install a meter counter. 1. Install a Ethernet PLC Data Acquisition terminal, and the customer provides the equipment IP address and acquisition point (register address), as well as PLC IP address, port number, and other information
2. It is necessary to prepare the internal network and IP allocation in advance. The PLC has interfaces and requires suppliers or Party A to enter the PLC to configure communication ports. Some register points can be obtained without the need for suppliers; However, during the implementation process, Party A is concerned that entering the PLC for configuration may affect the normal operation of the equipment (according to our implementation experience, it does not affect it). Therefore, after confirmation from the customer, we have adopted the method of increasing the meter count Sensor to obtain the equipment operation status and the number of passing meters, and indirectly obtain the unit processing efficiency through edge computing
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Feed tension
3. Discharge tension
4. Oven temperature
5. Ink ratio
6. Ink viscosity
7. Proportion of hardener "1. Discharge tension (mechanical instrument)
2. Feed tension (mechanical instrument)
3. Discharge tension (mechanical instrument)
4. Oven temperature (mechanical instrument)
5. Ink ratio (manual testing)
6. Ink viscosity (manually tested)
7.[hardener](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=2&q=%E7%A1%AC%E5%8C%96%E5%89%82&zhida_source=entity)Proportion (manual testing) "1. Mechanical instruments cannot collect data without interfaces
2. Manual testing projects cannot be automatically collected“
5. Printing machine P08 1 PLC Mitsubishi PLC Q03 RJ45 (Ethernet port) idle 3. Contact the manufacturer for equipment operation status and process parameters. If there is no response within a week, install a meter counter "1. Install a Ethernet port type PLC Data Acquisition terminal. The customer provides the equipment IP address, port number, and collection point (register address, etc.)
2. It is necessary to prepare the internal network and IP allocation in advance. The PLC has interfaces and requires suppliers or Party A to enter the PLC to configure communication ports. Some register points can be obtained without the need for suppliers; However, during the implementation process, Party A is concerned that entering the PLC for configuration may affect the normal operation of the equipment (according to our implementation experience, it does not affect it). Therefore, after confirmation from the customer, we have adopted the method of increasing the meter count Sensor to obtain the equipment operation status and the number of passing meters, and indirectly obtain the unit processing efficiency through edge computing
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Feed tension
3. Discharge tension
4. Oven temperature
5. Ink ratio
6. Ink viscosity
7. Proportion of hardener "1. Discharge tension (mechanical instrument)
2. Feed tension (mechanical instrument)
3. Discharge tension (mechanical instrument)
4. Oven temperature (mechanical instrument)
5. Ink ratio (manual testing)
6. Ink viscosity (manually tested)
7. Hardener ratio (manual testing) "" 1. Mechanical instruments cannot collect without interfaces
2. Manual testing projects cannot be automatically collected“
6 Printing screen printing machine PW01 1 PLC Omron CP1H without RS485 3. Equipment operating status+process parameters "1. Install PLC Data Acquisition terminal, customer installs communication module, provides equipment acquisition point (register address), provides port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device has already undergone port expansion and can collect internal register data. The device does not require support from the supplier. With the cooperation of Party A, the collected points can be moderately expanded according to needs." 1. Device operating status (power on, running, paused)
2. Vehicle speed "1. Vehicle speed 1. Vehicle speed (PLC) has been collected
7 Printing screen printing machine PW09 1 PLC Omron CP1H without RS485 3. Equipment operating status+process parameters "1. Install PLC Data Acquisition terminal, customer installs communication module, provides equipment acquisition point (register address), provides port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Vehicle speed 1. Vehicle speed (PLC) has been collected
8 Printing and screen printing machine PW06 1 PLC Omron CP1H without RS485 3. Equipment operation status+process parameters "1. Install PLC Data Acquisition terminal, customer installs communication module, provides equipment acquisition point (register address), provides port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Vehicle speed 1. Vehicle speed (PLC) has been collected
9 Printing press P01 1 1. Equipment operation status and meter counter "1. Install Data Acquisition terminal, using instrument data
2. It is necessary to prepare the factory network and IP allocation in advance. "The device controller itself does not have an interface, the supplier cannot support it, and the register points cannot be obtained. After customer confirmation, the method of increasing the meter count Sensor will be used to obtain the device operating status and station crossing meters, and the unit processing efficiency can be indirectly obtained through edge computing." 1. Equipment operating status (startup, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Feed tension
3. Discharge tension
4. Oven temperature
5. Ink ratio
6. Ink viscosity
7. The proportion of hardener has been removed
10 Cutting [Cutting and slitting machine](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=%E8%A3%81%E5%88%87%E5%88%86%E6%9D%A1%E6%9C%BA&zhida_source=entity) S21 1 PLC Siemens PLC CNC controller RJ45 (Ethernet port) 1. Equipment operation status "1. Install Data Acquisition terminal, using I/O connection, customer needs to provide IO point map
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, IO collection will be used to obtain equipment operating status." 1. Equipment operating status (power on, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Material receiving tension
3. Vehicle speed
1. Material release tension (NC controller)
2. Material receiving tension (NC controller)
3. Vehicle speed (NC controller)
The old NC controller cannot directly collect the feeding tension and receiving tension in the expected parameters
11 Cutting and slitting machine S20 1 PLC Siemens PLC S7-400 RS485 (serial port) none 1. Equipment operation status "1. Install Data Acquisition terminal, using I/O connection, customer needs to provide IO point map
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, IO collection will be used to obtain equipment operating status." 1. Equipment operating status (power on, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Material receiving tension
3. Vehicle speed "1. Discharge tension (PLC)
2. Material receiving tension (PLC)
3. Vehicle speed (PLC) "" 1. PLC has a bus interface
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the address of the data register point, and under this premise, data can be collected“
12. Cutting and slitting machine S22 1 PLC Panasonic FP-XH without serial port, terminal post 3. Equipment operation status+process parameters Contact the manufacturer to provide speed, tension and other data register addresses, as well as serial communication settings "1. Install port expansion PLC Data Acquisition terminal, customer provides equipment acquisition point (register address), port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Material release tension
2. Material receiving tension
3. Vehicle speed
1. Material release tension (PLC)
2. Material receiving tension (PLC)
3. Vehicle speed (PLC)
1. PLC interface has been expanded
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the address of the data register point, and under this premise, data can be collected“
13 Cutting foreign object detection machine S18 1 Computer RJ45 (Ethernet port) 3. Equipment operating status+process parameters Defect type, location, output, batch, number of waste products, product name "1. Defect detection software manufacturer open interface to collect defect types
2. Need to prepare the factory network and IP allocation in advance. "Data interface needs to be provided with the cooperation of the manufacturer." 1. Equipment operating status (power on, running, paused)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Discharge tension
2. Material receiving tension
3. Vehicle speed
1. Material release tension (instrument)
2. Material receiving tension (instrument)
3. Vehicle speed (instrument panel)
The vehicle speed has been collected, but the release tension and collection tension cannot be collected due to mechanical instrument control
14 Cutting foreign object detection machine S24 1 PLC Panasonic FP-XH None 3. Equipment operating status+process parameters Defect type, location, output, batch, scrap number, product name "1. Defect detection software manufacturer open interface to collect defect types
2. Need to prepare the factory network and IP allocation in advance. "Data interface needs to be provided with the cooperation of the manufacturer." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Material release tension
2. Material receiving tension
3. Vehicle speed
1. Material release tension (PLC)
2. Material receiving tension (PLC)
3. Vehicle speed (PLC)
1. PLC interface has been expanded
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the address of the data register point, and under this premise, data can be collected“
15 Cutting S23 1 PLC Panasonic FP-XH without serial port, terminal post 3. Equipment operation status+process parameters Contact the manufacturer to provide register addresses for speed, tension and other data, as well as serial communication settings "1. Install port expansion PLC Data Acquisition terminal, customer provides equipment acquisition point (register address), port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed
1. Material release tension
2. Material receiving tension
3. Vehicle speed
Demolished
16 blown film blown film machine F04 1 PLC Other X20 None 1. Equipment operation status: Install meter and ammeter (customer installed) for data collection 1. Install Data Acquisition terminal to collect meter data
2. Collect ammeter data, connect via RS485, and provide ammeter manual
3. It is necessary to prepare the factory network and IP allocation in advance. The PLC itself does not have an interface, the supplier cannot support it, and the register points cannot be obtained. After customer confirmation, the method of increasing the meter count Sensor will be used to obtain the equipment operating status and station distance, and the unit processing efficiency can be indirectly obtained through edge calculation. 1. Vehicle speed
2. Traction speed
3. Extrusion volume
4. Surface tension
5. Rotation time of air cushion roller
6. Corona common power
7. Pressure in network areas A, B, and C
8. Air volume
9. Temperature
10. Winding tension setting "1. Vehicle speed (PLC)
2. Traction speed (PLC)
3. Extrusion volume (PLC)
4. Surface tension (PLC)
5. Air cushion roller rotation time (PLC)
6. Corona common power (PLC)
7. Pressure in network areas A, B, and C (PLC)
8. Airflow (PLC)
9. Temperature (PLC)
10. Winding tension setting (PLC) "" 1. PLC has a mesh port
2. Party A is required to provide PLC communication Protocol and data register point addresses, under which data can be collected“
17 bag making machine B15 1 computer none 1. Equipment operation status "1. Install Data Acquisition terminal, using I/O connection, customer needs to provide lighthouse IO point map
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, IO collection will be used to obtain equipment operating status." 1. Equipment operating status (power on, running, pause)
1. Set the vehicle speed
2. Actual vehicle speed
3. Heat sealing time
4. Heating mold temperature
5. Wheel pressure "1. Set vehicle speed (industrial control motherboard)
2. Actual vehicle speed (industrial control motherboard)
3. Heat sealing time (industrial control motherboard)
4. Heating mold temperature (industrial control motherboard)
5. Wheel pressure (industrial control motherboard) "The industrial control motherboard has no interface and Protocol cannot be collected
18 pipes [KMK high-speed line](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=KMK%E9%AB%98%E9%80%9F%E7%BA%BF&zhida_source=entity) TG02 1 PLC Siemens S7-1200 RJ45 (Ethernet) Hub 3. Equipment Operation Status+Process Parameters "1. Install Ethernet type PLC Data Acquisition terminal, customer provides equipment IP address and acquisition point (register address), PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed "1. Air pressure
2. Injection volume
3. Water temperature
4. Energy
5. High frequency pressure
6. Cooling pressure
7. Cap torque and torque speed
8. Injection molding temperature
9. Sealing temperature
10. Sealing pressure
11. Oil temperature and pressure
12. Injection pressure and injection screw speed "1. Air pressure (PLC)
2. Injection volume (PLC)
3. Water temperature (PLC)
4. Energy (PLC)
5. High frequency pressure (mechanical instruments)
6. Cooling pressure (PLC)
7. Cap torque and torque speed
8. Injection molding temperature (PLC)
9. Sealing temperature (PLC)
10. Sealing pressure (mechanical instrument)
11. Oil temperature and pressure (none)
12. Injection pressure and injection screw speed (none) "PLC model is old and has no available interface. Some data comes from mechanical instruments and cannot be collected
19 pipe KMK high-speed line TG07 1 PLC Siemens PLC S7-1200 RJ46 (Ethernet port) hub 3. Equipment operation status+process parameters "1. Install Ethernet port PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed "1. Air pressure
2. Injection volume
3. Water temperature
4. Energy
5. High frequency pressure
6. Cooling pressure
7. Cap torque and torque speed
8. Injection molding temperature
9. Sealing temperature
10. Sealing pressure
11. Oil temperature and pressure
12. Injection pressure and injection screw speed "1. Air pressure (PLC)
2. Injection volume (PLC)
3. Water temperature (PLC)
4. Energy (PLC)
5. High frequency pressure (mechanical instruments)
6. Cooling pressure (PLC)
7. Cap torque and torque speed
8. Injection molding temperature (PLC)
9. Sealing temperature (PLC)
10. Sealing pressure (mechanical instrument)
11. Oil temperature and pressure (none)
12. Injection pressure and injection screw speed (none) "PLC model is old and has no available interface. Some data comes from mechanical instruments and cannot be collected
20 tube KMK high-speed line TG30 1 PLC Siemens PLC S7-1200 RJ47 (Ethernet port) hub 3. Equipment operation status+process parameters "1. Install Ethernet port PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed "1. Air pressure
2. Injection volume
3. Water temperature
4. Energy
5. High frequency pressure
6. Cooling pressure
7. Cap torque and torque speed
8. Injection molding temperature
9. Sealing temperature
10. Sealing pressure
11. Oil temperature and pressure
12. Injection pressure and injection screw speed "1. Air pressure (PLC)
2. Injection volume (PLC)
3. Water temperature (PLC)
4. Energy (PLC)
5. High frequency pressure (mechanical instruments)
6. Cooling pressure (PLC)
7. Cap torque and torque speed
8. Injection molding temperature (PLC)
9. Sealing temperature (PLC)
10. Sealing pressure (mechanical instrument)
11. Oil temperature and pressure (none)
12. Injection pressure and injection screw speed (none) "PLC model is old and has no available interface. Some data comes from mechanical instruments and cannot be collected
21 MIC [tube drawing machine](https://zhida.zhihu.com/search?content_id=274792160&content_type=Article&match_order=1&q=%E6%8B%89%E7%AE%A1%E6%9C%BA&zhida_source=entity) TG33 1 PLC Other B&R-2003 None 1. Equipment operating status "1. Install Ethernet type PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension
2. Energy of outer steel strip and inner steel strip
3. Cooling water temperature and cooling pressure
4. Vehicle speed
5. High frequency pressure
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension (mechanical instruments)
2. Energy of outer steel strip and inner steel strip (PLC)
3. Cooling water temperature (PLC), cooling pressure (mechanical instruments)
4. Vehicle speed (PLC)
5. High frequency pressure (mechanical instruments)
1. PLC has a network port
2. Vehicle speed has been collected
3. The parameters of external steel strip energy, internal steel strip energy (PLC), and cooling water temperature (PLC) need to be provided by Party A with PLC communication Protocol and data register point addresses. Under this premise, data can be collected
4. Other parameters are mechanical instruments and cannot be collected“
22 MIC Pipe Pulling Machine TG39 1 PLC Other B&R-2003 None 1. Equipment Operation Status "1. Install Ethernet type PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension
2. Energy of outer steel strip and inner steel strip
3. Cooling water temperature and cooling pressure
4. Vehicle speed
5. High frequency pressure
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension (mechanical instruments)
2. Energy of outer steel strip and inner steel strip (PLC)
3. Cooling water temperature (PLC), cooling pressure (mechanical instruments)
4. Vehicle speed (PLC)
5. High frequency pressure (mechanical instruments)
1. PLC has a network port
2. Vehicle speed has been collected
3. The parameters of external steel strip energy, internal steel strip energy (PLC), and cooling water temperature (PLC) need to be provided by Party A with PLC communication Protocol and data register point addresses. Under this premise, data can be collected
4. Other parameters are mechanical instruments and cannot be collected“
23 MIC Pipe Pulling Machine TG41 1 PLC Other B&R-2003 None 1. Equipment Operation Status "1. Install Ethernet type PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension
2. Energy of outer steel strip and inner steel strip
3. Cooling water temperature and cooling pressure
4. Vehicle speed
5. High frequency pressure
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension (mechanical instruments)
2. Energy of outer steel strip and inner steel strip (PLC)
3. Cooling water temperature (PLC), cooling pressure (mechanical instruments)
4. Vehicle speed (PLC)
5. High frequency pressure (mechanical instruments)
1. PLC has a network port
2. Vehicle speed has been collected
3. The parameters of external steel strip energy, internal steel strip energy (PLC), and cooling water temperature (PLC) need to be provided by Party A with PLC communication Protocol and data register point addresses. Under this premise, data can be collected
4. Other parameters are mechanical instruments and cannot be collected“
24 Tube Pulling Machine TG43 1 PLC Omron NJ301-1200 RJ45 (Ethernet port) None 3. Equipment operating status+process parameters "1. Install Ethernet type PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed
1. External high-frequency pressure, pressure strip pressure, internal steel strip pressure, external steel strip pressure
2. External high-frequency energy, internal high-frequency energy
3. Vehicle speed
4. Mold temperature heating temperature
1. External high-frequency pressure, pressure strip pressure, internal steel strip pressure, external steel strip pressure (mechanical instruments)
2. External high-frequency energy, internal high-frequency energy (PLC)
3. Vehicle speed (PLC)
4. Mold temperature heating temperature (instrument)
1. PLC has a network port
2. Vehicle speed has been collected
3. The energy of the outer steel strip and the energy of the inner steel strip (PLC) parameters need to be provided by Party A with the PLC data register point address, and under this premise, they can be collected
4. Other parameters are mechanical instruments and cannot be collected“
25 Tube Pulling Machine TG46 1 PLC Omron NJ301-1200 RJ45 (Ethernet port) None 3. Equipment operating status+process parameters "1. Install Ethernet type PLC Data Acquisition terminal, customer installs hub, provides equipment IP address and acquisition point (register address), provides PLC IP address, port number and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The customer has carried out a secondary renovation and installed an independent PLC for this equipment. Currently, Data Acquisition obtains data through the customer's installed PLC. With the customer providing the PLC register points, the parameters of the equipment can be extended." 1. Equipment operating status (power on, running, pause)
2. Vehicle speed "1. External high-frequency pressure, pressure strip pressure, internal steel strip pressure, external steel strip pressure
2. External high-frequency energy, internal high-frequency energy
3. Vehicle speed
4. Mold temperature heating temperature
1. Total gas pressure, inner steel strip pressure, outer steel strip pressure, forming shaft pressure, forming belt tension (mechanical instruments)
2. Energy of outer steel strip and inner steel strip (PLC)
3. Cooling water temperature and cooling pressure (mechanical instruments)
4. Vehicle speed (PLC)
5. High frequency pressure (instrument) "" 1. PLC has a network port
2. Vehicle speed has been collected
3. The energy of the outer steel strip and the energy of the inner steel strip (PLC) parameters need to be provided by Party A with the PLC data register point address, and under this premise, they can be collected
4. Other parameters are mechanical instruments and cannot be collected“
26 MIC Shoulder Injection Machine TG50 1 PLC Omron CP1H without RS232 3. Equipment Operation Status+Process Parameters "1. Install a port expansion PLC Data Acquisition terminal, and the customer provides the equipment acquisition point (register address), port number, baud rate, parity check bit, stop position and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Shoulder temperature
2. Shoulder speed
3. Discharge schedule
4. Discharge time
5. Blowing position
6. Blowing time
7. Feeding speed
8. Feeding position
9. Closing stroke
10. Pull out stroke
11. Hat speed
(These parameters are not available in the on-site record sheet)
1. Injection pressure, speed, time, and position
2. Mold opening pressure, speed, and position
3. Storage pressure, speed, and position
4. Screw temperature and hot runner temperature
5. Injection pressure, speed, and position
6. Discharge speed, discharge position, blowing time, blowing position
7. Feeding position, feeding speed, mold closing stroke, and tube pulling stroke. 1. Shoulder temperature (PLC)
2. Shoulder speed control (PLC)
3. Discharge stroke (PLC)
4. Discharge time (PLC)
5. Blowing position (PLC)
6. Blowing time (PLC)
7. Feeding speed (PLC)
8. Feeding position (PLC)
9. Closing stroke (PLC)
10. Pull out stroke (PLC)
11. Cap up speed (PLC)
(These parameters are not available in the on-site record sheet)
1. Injection pressure, speed, time, and position
2. Mold opening pressure, speed, and position
3. Storage pressure, speed, and position
4. Screw temperature and hot runner temperature
5. Injection pressure, speed, and position
6. Discharge speed, discharge position, blowing time, blowing position
7. Feeding position, feeding speed, mold closing stroke, and tube pulling stroke "1. PLC has a mesh port
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the PLC data register point address, and under this premise, data can be collected“
27 MIC Shoulder Injection Machine TG51 1 PLC Omron CJ2M RJ45 (Ethernet port) Ethernet 3. Equipment operation status+process parameters with switch "1. Install Ethernet port type PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.) information
2. The internal network and IP allocation of the device need to be prepared in advance. "The device has already been networked internally, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can be extended." 1. The PLC has a network port
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the PLC data register point address, and under this premise, data can be collected“
28 MIC Shoulder Injection Machine TG52 1 PLC Omron CJ2M RJ45 (Ethernet port) Ethernet 3. Equipment operation status+process parameters with switch "1. Install Ethernet port type PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.) information
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
29 MIC Shoulder Injection Machine TG54 1 PLC Omron CJ2M RJ45 (Ethernet port) Ethernet 3. Equipment operation status+process parameters with switch "1. Install Ethernet port type PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.) information
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
30 MIC Shoulder Injection Machine TG55 1 PLC Omron CJ2M RJ45 (Ethernet port) Ethernet 3. Equipment operation status+process parameters with switch "1. Install Ethernet port type PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.) information
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
31 MIC Shoulder Injection Machine TG57 1 PLC Omron CJ2M RJ45 (Ethernet) 3. Equipment operation status+process parameters with switch "1. Install Ethernet PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.)
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
32 MIC Shoulder Injection Machine TG58 1 PLC Omron CJ2M RJ45 (Ethernet port) Ethernet 3. Equipment operation status+process parameters with switch "1. Install Ethernet port type PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.) information
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
33 MIC Shoulder Injection Machine TG59 1 PLC Omron CJ2M RJ45 (Ethernet) 3. Equipment operation status+process parameters with switch "1. Install Ethernet PLC Data Acquisition terminal, customer provides equipment IP address, port number, and acquisition point (register address, etc.)
2. The internal network and IP allocation of the device need to be prepared in advance. The device has already been networked, and we have installed port isolation to collect internal register data. With the customer providing PLC register points, the parameters of the device can support expansion
34 MIC Shoulder Injection Machine TG63 1 Injection Molding Machine 3. Equipment Operation Status+Process Parameter Collection Injection Molding Data "1. Installing Injection Molding Machine Collector
2. It is necessary to prepare the factory network and IP allocation in advance. "Injection molding machine equipment has been equipped with a dedicated injection molding machine collection terminal, which collects the equipment operating status, number of stops, and process parameters of the injection molding machine." 1. Equipment operating status (startup, operation, pause)
2. Actual temperature
3. Actual output "1. Air pressure
2. Inlet water temperature
3. Water pressure
4. Oil temperature
5. Oil pressure
6. High frequency energy
7. Cooling time
8. Welding time
9. Injection pressure
10. Screw speed
11. Injection molding temperature
12. Sealing temperature and sealing pressure
13. Cap torque and torque speed "1. Air pressure (mechanical gauge)
2. Inlet water temperature (none)
3. Water pressure (none)
4. Oil temperature (mechanical gauge)
5. Oil pressure (mechanical gauge)
6. High frequency energy (none)
7. Cooling time (injection controller)
8. Welding time (none)
9. Injection pressure (injection controller)
10. Screw speed (none)
11. Injection temperature (injection controller)
12. Sealing temperature and sealing pressure (none)
13. Cap torque and torque speed (none) "Cooling time, injection pressure, and injection temperature can be supplemented and collected from the controller
35 MIC Shoulder Injection Machine TG64 1 AK618 3. Equipment Operation Status+Process Parameter Collection Injection Molding Data "1. Installing Injection Molding Machine Collector
2. It is necessary to prepare the factory network and IP allocation in advance for injection molding machine equipment. A dedicated injection molding machine collection terminal has been installed to collect the equipment operating status, number of stations passed, and process parameters of the injection molding machine
36 powder coating S89 1 PLC Panasonic FP-XH without RS232 3. Equipment operating status+process parameters "1. Install port expansion PLC Data Acquisition terminal, customer provides equipment acquisition point (register address), port number, baud rate, parity check bit, stop bit and other information
2. It is necessary to prepare the factory network and IP allocation in advance. "The device itself does not have any extra ports, and we have already expanded the ports to collect internal register data. The device does not require support from the supplier, and with the cooperation of Party A, the collected points can be moderately expanded according to the needs." 1. Equipment operating status (power on, running, paused)
2. Vehicle speed "1. Discharge tension (PLC)
2. Material receiving tension (PLC)
3. Vehicle speed (PLC)
1. Material release tension (PLC)
2. Material receiving tension (PLC)
3. Vehicle speed (PLC)
1. PLC port has been expanded
2. Vehicle speed has been collected
3. Other parameters require the first party to provide the PLC data register point address, and under this premise, data can be collected“
37 Corona machine S16 1 None 1. Equipment operating status with meter counter "1. Install Data Acquisition terminal to collect instrument data
2. It is necessary to prepare the factory network and IP allocation in advance. "PLC itself does not have interfaces, suppliers cannot support it, and register points cannot be obtained. After customer confirmation, we will use the method of increasing the meter count Sensor to obtain the equipment operating status and station crossing meters, and indirectly obtain the unit processing efficiency through edge computing." 1. Equipment operating status (startup, running, pause)
2. Distance of station crossing
3. Vehicle speed (calculated from meter data) "" 1. Material release tension (mechanical instrument)
2. Material receiving tension (mechanical instrument)
3. Vehicle speed (mechanical instrument panel)
1. Material release tension (mechanical instrument)
2. Material receiving tension (mechanical instrument)
3. Vehicle speed (mechanical instrument panel)
1. Vehicle speed has been collected
2. Other parameters are controlled by mechanical instruments and cannot be collected“