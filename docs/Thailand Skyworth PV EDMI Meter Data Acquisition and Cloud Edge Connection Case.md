<https://zhuanlan.zhihu.com/p/2108889904667162402>
**1. Project background and requirements**  
**1.1 Project Background**  
[Skyworth PV](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=%E5%88%9B%E7%BB%B4%E5%85%89%E4%BC%8F&zhida_source=entity)Layout of industrial and commercial PV power station business in Thailand, with sites located in multiple provinces of Thailand (such as[Beilan Prefecture](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=%E5%8C%97%E6%A6%84%E5%BA%9C&zhida_source=entity)Each station is equipped with EDIMk6EGeniUS series electronic energy meters (CT400/5, three-phase four wire system) as gateway meters, and matched with them[Skyworth SEC3000](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=%E5%88%9B%E7%BB%B4SEC3000&zhida_source=entity)Microgrid energy controller and local networking equipment. To support remote power generation statistics, equipment status monitoring, and electricity bill settlement analysis of overseas power stations, Skyworth requires the transmission of electricity meter data Real-time from each station back to[Skyworth Cloud Edge Platform](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=%E5%88%9B%E7%BB%B4%E4%BA%91%E8%BE%B9%E5%B9%B3%E5%8F%B0&zhida_source=entity)。  
**1.2 Project Implementation Location**  
In Thailand, the site is located on the roof/floor of commercial and industrial buildings PV power station. The local distribution room is mainly equipped with international brand equipment, and the electricity meters are EDMI (Australian EDMI Group, a mainstream metering brand in Southeast Asia). The communication environment relies on the local 4G operator network in Thailand, and there are no personnel stationed on site O&M.  
**1.3 Project Requirements**  
Without altering the original wiring and metering circuit of the EDMI meter, non-invasive infrared reading of meter data can be achieved through 4G wireless network[MQTTProtocol](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=MQTT%E5%8D%8F%E8%AE%AE&zhida_source=entity)Report in the JSON data format specified by Skyworth Cloud Edge to achieve automated collection and cross domain integration of core data such as cumulative energy, three-phase voltage/current, and active power of the electricity meter.
1. **Implementation difficulties**  
   Compared with the conventional national grid electricity meter collection project in China, the difficulty of this project lies in two dimensions: "overseas environment" and "cross domain Protocol"  
   Overseas meters do not have ready-made point meters: EDIMk6EGeniUS follows the international meter system (non State Grid DL/T645 Protocol), and there is no mature collection precedent or reference point table in China. It is necessary to combine the meter's infrared communication interface to read and compare the LCD display values item by item, restore the accumulated electrical energy[Three phase voltage and current](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=%E4%B8%89%E7%9B%B8%E7%94%B5%E5%8E%8B%E7%94%B5%E6%B5%81&zhida_source=entity)Method for reading fields such as phase separation power.  
   Cross domain data docking: Skyworth Cloud Edge Platform has clear specifications for reporting messages - MQTT transmission Protocol+specific JSON data format, field naming (such as energy\_total, meter\_model, active\_power\_a, etc.) must correspond one-to-one with the platform data model, and the collection side needs to complete field mapping and format conversion on the Gateway edge side.  
   Overseas network and remote O&M: The site relies on the local 4G network in Thailand, and Gateway needs to be adapted to local operator frequency bands (FDD-LTEB1/B3/B5/B8, TDD-LTEB38/B40/B41, etc.); The project site is far away from China, and the debugging is carried out remotely, which requires high equipment remote O&M and remote upgrade capabilities.  
   On site construction conditions are limited: the station distribution room is installed with the cooperation of local electricians and does not have professional debugging capabilities. The equipment must be "ready to use upon power connection" to minimize the workload of on-site construction and debugging.
2. **Technical plan for project implementation**  
   This project adopts our company's "MeterReader photoelectric reading head" and[DAQ-GP-DPU Communication Management Machine](https://zhida.zhihu.com/search?content_id=288225157&content_type=Article&match_order=1&q=DAQ-GP-DPU%E9%80%9A%E8%AE%AF%E7%AE%A1%E7%90%86%E6%9C%BA&zhida_source=entity)”The supporting collection plan. The infrared probe is attached to the EDMI meter's infrared communication window, allowing for non-invasive reading of data from the meter; After DAQ-GP-DPU Gateway completes data parsing and JSON packaging, it reports to Skyworth Cloud Edge Platform via MQTT Protocol on the local 4G network in Thailand.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c5/c511fc2a5bb19043.jpg)
