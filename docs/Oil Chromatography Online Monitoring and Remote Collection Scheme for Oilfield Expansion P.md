<https://zhuanlan.zhihu.com/p/2063968142154536126>
## Oilfield expansion project[Online monitoring of oil chromatography](https://zhida.zhihu.com/search?content_id=279724474&content_type=Article&match_order=1&q=%E6%B2%B9%E8%89%B2%E8%B0%B1%E5%9C%A8%E7%BA%BF%E7%9B%91%E6%B5%8B&zhida_source=entity)Modbus 30 point stable acquisition solution,[DAQ-IOT](https://zhida.zhihu.com/search?content_id=279724474&content_type=Article&match_order=1&q=DAQ-IOT&zhida_source=entity) This way of pairing 🛢️
**As a professional provider ofIoT,Data Acquisition, andsolution, the editor ofShanghai DAQ-IoTTechnology Co., Ltd., daq iot, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.**
*As a professional provider of IoT data acquisition solutions, daq-iot, the editor from Shanghai DAQ-IoT Technology Co., Ltd., will introduce the following content here and sincerely welcome everyone to discuss and communicate.*
---
Recently, my colleague brought back a list of oil chromatography online monitoring points for an oilfield expansion project from the project site. After scanning it, I immediately felt confident——**This list is written too skillfully**。
It didn't list a bunch of fancy system terms, but directly threw out the toughest thing:**Modbus Register Address Mapping Table**From the 8 core concentration points of 0018 total hydrocarbons to 002C CO2, and then to the equipment status code in register 55 and the 22 fine alarm bits in register 56. This is not just a table, this is what oilfield customers are looking for**Data integrity,Real-time, and device controllability**The direct request.
> 💡 **Key points highlighted by daq iot editor**When doing oil chromatography online monitoring (DGA), the biggest fear is not lack of data, but inaccurate data, untimely alarms, and inability to find history when the link is broken. This point table corresponds to the core monitoring indicators in the national standard GB/T 7252 "Guidelines for Analysis and Determination of Dissolved Gases in Transformer Oil". Today, let's talk about how to use TERM006TOKEN to "solder" these 30 points into the system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f3/f31abaa79637fc1d.jpg)
## 🔍 First, let's break down: the underlying message behind this point table
Many friends who do integration have headaches when they see Modbus addresses, thinking that as long as they can read numbers, it's enough. But in the oilfield expansion project, every address has its mission:
### 1. Core monitoring area (0018~002C): the lifeline of fault diagnosis
| address | parameter | Fault direction |
| --- | --- | --- |
| 0018​ | Total hydrocarbons | Comprehensively reflect whether there are overheating or discharge faults inside the equipment. |
| 0020​ | H2 (hydrogen gas) | Characteristic gases of partial discharge or oil cracking. |
| 0022​ | CO​ | The key indicators of aging of solid insulation materials (paper, cardboard). |
| 0024​ | CH4 (methane) | The main product of low-temperature overheating (150 ℃ -300 ℃). |
| 0026​ | C2H4 (ethylene) | The characteristic gas of high temperature overheating (>700 ℃). |
| 0028​ | C2H6 (ethane) | The product of medium temperature overheating (300 ℃ -700 ℃). |
| 002A​ | C2H2 (acetylene) | The iconic gas of arc discharge requires extreme attention once it appears. |
| 002C​ | CO2​ | Assist in determining the degree of aging of insulation materials. |
**DAQ-IoT Perspective**These 8 points are“[Three ratio method](https://zhida.zhihu.com/search?content_id=279724474&content_type=Article&match_order=1&q=%E4%B8%89%E6%AF%94%E5%80%BC%E6%B3%95&zhida_source=entity)The basis of calculation. If the collection of Gateway is only a simple transparent transmission and a packet is lost due to network fluctuations, resulting in a missing concentration value, the entire diagnostic logic will fail. What we need is**With verification, cache, and timing**Stable data flow.
### 2. Equipment status area (register 55): Perspective mirror of the process
`0000 初始`、`0001 自检`、`0004 油循环`、`0008 进油`、`0010 脱气`... until `0100 排油`。
**DAQ-IoT Perspective**This is not a simple status display, but**Process cycle monitoring**For example, in `0010 脱气` A prolonged state retention time may indicate a decrease in efficiency or blockage of the degassing system. Our Gateway needs to be able to parse these status bits and draw the process flow diagram of Real-time on the platform side.
### 3. Alarm code area (register 56): 22 security lines of defense
from `0001 载气压力异常` to `0015 油罐温度传感器电流异常`These 22 alarm positions cover four major systems: air, oil, and electrical circuits, as well asSensor.
**DAQ-IoT Perspective**This is the most challenging Gateway**Edge Computing Ability**The place. The traditional polling upload mode has a large alarm delay. We require Gateway to perform local operations on register 56**Bit wise parsing**Once a Bit is set to 1, it immediately triggers an MQTT emergency push instead of waiting for the next polling cycle.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/db/db097a1958d79987.jpg)
---
## 🛠 Solution toGateway: EdgeGateway+Local Cache+Cloud Edge Collaboration
In response to the complex field environment and unstable network in oil fields, we firmly reject the toy style solution of "USB to 485 module+computer" and adopt **[DAQ-GP-DPUIIOT](https://zhida.zhihu.com/search?content_id=279724474&content_type=Article&match_order=1&q=DAQ-GP-DPUIIOT&zhida_source=entity) Edge ComputingGateway**As the core collection unit.
### ① Protocol Layer: Native understanding of Modbus, rejecting "false collection"
OurGatewayhas an industrial grade Modbus stack built-in, perfectly supporting RTU and TCP modes.
* **Accurate mapping**In the Gateway configuration interface, we directly map the 8 16 bit registers 0018~002C (usually of Float type, occupying two 16 bit addresses) to JSON key value pairs. For example:`{"addr":"0018","value":356.7,"unit":"ppm"}`。
* **bit manipulation**Gateway supports registers 55 and 56 **Bit Masking**Function. For example, if we only care about the 0th bit of register 56 (abnormal carrier gas pressure), Gateway can only read the status of that bit, greatly improving communication efficiency.
* **coefficient correction**If the raw data output by the oil chromatography device needs to be multiplied by a coefficient (such as 0.01) to obtain the true concentration, Gateway can be used in**Calculation completed on the edge side**The final engineering quantity value uploaded to the cloud reduces the computing pressure on the cloud.
### ② Storage layer: network interruption and continuous transmission, zero data loss
On the oilfield site, especially in the expansion area, network tug of war is the norm.
* **local storage**DAQ-GP-DPUIOT has built-in 256MB NAND Flash and enables circular storage mode.
* **Continuation mechanism**When network disconnection is detected, Gateway automatically stores the collected 8 gas concentrations, status words, and alarm words in the local database. After the network is restored, Gateway will**Prioritize uploading historical data**Then switch to Real-time upload mode. This ensures that on the platform of the dispatch center, the curve is continuous and there will be no blank space due to the excavation of the optical cable on site.
### ③ Alarm layer: edge triggered, millisecond level response
We configure 22 types of alarms for register 56 on the Gateway side**Event triggering rules**：
* **Instant push**For example: `000A 载气时间异常` or `000B 油桶满告警`， After recognizing the change in position, Gateway does not wait for the polling cycle and immediately sends a RETAIN message to the cloud through MQTT.
* **Graded alarm**Pre set alarm levels in Gateway Firmware. For example,`000D 色谱传感器异常` Defined as a P0 level emergency alarm, directly triggering platform pop ups and SMS notifications; But `000C 气瓶压力低压告警` Defined as a P1 level warning, only recorded and prompted.
### ④ Transport layer: Multi network mutual backup, suitable for oilfield environment
* **Rich interfaces**Provide RS485 (connection to oil chromatography), RJ45 (connection to internal LAN), and 4G (wireless feedback) interfaces.
* **Wide voltage power supply**Supports 9-36V DC wide voltage input, suitable for unstable power supply environments on site.
* **Industrial Quality**Working temperature -40 ℃~85 ℃, IP30 protection, fanless design, dust-proof and corrosion-resistant, perfectly suitable for harsh environments in oilfield metering rooms and gathering stations.
---
## 📊 Technical Deviation Table (point-to-point response)
In order to provide a more intuitive understanding of how our solution meets customer needs, the editor has compiled a simplified technical deviation table:
| Bidding/User Requirement Points | DAQ-IoT Response Plan | corresponding product |
| --- | --- | --- |
| Collect a total of 8 gas concentration registers from 0018-002C | Supports Modbus RTU/TCP precise reading, Float/Long data type conversion, and edge side coefficient correction. | DAQ-GP-DPUIIOT |
| Read the device status code from register 55 | Supports 16 bit unsigned integer reading, bit parsing, and Real-time feedback to equipment sections (degassing, oil inlet, etc.). | DAQ-GP-DPUIIOT |
| Analyze register 56 with a total of 22 alarm bits | Supports bit wise bit level parsing, edge side alarm triggering, and millisecond level MQTT push. | DAQ-GP-DPUIIOT |
| Data stability requirements (resistant to network fluctuations) | Built in 256MB storage, supports network disconnection and data continuity. | DAQ-GP-DPUIIOT |
| System docking requirements | Support MQTT/HTTP/TCP Protocol, JSON format output, seamless integration with SCADA, MES or self built cloud platforms. | DAQ-IOT Platform |
| On site installation and debugging | Rail mounted installation, only requires electrical connection to 485 line on site; The configuration and debugging will be completed remotely by our company. | Technical services |
---
## 🚀 Landing rhythm: simpler than you think
Many customers are concerned about the complexity of oil chromatography docking, but in the DAQ-IoT solution, on-site work is actually very simple:
1. **Pre configuration (remote)**You only need to provide the Modbus Protocol instruction manual for the oil chromatography device (or just use the dot matrix above). Our engineers complete the configuration of Gateway in the background, including address mapping, data type definition, and alarm rule setting.
2. **On site installation (foolproof)**The courier received Gateway, and the on-site electrician connected the RS485 terminal (A/B) of Gateway in parallel to the communication port of the oil chromatography device and connected it to a 24V power supply.
3. **Cloud activation**Gateway is online and automatically connects to the [TERM006TOKEN] IoT platform. You can see the Real-time curve of 0018 total hydrocarbons and the alarm status of register 56 on your computer.
4. **Long term O&M**If new monitoring points (such as micro water H2O) are added in the future, simply modify the configuration in the cloud, and Gateway will automatically synchronize,**No on-site upgrade required**。
> **hot tip**Regarding the points mentioned in the point table `002A C2H2 (乙炔)` This key discharge fault characteristic gas is supported by our system**Mutation alarm**You can set a threshold, for example, if the concentration of C2H2 increases by more than 20% compared to the previous collection, even if it does not exceed the standard, the system will mark it as "suspected abnormal" and remind inspection personnel to pay attention.
**You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! (=^\_^=)**
This plan only requires ordinary workers to connect and install electricity on site, without the need for debugging! We provide free remote guidance, remote configuration and debugging services, and can stably send data to your SCADA system or cloud platform. Free consultation service forIoTsolution!
---
📩 If you also have a similar one on hand**Oilfield expansion, substation O&M, power plant DCS renovation**The project is worrying about holding a PLC/modbus point table like this in your hand. Why don't you send it to us. DAQ-IoT The editor will provide you with a free one**Technical Feasibility Analysis Report**and**Point to point configuration scheme**。
> **Shanghai DAQ-IoTNetwork Technology Co., Ltd. (DAQ-IoT)**  
>  Official website:[www.daq-iot.com](https://link.zhihu.com/?target=https%3A//yuanbao.tencent.com/chat/naQivTmsDa/www.daq-iot.com)  
>  Focusing on industrial IoT Data Acquisition, making the Internet of Things simpler 🌐