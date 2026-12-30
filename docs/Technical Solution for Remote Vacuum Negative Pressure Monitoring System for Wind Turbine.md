<https://zhuanlan.zhihu.com/p/2091600423954158247>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT [data acquisition](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
**I. Project Background and Construction Goals**
**1.1 Project Background**
Resin vacuum infusion and curing processes for wind turbine blades have strict requirements on mold cavity vacuum degree. Vacuum fluctuations and pipeline leaks will directly cause blade quality defects such as bubbles, dry fibers, and uneven wall thickness, leading to material scrap and schedule losses.  
 On-site vacuum pumps are mostly arranged below the platform, so operators cannot intuitively read vacuum operation data, and leak hazards cannot be discovered in time, creating obvious quality risks and safety hazards. The original monitoring means mainly relied on single-point local instruments, lacking distributed multi-point acquisition, centralized large-screen display, and multi-channel alarm notification capabilities; once a leak occurs, locating the point takes a long time.
This project deploys a total of **9 sets [monitoring system](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=%E7%9B%91%E6%B5%8B%E7%B3%BB%E7%BB%9F&zhida_source=entity)** , providing full-coverage monitoring of multiple production molds.
**1.2 Construction Objectives**
1. **24h uninterrupted real-time monitoring**: continuous collection of vacuum degree at all measurement points including mold root, mid-blade, blade tip, leading edge, and trailing edge, with centralized visual display on the on-site large screen;
2. **Multi-level rapid alarm**: when the vacuum degree exceeds the limit,**on-site audible and visual alarm + DingTalk robot remote push alarm**, overall alarm response time ≤10s;
3. **Local configurable management**: complete parameter configuration such as alarm thresholds and acquisition cycle on the on-site touch terminal;
4. **Complete data traceability**: vacuum history data and alarm events are stored locally, supporting export and query, providing original basis for process review and leak cause analysis;
5. **Modular and easy maintenance**: sensors and acquisition modules are standardized; equipment can be quickly disassembled and reused when molds change; sensor faults can be quickly replaced.
**II. Overall System Design Principles**
Given the industrial site environment of wind power workshops with high dust, large temperature spans, and strong electromagnetic interference, the system follows these design principles:
1. **Industrial grade reliability**: on-site equipment operates over a wide temperature range -40°C to +120°C; outdoor/workshop equipment protection rating reaches IP95; anti-vibration and anti-electromagnetic interference;
2. **Low-latency response**: overall delay from abnormal measurement point triggering alarm to DingTalk message push completion ≤10 seconds;
3. **Easy maintenance and reuse**: the whole system adopts a modular architecture, with flexible increase/decrease of measurement points; mold change and disassembly are simple; sensors support quick plug-in replacement;
4. **Good compatibility**: adapts to mainstream mold vacuum pipeline systems in the wind power industry, compatible with 4-20mA analog output vacuum sensors, standard [Modbus RTU](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity) communication protocols;
5. **Edge-local priority**: acquisition, threshold judgment, and alarm logic are completed at the local edge terminal; network interruption does not affect on-site monitoring and audible/visual alarms; after network recovery, historical data is automatically re-uploaded to avoid data loss.
6. **Overall system architecture**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/7710aaf13d14d461.jpg)
The system adopts a classic three-layer architecture:**sensing acquisition layer - control processing layer - alarm and application layer**, relying on Shanghai DAQ-IoT [SC-GP-GW](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=SC-GP-GW&zhida_source=entity) series of general-purpose industrial data acquisition gateways as the core data processing hub, integrating analog acquisition, Modbus bus, edge logic judgment, wireless/wired transmission, local HMI display, and third-party message push; the entire architecture adapts to complex workshop conditions.
1. **Sensing acquisition layer**: distributed [vacuum negative pressure sensors](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=%E7%9C%9F%E7%A9%BA%E8%B4%9F%E5%8E%8B%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity) , collecting vacuum negative pressure physical quantities at each mold point and outputting RS485 industrial standard signals;
2. **Control processing layer**: analog acquisition module + industrial data acquisition gateway + [HMI touch all-in-one machine](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=HMI+%E8%A7%A6%E6%8E%A7%E4%B8%80%E4%BD%93%E6%9C%BA&zhida_source=entity) , completing signal conversion, data parsing, threshold logic calculation, and local data storage; the gateway is responsible for external data forwarding and DingTalk alarm message push;
3. **Alarm and application layer**: on-site audible and visual alarms, local large-screen HMI display, DingTalk robot alarm push; local USB flash drive stores historical data for later export and process analysis.
**IV. Detailed Hardware Solution Configuration**
**4.1 Sensing Acquisition Layer (Vacuum Detection Points)**
Each mold is configured with:**10 vacuum detection points No. 1 and 4 vacuum detection points No. 2, totaling 14 vacuum measurement points**, respectively arranged at key vacuum pipeline positions such as mold root, mid-blade, blade tip, leading edge, and trailing edge.
1. **Industrial absolute pressure vacuum negative pressure sensor**
* Measurement range: covers -10 bar negative pressure range;
* Accuracy: overall accuracy better than 1% FS; 0.3% FS high-precision grade recommended;
* Signal output: 4~20mA current output, resistant to industrial site interference;
* Installation interface: G1/4 standard stainless steel pressure connector, suitable for mold vacuum pipelines;
* Installation requirements: sensor as close to the mold as possible, installation distance ≤1m; vertical installation to prevent liquid accumulation in the pipeline from entering the sensor;
* Matching cable: shielded signal cable; keep ≥30cm spacing from power cables during wiring to reduce data jumps caused by interference.
1. **Analog acquisition conversion unit**  
    Receives multiple 4~20mA signals, converts them into standard Modbus-RTU RS485 bus data output, and connects to the data acquisition gateway; with lightning protection and overvoltage protection, suitable for the strong electromagnetic environment of wind power workshops.
