<https://zhuanlan.zhihu.com/p/2116981027394667238>
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data acquisition, the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
Mail:export@daq-iot.com
*Product Technical Specification*
| Document Number | DAQ-IOT-AC4G-SP-01 |
| --- | --- |
| Product model | [DAQ-GP-AC4G](https://zhida.zhihu.com/search?content_id=289720568&content_type=Article&match_order=1&q=DAQ-GP-AC4G&zhida_source=entity) |
| Document version | V1.0 |
| Compilation unit | Shanghai DAQ-IoTNetwork Technology Co., Ltd |
| Preparation Date | December 2026 |
---
## 1 Product Overview
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cd/cd975eda1a78222e.jpg)
DAQ-GP-AC4G is an industrial grade 4G/WiFi cloud box developed byShanghai DAQ-IoTTechnology Co., Ltd. for the conversion ofData AcquisitionandProtocolin screw air compressors. The device reads the operating data of the air compressor main control through RS485 or CAN bus, and uploads it to the 4G Cat.1 or WiFi network[IoTcloud platform](https://zhida.zhihu.com/search?content_id=289720568&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Simultaneously outputting standards locally [Modbus RTU](https://zhida.zhihu.com/search?content_id=289720568&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)For direct reading by DCS, PLC, SCADA, MES and other systems. The whole machine is designed to be installed on a 35 mm guide rail and can be directly installed inside the air compressor control box or air compressor station control cabinet.
The device is in a bypass position on the acquisition link, only reading the operating data provided by the air compressor controller to the outside world, without intervening in the protection and interlocking logic of the air compressor, and without modifying the original control program. The local operation mode, safety protection, and fault shutdown behavior of the renovated air compressor are consistent with those before the renovation, which is particularly crucial for the intelligent upgrade of existing equipment.
Configuring a cloud box completes the data upload of a single air compressor to the cloud; After multiple devices are connected to the same platform, centralized monitoring, multi machine joint control, and energy consumption accounting of the air compression station can be achieved. The equipment is suitable for the digital matching of newly built air compressor stations and also for the retrofit of in-service air compressors.
## 2 Working principle and system composition
### 2.1 Data Link
The air compressor controller provides operating parameters to the outside world through RS485 or CAN bus. The cloud box parses data frames according to the controller Protocol, completes unit conversion, status determination, and data caching locally, and then uploads them to the cloud platform in an encrypted manner through 4G/WiFi network. The cloud platform completes storage, curve drawing, alarm determination, and multi machine joint control strategy issuance. The same data can be output locally via the second RS485 channel in Modbus RTU slave mode for the on-site control system to read.
The two data paths are independent of each other: when the 4G link is abnormal, the local Modbus output is not affected; When the local control system is not connected, cloud monitoring runs as usual.
### 2.2 Components
The whole machine consists of a main control unit, a 4G communication module, two isolated RS485 interfaces (acquisition port and forwarding port), an optional CAN interface, a local storage unit, a wide voltage power module, and a status indicator unit. The panel is equipped with four sets of indicator lights for power, network, communication, and alarm, which can be used on site to determine whether the device is powered on, registered to the network, in communication with the controller, and whether there is an alarm.
### 2.3 Protocol Adaptation Method
Different brands and generations of air compressor controllers use their own private communication Protocol, and the cloud box has a built-in Protocol library that matches controller brands and models, covering[Pratt&Whitney MAM Series](https://zhida.zhihu.com/search?content_id=289720568&content_type=Article&match_order=1&q=%E6%99%AE%E4%B9%90%E7%89%B9+MAM+%E7%B3%BB%E5%88%97&zhida_source=entity), as well as Atlas Copco, Bolet, Lingefeng, Quincy Fiac、[ABAC](https://zhida.zhihu.com/search?content_id=289720568&content_type=Article&match_order=1&q=ABAC&zhida_source=entity) Waiting for controllers equipped with mainstream models. For controllers not included in theProtocollibrary, the register point table can be configured according to the communicationProtocolmanual provided by the manufacturer without changing the controller program.
The acquisition process only involves read register operations for the controller. Remote start stop, add/unload, and other write operations are disabled by default when leaving the factory. They need to be separately enabled on the platform according to account permissions and confirmed on-site that the device is in a state that allows remote operations.
## Specification 3 Hardware
Table 1 Main Hardware Specifications
| project | Specification |
| --- | --- |
| Product model | DAQ-GP-AC4G |
| Wireless standard | 4G Cat.1， Support domestic operator networks and overseas multi band versions |
| antenna | External antenna, SMA interface, can be led outside the cabinet or inside the cabinet door |
| Collection Interface | RS485（A/B）， Optoelectronic isolation, supporting 1200-112200 bps |
| extended interface | CAN bus interface (optional, compatible with CAN Protocol models) |
| Forwarding interface | RS485, Modbus RTU slave, configurable point table |
| power supply | DC 9-30V wide voltage input, typical 12V/24V |
| Power consumption | Low power design, long-term online operation inside the cabinet (reference value of about 2 W) |
| local storage | Built in storage, supports network disconnection caching and post recovery retransmission |
| Operating temperature | -20 ℃~+70 ℃ (industrial grade wide temperature range) |
| Installation method | Installation of 35mm DIN rail buckle |
| Shell and Protection | Flame retardant engineering plastic shell, installed inside the cabinet |
| status indicator | Power supply, network, communication, alarm |
| configuration method | Web page configuration, platform remote parameter distribution, remote upgrade |
Note: Power consumption and operating temperature are reference values based on the overall design of the machine, and specific factory test data shall prevail; Confirm the overseas version frequency band and certification according to the ordering requirements.
## 4. Collecting parameters
The parameters collected by the cloud box depend on the point table provided by the air compressor controller to the outside world. The following table shows the parameter range that can be read by common models. The actual available parameters shall be based on the on-site controller model and the Protocol point table.
Table 2 Typical Collection Parameters
| parameter category | Collect content | Usage Instructions |
| --- | --- | --- |
| Operating status | Loading, unloading, no-load, shutdown, fault, remote/local | Restore the operating conditions of the equipment and calculate the loading rate |
| pressure | Exhaust pressure, system pressure set value | Judging gas supply capacity and pipeline pressure fluctuations |
| temperature | Exhaust temperature, engine temperature | Overtemperature warning, assisting in determining cooling and lubrication status |
| time | Duration of this run, cumulative running time, loading time | Maintenance cycle reminder and operational efficiency analysis |
| electrical | Motor current and load rate | Assess load level and identify no-load operation |
| Alert | Fault codes and maintenance reminders | Remote fault push, reducing downtime for handling |
| valve component | IGV valve position, BOV valve status, fan status | Some models are readable and used for analyzing the adjustment process |
| energy consumption | Host current and power (equipped with CT transformer) | Calculate gas electricity ratio in conjunction with gas production |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/28/282d1e8aeb9411f5.jpg)
## 5 Functional Features
### 5.1 Protocol Adaptation and Data Acquisition
Built in multi brand air compressor controller library Protocol, can be adapted by selecting according to brand and model. Private Protocol is converted into a unified data model within the device, and there is no need to worry about controller differences between the upper platform and local system. On site, only two RS485 wires are connected to the power supply, without changing the wiring logic of the controller.
### 5.2 Cloud Monitoring and Alarm
After uploading the data to the cloud platform, the Real-time parameters, operating curves, and historical records can be viewed in the web backend and mobile end. Users can customize alarm conditions, and push notifications according to the set method after triggering events such as overheating, overpressure, fault shutdown, and maintenance expiration. Historical data supports exporting by time period for monthly energy consumption statistics and operational analysis.
### 5.3 Remote Operation and Permission Management
Platform authorization based on account classification: ordinary accounts can only view data; O&M account can perform fault reset and parameter viewing after authorization; Remote start stop and loading/unloading operations are disabled by default and must be enabled by the administrator with a trace of the operation. All remote operations record the operator, time, and content of the operation for easy traceability afterwards.
### 5.4 Multi machine Joint Control
After multiple air compressors are connected to the same platform, they can be switched in two strategies: time priority or sequential priority, to balance the cumulative running time of each unit and reduce the situation of multiple units being unloaded at the same time. The joint control strategy is configured and issued on the platform side, and the cloud box is only responsible for execution and status feedback. Strategy adjustments do not require on-site deployment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/83/83ebd09c493dc29e.jpg)
### 5.5 Local System Integration
The second RS485 output is in standard Modbus RTU slave mode, and the register address table is provided with the device. The existing DCS, PLC, SCADA or MES in the factory can simply read the data from the air compressor according to the point table and integrate it into the original monitoring screen, without waiting for cloud data or changing the existing system architecture.
### 5.6 Edge Computing and Network Interruption Continuation
Cloud Box completes preprocessing such as idle time statistics, cumulative energy consumption per unit, and gas electricity ratio calculation locally, and only uploads processing results and key curve points to reduce platform load and traffic consumption. During network interruption, data is written to local storage, and after network recovery, it is automatically replenished in chronological order to ensure continuous operation records.
### 5.7 Open Interface
The cloud platform provides interfaces to push device data to customer owned platforms, group energy management systems, or third-party platforms. Interface documents are provided with the project.
## 6 Typical Application Scenarios
Table 3 Typical Application Scenarios
| scene | Application method |
| --- | --- |
| Digital transformation of air compression station | Multiple air compressors are connected to the same platform for centralized monitoring of operating status and energy consumption, and combined with joint control strategies to reduce no-load losses |
| Remote after-sales service for air compressor O&M | Whole machine manufacturers and agents view user device operation data through the platform, and faults are discovered before repairs are reported, reducing the number of on-site visits |
| Air compressor leasing and contract energy management | Calculate costs based on actual operating hours and gas production, with the lessee and user sharing the same operating record |
| Compressed air energy consumption accounting | Equipped with CT transformers to collect the power of the host and compare it with the gas production to calculate the gas electricity ratio, providing a data baseline for energy-saving renovation |
| Export supporting projects | The overseas version is selected according to local frequency bands and certification requirements, supports remote debugging and parameter distribution, and reduces cross-border service costs |
## 8 Installation and Debugging
### 8.1 Installation location and power supply
The cloud box is installed on a 35 mm guide rail inside the air compressor control box or air compressor station control cabinet, avoiding strong interference sources such as frequency converters and contactors. The antenna is led to the non-metallic area outside the cabinet or inside the cabinet door. The power supply is taken from the DC 24V or DC 12V power supply inside the cabinet. Before connecting, confirm that the voltage is within the range of 9-30V and verify the polarity and grounding.
### 8.2 Wiring Points
RS485 uses shielded twisted pair cables, with A/B polarity not reversed, and the shielding layer is grounded at one end. When the bus length exceeds 50 meters or there are many connected devices, terminal resistors should be installed at the end of the bus. When multiple controllers share a bus, the addresses of each station must not conflict. The CAN interface model should be wired according to the CAN-H and CAN\_L defined by the controller manufacturer, and the terminal resistance configuration should be confirmed.
### 8.3 Parameter Configuration
After the first power on, you can contact our engineers to configure the controller brand and model, communication parameters (baud rate, data bits, parity bits, station number), upload cycle, APN, and platform address through the website. After the configuration is completed, the device automatically registers with the platform, adds the corresponding device to the platform device list, and binds customer and site information.
### 8.4 Cloud Verification
Observe the status of the network light and communication light on the panel, log in to the platform to confirm that the device is online, the parameter refresh is normal, and the values are consistent with the controller panel display. Simulate triggering the alarm function and confirm that the pushed object and content are correct. After the above confirmation, it will be delivered for use.
## 9 Ordering Information
Table 5 Models and configurations
| Ordering model | Main Configuration | Suitable occasions |
| --- | --- | --- |
| DAQ-GP-AC4G | 4G Cat.1， Dual RS485, rail installation | Conventional screw air compressor data uploaded to the cloud |
| DAQ-GP-AC-modbus | On the basis of the above, add CAN interface, convert to modbus Protocol, and adapt to Atlas air compressor | Controller models that only provide CAN communication |
| DAQ-GP-AC4G-E | Overseas frequency band version, certified and configured according to the target market | Export supporting projects |
Please indicate the brand of the air compressor, controller model, communication interface type and quantity, and whether CT transformers and distribution boxes are required when placing an order. The annual data card is provided with the device and can be renewed upon expiration.
## 10 Technical Services
The company provides selection consultation, Protocol adaptation confirmation, remote debugging, and on-site technical support. The warranty period and after-sales terms of the equipment shall be executed in accordance with the purchase contract. For controllers not yet included in theProtocollibrary, after the customer provides theProtocolcontroller communication manual, the company completes the point table configuration and issues a test record.