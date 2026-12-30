<https://zhuanlan.zhihu.com/p/2068291517714798577>
As a professional provider of IoT Data Acquisitionsolutionand an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data acquisition solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8a/8a88f06996f0c181.jpg)
**1、 Project Background and Requirements Analysis**
**1.1 Industry Background**
Mining exploration and geological hazard monitoring are important means to ensure safe production in mines and prevent geological hazards. Traditional temperature monitoring methods often use manual inspection, wiredSensor, or short-term recorders, which have problems such as discontinuity, difficult wiring, high maintenance costs, and inability to issueReal-timewarnings. Especially in remote mining areas, surface crack monitoring and other field scenarios, the power supply and communication conditions are extremely limited, and traditional monitoring schemes are difficult to meet the long-term, stable, and online monitoring needs ofReal-time.
With the rapid development ofIoTtechnology, the combination of wireless sensor networks and solar powered technology provides a newsolutionfor field temperature monitoring.[4G solar powered wireless temperature Sensor](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=4G%E5%A4%AA%E9%98%B3%E8%83%BD%E4%BE%9B%E7%94%B5%E6%97%A0%E7%BA%BF%E6%B8%A9%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)No wiring or external power supply is required, enabling long-distance, wide range, all-weather temperature Data Acquisition and transmission, making it an ideal choice for mining exploration and surface crack temperature measurement.
**1.2 Requirement analysis**
**Mining exploration scenario:**Abnormal underground temperature is one of the important indicators for mineral exploration. Through long-term continuous monitoring of surface and borehole temperatures in mining areas, geothermal anomaly zones can be identified, and the location and scale of ore bodies can be inferred, providing data support for exploration decisions.
**Surface crack monitoring scenario:**Mining and underground construction activities may cause surface subsidence and crack development. The temperature changes in the crack area (such as temperature anomalies caused by groundwater activity and gas escape) are important indicators for evaluating crack activity and predicting geological disasters. Monitoring the temperature changes of cracks can provide key basis for disaster warning.
**Core requirements:**
* Long term stable operation in the field without electricity or network environment
* High precision temperature acquisition to meet the accuracy requirements of geological monitoring
* 4G wireless transmission, data Real-time uploaded to cloud platform
* Solar powered, low-power design, sustainable operation on rainy days
* Multi point distributed deployment, unified platform management
* Automatic alarm for abnormal temperature, supporting multi-level warning thresholds
**2、 Product Overview**
**2.1 Product Introduction**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e0/e02213845788bd6b.jpg)
[DAQ-SP-Pt1004G](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=DAQ-SP-Pt1004G&zhida_source=entity) Solar Wireless Temperature Sensor Product Image
DAQ-SP-Pt1004G is a 4G solar powered wireless temperature sensor independently developed bySensorNetwork Technology Co., Ltd. This product adopts high precision[PT100 platinum resistor](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=PT100%E9%93%82%E7%94%B5%E9%98%BB&zhida_source=entity)The temperature probe, combined with efficient solar panels and large capacity built-in batteries, is designed specifically for outdoor scenarios without electricity or networks, and can achieve long-term, continuous, and high-precision online monitoring of environmental temperature or medium temperature.
The product integrates 4G wireless communication module, and data is directly uploaded to[Data acquisition IoT View cloud platform](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94View%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Users can view monitoring data, set alarm thresholds, and export historical reports anytime and anywhere through computers or mobile devices. The product has a high protection level, is easy to install, does not require wiring, and is widely used in various field application scenarios such as mining exploration, geological monitoring, pipeline temperature measurement, and environmental monitoring.
**2.2 Product Features**
| characteristic | Explanation |
| --- | --- |
| Solar power supply | Efficient monocrystalline silicon solar panels, combined with large capacity built-in lithium batteries, can work continuously for 7-15 days on rainy days |
| 4G wireless transmission | Support 4G networks of China Mobile, China Unicom, and China Telecom, with full network coverage and data upload to the cloud platform Real-time |
| PT100 high-precision temperature measurement | Using A-grade PT100 platinum resistance, temperature measurement accuracy ± 0.2 ℃, range -50 ℃~+200 ℃ (customizable) |
| Low power design | Extremely low power consumption in deep sleep mode, configurable sampling interval, balancing data density and battery life |
| High protection level | [IP67 protection level](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=IP67%E9%98%B2%E6%8A%A4%E7%AD%89%E7%BA%A7&zhida_source=entity)Waterproof and dustproof, suitable for harsh outdoor environments |
| Easy installation | Wall mounted/pole mounted/buried installation methods, ready to use, no wiring required |
| Remote configuration | Support remote modification of sampling intervals, alarm thresholds, and other parameters on cloud platforms without on-site operation |
**3、 System architecture design**
**3.1 Overall Architecture**
This scheme adopts a four layer architecture of "perception layer transport layer platform layer application layer" to achieve full link coverage from Data Acquisition to visualization applications.
* **Perception layer:**DAQ-SP-Pt1004G Wireless Temperature Sensor, responsible for collecting temperature data
* **Transport layer:**4G cellular network for wireless data transmission
* **Platform layer:**Data acquisition IoT View cloud platform, responsible for data storage, processing, analysis, and management
* **Application layer:**Multi terminal applications such as web, mobile apps, WeChat mini programs, etc. provide monitoring and warning services to users
**3.2 Data Flow Direction**
PT100 temperature probe collects temperature signals → Sensor internal AD conversion and data processing → 4G module uploads data through operator network → cloud platform receives and stores data → users view Real-time data, historical curves, and alarm information through web/app.
**3.3 Network Topology**
The system adopts a star shaped network topology structure, where eachSensorindependently communicates with the cloud platform through a 4G network without interfering with each other. The number of measurement points can be flexibly expanded according to actual needs, and from a single measurement point to hundreds or thousands of measurement points, they can be uniformly connected to the View cloud platform for management.
**4、 Application Plan for Temperature Monitoring in Mining Exploration**
**4.1 Application Scenarios**
Geothermal anomalies are important indicators for mineral exploration. Many metal deposits, non-metal deposits, and energy minerals are formed with hydrothermal activity, leading to an increase in the temperature of surrounding rocks. Through long-term continuous monitoring of surface temperature in mining areas, geothermal anomaly areas can be identified, and the location, scale, and occurrence of underground ore bodies can be inferred, providing scientific basis for exploration drilling layout.
**4.2 Monitoring Plan**
**Measurement point arrangement:**According to the geological structure characteristics of the exploration area, temperature monitoring points are arranged in a grid or profile pattern. The spacing between measuring points is determined according to the requirements of exploration accuracy, generally ranging from 50 to 200 meters. Key abnormal areas can be encrypted and arranged.
**Installation method:**Using shallow hole burial method, drill holes 0.5-2 meters deep at each measuring point, embed PT100 temperature probe into the bottom of the hole, backfill with insulation material, and ensure that the probe is in full contact with the rock and soil. The solar host is installed on the ground or bracket near the measuring point, facing south to obtain optimal lighting.
**Sampling strategy:**The sampling interval in regular monitoring mode is set to 10-30 minutes, and the monitoring period for abnormal areas or key areas can be shortened to 1-5 minutes. The data Real-time is uploaded to the cloud platform and supports remote adjustment of sampling frequency.
**4.3 Data Analytics and its Applications**
**Temperature field analysis:**Through the temperature contour map function of the cloud platform, the surface temperature distribution characteristics of the mining area are visually displayed, and high-temperature and low-temperature abnormal areas are identified.
**Time series analysis:**Analyze the temperature variation patterns of each measuring point over time, eliminate the influence of seasonal temperature fluctuations, and extract temperature anomaly signals related to geological activities.
**Exception recognition:**Establish a temperature baseline model based on historical data, and automatically trigger an abnormal alarm when the measured temperature deviates from the baseline beyond the set threshold, prompting exploration personnel to pay attention.
**Exploration decision support:**Combining multiple sources of data such as geology, geophysical exploration, and geochemical exploration, comprehensively analyzing the geological causes of temperature anomalies, providing data support for drilling layout and reserve estimation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c6/c6c7843fbcbc5f75.jpg)
Temperature historical curve data
**5、 Application scheme for online monitoring of surface crack temperature measurement**
**5.1 Application Scenarios**
Mining, underground engineering construction, karst collapse and other activities may cause surface subsidence and crack development. The activity of surface cracks is directly related to the safety of surrounding buildings, roads, and pipelines. The temperature change in the crack area is an important indicator for evaluating crack activity - active cracks are often accompanied by phenomena such as groundwater activity, gas escape, and frictional heat generation between rock and soil, resulting in differences in crack temperature from the surrounding surface.
**5.2 Monitoring Plan**
**Measurement point arrangement:**Install temperature monitoring points on both sides and inside the surface cracks. At least 3 monitoring sections should be arranged for each crack, with 1 control measurement point on each side of the crack and 1 monitoring point inside the crack. Key monitoring sections can be encrypted and arranged.
**Installation method:**
* Comparison points on both sides of the crack: PT100 probes are installed using surface patching or shallow burial methods to monitor background temperature
* Internal monitoring points of cracks: Insert the PT100 probe deep into the crack, fix it on the crack wall, and monitor the temperature changes inside the crack
* Solar host: installed on a stable surface or column near the crack, ensuring that the solar panel faces due south
**Sampling strategy:**The regular monitoring sampling interval is 15-30 minutes; Increase the frequency of disasters such as rainy season and thawing period to 5-10 minutes. Automatically trigger encrypted sampling when the temperature change rate exceeds the threshold.
**5.3 Data Analytics and Warning**
**Temperature difference analysis:**Real-time Calculate the difference between the temperature inside the crack and the background temperature on both sides, and analyze the trend of temperature difference over time. An increase in temperature difference may indicate enhanced crack activity.
**Temperature rate analysis:**Calculate the temperature change rate, and trigger a warning when the rate exceeds the set threshold, indicating that cracks may be undergoing rapid changes.
**Multi level warning:**Set three-level warning thresholds - Attention level, Warning level, and Danger level. Different levels correspond to different response measures, from strengthening observation to activating emergency plans.
**Trend prediction:**Establish a temperature change trend model based on historical data, predict the temperature change trend in the future, and provide forward-looking basis for disaster warning.
**6、 Data acquisition IoT View cloud platform functionality**
**6.1 Platform Overview**
The Data Collection IoT View Cloud Platform is a data monitoring and management platform independently developed byShanghai DAQ-IoTNetwork Technology Co., Ltd. It provides unified access, data storage, visual display, alarm management, and other services for variousIoTdevices. The platform adopts theMicroservicesarchitecture, supports concurrent access of massive devices, and has the characteristics of high reliability, high scalability, and easy maintenance.
**6.2 Core Functions**
| functional module | Functional Description |
| --- | --- |
| Device Management | Device registration, group management, status monitoring, remote configurationFOTA |
| Real-time Monitoring | Real-time Data display, equipment status monitoring, GIS map positioning, multi device comparison |
| historical data | Historical data query, trend curve analysis, data export (Excel/CSV), report generation |
| Alarm Management | Multi level threshold setting, multiple alarm methods (SMS/WeChat/email/APP push), alarm record query, alarm statistical analysis |
| Data Analytics | Temperature contour map, statistical analysis (maximum/minimum/average), trend prediction, anomaly identification |
| User Management | Multi level user permissions, role management, operation logs, data security |
| open interface | RESTful API、[MQTT](https://zhida.zhihu.com/search?content_id=280616940&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)Access, data forwarding, third-party system integration |
**6.3 Multi terminal Access**
The View cloud platform supports multiple terminal access methods, allowing users to view monitoring data anytime and anywhere
* **Web end:[http://view.daq-iot.com](https://link.zhihu.com/?target=http%3A//view.daq-iot.com/)** The most complete function, suitable for daily monitoring and management and Data Analytics
* **Mobile APP:**Support Android/iOS, convenient for on-site personnel to view on mobile devices
* **WeChat Mini Program:**No installation required, scan code to use, quickly view data and alarms
**7、 Implement deployment plan**
**7.1 Implementation Process**
1. **Requirement research:**Understand monitoring targets, number of measurement points, installation environment, communication conditions, etc
2. **Scheme design:**Develop a plan for measuring point layout, equipment selection, and platform configuration
3. **Equipment procurement:**Purchase DAQ-SP-Pt1004G Sensor and its supporting accessories according to the plan
4. **Platform deployment:**Create devices, configure alarm rules, and set user permissions on the View cloud platform
5. **On site installation:**Technical personnel install and debug Sensor on site, verify data upload
6. **Trial operation:**System trial run for 7-15 days to verify stability and data accuracy
7. **Acceptance and delivery:**System acceptance, delivery to users for use, and provision of operational training
8. **O&M Service:**Provide long-term technical support andO&Mservices
**7.2 Installation Requirements**
![图片](https://picx.zhimg.com/v2-465d3464e5932496ea3ed1af5124ab69_1440w.jpg)
DAQ-SP-Pt1004G Outdoor Installation Application Scenario Diagram
**Solar panel orientation:**Facing due south (Northern Hemisphere), with a tilt angle approximately equal to the local latitude, to ensure maximum solar energy reception.
**Installation location:**Choose a well lit and unobstructed location to install the Sensor host, avoiding trees, buildings, and other obstructions to sunlight.
**Signal requirements:**The installation location needs to have 4G network signal coverage, and the recommended signal strength is above -90dBm. Areas with weak signals can be connected to external high gain antennas.
**Probe installation:**Select the appropriate installation method for the PT100 probe based on the monitoring target - surface monitoring can be done using adhesive or shallow burial methods; Deep monitoring adopts the method of drilling and burying to ensure that the probe is in full contact with the measured medium.
**7.3 Maintenance and upkeep**
The product design is maintenance free, but it is recommended to conduct the following checks regularly:
* Check the surface cleanliness of solar panels every quarter and promptly remove dust, snow, and other obstructions
* Check the integrity of the probe cable once a year to ensure there is no damage
* Regularly log in to the cloud platform to check the online status and data quality of devices
* The battery has a lifespan of over 5 years and can be replaced with a built-in lithium battery upon expiration
**8、 Typical application cases**
**8.1 Case 1: Geothermal Temperature Monitoring Project in a Metal Mine Exploration Area**
**Project Background:**A certain non-ferrous metal exploration company is conducting mineral exploration work in a mining area in northwest China, and needs to identify geothermal anomaly areas through surface temperature monitoring to guide drilling layout. The mining area is located in a remote mountainous area, without mains power supply or wired network coverage.
**solution：**Deploy 32 DAQ-SP-Pt1004G solar wireless temperature sensors Sensor, arranged in a 200 meter grid within a 5 square kilometer exploration area. The probe adopts a 1-meter shallow hole burial method to collect temperature data of shallow underground rock and soil. The data is uploaded to the Data Collection IoT View cloud platform via the 4G network Real-time.
**Implementation effect:**
* Continuous monitoring of temperature field in the exploration area has been achieved, with a data integrity rate of over 99.5%
* Successfully identified 3 geothermal anomaly areas, of which 1 was verified by drilling as a mineral bearing structure
* Compared to traditional manual temperature measurement methods, the efficiency is increased by more than 10 times and the cost is reduced by 60%
* Working continuously for 12 days without interruption on rainy days, the solar power supply solution is reliable
**8.2 Case 2: Temperature Monitoring and Early Warning Project for Surface Cracks in a Certain Open pit Mine**
**Project Background:**The mining depth of a large open-pit iron mine continues to increase, and multiple surface cracks have appeared on the slope, posing a risk of landslides. The mining party needs to monitor the activity of cracks usingReal-timeto promptly detect any abnormal changes and ensure production safety.
**solution：**Deploy 24 DAQ-SP-Pt1004G temperature sensors Sensor on 5 main cracks, with 3 monitoring sections arranged for each crack. Each section is equipped with monitoring points inside the crack and control points on both sides. Set a three-level temperature warning threshold, and automatically push abnormal situations to safety management personnel through SMS and WeChat.
**Implementation effect:**
* 24-hour monitoring of crack temperature has been achieved, with a data update frequency of 5 minutes
* Successfully warned of 2 incidents of accelerated crack activity, buying valuable time for emergency response
* Temperature difference analysis effectively distinguishes between active cracks and stable cracks, providing a basis for prioritizing treatment
* The system runs stably and works normally in extreme temperature environments ranging from -20 ℃ to+45 ℃
**8.3 Case 3: Monitoring project for surface subsidence temperature in goaf of a coal mine**
**Project Background:**A subsidence crack appeared on the surface above the goaf of a coal mine, affecting the safety of nearby villages. Long term monitoring of crack temperature is required to evaluate the degree of activation in goaf and provide data support for relocation decisions.
**solution：**Deploy 18 DAQ-SP-Pt1004G solar temperature sensors Sensor and arrange monitoring sections along the crack direction. The probe is buried 0.5-1 meters deep in the crack to monitor temperature changes inside the crack. Integrate data into the coal mine safety monitoring platform for comprehensive analysis of displacement, stress, and other monitoring data.
**Implementation effect:**
* Established a baseline database for surface crack temperature in goaf areas
* Discovering the impact of seasonal temperature changes on crack activity
* Provided key temperature dimension data for the stability assessment of goaf
* The system has been running stably for more than 2 years, and the maintenance free effect is significant
**8.4 Case Four: Monitoring Project of Thermal Gas in Ground Cracks in Ordos, Xinjiang**
**Project Background:**Multiple ground fissures have developed on the surface of a goaf in a coal mine in Ordos, Xinjiang, with the appearance of hot gas escaping from the fissures. The mining party needs to conduct long-term online monitoring of the temperature of hot gases inside the cracks, evaluate the risk of spontaneous combustion and gas activity in the goaf, and provide data support for disaster warning and governance decisions. The project site is located in the Gobi Desert, without mains power supply. The lowest temperature in winter is -20 ℃, and the highest temperature in summer is 50 ℃. The temperature difference between day and night is large, and the environmental conditions are harsh.
**Technical Requirements:**
* Tested object: Hot gas in ground fissures
* Split design: The probe and transmitter are installed separately, with the probe extending into the crack and the transmitter placed on the surface
* Probe length: standard size, suitable for crack depth
* Signal transmission: A high temperature resistant shielded wire with a length of 2 meters is used between the probe and the transmitter, which can work for a long time in an environment of 200 ℃
* Transmitter operating temperature: -20 ℃~+50 ℃, suitable for extreme temperatures in winter and summer in Xinjiang region
* Temperature measurement range: 0 ℃~300 ℃, covering the temperature range of hot gases
* Temperature measurement accuracy: 0.5 level, meeting the monitoring accuracy requirements
**solution：**Deploy 16 DAQ-SP-Pt1004G split type high-temperature solar wireless temperature sensors Sensor. The PT100 temperature probe penetrates 1-2 meters into the interior of the ground fissure and comes into direct contact with hot gases; The transmitter host is installed on the ground bracket next to the crack, facing south to obtain the best lighting. The probe and transmitter are connected using a 2-meter long high-temperature resistant shielded signal cable. The shielding layer effectively suppresses external electromagnetic interference, and the cable insulation layer can withstand long-term operation at a high temperature of 200 ℃. The data is uploaded to the data acquisition IoT View cloud platform through the 4G network Real-time, and a three-level temperature alarm threshold is set. Abnormal situations are automatically pushed to the security management personnel's mobile phones.
**Implementation effect:**
* 24-hour continuous online monitoring of hot gas temperature in ground fissures has been achieved, with a sampling interval of 10 minutes and a data integrity rate of 99.8%
* Successfully detected abnormal temperature rise of hot gas in 3 cracks, with the highest temperature reaching 187 ℃, and promptly initiated emergency response measures
* The split design effectively isolates the influence of high temperature environment on the transmitter, and the working temperature of the transmitter is always within the safe range of -20 ℃~+50 ℃
* High temperature resistant shielded wire operates stably and works for a long time in a hot gas environment of 200 ℃ without attenuation or interference
* The solar power supply solution is suitable for the electricity free environment in the Gobi desert, and can work continuously for more than 10 days without interruption on rainy days
* Provided key temperature data support for the risk assessment of spontaneous combustion in goaf and the development of ground fissure treatment plans
**9、 Technical parameters**
**9.1 DAQ-SP-Pt1004G Technical Parameters**
| parameter item | technical indicators |
| --- | --- |
| Product model | DAQ-SP-Pt1004G |
| Temperature measurement Sensor | PT100 Platinum Resistance (Class A) |
| Measuring range | -50 ℃~+200 ℃ (customizable and expandable) |
| Temperature measurement accuracy | ± 0.15 ℃ (within the range of 0 ℃~50 ℃) |
| resolution | 0.01℃ |
| Sampling interval | 1 minute to 24 hours configurable |
| communication method | 4G full network (China Mobile/China Unicom/China Telecom) |
| Communication Protocol | MQTT / HTTP |
| power supply method | Solar panel+built-in lithium battery |
| Solar panel power | 2W (high-efficiency monocrystalline silicon) |
| battery capacity | 3.7V/5000mAh (customizable for larger capacity) |
| battery life | Working continuously for 7-15 days on rainy days (with a 30 minute sampling interval) |
| Degree of protection | IP67 |
| working temperature | -40℃ ~ +85℃ |
| Probe cable length | Standard 2 meters (customizable 5 meters/10 meters/20 meters) |
| Probe material | 304 stainless steel (customizable 316L anti-corrosion type) |
| Shell material | ABS engineering plastic+aluminum alloy bracket |
| Installation method | Wall mounted/pole mounted/buried/flange installation |
| Overall dimensions | 120mm × 80mm × 35mm (host) |
| Total weight | About 300g |
**9.1.1 Customized parameters for split type high-temperature type**
For special application scenarios such as monitoring hot gases in ground fissures and measuring temperature in high-temperature pipelines, DAQ-SP-Pt1004G can provide customized versions of split type high-temperature models with the following core parameters:
| parameter item | Customized indicators |
| --- | --- |
| structural form | Split type (probe and transmitter installed separately) |
| Tested medium | Gas, liquid, solid surfaces (suitable for high temperature scenarios) |
| Measuring range | 0 ℃~300 ℃ (high temperature type) |
| Temperature measurement accuracy | Level 0.5 |
| Probe form | Standard length PT100 probe (customizable length) |
| signal cable | High temperature resistant shielded wire, standard length 2 meters (customizable) |
| Cable temperature resistance | Long term work at 200 ℃ environment |
| shielding performance | Double layer shielding, anti electromagnetic interference |
| Transmitter operating temperature | -20 ℃~+50 ℃ (transmitter end) |
| Applicable scenarios | Ground fissure hot gas monitoring, high-temperature pipeline temperature measurement, kiln surface temperature measurement, etc |
| Customization Description: In addition to standard products, Shanghai DAQ-IoT can provide customized services according to customers' specific application needs, including temperature measurement range expansion, probe form customization, cable length and material selection, special protection level, etc. For details, please consult the sales engineer. |
| --- |
**9.2 View Cloud Platform Parameters**
| parameter item | technical indicators |
| --- | --- |
| Device access capacity | Single tenant supports 100000 devices |
| Data storage cycle | Default 3 years, expandable |
| Data update frequency | The fastest is 1 minute |
| alarm method | SMS/WeChat/email/APP push/voice call |
| Data export | Support exporting in Excel/CSV/PDF format |
| API interface | RESTful API / MQTT / WebSocket |
| Deployment method | Public Cloud SaaS/Private Cloud Deployment |
| Data Security | SSL encrypted transmission/data encryption storage/multi-level permissions |
**10、 Advantages of the plan**
**10.1 Technical advantages**
**Solar powered, no wiring and maintenance required:**Efficient solar panels combined with large capacity lithium batteries can work continuously for 7-15 days on rainy days, completely eliminating dependence on mains electricity and suitable for outdoor environments without electricity. Low power design ensures long-term stable operation and significantly reduces maintenance costs.
**4G wireless transmission, wide coverage:**Adopting 4G full network module, supporting three major operator networks, data can be transmitted wherever there is a mobile signal. No need to build Gateway, flexible deployment of measurement points, can cover a wide range of monitoring areas.
**PT100 high-precision temperature measurement:**Adopting A-grade PT100 platinum resistance Sensor, the temperature measurement accuracy reaches ± 0.15 ℃, meeting the high-precision application requirements of geological monitoring, industrial temperature measurement, etc. Wide temperature measurement range suitable for various extreme environments.
**High protection level, suitable for harsh environments:**IP67 protection level, waterproof and dustproof, wide temperature range of -40 ℃~+85 ℃, can operate stably for a long time in harsh environments such as mines, wilderness, deserts, and high cold.
**10.2 Economic advantages**
**Low deployment cost:**No wiring, no mains power, no Gateway, a single measuring point can work independently, significantly reducing initial construction costs. Compared to traditional wired monitoring solutions, the overall cost has been reduced by more than 50%.
**O&M Low cost:**Solar power supply is free of electricity fees, wireless transmission is free of communication line maintenance, product design life is over 5 years, and long-term O&M cost is extremely low. Cloud platform unified management reduces manual inspection workload.
**Strong scalability:**The system supports flexible expansion of the number of measurement points, from a few to several thousand, which can be managed uniformly. Newly added measurement points can be put into use by installing equipment and registering the platform, without the need to modify the existing system.
**10.3 Service Advantages**
**Independent research and development, controllable technology:**Hardwareis independently developed and produced byShanghai DAQ-IoTTechnology Co., Ltd. The full chain technology fromHardwareto cloud platform is independently controllable, and customized development services can be provided according to customer needs.
**Professional team, quick response:**We have a professional technical support team that provides full process services from solution design, installation guidance toO&Mguarantee. 24/7 technical support to ensure stable system operation.
**Experienced in the industry:**Having rich project experience in multiple industries such as mining, geology, environmental protection, and industry, with a deep understanding of industry needs, we can provide customers with the most practicalsolution.
**Shanghai DAQ-IoTNetwork Technology Co., Ltd**
[http://DAQ-IOT.com](https://link.zhihu.com/?target=http%3A//DAQ-IOT.com) |Professional IoTData Acquisitionand monitoring solution provider