**4.2 Core Hardware of Control and Processing Layer**
Centered on the Shanghai DAQ-IoT SC-GP-GWRTU general-purpose edge data acquisition gateway, paired with an HMI touch all-in-one machine, it realizes integrated local computing, display, storage, and forwarding.
| equipment | Functional Description | Key parameter requirements |
| --- | --- | --- |
| Industrial edge data acquisition gateway (SC-GP-GWRTU) | Connects to RS485 acquisition modules; performs Modbus master polling of measurement points; edge threshold judgment; data forwarding; DingTalk alarm message push; breakpoint resume; web-based remote configuration and debugging | Supports multiple RS485; supports [MQTT](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) /HTTP; supports 4G/Wi-Fi/wired Ethernet; DC9-24V power supply; watchdog and disconnection cache; supports third-party webhook message push |
| HMI-PLC touch all-in-one machine | Local large screen visually displays vacuum values of all measurement points; on-site alarm threshold configuration; audible/visual alarm DO output control; local USB flash drive stores historical data and alarm records; on-site human-machine interaction | Industrial wide temperature; supports local USB storage; supports Modbus communication with the gateway; DO switch output interface; 128G USB flash drive can store more than 3 months of full data |
| 24V [DC switching power supply](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=%E7%9B%B4%E6%B5%81%E5%BC%80%E5%85%B3%E7%94%B5%E6%BA%90&zhida_source=entity) | Provides power for sensors, acquisition modules, gateway, and HMI | Industrial-grade, with overload and short-circuit protection |
|  |
| --- |
**4.3 Alarm and Output Hardware**
1. **On-site audible and visual alarm**: 220V power supply, ≥110dB buzzer volume, strobe warning light, receives HMI/gateway switch output signals, triggers immediately when exceeding the limit; installed near the mold large screen so on-site workers can directly see and hear the alarm.
2. **Alarm push link**: the data acquisition gateway supports HTTP WebHook; when leakage, vacuum over-limit, or communication failure occurs, it automatically assembles an alarm message and pushes it to the DingTalk robot, enabling remote mobile phone reception of alarm messages.
**V. Software Function Design**
The software is divided into **local HMI configuration program** + **edge gateway built-in business logic** two major parts; no complex cloud platform is required to complete the entire monitoring business.
**5.1 HMI Touch All-in-One Configuration Software Functions**
1. **Real-time large-screen monitoring screen**: displays real-time vacuum values of 14 measurement points for each mold by page, distinguishes normal/warning/alarm states by color, and visually distinguishes vacuum measurement points No. 1 and No. 2;
2. **Local threshold configuration function**: on-site operators can directly set upper and lower alarm thresholds for vacuum at each measurement point on the touchscreen without remote computer operation;
3. **Alarm event management**: alarm pop-up prompt, alarm time, measurement point number, and over-limit value records; supports alarm confirmation and alarm history query;
4. **Local data storage**: writes vacuum time-series data and all alarm events to an external USB flash drive; supports exporting CSV history from the USB drive for process review;
5. **IO linkage logic**: after a measurement point exceeds the limit, outputs a DO signal to directly trigger the on-site audible and visual alarm.
**5.2 Built-in Functions of Edge Data Acquisition Gateway (DAQ-IOT Gateway)**
1. Modbus-RTU master, periodically polls all RS485 acquisition modules with millisecond-level acquisition;
2. Disconnection local cache: caches measurement point data during network disconnection, and automatically re-sends after network recovery, without losing alarm and measurement data;
3. DingTalk Webhook alarm push: identifies abnormal events forwarded by HMI or judged locally, assembles alarm content (mold number, measurement point location, real-time vacuum value, alarm type, time), and pushes it to the DingTalk group robot;
4. Supports web-based remote configuration of gateway parameters and remote viewing of gateway online status, convenient for later operation and maintenance;
5. Extensible: later all vacuum data can be synchronously uploaded to a private cloud, third-party platform, factory [MES](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=MES&zhida_source=entity) system.
**5.3 Communication Fault Alarm**
In addition to vacuum over-limit alarms, the system adds communication abnormality alarms; when a measurement point sensor is disconnected or the bus fails, the system also triggers local audible/visual + DingTalk alarms, avoiding the blind spot where “measurement points are offline but there is no prompt”.
**VI. On-site Installation and Commissioning Specifications**
**9.1 Hardware Installation Requirements**
1. **Sensor Installation**: sensors should be as close as possible to the mold vacuum port, distance ≤1m; vertical installation to prevent water/liquid accumulation; G1/4 threads must be well sealed;
2. **Acquisition control box**: the control cabinet is installed at the nearest position on the blade root side of the mold, with acquisition modules, data acquisition gateway, and switching power supply arranged inside; dustproof and waterproof;
3. **Wiring specifications**: all sensors use shielded signal cables, with the shielding layer grounded at one end; spacing between signal cables and strong-current power cables ≥30cm; cables laid along workshop trenches;
4. **Display and alarm equipment**: the HMI display large screen is installed at a high point of the mold for convenient inspection; the audible and visual alarm is fixed around the large screen; control cables are uniformly gathered to the blade root control box of the mold.
**9.2 System Commissioning Process**
1. **Program download and parameter configuration**: download the HMI configuration program, configure each measurement point address and alarm threshold; configure gateway Modbus parameters and DingTalk robot webhook address;
2. **Whole-machine power-on self-check**: check sensor power supply, RS485 bus communication, HMI display, gateway network status, and audible/visual alarm hardware;
3. **On-site accuracy calibration**: use a standard vacuum gauge for on-site comparison calibration, controlling measurement deviation ≤±1kPa;
4. **Data recording test**: the system continuously collects for 30 minutes; check USB history records to confirm that time-series data is completely stored;
5. **Simulated leak alarm test (core)**
* Manually release a small amount of air so that the vacuum degree reaches the alarm threshold; confirm that the on-site audible/visual alarm triggers immediately and the DingTalk group receives the alarm message;
* Simulate sensor disconnection to verify that the communication fault alarm function works normally;
* After the alarm is completed, the on-site touchscreen supports resetting and clearing the alarm.
**VII. Core Advantages of the Solution**
1. **Multi-point distributed monitoring**: one mold monitors 14 points simultaneously, distinguishing vacuum circuit No. 1 and No. 2, changing the traditional single-point monitoring mode; it can directly locate the specific area where leakage occurs and greatly shorten leak troubleshooting time;
2. **Multi-level alarm and rapid response**: local audible/visual alarm + DingTalk remote push dual alarms, alarm delay ≤10 seconds; early leakage can be identified;
3. **Complete data traceability**: time-series vacuum curves and all alarm events are stored locally on the USB drive, providing real original data for infusion process optimization and quality defect review;
4. **Reusable equipment and strong scalability**: modular design, measurement point count can be increased or decreased as needed; mold change disassembly is convenient; the entire hardware can be reused among different molds, reducing total project investment;
5. **Edge-localized operation**: disconnection from the external network does not affect on-site monitoring and alarms; after network recovery, data is automatically re-uploaded, adapting to workshop conditions with unstable factory networks;
6. **Open and compatible**: the whole system does not lock into a single brand of sensors and acquisition hardware; all use standard Modbus and 4-20mA industrial general interfaces, with broad choices for later spare parts procurement.
**VIII. Project Implementation Process**
1. **Equipment procurement and cabinet integration**: procurement of vacuum sensors, acquisition modules, data acquisition gateway, HMI all-in-one machine, power supply, and alarm devices; complete control cabinet internal wiring, HMI configuration development, and gateway parameter pre-configuration;
2. **On-site construction, installation and commissioning**: install and wire sensors, control cabinets, large screens, and audible/visual alarms at the workshop site; carry out calibration and full-process simulated leak alarm tests;
3. **Operation and maintenance training**: provide operation training for production and equipment maintenance personnel, including threshold modification, alarm confirmation, USB history data export, and simple troubleshooting;
4. **Project delivery**: deliver complete [Technical Documentation](https://zhida.zhihu.com/search?content_id=285012219&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E6%96%87%E6%A1%A3&zhida_source=entity) : wiring drawings, configuration instructions, and operation and maintenance manual.
**IX. Later Extensible Capabilities (Optional)**
Relying on the platform docking capability of the Shanghai DAQ-IoT industrial gateway, the project can expand functions as needed later:
1. Concentrate all vacuum data of 9 sets of molds to the cloud, and view the vacuum operation status of all molds in the plant via web/mobile;
2. Dock with the factory MES system, bind vacuum process data with blade production work orders, and realize work-order-vacuum data associative traceability;
3. Add data analysis, automatically count the vacuum decay rate during the pressure holding stage, assist in judging pipeline health, and realize preventive maintenance.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/75/75e586f210cb354f.jpg)