Image: MeterReader photoelectric reading head and communication management machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/91/912e8f86adbe9974.jpg)
Image: Networking architecture (collecting overseas EDMI meters, 4G docking with Skyworth Cloud Edge)  
The main equipment configuration is as follows:
| Serial number | Device Name | Model/Description | quantity | Usage Instructions |
| --- | --- | --- | --- | --- |
| 1 | Photoelectric reading head | MeterReader (Wiegand/485 interface) | Quantity according to the table | Adsorbed to the infrared window of EDMI meter, non-invasive reading of meter data |
| 2 | Edge ComputingGateway | DAQ-GP-DPU (Communication Management Unit) | 1 unit per site | Data parsing, JSON packaging, and reporting to Skyworth Cloud Edge via MQTT over 4G |
| 3 | 4G data card | Thai local operator SIM | 1 sheet per site | Adapt to local FDD-LTE/TDD-LTE frequency bands, wireless backhaul |
**Gateway Key Capability**  
Communication Protocol: Supports MQTT/TCP/UDP/HTTP, built-in Node RED visual programming, and can flexibly customize JSON messages according to platform specifications;  
Network standards: TDD-LTEB34/B38/B39/B40/B41, FDD-LTEB1/B3/B5/B8, covering mainstream 4G frequency bands in Thailand;  
Acquisition interface: 4-channel RS485, RS232, CAN, compatible with multiple meters/devices for access;  
Reliability: Supports network disconnection caching and resending after network recovery, with a working temperature of -40~80 ℃, suitable for on-site environments at overseas sites;  
O&M Capability: Supports remote configuration, remote upgrade, and remote management, meeting the remote O&M needs of cross-border projects.
1. **On site installation, implementation, and debugging**  
   Before the implementation of the project, our company and relevant personnel from Skyworth Thailand completed on-site inspections to confirm the installation location of the meters, the orientation of the infrared window, the power supply and 4G signal situation inside the distribution cabinet. The following are on-site environmental photos of each station.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/31/31b1e4cf05dbb506.jpg)
Image: EDIMk6EGeniUS gateway energy meter inside the station distribution cabinet
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a1902d818392df2.jpg)
Image: Skyworth SEC3000 Microgrid Energy Controller and Site Networking Equipment
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df6607155c0c0be9.jpg)
Image: Site data aggregation cabinet (installation environment for collection and communication equipment)
![图片](https://picx.zhimg.com/v2-5dce3389b8467286720180ff3776ae62_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aa2023fa30c114f2.jpg)
Image: Site factory environment (left) and on-site wireless network information (right)  
**Installation and debugging process**  
On site installation: Align and attach the MeterReader photoelectric reading head to the EDMI meter infrared communication window, and connect the probe lead to the nearby DAQ-GP-DPU Gateway; Gateway Connect the power and connect to the local network. Ordinary electricians can complete the installation without dismantling the meter or modifying the original metering circuit and wiring throughout the process.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/13/135888c3d570e454.jpg)
Image: DAQ-GP-DPU acquisition device installed next to EDMI meter Gateway
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/626e1d3ebad1e71c.jpg)
Image: MeterReader photoelectric reading head aligned with EDIMk6EGeniUS infrared window
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/87/87e79164afa13b4a.jpg)
Image: Overall installation effect of station distribution cabinet
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/02/0273859af0d67afb.jpg)
Image: On site power on debugging
1. **Cross domain data integration and achievement display**  
   During the debugging phase, meter reading parsing and JSON message packaging were completed using the Gateway visual programming environment, and field by field comparisons were made with the Skyworth Cloud Edge Platform data model for confirmation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/91/9190da4cbc4da59b.jpg)
Figure: EDMI meter collection fields and meanings (debugging records)
| field | meaning | field | meaning |
| --- | --- | --- | --- |
| Ftotal | Accumulated electrical energy value (kWh) | actpower | Total active power (W) |
| volA/volB/volC | A/B/C phase voltage (V) | actpowerA/B/C | Active power of phases A/B/C (W) |
| currentA/currentB/currentC | A/B/C phase current (A) | meter\_model | Meter model (such as 2000-6EXX) |
Gateway Assemble meter readings into a specific JSON format according to Skyworth Cloud Edge specifications (key fields include energy\_total cumulative energy, meter\_model meter model, active\_power\_a equal phase power), and report via MQTT Protocol. During the debugging period, check the message content item by item in the Node RED debugging window to confirm that the field values are consistent with the display on the meter LCD.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7b/7bdd758bbb09d4c8.jpg)
Image: Node RED Debugging Window Verify MQTT JSON Report Message  
After the default cloud platform is used for data reporting, the platform side can view the device's online status, cumulative energy, and historical curves through Real-time
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/32/324122cacdbf20d6.jpg)
Image: Default Cloud Platform Device Online Status and Accumulated Energy
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6d/6d7ea6abb119d915.jpg)
Figure: Cumulative Energy Real-time Curve on the Platform
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df356b52630b22a5.jpg)
Figure: Viewing Platform Data Point Curve
1. **Project Highlights and Customer Value**
**6.1 Non invasive overseas meter collection**
By aligning the infrared probe with the EDMI meter's infrared window to read data, there is no need to dismantle the meter or connect it to a secondary metering circuit. The original wiring and metering accuracy of the meter remain unchanged, meeting the safety requirements of overseas stations for gateway meters.
**6.2 Cross domain Protocol docking capability**
Completed EDMI meter reading conversion to MQTT+JSON on the edge side of Gateway, directly connected to the Skyworth Cloud Edge Platform data model, without the need for customers to do secondary development on the platform side, shortening the system debugging cycle.
**6.3 Deployment methods adapted to overseas environments**
Gateway is compatible with the local 4G frequency band in Thailand and supports network interruption and remote O&M; The equipment is ready to install and use, and can be installed on-site by local electricians, reducing personnel and time costs for cross-border projects.
**6.4 replicable overseas project models**
The "Optical Reader+Edge Computing Gateway+MQTT/JSON Cloud Edge Connection" solution formed by this project can be replicated to other overseas sites and similar international meter (EDMI, etc.) collection scenarios, providing a low-cost and fast deployment path for overseas PV power station data return.