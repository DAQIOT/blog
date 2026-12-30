<https://zhuanlan.zhihu.com/p/2043049303099299703>
**[DAQ-GP-Inverter4G](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=DAQ-GP-Inverter4G&zhida_source=entity) Multi channel forwarding technology solution for inverter Data Acquisition**
1. **Solution Overview**
**1.1 Project Background**
Currently,PV power stationcommonly uses original factory matching collection sticks to report data to the brand's own cloud platform for remoteO&M, fault diagnosis, and quality assurance services. But the original platform has extremely strong data closure and cannot directly connect with enterprises[Energy Management System](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E8%83%BD%E6%BA%90%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)（EMS）、 Third party PV monitoring platform, government energy consumption supervision platform, electricity sales trading platform and other external systems.
If the original collection rod is directly removed or replaced, it will**Permanent loss of remote O&M access and equipment warranty services from the original factory**The traditional broken line parallel acquisition scheme is prone to problems such as RS485 bus conflicts, data packet loss, and factory communication anomalies, posing significant risks.
**1.2 Core Design Objectives**
[Shanghai DAQ-IoT Network Technology](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80&zhida_source=entity)The plan is based on**DAQ-GP Inverter 4G Intelligent Data Acquisition Terminal**, using**Non invasive series conversion+bus parallel monitoring**Technology, implementation:
* ✅ **100% retention of original factory links**: Do not modify any existing circuits, do not replace original acquisition rods, do not interfere with factory data reporting and remote control
* ✅ **Plug and play extension 485**Directly lead out an independent RS485 interface through a dedicated three-way adapter, without the need for broken wiring
* ✅ **Stable integration with third-party platforms**Convert inverter data to standard Protocol and forward it to any designated third-party platform
* ✅ **Industrial grade reliability**Wide temperature and pressure range, anti-interference design, suitable for complex outdoor environments PV power station
* ✅ **Zero configuration rapid deployment**Built in mainstream inverter Protocol library, ordinary electricians can complete installation in 5 minutes
**1.3 Core highlights of the plan**
* **Completely transparent access**The original factory system is unable to detect the presence of newly added devices, which does not affect any original factory functions and warranty
* **No bus conflict risk**Adopting a passive listening priority mechanism to avoid communication competition with the original collection stick from the root Shanghai DAQ-IoT network technology
* **Full brand compatibility**: Supports over 98% of mainstream PV inverter brands and models on the market
* **Multi channel independent forwarding**Can independently distribute data to up to 5 third-party platforms simultaneously
* **Shanghai DAQ-IoT Network Technology's Ground Data Cache**Automatically cache historical data for ≥ 30 days in case of network interruption, resume breakpoint transmission after recovery
**2、 Core Product Introduction: DAQ-GP Inverter 4G Intelligent Acquisition Terminal**
**2.1 Product Appearance and Interface Description**
Shanghai DAQ-IoT Network Technology's products are**Special three-way adapter**and**4G intelligent collection host**Composed of two parts, perfectly matching the installation method shown in the diagram:
* **Special three-way adapter**One end is connected to the RS485 interface of the inverter, the other end is connected to the original acquisition rod, and an independent RS485 signal line is led out from the side to the acquisition host
* **4G intelligent collection host**Industrial grade metal casing, built-in 4G full network module and Protocol parsing engine
**2.2 Hardware Technical Parameters**
| parameter item | technical indicators |
| --- | --- |
| Product model | DAQ-GP-Inverter4G |
| Collection interface | 1-channel optoelectronic isolation RS485 (A/B/GND) |
| communication interface | 4G full network (China Mobile/China Unicom/China Telecom)+optional WiFi/Ethernet |
| power input | DC9-36V wide voltage, can be directly powered from the inverter auxiliary power supply, power consumption ≤ 3W |
| data caching | 16MB Flash， Can cache historical data for ≥ 60 days (with a 5-second reporting interval) |
| Working environment | -40 ℃~+85 ℃, IP30 protection (indoor), optional IP65 outdoor waterproof shell |
| Degree of protection | 1500V photoelectric isolation+power isolation, anti-static ± 15kV |
| Installation method | Rail mounted or wall mounted installation |
| size | 100mm × 85mm × 30mm (excluding antenna) |
**2.3 Core functional characteristics**
* Built in Huawei, Sunshine, Jinlang, Gudewei[GoodWe](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E5%8F%A4%E7%91%9E%E7%93%A6%E7%89%B9&zhida_source=entity)Waiting for 20+brands and 300+models of inverters private Protocol library
* support [Modbus RTU](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)/TCP、[MQTT v3.1](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=MQTT+v3.1&zhida_source=entity)/V5.0, HTTP/HTTPS, JSON and other standards Protocol
* Support custom data point filtering, scaling, offsetting, and format conversion
* Support remote configuration OTAFOTA、 Equipment status monitoring
* Support inverter fault alarm, communication abnormality alarm, and data over limit alarm
* Support breakpoint continuation, data supplementation, heartbeat detection, and automatic reconnection
**3、 Overall System Design**
**3.1 System topology structure (fully corresponding to the illustrated scheme)**
| Inverter equipment ↓ [Dedicated three-way adapter] ← → Original acquisition rod ← → Original factory cloud platform (100% retention of all functions) ↓ DAQ-GP Inverter 4G intelligent acquisition terminal ↓ Third party platform 1 (enterprise EMS/SCADA system) ↓ Third party platform 2 (government energy consumption supervision platform) ↓ Third party platform N (any designated platform) |
| --- |
**3.2 Working principle**
The RS485 bus adopts a multi master and multi slave topology structure, supporting the simultaneous mounting of multiple devices. Shanghai DAQ-IoT Network Technology's solution passed**Special three-way adapter**Simultaneously branch the RS485 signal of the inverter to the original acquisition rod and DAQ-GP Inverter 4G terminal without attenuation:
1. **The original factory link is completely independent**The original collection stick maintains its original working mode, communicates normally with the inverter, and reports data to the original platform. All remote O&M, fault diagnosis, and FOTA functions from the original factory are not affected in any way
2. **DAQ-GP Inverter 4G Passive Monitoring**The terminal defaults to using**Pure passive monitoring mode**Without sending any commands to the bus, only Real-time captures the communication data packets between the original acquisition rod and the inverter, and parses all operating parameters
3. **Intelligent time-sharing polling backup**Enable only when some brands' encryption Protocol cannot obtain all data through monitoring**Bus idle detection polling mode**Only send query instructions during the communication gap of the original collection rod, completely avoiding conflicts
4. **Protocol Conversion and Forwarding**The terminal converts the parsed inverter data into the standard format required by the third-party platform and forwards it to the designated server through 4G network
**4、 The core technical guarantee for zero impact on the operation of the original factory**
This is the core advantage ofShanghai DAQ-IoT's solution that distinguishes it from all other collection solutions, ensuring absolute security of the original factory system through four layers of technical protection:
**4.1 Hardware level dual electrical isolation**
The RS485 interface of DAQ-GP Inverter 4G adopts**1500V photoelectric isolation+DC-DC power isolation**Dual design:
* Completely isolate the electrical connection between the newly added equipment and the original factory bus, so that even if there is a short circuit, burn out or other fault in the acquisition terminal, it will not damage the inverter or original acquisition rod in reverse
* Block common mode interference and ground loop interference to ensure the stability and reliability of original factory communication
* Complies with the PV power station electrical safety regulations and has passed CE and FCC electromagnetic compatibility certifications
**4.2 Pure passive listening priority mechanism**
* **Default working mode**After the terminal is powered on, it automatically enters pure passive monitoring mode, does not send any data frames, and only exists as a bus "spectator"
* **No communication competition**Avoiding the risk of bus conflict with the original acquisition rod from the root Shanghai DAQ-IoT network technology, the original system cannot detect the presence of newly added devices
* **Data integrity assurance**Can parse all data points queried by the original collection rod, including Real-time power, power generation, voltage, current, temperature, fault codes, etc
**4.3 Intelligent bus idle detection technology**
When the active polling mode is enabled (only for partial encryption Protocol):
* Built in high-precision bus idle detection algorithm, Real-time monitors bus status
* Send query commands only during the gap between two communications of the original collection rod (usually ≥ 500ms)
* Once the bus is detected to be occupied, immediately pause sending and wait for the next idle cycle
* The polling interval can be configured (recommended to be ≥ 30 seconds, much longer than the original factory polling interval of 1-5 seconds)
**4.4 Professional impedance matching design**
Special three-way adapter built-in**Signal amplification and impedance matching circuit**：
* Ensure that the two signals are transmitted without attenuation or distortion
* Avoid signal reflection and error caused by mismatched bus impedance
* Supports RS485 communication distance of up to 1000 meters
**5、 Mainstream brand inverter adaptation list**
DAQ-GP Inverter 4G has a built-in full brand inverter library Protocol, supporting plug and play:
| brand | Representative model series | Support Protocol | Number of collection points | Plug and Play |
| --- | --- | --- | --- | --- |
| Huawei | SUN2000 full series (household/commercial/centralized) | Private Protocol+Modbus RTU | 150+ | ✅ |
| Sungrow Power Supply | SG, SH, SP full series | Private Protocol | 120+ | ✅ |
| [Jinlang Technology](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E9%94%A6%E6%B5%AA%E7%A7%91%E6%8A%80&zhida_source=entity) | GCI, G3, G4, G6 full series | Modbus RTU | 100+ | ✅ |
| Goodwell | GW, DT, DS, HT full series | Modbus RTU | 95+ | ✅ |
| GoodWe | MAX, MIN, MAC, MID full series | Private Protocol | 110+ | ✅ |
| [Shangneng Electrical](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E4%B8%8A%E8%83%BD%E7%94%B5%E6%B0%94&zhida_source=entity) | SP, SC, ST full series | Modbus RTU | 90+ | ✅ |
| [Special Transformer Electrician](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E7%89%B9%E5%8F%98%E7%94%B5%E5%B7%A5&zhida_source=entity) | TS, TC, TL full series | Modbus RTU | 85+ | ✅ |
| [Chint Power](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E6%AD%A3%E6%B3%B0%E7%94%B5%E6%BA%90&zhida_source=entity) | CPS, CHS full series | Modbus RTU | 80+ | ✅ |
| other brands | All inverters that support RS485 communication | Customizable Protocol | On demand development | 3-5 working days |
**6、 Detailed installation and deployment guide (fully corresponding to the illustrated operation)**
**6.1 Preparation before installation**
* Tool: A Phillips screwdriver
* Confirm that the inverter model is compatible with DAQ-GP Inverter 4G
* Confirm that the installation location has a good 4G signal (recommended signal strength ≥ -80dBm)
**6.2 Installation steps for a single household inverter (completed in 5 minutes)**
1. **Safe power outage**Disconnect the AC side circuit breaker of the inverter, then disconnect the DC side circuit breaker, and wait for 5 minutes to ensure that the equipment is completely discharged
2. **Adapter installation**：
* Gently unplug the original collection stick from the RS485 interface of the inverter
* Insert the upper interface of the dedicated three-way adapter into the RS485 interface of the inverter
* Insert the original collection stick into the lower interface of the three-way adapter
* Confirm that all interfaces are securely plugged in without any looseness
1. **Collecting terminal wiring**：
* Connect the RS485 wire from the side of the three-way adapter to the terminals of DAQ-GPInverter4G: A to A, B to B, and GND to GND
* Power wiring: prioritize taking power from the DC12V/24V auxiliary power terminal of the inverter; If there is no auxiliary power supply, use the matching DC12V power adapter
1. **Antenna installation**Tighten the 4G omnidirectional antenna and place it in a location with good signal (avoiding metal obstruction)
2. **Power on test**：
* Close the DC side circuit breaker of the inverter first, and then close the AC side circuit breaker
* Power on DAQ-GP Inverter 4G and observe the status of the indicator light:
* Power light (PWR): Constant light indicates normal power supply
* 4G light (NET): flashing indicates normal network connection
* Collect light (COL): Flashing indicates that data is being collected
1. **Platform Configuration**：
* Log in to the Device Management platform through a mobile app or website
* Select the corresponding inverter brand and model
* Fill in the server address, port, device number, Protocol type and other parameters of the third-party platform
* Enable 'Passive Listening Mode' (default enabled)
1. **data validation**：
* Simultaneously log in to both the original factory platform and third-party platforms
* Confirm that the data on both sides is consistent and there is no delay
* Confirm that all functions of the original platform (remote control, fault alarm, FOTA, etc.) are functioning properly
**6.3 Installation of multiple industrial and commercial inverters**
1. Find any node on the original RS485 bus (usually on the inverter side or the original concentrator side)
2. Connect the RS485 line of DAQ-GP Inverter 4G in parallel to the bus (A to A, B to B, shielding layer single ended grounded)
3. The remaining steps are the same as the household installation process
4. When configuring the terminal, select "Multi machine Cascade Mode" and set the address range of the inverter slave station
**7、 Data forwarding and platform integration instructions**
**7.1 Supported ForwardingProtocol**
* IoTProtocol: MQTT v3.1, MQTT v5.0 (supports SSL/TLS encryption)
* Industrial Protocol: Modbus TCP, OPC UA
* Universal Protocol: HTTP/HTTPS, WebSocket, JSON
* Customization Protocol: Private Protocol can be developed according to the requirements of third-party platforms
**7.2 Mainstream third-party platforms supported**
* Cloud platform:[Huawei Cloud](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E5%8D%8E%E4%B8%BA%E4%BA%91&zhida_source=entity)Alibaba Cloud, Tencent Cloud, Baidu AI Cloud[AWS](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=AWS&zhida_source=entity)
* Energy management systems: various enterprise EMS, SCADA systems, BMS systems
* Government platforms: online monitoring platforms for energy consumption and carbon emissions in various regions
* PV O&M Platform:[Sunshine Cloud](https://zhida.zhihu.com/search?content_id=275705443&content_type=Article&match_order=1&q=%E9%98%B3%E5%85%89%E4%BA%91&zhida_source=entity)Third party O&M platforms such as Jinlang Cloud and Gudewei Cloud
* Electricity sales trading platform: various electricity trading center platforms
**7.3 Data forwarding configuration**
* Customizable data reporting interval (adjustable from 1 second to 1 hour)
* Customizable reporting data points, only forwarding data required by third-party platforms
* Support data preprocessing: unit conversion, range scaling, offset correction, data filtering
* Support batch device configuration and management, suitable for large-scale power plant deployment
**8、 Comparison of program advantages**
| Comparison item | DAQ-GP Inverter 4G Solution | Replacing the original collection stick solution | Traditional line breaking collection scheme |
| --- | --- | --- | --- |
| Impact of original factory platform | Completely unaffected, retaining all functions and warranty | Completely lose the original factory platform and warranty | Easy to cause bus conflicts, leading to abnormal factory data |
| Installation difficulty | Plug and play, completed in 5 minutes without breaking the cable | The original equipment needs to be dismantled, and the wiring is complex | Wiring needs to be broken, which poses a safety hazard |
| Bus conflict risk | Zero risk (passive monitoring mode) | None | High risk |
| Brand compatibility | Built in 300+models Protocol, identifying different brands | Only supports third-party collectors from a single brand | Need to develop Protocol independently, poor compatibility |
| Data reliability | Shanghai DAQ-IoT NetEase Technology can customize cache for 60 days+breakpoint resume | Dependent on third-party platforms, without Shanghai DAQ-IoT technology's local cache | No cache, network interruption, data loss |
| scalability | Supports up to 5 platforms to forward simultaneously | Only supports a single platform | Only supports a single platform |
| Maintained as Shanghai DAQ-IoT Network Technology | Remote configuration upgrade, no on-site maintenance required | Equipment needs to be replaced on site due to malfunction | Difficulty in troubleshooting |
**9、 Common problem troubleshooting**
1. **Abnormal data on the original factory platform**
* Check if the three-way adapter is securely plugged in and if the contact is good
* Confirm that DAQ-GP Inverter4G has enabled 'passive listening mode' and disabled active polling
* Check if the RS485 wiring is correct and if A/B is connected incorrectly
* Restart the original collection stick and inverter
1. **Third party platforms cannot receive data**
* Check the 4G signal strength and replace the high gain fiberglass antenna when the signal is weak
* Confirm that the third-party platform server address, port, and device number are configured correctly
* Check if the inverter brand and model are selected correctly, and if Protocol matches
* Check the device logs to confirm if the data was collected properly
1. **Inconsistent data between the two platforms**
* Check if the data reporting interval is set reasonably (it is recommended to maintain consistency with the original factory)
* Confirm that the scaling ratio and offset configuration of the data points are correct
* Restart DAQ-GP Inverter 4G and resynchronize historical data
1. **Bus interference issue**
* Use shielded RS485 wire (RVSP 2 × 0.75mm ²), with the shielding layer grounded at one end
* The communication line should be kept away from strong electrical lines (such as AC output lines, PV DC lines), with a parallel distance of ≥ 30cm
* Add a 120 Ω terminal resistor at the end of the bus
**10、 After sales service and support**
* provide**1-year free warranty**Lifetime technical support
* Free update service for mainstream brand inverters Protocol
* Free remote debugging and configuration guidance provided
* We can provide customized Protocol development and platform integration services
* Batch projects can provide on-site installation guidance and technical training
* 24/7 technical support hotline, response within 1 hour