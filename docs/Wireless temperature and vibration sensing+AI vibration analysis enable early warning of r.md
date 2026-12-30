<https://zhuanlan.zhihu.com/p/2063310752241521660>
## 1、 Project Background
### 1.1 Customer Profile
This project is for a certain location in Henan Province[Industrial Internet platform](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E4%BA%92%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)The project is located in the chemical production base of multiple enterprises in a certain city within the province, mainly focusing on fine chemical products, and is a key chemical enterprise in the region.
### 1.2 Business pain points
In chemical production facilities, various types of motor-driven centrifugal pumps, shielded pumps, compressors, etc. are the core power equipment. These devices operate in harsh environments with high temperature, high pressure, flammability, and explosiveness for a long time. Once an abnormal shutdown occurs, it will lead to:
1. Production interruption losses: The direct economic losses caused by a single unplanned shutdown can reach tens of thousands to millions of yuan
2. Safety risk: Failure of critical pump groups may lead to major safety accidents such as medium leakage, fire and explosion
3. High maintenance costs: The traditional regular maintenance mode has problems of "over repair" or "disrepair", with high spare parts inventory and labor costs
4. Data blind spot: Lack of monitoring methods Real-time, equipment operation status relies on manual inspection, making it difficult to detect early warning signs of faults
### 1.3 Project Objectives
* Realize vibration (three-axis acceleration) and temperature Real-time collection for 13 core devices, with a collection period of ≤ 5 minutes
* Build "Sensor → Explosion proof Gateway →[5G routing](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=5G%E8%B7%AF%E7%94%B1&zhida_source=entity)The full wireless transmission link of the platform has a packet loss rate of less than 1%
* Connect to the industrial equipment health management platform to achieve fault warning push and historical trend analysis
* Promote enterprises to shift from "planned maintenance" to“[Predictive maintenance](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E9%A2%84%E6%B5%8B%E6%80%A7%E7%BB%B4%E4%BF%AE&zhida_source=entity)Transform and reduce maintenance costs by over 20%
**II solution**  
**2.1 Overall System Architecture**  
This project adopts a four layer wireless transmission architecture, which eliminates the need for signal cables throughout the entire process, minimizing the construction difficulty and impact on production in hazardous areas
| level | core equipment | deployment location | Main functions |
| --- | --- | --- | --- |
| perception layer | [Intrinsic safety wireless thermal oscillator Sensor](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E6%9C%AC%E5%AE%89%E5%9E%8B%E6%97%A0%E7%BA%BF%E6%B8%A9%E6%8C%AF%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity) | Motor bearing seat/pump body | Vibration+temperature acquisition |
| aggregation layer | Explosion proof wireless Gateway Exd IIC T4 Gb | Wall installation in each pump area | Wireless data aggregation/forwarding |
| Transport Layer | 5G/LTE [industrial router](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E8%B7%AF%E7%94%B1%E5%99%A8&zhida_source=entity) | Distribution room/control room | Remote data transmission |
| Platform layer | Vibration Fault Diagnosis System Platform | Enterprise intranet/cloud | Data Analytics/Warning Display |
**2.2 Core Product: Intrinsic Safety Wireless Temperature Vibration Sensor**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/88/88fcf92bb0af7fbf.jpg)
| parameter item | specification value |
| --- | --- |
| Explosion-proof marking | Ex ia IIC Ga/Ex ia IIC T ₄ Db (intrinsic safety type) |
| Certificate of Authentication | CCRI 23.7515X |
| Vibration measurement range | Acceleration 0~200 m/s ², effective velocity 0~10 mm/s |
| Frequency response | 10~5000 Hz（-3dB）， Covering common mechanical failure frequencies |
| Temperature measurement range | -40~+125 ℃, accuracy ± 1 ℃ |
| wireless communication | Sub-1GHz（470~510 MHz）， Strong penetration and good anti-interference ability |
| power supply method | Built in lithium-ion battery, with a lifespan of over 3 years, can be connected to an external 3.6V power supply |
| Degree of protection | IP68， Suitable for harsh industrial environments |
| Installation method | Magnetic/M8 stud installation, no drilling required, zero damage to equipment |
This project uses intrinsically safe wireless thermal oscillator Sensor, which has the following technical characteristics:  
**2.3 Explosion proof Design**  
The chemical plant area where the project is located belongs to explosive gas environment (Zone 1/Zone 2), and the gas grouping is mainly based on IIC level (involving high-risk media such as butadiene, styrene, acrylic esters, etc.). All electrical equipment has obtained national explosion-proof certification:
* Sensoradopts intrinsically safe (ib/ia) explosion-proof design, which will not ignite surrounding explosive gases even if internal faults occur
* TheGatewaybox adopts an explosion-proof (Exd) junction box, which isolates the ignition source through an increased safety shell
* Strictly implement the hot work/temporary electricity permit system in all construction processes to ensure zero safety accidents  
  **2.4 Wireless Communication Solution**  
  BetweenSensorand explosion-proofGateway, Sub-1GHz industrial wirelessProtocol(frequency range 470-510 MHz) is used, which has the characteristics of strong penetration and good anti-interference ability, especially suitable for dense metal pipeline environments in chemical plants. A singleGatewaycan access up to 37Sensornodes, covering a radius of approximately 100-300 meters. This project is equipped with 3 explosion-proof Gateway, covering the butadiene pump shed area (13 Sensor), latex unit area (16 Sensor), and circulating water pump room/incinerator area (8 Sensor).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/32/320557165e52ce7f.jpg)
