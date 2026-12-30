<https://zhuanlan.zhihu.com/p/2033156524680405004>
## As a professional provider of IoT Data Acquisition solution, an expert (professional account) in the industrialIoTData Acquisitionindustry, daq iot, the editor of Shanghai DAQ-IoT Technology Company, would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas. Our company can handle the following common communication interfaces: CAN/RS485/Bus/4~20mA/Profibus/CC Link/HART/IO switch values and other industrialProtocol:
## [modbus](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=modbus&zhida_source=entity) RTU TCP/HJ212/[IEC104](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=IEC104&zhida_source=entity)/DLT645/DLMS/[IEC61850](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=IEC61850&zhida_source=entity)/MQTT, etc
## As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data [acquisition](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
## Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, [CC-Link](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=2&q=CC-Link&zhida_source=entity), HART, digital I/O, etc.
## Industrial Protocols: [Modbus RTU](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fc/fcb27e832785387d.jpg)
### Purpose
Objective and Intended Use:
Automatic Data Collection for:
* Operational energy and water monitoring and reporting
* Tenant sub-metering for internal cost allocation and billing
* Validating energy and water invoices
* Reference data for Sustainability / ESG reporting (e.g. [GHG](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=GHG&zhida_source=entity) Protocol, LEED, IFC)
* Load profiling and consumption trending
### Data Acquisition, Communication and Automation
* All electricity and water meters shall be connected to data gateways.
* Manual meter reading shall not be required during normal operation after installation of smart meters.
* 30-minute interval data shall be automatically transmitted to:
+ A cloud-based data storage platform, or
+ A local server with secure cloud interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/65985ac76a38d2be.jpg)
### LEED Requirement for Energy Meters
Install advanced energy metering for all base building energy sources used by the building. The advanced energy metering must have the following characteristics:
* Meters must be permanently installed, record at intervals of one hour or less, and capable of transmitting data to a remote location
* Electricity meters must record both consumption and demand. Whole-building electricity meters should record the power factor, if appropriate.
* The data collection system must use a local area network, building automation system, wireless network, or comparable communication [infrastructure](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=infrastructure&zhida_source=entity).
* The system must be capable of storing all meter data for at least 36 months
* The data must be remotely accessible.
* All meters in the system must be capable of reporting hourly, daily, monthly and annual energy use.
Install meters for future tenant spaces so that tenants will be capable of independently metering energy consumption for all systems dedicated to their space. Provide a sufficient number of meters to capture total tenant energy use with a minimum of one meter per energy source per floor.
### DAQ-IOT Energy Meter Scope
**Main Meter Requirements:**
Recommended meters shall comply with the following minimum [parameter](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=parameter&zhida_source=entity) requirements:
| Parameter | Requirement |
| --- | --- |
| Accuracy Class | Class 0.5 |
| Data [Transmission](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=Transmission&zhida_source=entity) Interval | TimestampedMinimally 30-min or less |
| Measured Data Points | Active energy (kWh)Active Power (kW)Voltage (V)Current (A)Power Factor |
| Communication Protocol | Wireless communication shall preferably be based on non‑cellular technologies suitable for industrial environments (e.g. [LoRa](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)/LoRaWAN or equivalent). |
| Physical Interface | Wireless communication to gateway; wired pulse / M-Bus / Modbus outputs may be provided as secondary interfaces where available |
| System Integration | Meters shall: [Integrate](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=Integrate&zhida_source=entity) with central/local server every 30minutesMUST wirelessly connect to a gateway or local storage server |
Meters shall be suitable for LV systems operating at approximately 400/415 V, 50 Hz.
All electricity meters shall be CT-operated (1A or 5A secondary). Typical feeder ratings are expected to range from 400 A - 3,200A. CTs shall be specified accordingly where required and included into the BOQ.
Advanced power quality analysis (e.g. [harmonics](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=harmonics&zhida_source=entity), sag/swell, [EN50160](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=EN50160&zhida_source=entity) compliance) is **not required.**
**Sub Meter Requirements:**
Recommended meters shall comply with the following minimum parameter requirements:
| Parameter | Requirement |
| --- | --- |
| Accuracy Class | Class 1 |
| Data Transmission Interval | TimestampedMinimally 30-min or less |
| Measured Data Points | Active energy (kWh)Active Power (kW)Voltage (V)Current (A)Power Factor |
| Communication Protocol | Wireless communication shall preferably be based on non‑cellular technologies suitable for industrial environments (e.g. LoRa/LoRaWAN or equivalent). |
| Physical Interface | Wireless communication to gateway; wired pulse / M‑Bus / Modbus outputs may be provided as secondary interfaces where available |
| System Integration | Meters shall: Integrate with central/local server every 30minutesMUST wirelessly connect to a gateway or local storage server |
Meters shall be suitable for LV systems operating at approximately 400/415 V, 50 Hz.
All electricity meters shall be CT-operated (1A or 5A secondary). Typical feeder ratings are expected to range from 40A - 800A. CTs shall be specified accordingly where required.
### Water Meters
**Main Meter Requirements**
Recommended meters shall comply with the following minimum parameter requirements:
| Parameter | Requirement |
| --- | --- |
| Accuracy Class | R200 (preferred) or minimum R160 |
| Data Transmission Interval | TimestampedMinimally 30-min or less |
| Measured Data Points | Cumulative water volume (m³)Instantaneous flow rate (m³/h or L/min)Meter status / fault flags |
| Communication Protocol | Wireless communication shall preferably be based on non‑cellular technologies suitable for industrial environments (e.g. LoRa/LoRaWAN or equivalent). |
| Physical Interface | Wireless communication to gateway; wired pulse / M‑Bus / Modbus outputs may be provided as secondary interfaces where available |
| System Integration | Meters shall: Integrate with central/local server every 30minutesMUST wirelessly connect to a gateway or local storage server |
**Sub Meter Requirements:**
Vendors shall provide one water meter at each tenant water supply point and other landlord-specified sub-distribution point.
Recommended meters shall comply with the following minimum parameter requirements:
| Parameter | Requirement |
| --- | --- |
| Accuracy Class | R80 / R100 |
| Data Transmission Interval | TimestampedMinimally 30-min or less |
| Measured Data Points | Cumulative water volume (m³)Instantaneous [flow rate](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=2&q=flow+rate&zhida_source=entity) (m³/h or L/min)Meter status / fault flags |
| Communication Protocol | Wireless communication shall preferably be based on non‑cellular technologies suitable for industrial environments (e.g. LoRa/LoRaWAN or equivalent). |
| Physical Interface | Wireless communication to gateway; wired pulse / M‑Bus / Modbus outputs may be provided as secondary interfaces where available |
| System Integration | Meters shall: Integrate with central/local server every 30minutesMUST wirelessly connect to a gateway or local storage server |
Water meters are intended for cold water applications, installed on pressurised HDPE piping. Typical operating pressures are expected to be within standard industrial ranges (e.g. PN10/PN16). Installation [orientation](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=orientation&zhida_source=entity) shall be predominantly horizontal unless otherwise stated.
### Meter Communication Infrastructure
Vendors should also recommend and cost for the following hardware to enable automatic data collection into a server, forming part of the meter communication infrastructure:
* **Meter Gateway(s) / Data Concentrator(s)**  
  Hardware capable of collecting data from multiple smart meters (electricity and/or water) and aggregating such data for onward transmission to a central server, [BMS](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=BMS&zhida_source=entity), or data storage platform.
* **Wireless Communication Equipment**  
  Where meters are required to communicate wirelessly, vendors shall include the necessary communication hardware such as wireless radio modules, modems, antennas, or repeaters to support reliable data transmission between meters and gateways in an industrial environment.
* **Supporting Power and Ancillary Hardware**  
  Any auxiliary power supplies, cabling, mounting accessories, or enclosures required to support continuous operation of the communication infrastructure.
* **Protocol Conversion and Integration Capability**  
  Gateways shall support open communication protocols (e.g. Modbus RTU/TCP) and provide seamless [integration](https://zhida.zhihu.com/search?content_id=274060311&content_type=Article&match_order=1&q=integration&zhida_source=entity) with downstream systems, including local servers, BMS platforms, or cloud-based data lakes.
* **Scalability and Reliability**  
  The proposed meter communication infrastructure shall be scalable to accommodate additional meters in future phases and be suitable for continuous, unattended operation with appropriate data buffering in the event of temporary communication loss.
Vendors shall clearly itemise and price the above components separately from meter hardware, and describe the proposed communication architecture, including data flow from meters to gateways and onward to the central system.