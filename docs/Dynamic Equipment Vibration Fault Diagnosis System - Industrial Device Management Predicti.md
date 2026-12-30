<https://zhuanlan.zhihu.com/p/2085067447229597152>
As a professional provider of IoT Data Acquisitionsolutionand an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT [data acquisition](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
-----------------------------------------------------------------------------------------------------------
**preparing unit**Shanghai DAQ-IoTNetwork Technology Co., Ltd
**1 Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5c/5cd6d7c669e9d468.jpg)
**1.1 Product Introduction**
The vibration fault diagnosis system is aimed at industrial rotating machinery equipment (water pumps, fans, motors, reducers, spray towers, etc.), based on vibration acquisitionEdge Computing、 Signal analysis andBig Datamodeling technology are used to achieve online monitoring of equipment vibration status, fault warning, and fault diagnosis analysis, replacing traditional manual inspection and completing the task[predictive maintenance](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E9%A2%84%E6%B5%8B%E6%80%A7%E7%BB%B4%E6%8A%A4&zhida_source=entity)Identify bearing damage in advance[Unbalanced rotor](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E8%BD%AC%E5%AD%90%E4%B8%8D%E5%B9%B3%E8%A1%A1&zhida_source=entity)Typical faults such as misalignment and loose base can reduce unplanned downtime and lower equipment costs.  
This system belongs to the Internet of Things for data acquisition[Industrial Internet](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E4%BA%92%E8%81%94%E7%BD%91&zhida_source=entity)The equipment predictive maintenance subsystem is suitable for process industries such as chemical, water, metallurgy, and building materials. It can be deployed independently or integrated with theIndustrial Internetplatform to achieve data interoperability among multiple systems.
**1.2 Application Scenarios**
* The circulating water pump, spray tower, and wind turbine unit in the chemical industrial park are online[Vibration Monitoring](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E6%8C%AF%E5%8A%A8%E7%9B%91%E6%B5%8B&zhida_source=entity)
* Predictive maintenance project for factory rotating equipment, replacing regular manual inspections
* 5G+Industrial Internet platform submodule, device status perception, fault visualization displayed on a large screen
* Intelligent transformation of old equipment, no need to modify the original equipment body, external Sensor to collect data
**1.3 Project Case Reference**
Shanghai DAQ-IoTNetwork Technology Co., Ltd. has undertaken multiple 5G+Industrial Internetplatform construction projects, including the Chengdu 5G+Industrial Internetplatform predictive maintenance sub project. This vibration fault diagnosis system has been implemented as a core business module and deployed for four key equipment in the factory area, including circulating water pumps and spray towers; The system Real-time collects effective vibration velocity values, time-domain waveforms, frequency spectra, and process temperature parameters, realizes equipment status visualization, realizes equipment normal/attention/abnormality/alarm/danger level five status statistics, event alarm records, historical data tracing, and provides digital support for the equipment O&M.
**2. Overall System Architecture**
It is divided into four layers: perception layer - edge collection layer - platform service layer - visualization application layer
1. **perception layer**：[Vibration Sensor](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E6%8C%AF%E5%8A%A8%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Temperature composite Sensor is installed at measuring points of water pumps, motors, and spray towers to collect raw signals of vibration acceleration, velocity, and temperature.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/75/751977fdc4ade506.jpg)
1. **Edge collection layer**Shanghai DAQ-IoT Network Industry Gateway, supports Modbus[SML](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=SML&zhida_source=entity) Wait for the industrial Protocol to complete the acquisition of raw vibration signals, edge preprocessing, and simple threshold judgment; Support 5G/Ethernet access, upload raw waveform data and statistical feature values to the cloud platform.
2. **Platform service layer**Platform backend services, including data storage Time Series Database, vibration signal algorithm analysis, fault feature library, fault diagnosis model, and alarm Rule Engine; Complete time-domain analysis and spectral analysis, extract vibration effective values, peak values, and other features, match fault feature libraries, and output fault analysis results.
3. **Visualization application layer**Large screen visualization, WEB management end, realizing device overview, trend curve[time-domain waveform plot](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E6%97%B6%E5%9F%9F%E6%B3%A2%E5%BD%A2%E5%9B%BE&zhida_source=entity)、[spectrum analysis](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=2&q=%E9%A2%91%E8%B0%B1%E5%88%86%E6%9E%90&zhida_source=entity)Process parameter curve, equipment ledger, event alarm record, historical query function, refer to the screenshot vibration fault diagnosis system large screen interface.
**3 Core Function Description**
**3.1 Equipment Overview and Statistics**
1. Statistics on the total number of monitoring devices, including the number of normal and abnormal devices, as well as the counting of dangerous events;
2. Classification and statistics of equipment status: normal equipment, attention equipment, abnormal equipment, alarm equipment, dangerous equipment, with card based visual display of equipment health distribution;
3. Counting of dangerous events Real-time, automatic counting of dangerous fault events.
**3.2 Equipment Ledger and Equipment List**
1. Equipment List: Display all monitoring equipment, such as P2808A secondary sulfur spray tower, P3104A circulating water pump 300, P3104D circulating water pump 600, P2805A fourth stage falling film absorption; Devices are identified by health status color.
2. Historical query: supports retrieving historical vibration and process data from the time dimension, and tracing the operating status of historical equipment.
3. Equipment information ledger: Maintain basic file information such as equipment number, equipment name, and equipment cardId, and manage the binding relationship of measurement points.
**3.3 Vibration signal analysis module**
**3.3.1 Amplitude Trend Chart**
display**Effective value of vibration velocity**Time varying curve, unit: mm/s; Track the trend of vibration amplitude changes over a long period of time, capture the slow deterioration process of vibration, identify the slow deterioration trend of equipment, and use it for early fault identification.
**3.3.2 Time domain waveform diagram**
Original vibration time-domain waveform, horizontal axis time, vertical axis vibration velocity mm/s; Reflect the instantaneous vibration waveform of the equipment and identify the characteristics of impact and loosening faults.
**3.3.3 Spectrum analysis**
Speed spectrum diagram, horizontal axis frequency Hz, vertical axis vibration amplitude mm/s; Perform FFT on vibration signals [fast Fourier transform](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E5%BF%AB%E9%80%9F%E5%82%85%E9%87%8C%E5%8F%B6%E5%8F%98%E6%8D%A2&zhida_source=entity)Convert time-domain signals into frequency-domain signals.
| Business value: Identifying faults through spectral features such as rotor imbalance, coupling misalignment, bearing failure, and base looseness. Different faults correspond to unique frequency components, providing core basis for fault localization. |
| --- |
**3.4 Monitoring of Process Parameters**
Synchronize the collection of equipment auxiliary process parameters, take screenshots of example temperature parameters, and form temperature time series curves.
| Business value: Combining abnormal vibration with process parameters for comprehensive judgment, distinguishing whether the vibration change is caused by equipment failure or working condition disturbance, and avoiding false alarms. |
| --- |
**3.5 Event Recording and Alarm Management**
1. All system anomalies, alarms, and dangerous events are recorded in the event log, including the event time, associated devices, alarm level, and alarm description;
2. Support alarm rule configuration: output multi-level alarms based on vibration effective value threshold and spectral feature model (Attention Exception Alarm Danger);
3. Support docking message push, expandable SMS and platform message push O&M personnel.
**3.6 Predictive Maintenance Business Capability**
1. Based on historical vibration Big Data, evaluate the trend of equipment degradation and predict the remaining operable period;
2. Provide maintenance suggestions and prompt O&M personnel: Do you need to refuel, replace bearings, align couplings, achieve predictive maintenance, and differentiate from traditional post fault repairs.
**3.7 Platform docking capability**
1. Can be connected as a submodule to the 5G+Industrial Internet platform, outputting device status, alarms, and statistical data upwards;
2. Open API interface to support data integration with third-party business systems;
3. Support unified management of multi tenant and multi factory equipment.
**4 Key Technical Principles**
1. **Time domain signal analysis**Extract the effective value and peak value of vibration velocity[kurtosis](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E5%B3%AD%E5%BA%A6&zhida_source=entity)Equivalent characteristic quantities reflect the overall intensity of vibration; Vibration speed is a universal indicator for evaluating the vibration of rotating machinery.
2. **FFT spectrum analysis**Fast Fourier transform decomposes the vibration time-domain waveform into different frequency components, and the vast majority of rotating machinery faults can be identified through spectral features.
3. **Fault feature library**Built in industrial rotating equipment fault knowledge base, including bearing fault frequency, rotation frequency, and doubling characteristics, automatically matching spectrum to identify fault types.
4. **Edge+Cloud Collaboration**Industrial Gateway edge side collects raw vibration waveforms and performs simple threshold filtering; Cloud based complex spectrum computing and AI fault diagnosis, balancing bandwidth and analytical capabilities.
5. **[Time Series Database](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=2&q=%E6%97%B6%E5%BA%8F%E6%95%B0%E6%8D%AE%E5%BA%93&zhida_source=entity)**Massive vibration time-series data storage, supporting long-term historical curve query and playback.
**5 Hardware matching (Shanghai DAQ-IoT network matching product)**
| equipment | Explanation |
| --- | --- |
| Vibration Temperature Composite Sensor | Adsorption/bolt installation, collecting vibration and temperature signals |
| Data Acquisition IoT Industrial Gateway | Support 5G, Ethernet, Modbus Protocol access Sensor, cloud data, edge preprocessing |
| Server/Cloud Resources | Deploy a vibration fault diagnosis platform that supports both private deployment and Public Cloud deployment modes |
Deployment instructions: Sensor is installed at the bearing seat of the equipment; Gateway is deployed nearby, with simple wiring, no intrusion into the original production line, and a short renovation construction period.
**6 System Deployment Modes**
1. **Public Cloud SaaS model**Directly using the cloud platform, Hardware can be connected to the internet upon power on, with fast online speed and suitable for small and medium-sized projects.
2. **Privatization On-Premise**The entire vibration fault diagnosis system is deployed on the customer's intranet server, with data not leaving the factory, making it suitable for enterprises with high data security requirements such as chemical engineering; Can be integrated into the customer's local large screen andIndustrial Internetplatform.
3. **Mixed deployment**Edge Gateway local collection, partial analysis running locally, key data synchronized with the higher-level Industrial Internet platform.
**7 System operating environment**
**7.1 Server**
Operating System: Linux; Database: Time Series Database+relational database; Support Docker deployment Containerization.
**7.2 Client side**
Web browsers can access visual large screens and management pages without the need to install a client; Support displaying monitoring interfaces on large screen displays.
**8 System benefit analysis**
1. **Reduce unplanned downtime**Early identification of potential faults, arranging maintenance before equipment damage, to avoid sudden shutdowns and production losses.
2. **Reduce the cost ofO&M**Reduce a large amount of manual inspection workload, shift from regular maintenance to predictive maintenance, and avoid excessive maintenance.
3. **Digital ledger**Equipment full lifecycle vibration data retention, fault traceability, providing data support for equipment technical transformation.
4. **Reduce security risks**The failure of rotating equipment often accompanies safety risks, and early warning should be given to avoid potential safety hazards caused by equipment damage.
**List of 9 Typical Fault Diagnosis Abilities**
| Fault Type | Diagnostic Basis |
| --- | --- |
| Unbalanced rotor | The amplitude significantly increases at the frequency conversion point |
| Coupling misalignment | 2x frequency conversion highlights |
| Bearing wear/pitting corrosion | The characteristic frequency of bearing failure appears |
| Loose base | Multi frequency, time-domain impulse waveform |
| Equipment operating condition disturbance | Vibration changes synchronously follow changes in process parameters |
**10 Delivery List**
1. Vibration fault diagnosis system software platform (including WEB large screen, backend management[Fault diagnosis algorithm](https://zhida.zhihu.com/search?content_id=284029163&content_type=Article&match_order=1&q=%E6%95%85%E9%9A%9C%E8%AF%8A%E6%96%AD%E7%AE%97%E6%B3%95&zhida_source=entity)）
2. Deployment implementation plan document, product manual, O&M manual
3. Docking and debugging services, integrating data acquisition IoT Gateway and vibration Sensor for joint debugging
4. Debugging of the Industrial Internet platform interface; On site training for personnel using the system O&M