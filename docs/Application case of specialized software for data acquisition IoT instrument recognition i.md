<https://zhuanlan.zhihu.com/p/2073116416425857889>
**[Specialized software for data acquisition and IoT instrument recognition](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E4%BB%AA%E8%A1%A8%E8%AF%86%E5%88%AB%E4%B8%93%E7%94%A8%E8%BD%AF%E4%BB%B6&zhida_source=entity)Application cases in chemical plants**
**—— [Intelligent Inspection Project for Langxi Delong Metal Passivation Production Line](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E9%83%8E%E6%BA%AA%E5%BE%97%E9%9A%86%E9%87%91%E5%B1%9E%E9%92%9D%E5%8C%96%E7%94%9F%E4%BA%A7%E7%BA%BF%E6%99%BA%E8%83%BD%E5%B7%A1%E6%A3%80%E9%A1%B9%E7%9B%AE&zhida_source=entity)**
**1、 Customer background**
Langxi Delong Metal Products Co., Ltd. is a production-oriented enterprise specializing in metal surface treatment, with the core process being metal passivation treatment. The passivation production line in the factory area includes **[Ultrasonic oil removal tank](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E8%B6%85%E5%A3%B0%E6%B3%A2%E9%99%A4%E6%B2%B9%E6%A7%BD&zhida_source=entity)Electrolytic degreasing tank[Hot water immersion washing tank](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E7%83%AD%E6%B5%B8%E6%B0%B4%E6%B4%97%E6%A7%BD&zhida_source=entity)Pre passivation tank, passivation tank[Zhonghe tank](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E4%B8%AD%E5%92%8C%E6%A7%BD&zhida_source=entity)Alkaline tank[closed slot](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E5%B0%81%E9%97%AD%E6%A7%BD&zhida_source=entity)** Waiting for multiple process units, each slot is equipped with independent [PH meter](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=PH+%E8%AE%A1&zhida_source=entity)There are more than ten online instruments along the entire line, including temperature control meters.
[Passivation process](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E9%92%9D%E5%8C%96%E5%B7%A5%E8%89%BA&zhida_source=entity)Extremely strict requirements for the temperature and pH value of the tank solution - temperature deviation exceeding ± 5 ℃, pH value deviation[Process window](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E5%B7%A5%E8%89%BA%E7%AA%97%E5%8F%A3&zhida_source=entity)All of these will directly lead to insufficient adhesion of the coating and a decrease in salt spray resistance, resulting in the scrapping of the entire batch of workpieces.
**2、 Customer pain points**
| pain point | specific manifestations |
| --- | --- |
| Low efficiency of manual inspection | The operator patrols the line every 2 hours and records more than ten pieces of instrument data, which is time-consuming and prone to missing or making mistakes |
| Abnormal response lag | Temperature control meter jumping and pH meter drift often need to wait until the next round of inspection to be discovered, and the product has been processed in the unqualified tank solution for several tens of minutes in the middle |
| Old instruments cannot be connected to the internet | On site pH meters and temperature control meters are mostly analog pointers/digital tube displays, without RS485/Ethernet interfaces. Traditional data acquisition solutions require the replacement of all instruments, resulting in high renovation costs and significant production losses |
| Data cannot be traced | Paper records are difficult to archive and query, and when quality problems occur, it is impossible to trace the process parameters at that time |
| High labor costs | Dedicated personnel are responsible for meter reading, and it is difficult to ensure the quality of night and holiday inspections |
**III solution**
[Shanghai DAQ-IoT website](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)Deploying for Langxi Delong Metal **Specialized software system for instrument reading recognition**, using **Visual recognition camera+Edge Computing+cloud data platform** Architecture, in **Do not replace any existing instruments, do not stop production for renovation** On the premise of achieving automatic collection of instrument data, monitoring of Real-time, and abnormal alarms for the entire line.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c7/c7a7367c62ccc26b.jpg)
**3.1 System Architecture**
| ┌─────────────────────────────────────────────────┐│   On site layer (no need for renovation) ││ [PH meter](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=PH%E8%AE%A1&zhida_source=entity) X 8 | Temperature Control Meter X 7 | The original control cabinet remains unchanged └----------------------------------------------------------------------------------   │ Optical image (without wiring) ┌────────────────────▼────────────────────────────┐│   Collection layer: IP camera+Edge Computing box │ │ High definition camera aimed at dashboard, capturing digital tube/pointer images │ │ Instrument recognition software V2.0 local running recognition algorithm └-------------------------------------------------------------------------------/[MQTT](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/Modbus ┌────────────────────▼────────────────────────────┐│   Platform layer: Delong Passivation Line Online Data Query System ││ Real-time Data | Historical Curve | Upper and Lower Limit Alarm | Data Export │└---------------------------------------------------------------------- |
| --- |
**3.2 Core Technology Principles**
Specialized software for instrument recognition **IP camera** Real-time collects instrument panel images and uses self-developed digital recognition algorithms to accurately identify the numerical values displayed on the digital display
1. **Identification area box selection**Select a separate recognition area for each instrument in the software interface, supporting rectangular box selection. One camera can simultaneously recognize multiple instruments
2. **preprocessing parameters**Grayscale, binarize, and denoise the image to eliminate workshop reflections and dust interference
3. **digit recognition**Based on template matching+ [Feature point algorithm](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E7%89%B9%E5%BE%81%E7%82%B9%E7%AE%97%E6%B3%95&zhida_source=entity)Identify seven digit digital tubes with an accuracy of ± 1 word
4. **data output**Recognition results according to configuration **register address**(such as passivation tank temperature control 2 → address 103, data type float\_abcd) output, can be integrated with customers' existing SCADA[MES](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=MES&zhida_source=entity) system
| From the on-site screenshot, it can be seen that the software's recognition result for the passivation tank temperature control meter is 35 ℃, which is completely consistent with the actual display of the instrument. The recognition area coordinates accurately lock the position of the digital tube. |
| --- |
**4、 Implementation content**
**4.1 Instrument point coverage**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/99/99761cbd27657878.jpg)
| Serial number | Instrument name | process parameters | Identification method | Alarm upper and lower limits |
| --- | --- | --- | --- | --- |
| 1 | Ultrasonic degreasing pH meter | PH value | Digital tube visual recognition | 10±2 |
| 2 | Electrolytic degreasing pH meter | PH value | Digital tube visual recognition | 10±2 |
| 3 | Neutralization tank pH meter | PH value | Digital tube visual recognition | 7±2 |
| 4 | Passivation tank pH meter | PH value | Digital tube visual recognition | 3±1 |
| 5 | Alkalization tank pH meter | PH value | Digital tube visual recognition | 3±1 |
| 6 | Closed slot pH meter | PH value | Digital tube visual recognition | 9.5±2 |
| 7 | Ultrasonic oil removal and temperature control | Temperature ℃ | Digital tube visual recognition | 50±5 |
| 8 | Temperature control of electrolytic oil removal tank | Temperature ℃ | Digital tube visual recognition | 50±5 |
| 9 | Temperature control of hot water immersion washing tank | Temperature ℃ | Digital tube visual recognition | 45±5 |
| 10 | Pre passivation tank temperature control | Temperature ℃ | Digital tube visual recognition | 30±5 |
| 11 | Passivation tank temperature control (× 3) | Temperature ℃ | Digital tube visual recognition | 30±5 |
**4.2 Software Function Modules**
**① Data source configuration**
* Support multiple IP camera access, each camera can be configured with multiple instrument recognition areas
* Data source naming, register address mapping, data type configuration (supports multiple byte orders such as float\_abcd)
**② Identify template configuration**
* Preprocessing parameters: adjustable brightness, contrast, and binary threshold
* Numerical parameters: Number of digits, decimal point position, sign configuration
* Identification area parameters: Visual box selection, supports rectangular/polygonal areas, one click save selection
**③ Application software parameters**
* The collection frequency can be configured (default 5 minutes/time, automatically encrypted in case of abnormalities)
* Abnormal filtering switch to prevent accidental misidentification leading to false alarms
* Data upload Protocol configurable (MQTT/HTTP/Modbus TCP)
**④ Software recognition results**
* Real-time Display the current recognition value and recognition area coordinates
* Support single step recognition testing and batch testing, convenient for on-site debugging
* Compare the recognition result with the center value and upper and lower limits Real-time
**4.3 Online Data Query Platform**
After the data is uniformly stored in the database, it is processed through **Delong passivation line online data query** Web interface for management:
* **Search by device**Pull down to select a specific instrument (such as "electrolytic oil removal tank temperature control") and view the historical data of that point
* **Filter by time**Specify start and end dates, export data for any time period
* **Alarm threshold display**Display each record simultaneously **Value, center value, lower limit, upper limit**Automatically mark in red when exceeding the time limit
* **data traceability**Accurate to second level timestamp (such as 2026/8/18 17:36:23), quality issues can be traced back accurately
**5、 Implementation effect**
**5.1 Data Acquisition Effect**
From the on-site operation data, the system runs stably:
* Continuous collection of temperature control data for passivation tank, with values within **32℃~33℃** Normal range fluctuation
* The collection interval is uniform, and the timestamp is continuous without any breakpoints
* The system has the ability to filter outliers and automatically remove interference data such as "building chemical leakage temperature control"
* **software**Specialized software for instrument recognition V2.0, which visually recognizes instrument readings through IP cameras
* **scene**Metal surface treatment passivation production line, including ultrasonic degreasing, electrolytic degreasing, hot dip water washing, pre passivation, passivation, neutralization, alkalization, sealing and other process tanks
* **instrument**Each slot is equipped with a pH meter and a temperature control meter, totaling more than ten instruments
* **data**Recognition results with center value/upper and lower limit alarms, stored in the database for online query, supporting register address mapping (float\_abcd) output
**5.2 Quantitative benefits**
| indicator | Before implementation | After implementation | degree of improvement |
| --- | --- | --- | --- |
| inspection frequency | 2 hours/time, manual | 5 minutes/time, automatic | Increase by 24 times |
| Abnormal discovery time | Average 60 minutes | ≤ 5 minutes | Shorten by 92% |
| Instrument renovation cost | 15 pieces need to be replaced[smart meter](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E4%BB%AA%E8%A1%A8&zhida_source=entity)Approximately 30000 to 50000 yuan | 0 yuan (utilizing old materials) | Save 100% |
| Production shutdown and renovation time | Need to stop production for 2-3 days for wiring debugging | 0 days (camera installation without shutdown) | No shutdown losses |
| Manual meter reading hours | About 2 people per hour per day | 0 | Annual savings of approximately 730 working hours |
| Data traceability rate | Paper records, about 60% of which can be checked | Electronic archiving, 100% traceable | Increase by 40% |
**5.3 Value of Typical Scenarios**
**Scenario 1: Automatic alarm for abnormal temperature control at night**  
The temperature control meter of a passivation tank on a night shift rose to 38 ℃ due to the adhesion of the contactor. The system recognized the limit within 5 minutes and triggered an alarm. The on duty personnel dealt with it in a timely manner, avoiding a whole tank[passivation solution](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=%E9%92%9D%E5%8C%96%E6%B6%B2&zhida_source=entity)Scrap (about 8000 yuan).
**Scenario 2: Precise tracing of quality issues**  
A batch of workpieces failed the salt spray test. By querying the historical data of the system, it was found that the pH value of the electrolytic degreasing tank in the batch briefly dropped to 9.5 (lower limit 8), which was quickly identified as insufficient degreasing. After targeted adjustments to the process, the problem was solved.
**6、 Advantages of the plan**
1. **Zero modification access**No instrument replacement, no wiring, no production stoppage, camera alignment is available, especially suitable for old factory renovation
2. **High recognition accuracy**Optimization algorithm for industrial digital tubes, with recognition accuracy ≥ 99.5%, anti reflection and anti dust properties
3. **One multi meter**A single high-definition camera can simultaneously recognize 4-8 instruments, with low cost Hardware
4. **Strong compatibility**The recognition result supports multiple Protocol outputs such as Modbus TCP, MQTT, HTTP, etc., seamlessly integrating with existing SCADA/MES/ERP
5. **Deploy quickly**From camera installation to system launch, a single production line can be completed in 1-2 days
6. **data compliance**All process parameters are automatically archived to meet the requirements [ISO 9001](https://zhida.zhihu.com/search?content_id=281644131&content_type=Article&match_order=1&q=ISO+9001&zhida_source=entity)、 IATF 16949 and other system audit requirements
7. **7、 Customer reviews**
| I used to worry that the old instruments wouldn't be able to connect to the internet, and it would cost tens of thousands of dollars to replace them all and have to be shut down. With this visual recognition solution, one camera can handle it without touching the original wiring. Now, all the temperature and pH values of the tanks can be seen on the office computer, and an automatic alarm will be triggered when the temperature exceeds the limit, which is much more worry free. Langxi Delong Metal Production Manager |
| --- |
**Regarding Shanghai DAQ-IoT website**
Shanghai DAQ-IoT Network Technology Co., Ltd. focuses on the industrial IoT field, providing **Instrument visual recognition PLC Data Acquisition、 Equipment networking, industrial data platform** To serve industries such as chemical engineering, metal surface treatment, mechanical processing, and food and pharmaceuticals, and to assist enterprises in achieving digital and intelligent production data at the lowest possible transformation cost through the use ofsolutionproducts.