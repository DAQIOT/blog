<https://zhuanlan.zhihu.com/p/2119778547288090332>
## Monitoring system for bearing status and shielding sleeve leakage of pump in storage tank area[Technical Solution](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E6%96%B9%E6%A1%88&zhida_source=entity)
**Compilation unit:** [Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)  
**Date:** December 2026
### 1、 Project Background and Requirements Analysis
### 1.1 Policy and Standard Background
According to the Emergency Management Department's release《[Guidelines for Safety Risk Investigation and Management of Hazardous Chemical Enterprises](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=%E5%8D%B1%E9%99%A9%E5%8C%96%E5%AD%A6%E5%93%81%E4%BC%81%E4%B8%9A%E5%AE%89%E5%85%A8%E9%A3%8E%E9%99%A9%E9%9A%90%E6%82%A3%E6%8E%92%E6%9F%A5%E6%B2%BB%E7%90%86%E5%AF%BC%E5%88%99&zhida_source=entity)》And relevant regulatory requirements,[AQ 3063-2015](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=AQ+3063-2015&zhida_source=entity)Article 6.2.2.2 and 6.2.2.3 of the Design Specification for Automation Control Systems in Chemical Enterprises clearly stipulate that:
**(1) Remote vibration monitoring should be installed for process pumps and compressors in newly built storage tanks for Class A, B, and C flammable liquids.**
**(2) When transporting extremely hazardous and highly hazardous liquids, bearing condition monitoring, shielding sleeve leakage monitoring, or shielding sleeve temperature detection should be set up.**
### 1.2 On site pain point analysis
Traditional tank farm pump monitoring faces the following challenges:
**High risk environment:** There are flammable and explosive gases present on site, which poses a high risk of manual inspection and makes it difficult to achieve 24-hour monitoring.
**Old and heterogeneous equipment:** Many in-service pumps lack digital interfaces or have messy brands, and Protocol is not compatible.
**Maintenance lag:** The traditional 'post repair' mode can lead to unplanned downtime and affect production safety.
### 1.3 Construction Objectives
Build a set **Non invasive, edge intelligent, multi-dimensional perception** The pump monitoring system achieves comprehensive perception of vibration, temperature, and leakage, and uses AI algorithms to predict faults, meeting compliance requirements and improving intrinsic safety levels.
### 2、 Overall Design Proposal
### 2.1 Design Principles
**Intrinsic safety:** All on-site equipment shall be of intrinsic safety or explosion-proof type, suitable for hazardous area classification.
**Non invasive modification:** Try not to damage the original pump control circuit as much as possible, and use an external Sensor and wireless/wired fusion transmission.
**Edge Intelligence:** Perform Data Cleaning and feature extraction at the edge, only uploading key feature values to reduce network load.
### 2.2 System Architecture
The system adopts the classic "end edge management cloud" architecture:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a0/a04730dbc512eda0.jpg)
●
**Perception layer:** Deploy wireless explosion-proof vibration Sensor, shielding sleeve temperature Sensor, and high-sensitivity leak detection probes.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ef/efc1d6ea41b5c492.jpg)
**Edge layer (core advantage):** deploy**Shanghai DAQ-IoT self-developed by NetEase Technology Co., Ltd [DAQ-GP series Edge ComputingGateway](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=DAQ-GP+%E7%B3%BB%E5%88%97%E8%BE%B9%E7%BC%98%E8%AE%A1%E7%AE%97%E7%BD%91%E5%85%B3&zhida_source=entity)**Gatewayhas a built-inProtocolparsing library and lightweight AI model, which enables on-site vibration spectrum analysis and leakage threshold judgment.
**Transport layer:** Adopting industrial grade wireless Mesh network or wired RS485 to Ethernet to ensure secure transmission of data in explosion-proof areas.
**Platform layer:** The data acquisition IoT cloud platform and DCS system interface enable Data Visualization, alarm push, and trend analysis.
### 3、 Core Hardware selection and technical solution
### 3.1 Monitoring of pump bearing status (vibration monitoring)
In response to the requirement of "remote vibration monitoring", we adopt**Non invasive external installation solution**。
**Equipment selection:** select**Wireless explosion-proof three-axis vibration temperature integrated Sensor, model: DAQ-LP VIBLoRa**。
**Technical advantages:**
**Strong magnetic adsorption installation:** No need to drill or weld holes on the pump body, strong magnetic adsorption is applied to the predetermined position of the bearing seat, and installation only takes 3 minutes without damaging the integrity of the equipment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e37c93644a416e1.jpg)
**[ISO 10816](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=ISO+10816&zhida_source=entity) Standard alignment:** Sensor has a built-in accelerometer that directly outputs the effective value of vibration velocity (mm/s), which meets the ISO 10816 evaluation standard for rotating machinery.
○
**Edge feature extraction:** Gateway has a built-in FFT (Fast Fourier Transform) algorithm that can identify characteristic frequencies such as imbalance, misalignment, and bearing wear. It not only monitors "vibration failure", but also "why vibration occurs".
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/58/583222e2e9d34052.jpg)
### 3.2 Shielding sleeve leakage and temperature monitoring
In response to the requirements of "leakage monitoring or temperature detection of shielding sleeves", adopt**Multi sensor fusion technology**。
**Temperature monitoring:** Deploy at the cooling water outlet or stator winding of the shielded motor**PT100 high-precision temperature Sensor**。
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f4/f4df5ac251045fdf.jpg)
**Leakage monitoring:**
**Option A (Leakage Probe):** Deploy at the leakage port (if any) or collection pit of the shielding sleeve**Electrochemical/Infrared Leakage Sensor**Detect trace leaks of gas or liquid.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/42/42cfb140471c8527.jpg)
**Option B (Conductivity/Impedance Monitoring):** For shielded pumps, monitor the conductivity changes of the circulating fluid to determine if there is any medium leakage or mixing.
**Technical advantages:** adopt**High sensitivity MEMS Sensor**The response time is less than 10 seconds and supports intrinsically safe power supply in explosion-proof areas.
### 3.3 Core Transmission Equipment: DAQ-GP IOTgateway Edge ComputingGateway
This is the core hub of this plan, perfectly reflecting the technical strength of data acquisition IoT.
**Multiple Protocol Compatibility:** built-in [Modbus RTU/TCP](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=Modbus+RTU%2FTCP&zhida_source=entity)、 OPC UA and other technologies such asProtocolcan directly read data from on-site intelligent instruments and are compatible with third-party PLC data.
**Network disconnection cache and continuation:** Equipped with a built-in storage chip, data can be stored locally for up to 30 days in case of network interruption, and automatically replenished after network recovery to ensure data integrity.
**Edge AI alarm:** Gateway Local run anomaly detection model. When vibration occurs[High frequency mutation](https://zhida.zhihu.com/search?content_id=290199905&content_type=Article&match_order=1&q=%E9%AB%98%E9%A2%91%E7%AA%81%E5%8F%98&zhida_source=entity)When the temperature rises sharply, Gateway directly drives the on-site sound and light alarm and pushes messages to the mobile phone, without relying on cloud networks and responding with zero delay.
### 4、 Software Platform and AI Predictive Maintenance
### 4.1 Data Collection IoT Cloud Platform
**3D visualization large screen:** Reproduce the distribution of pumps in the storage tank area in the form of a 3D model, and display the health status (green/yellow/red) of each pump in Real-time.
**Trend analysis:** Provide historical curves of vibration speed, temperature, and leakage volume, supporting comparative analysis of multiple devices.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9d82dfb8401d10af.jpg)
### 4.2 AI Predictive Maintenance (Core Competitiveness)
Based on the large model technology accumulated by the company in the air compressor cloud box, we provide this solution with**Equipment Health Butler Service**：
**Fault prediction:** Based on historical data training models, potential faults such as bearing wear and cavitation can be alerted 7-14 days in advance.
**Health rating:** Generate a health index (0-100 points) for each device, guiding maintenance strategies to shift from "regular maintenance" to "condition based maintenance".
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/19/195d0d205ba5c578.jpg)
### 5、 Summary of program advantages
1.
**Compliance assurance:** The plan fully complies with the mandatory requirements for remote vibration monitoring and leakage monitoring in AQ 3063-2015 standard.
2.
**Zero interference during construction:** Adopting wireless and magnetic installation, without the need to modify existing process pipelines and electrical circuits, it is particularly suitable for the renovation of existing chemical plants.
3.
**Technical barriers of data acquisition IoT:** Compared to traditional integrators, we have**Bottom layer Hardware self-developed capability**and**AI algorithm capability**Our edge Gateway is not just a transmission tool, but also an intelligent node with computing power that can significantly reduce false alarm rates.
4.
**High cost-effectiveness:** Edge Computingreduces cloud computing power consumption, and wireless solutions save a lot of wiring costs. The overall cost is reduced by more than 30% compared to traditional wired DCS retrofit solutions.
### 6、 After sales service and training
**Warranty period:** The core Hardware provides a 2-year warranty, and the software platform is upgraded for free for life.
**Regular inspection:** Provide remote health report analysis once every quarter.
**train:** Provide on-site operation training and backend management system usage training.
**Shanghai DAQ-IoTNetwork Technology Co., Ltd**  
*Professional Industrial IoT solution Provider*