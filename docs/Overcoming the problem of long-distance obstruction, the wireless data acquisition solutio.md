<https://zhuanlan.zhihu.com/p/2098736031851870014>
This project is[Jiangsu Jiepu Electronics](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=%E6%B1%9F%E8%8B%8F%E6%8D%B7%E6%99%AE%E7%94%B5%E5%AD%90&zhida_source=entity)PVand energy storage system provide wireless collection of electricity meter data as a whole. By deploying infrared probes and[Point to point wireless Gateway](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=%E7%82%B9%E5%AF%B9%E7%82%B9%E6%97%A0%E7%BA%BF%E7%BD%91%E5%85%B3&zhida_source=entity)Stable transmission of electrical energy data from a distance of 400 meters and in obstructed scenarios to the communication management machine, and unified conversion into[ModbusTCPProtocol](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=ModbusTCP%E5%8D%8F%E8%AE%AE&zhida_source=entity), ultimately converging to[EMA microgrid control cabinet](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=EMA%E5%BE%AE%E7%BD%91%E6%8E%A7%E5%88%B6%E6%9F%9C&zhida_source=entity)To achieve monitoring and refined management ofPVpower generation, energy storage charging and discharging, and 10kV main incoming line.
| Number of electricity meters | 11 yuan |
| --- | --- |
| Wireless Gateway | 15 units |
| transmission distance | 400 meters |
| Collection point location | 33 of them |
**1、 Project Overview**  
ThePVproject of Jiangsu Jiepu Electronics is located in Wuxi City, Jiangsu Province[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)The PV and energy storage system meter data wireless acquisition project tailored for Jiangsu Jiepu Electronics Co., Ltd. This project is aimed at 11 national grid standard Protocol smart meters in the factory area, using a point-to-point infrared wireless acquisition scheme. The Protocol conversion is completed through a communication management machine, and finally aggregated to the EMA microgrid control cabinet in Modbus TCP form, achieving stable and remote monitoring of PV, energy storage, and total incoming power data.  
This project is supplied and implemented byShanghai DAQ-IoTNetwork Technology Co., Ltd. The core solution is to solve the problem of electricity meters in complex working conditions such as large factory areas, scattered distribution rooms, long point-to-point wireless transmission distances, and building barriers in between.
**2、 Project Background and Challenges**  
**2.1** **Project Background**  
Jiangsu Jiepu Electronics Co., Ltd. has built a PV power generation system and energy storage system in the factory area to meet the needs of green manufacturing and refined energy management. Multiple smart meters that comply with State Grid standards have been installed to measure the PV power generation, energy storage charging and discharging, and 10kV total incoming line electricity. To achieve unified collection and monitoring of power data for the entire plant by the microgrid control cabinet, a reliableData Acquisitionand transmission scheme are required.  
**2.2** **face challenges**  
● Long collection distance: The maximum distance between the sender and receiver is about 400 meters, far exceeding the reliable transmission distance of traditional RS485 wired communication.  
Multiple on-site obstructions: Buildings, equipment, pipelines, etc. in the factory area obstruct wireless signals, making ordinary wireless transmission susceptible to interference.  
● Scattered distribution of electricity meters: 11 electricity meters are distributed in multiple areas such as the 10kV main incoming line,PVdistribution room, and energy storage distribution room, with physically dispersed locations.  
● Protocol Integration complexity: The electricity meter uses State Grid 645 Protocol, while the microgrid control cabinet requires Modbus TCP Protocol, which must be converted.  
● High construction difficulty: If wired laying is used, it requires crossing the factory building, drilling through walls, long construction period, high cost, and affecting production.
**III solution**  
**3.1** **Solution Architecture**  
This project adopts a three-layer architecture of "infrared acquisition+point-to-point wireless transmission+Protocol conversion":  
1. Collection layer: Install SC-GP-IR485 infrared probes in front of each State Grid meter dial to non invasively read meter data through infrared means, avoiding disassembling or wiring the meter itself.  
2. Transport layer: The infrared probe is connected to the SC-GP-GWRTU point-to-point wireless transmission Gateway transmitter, and the meter data is wirelessly transmitted point-to-point to the receiver Gateway; The receiving end Gateway summarizes and connects to the communication management machine through the RS485 bus.  
3. Aggregation layer: The DAQ-GP-DPU communication management machine uniformly converts the State Grid 645 Protocol data of each electricity meter into Modbus TCP Protocol, and finally pushes the data to the EMA microgrid control cabinet through Ethernet.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ab/ab777d4433bafec7.jpg)
**3.2** **Wiring design for sender/receiver**  
On the sending end side, the SC-GP-IR485 infrared probe is directly attached to the infrared communication window of the electricity meter, and connected to the nearby SC-GP-GWRTU via RS485 to send Gateway; On the receiving end side, four receivers Gateway are connected in parallel via RS485 bus to the COM1-COM4 serial ports of DAQ-GP-DPU communication management machine for communication management[Machine Classic](https://zhida.zhihu.com/search?content_id=286344219&content_type=Article&match_order=1&q=%E6%9C%BA%E7%BB%8F&zhida_source=entity)Ethernet communicates with EMA microgrid control cabinets via Modbus TCP.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d0/d075aa342581bc39.jpg)
**3.3** **Transmission network design**  
According to the distribution of electricity meters on site, the project will divide 11 electricity meters into 3 major areas and 4 receiving channels. Among them, 6 signals ofPVare combined into 2 receivers, 3 signals of energy storage are combined into 1 receiver, and 2 signals of 10kV main incoming line are independently received. A total of 4 receiversGatewayare used to fully optimize the port resources on the receiving side.
| region | Number of electricity meters | Receive Gateway | Management machine serial port | Send Gateway group |
| --- | --- | --- | --- | --- |
| 10kV main incoming line | 2 pieces | 10KV receiving | COM2 | 10KV transmission 1, 10KV transmission 2 |
| PV Power Generation | 6 pieces | PV Receive 1 | COM4 | PV Send 1-1, 1-2, 1-3 |
| PV Power Generation | 6 pieces | PV Receiving 2 | COM3 | PV Send 2-1, 2-2, 2-3 |
| Energy Storage System | 3 pieces | Energy storage reception | COM1 | Energy storage sending 1, 2, 3 |
**4、 Equipment List**
| Serial number | Device Name | model | quantity | Usage Instructions |
| --- | --- | --- | --- | --- |
| 1 | Point to point transmission Gateway | SC-GP-GWRTU | 15 units | 11 transmitters+4 receivers to achieve point-to-point wireless data acquisition |
| 2 | Infrared probe | SC-GP-IR485 | 11 of them | Installed in front of the State Grid meter panel, infrared reading of meter data |
| 3 | Communication management machine | DAQ-GP-DPU | 1 unit | Summarize RS485 data and convert it to Modbus TCP Protocol |
**5、 Construction Implementation Record**  
During the project implementation, Shanghai DAQ-IoT Network Technology Co., Ltd. assigned unique numbers and registered records to each meter and each Gateway. The construction records cover key information such as meter number, host number, management machine serial port, distribution room location, and communication Protocol. The following are on-site installation photos and records of electricity meters in various regions.  
**5.1** **Installation of communication cabinet at the receiving end (10kV main transformer and distribution room)**  
Install 4 SC-GP-GWRTU receivers Gateway and 1 DAQ-GP-DPU communication management machine in the receiving cabinet, with stable power supply provided by Schneider UPS; Four receiving signals are connected to the communication management machine COM1- COM4 serial ports via RS485 bus.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e326f914a48025bc.jpg)
**5.2** **10kV main incoming power meter**
| Slave name | Host ID | meter number | distribution room | Protocol |
| --- | --- | --- | --- | --- |
| 10KV transmission 1 | 864865083368292 | 1606075420 | Total change | DL/T645 |
| 10KV transmission 2 | 863304083367708 | 1606075417 | Total change | DL/T645 |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a1/a1d03a273800f748.jpg)
**5.3** **PV electric meter**
| Slave name | Host ID | meter number | distribution room | Protocol |
| --- | --- | --- | --- | --- |
| PV Send 1-1 | 864536071830291 | 1564724384 | workshop | DL/T645 |
| PV Send 1-2 | 864865084982702 | 1564724383 | Distribution Room No.2 | DL/T645 |
| PV Send 1-3 | 863304083358921 | 1564724386 | Distribution Room No.2 | DL/T645 |
| PV Send 2-1 | 863304083517781 | 1548242782 | Distribution room No. 8 | DL/T645 |
| PV Send 2-2 | 863304083368599 | 1548242780 | Distribution room No. 8 | DL/T645 |
| PV Send 2-3 | 863304082823636 | 1548243152 | Distribution room No. 8 | DL/T645 |
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/88/881a90da2e171b2a.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/06/06d79c4c9765b9b6.jpg)
**5.4** **Energy storage meter**
| Slave name | Host ID | meter number | distribution room | Protocol |
| --- | --- | --- | --- | --- |
| Energy storage sending 1 | 861556077256252 | 1584767550 | Distribution Room No.2 | DL/T645 |
| Energy storage sending 2 | 861556077262656 | 1559295941 | Distribution Room No.2 | DL/T645 |
| Energy storage sending 3 | 863304083357733 | 1572665638 | Distribution Room No.2 | DL/T645 |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cf/cf385e26164df68e.jpg)
**5.5** **Collection point location**  
Each meter collects three types of core energy data uniformly, with register addresses allocated in order and data types all being float:
| Meter name | point name | register address |
| --- | --- | --- |
| 10KV transmission 1 | Positive active total electrical energy | 0 |
| 10KV transmission 1 | Reverse active total electrical energy | 2 |
| 10KV transmission 1 | Instantaneous total active power | 4 |
| 10KV transmission 2 | Positive active total electrical energy | 6 |
| 10KV transmission 2 | Reverse active total electrical energy | 8 |
| 10KV transmission 2 | Instantaneous total active power | 10 |
| PV Send 1-1 | Positive active total electrical energy | 12 |
| PV Send 1-1 | Reverse active total electrical energy | 14 |
| PV Send 1-1 | Instantaneous total active power | 16 |
| PV Send 1-2 | Positive active total electrical energy | 18 |
| PV Send 1-2 | Reverse active total electrical energy | 20 |
| PV Send 1-2 | Instantaneous total active power | 22 |
| PV Send 1-3 | Positive active total electrical energy | 24 |
| PV Send 1-3 | Reverse active total electrical energy | 26 |
| PV Send 1-3 | Instantaneous total active power | 28 |
| PV Send 2-1 | Positive active total electrical energy | 30 |
| PV Send 2-1 | Reverse active total electrical energy | 32 |
| PV Send 2-1 | Instantaneous total active power | 34 |
| PV Send 2-2 | Positive active total electrical energy | 36 |
| PV Send 2-2 | Reverse active total electrical energy | 38 |
| PV Send 2-2 | Instantaneous total active power | 40 |
| PV Send 2-3 | Positive active total electrical energy | 42 |
| PV Send 2-3 | Reverse active total electrical energy | 44 |
| PV Send 2-3 | Instantaneous total active power | 46 |
| Energy storage sending 1 | Positive active total electrical energy | 48 |
| Energy storage sending 1 | Reverse active total electrical energy | 50 |
| Energy storage sending 1 | Instantaneous total active power | 52 |
| Energy storage sending 2 | Positive active total electrical energy | 54 |
| Energy storage sending 2 | Reverse active total electrical energy | 56 |
| Energy storage sending 2 | Instantaneous total active power | 58 |
| Energy storage sending 3 | Positive active total electrical energy | 60 |
| Energy storage sending 3 | Reverse active total electrical energy | 62 |
| Energy storage sending 3 | Instantaneous total active power | 64 |
**6、 Project Highlights**  
**6.1** **Non invasive infrared acquisition**  
Using SC-GP-IR485 infrared probe to align with the infrared window of the electricity meter to read data, there is no need to dismantle the meter, no need to wire it, and it does not affect the original metering function of the electricity meter and the sealing of the power grid calibration. The deployment is fast, safe and reliable.  
**6.2** **Long distance point-to-point wireless transmission**  
SC-GP-GWRTU Gateway adopts point-to-point wireless technology, which enables stable transmission between the transmitting and receiving ends even if there is a distance of 400 meters or building barriers, avoiding large-scale wiring construction.  
**6.3** **Protocol Unified Conversion**  
Through the DAQ-GP-DPU communication management machine, various on-site State Grid 645 Protocol electricity meter data are uniformly converted into Modbus TCP Protocol that can be recognized by the microgrid control cabinet, achieving seamless integration.  
**6.4** **Flexible grouping and merging reception**  
PV 6 signals are merged into 2 receivers, and 3 energy storage signals are merged into 1 receiver, effectively reducing the resource occupation of receiving devices and serial ports while ensuring data integrity.  
**6.5** **Full ledger management**  
From the meter number, Gateway number to the register address, the project has established a complete construction and configuration ledger for later O&M expansion and troubleshooting.
**7、 Application effect**  
After the completion of the project, the EMA microgrid control cabinet can Real-time obtain the forward active total energy, reverse active total energy, and instantaneous total active power data of 11 State Grid meters, achieving:  
PV Accurate measurement and statistics of power generation;  
Dynamic monitoring of the charging and discharging capacity of energy storage systems;  
Mastery of the power consumption of the 10kV main incoming line byReal-time;  
The data support required for energy efficiency analysis and optimization scheduling of microgrids in the factory area.
**8、 Customer Value**  
Reduce construction costs: No need to lay RS485 cables over long distances, reducing the impact of wall drilling and production downtime.  
Shorten construction period: Infrared+wireless solution is installed and used immediately, with efficient on-site deployment.  
Ensuring measurement security: Non invasive collection does not change the structure of the electricity meter and retains the original measurement accuracy.  
Improve management efficiency: After unified Protocol conversion, data can be directly connected to the existing microgrid control platform.  
Support smooth expansion: Modular Gateway design facilitates the later addition of electricity meters or expansion of monitoring areas.
**9、 Summary**
The Jiangsu Jiepu ElectronicsPVproject is a typical application case ofShanghai DAQ-IoTTechnology Co., Ltd. in the fields of industrialPVand energy storageData Acquisition. The project successfully solved the problem of State Grid electricity meterProtocolin long-distance, obstructed, and multi-point scenarios through an innovative combination of infrared acquisition, point-to-point wireless transmission, and Modbus TCP conversion. It provides a replicable and promotable practical sample for the intelligentO&Mof new energy systems in manufacturing enterprises