**3、 Implementation status**  
**3.1 Coverage range of monitoring equipment**  
This project covers a total of 13 core power equipment, distributed in 5 different functional areas within the factory area, with a total installation of approximately 37 Sensor points:
| Device description | Motor power | the area where it is located | measurement points |
| --- | --- | --- | --- |
| Butyl acrylate conveying/unloading pump | 11 kW | Latex pump shed area | four o'clock |
| Styrene conveying/unloading pump | 11~37 kW | Latex plant area | six o'clock |
| Butadiene shielded pump | 18.5 kW | Butadiene pump shed area | four o'clock |
| Butadiene unloading pump | 18.5 kW | Butadiene pump shed area | four o'clock |
| Butadiene compressor | 22 kW | Butadiene area | two o'clock |
| circulating water pump | 110 kW | circulating water pump house | two o'clock |
| Combustion assisting fan for incinerator | 7.5 kW | Incinerator area | two o'clock |
| Acrylic acid delivery pump | 7.5 kW | Latex plant area | two o'clock |
**3.2 On site installation situation**  
The project started construction in May 2026 and went through three stages: on-site investigation, equipment installation, and system debugging. The entire construction was completed and accepted in July 2026. The following are the key milestones of on-site construction:  
**3.2.1 Sensor Installation**  
Sensoris installed on the motor drive end/non drive end bearing seat and key measuring points of the pump body using magnetic seat adsorption method. Before installation, the contact surface is polished and cleaned to the metal color to ensure signal transmission accuracy. For stainless steel shielded pumps, M8 bolts are used for fixing:
![图片](https://picx.zhimg.com/v2-a1c6c1df46ccb18be17bfa6dce764352_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/83/835d32bad69dcdf5.jpg)![图片](https://picx.zhimg.com/v2-4b6f0b06f0119680b017d2c7523effba_1440w.jpg)
**3.2.2 Explosion proof Gateway Deployment**  
Three explosion-proof wireless Gateway are deployed on the walls near each pump area, using wall mounted fixation and equipped with external devices[LoRa](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)The antenna ensures signal coverage. Gateway The box is of Exd explosion-proof type and is marked with a warning sign "Do not open the lid with power on":
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/24/2478f29f65a371a2.jpg)![图片](https://picx.zhimg.com/v2-e0ece7916c388c2db5918fab88824f44_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/96/96b346bbcb772ae1.jpg)
**3.2.3 Installation completion effect**  
After the installation of all equipment is completed, the site presents a standardized and tidy effect. The explosion-proof Gateway box is powered locally and reliably grounded. Sensor is evenly distributed and clearly labeled
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/73/7391d6eddf5868f4.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/67/67ed8f912a996f91.jpg)
**3.2.4 Overview of Equipment Area**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8f/8f3aa83f0e98f21d.jpg)
**4、 Platform application effect**  
**4.1 Vibration Fault Diagnosis System**  
AllSensordata is uploaded to the "Vibration Fault Diagnosis System" of the Industrial Equipment Health Management Platform through explosion-proofGatewayand 5G networkReal-time. This platform provides complete functions such as device monitoring large screen, trend analysis, spectrum analysis, and fault warning:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/de/de5e7ea166450aa1.jpg)
**4.2 Data Analytics Ability**  
The platform provides multi-dimensional Data Analytics functions, including time-domain waveform, frequency-domain analysis, performance parameter trends, etc., to help O&M personnel accurately locate equipment abnormalities:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/3007a3c44c5df747.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e9/e9a6054aeb357c90.jpg)
**4.3 Project outcome indicators**
| indicator item | Target value | Actual achievement |
| --- | --- | --- |
| Number of monitoring devices | ≥ 10 units | 13 units (exceeded by 30%) |
| Sensor Online rate | ≥95% | 100% (all online) |
| Data Acquisition cycle | ≤ 5 minutes | ≤ 5 minutes (up to standard) |
| Wireless signal strength | RSSI ≥ -80 dBm | -65~-78 dBm (excellent) |
| Temperature measurement accuracy | Deviation ≤ 2 ℃ | ≤ 1.5 ℃ (better than target) |
| Grounding resistance | ≤4Ω | 1.2~2.8 Ω (qualified) |
| construction period | ~15 working days | 7 days (completed ahead of schedule) |
| safety accident | Starting from 0 | Starting from 0 (up to standard) |
**5、 Application value**  
**5.1 Economic benefits**
* Reduce unplanned downtime: Through early fault warning, it is expected to avoid 2-3 sudden downtime events per year, with indirect economic benefits exceeding one million yuan
* Optimize spare parts management: Develop spare parts procurement plans based on actual equipment health status, reducing spare parts inventory capital usage by approximately 25%
* Extend equipment lifespan: timely detection and handling of early defects to prevent small faults from evolving into major damage, and extend the service life of critical equipment by 15% to 20%
* Reduce O&M manpower: shift from passive inspection to active warning, increase inspection efficiency by more than 40%  
  **5.2 Safety benefits**
* Intrinsic safety design: Sensor adopts intrinsic safety explosion-proof, which can be safely used even in hazardous areas without increasing additional risks
* Leakage prevention: issues such as pump group seal failure and bearing overheating can be detected early on, effectively preventing hazardous chemical leakage accidents
* Compliance Guarantee: Satisfy《[Guidelines for Safety Risk Investigation and Management of Hazardous Chemical Enterprises](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E5%8D%B1%E9%99%A9%E5%8C%96%E5%AD%A6%E5%93%81%E4%BC%81%E4%B8%9A%E5%AE%89%E5%85%A8%E9%A3%8E%E9%99%A9%E9%9A%90%E6%82%A3%E6%8E%92%E6%9F%A5%E6%B2%BB%E7%90%86%E5%AF%BC%E5%88%99&zhida_source=entity)》Requirements for monitoring the status of key equipment  
  **5.3 Value of Digital Transformation**
* Data asset accumulation: Establish a complete equipment operation database to provide a data foundation for subsequent AI model training and intelligent decision-making
* Transparent management: Management can view the health status of devices at any time through mobile devices, making decisions based on evidence
* Reproducible Promotion: This project has developed a mature predictive maintenance system for chemical industry equipment solution, which can be quickly replicated to other facilities and bases
## 6、 Summary and Prospect
This project successfully achieved wireless temperature and vibration online monitoring of 13 core power equipment in the chemical production base, and built a complete technical chain from perception, transmission to analysis and early warning. The smooth implementation of the project fully validated the following key technical capabilities:
1. intrinsically safe[Wireless sensing technology](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E6%97%A0%E7%BA%BF%E4%BC%A0%E6%84%9F%E6%8A%80%E6%9C%AF&zhida_source=entity)Reliability in Zone 1/Zone 2 Explosive Hazardous Environments
2. [Sub-1GHz wireless communication technology](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=Sub-1GHz%E6%97%A0%E7%BA%BF%E9%80%9A%E4%BF%A1%E6%8A%80%E6%9C%AF&zhida_source=entity)Stable penetration capability in dense metal pipeline environment
3. vibration[Fault diagnosis algorithm](https://zhida.zhihu.com/search?content_id=279589643&content_type=Article&match_order=1&q=%E6%95%85%E9%9A%9C%E8%AF%8A%E6%96%AD%E7%AE%97%E6%B3%95&zhida_source=entity)Effective identification of typical fault modes in rotating machinery equipment
4. Feasibility and safety of non-stop construction plan in continuous production enterprises
Looking ahead, this project will continue to deepen its application: on the one hand, it will expand the monitoring scope and gradually cover all Class A key equipment in the factory area; On the other hand, the introduction of AI fault prediction models enables a leap in the ability from "state monitoring" to "remaining life prediction", helping enterprises fully move towards the new era ofSmart Manufacturing.