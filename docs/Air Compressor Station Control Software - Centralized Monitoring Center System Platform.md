<https://zhuanlan.zhihu.com/p/2071304559142629402>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution professional provider, industrial Data Acquisition expert (professional account), and data acquisition IoT editor daq iot would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq - iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
**1 Air compressor[Centralized monitoring system](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E9%9B%86%E4%B8%AD%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
**1.1[Centralized monitoring center](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E9%9B%86%E4%B8%AD%E7%9B%91%E6%8E%A7%E4%B8%AD%E5%BF%83&zhida_source=entity)**
Shanghai DAQ-IoT Network Technology R&D[Air compressor station](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E7%A9%BA%E5%8E%8B%E6%9C%BA%E7%AB%99&zhida_source=entity)The centralized monitoring center provides a three-level drilling view from "panorama → station building → equipment", and this platform extends its capabilities to multi terminal visualization.
Panoramic cockpit (large screen): GIS map displays the geographical locations and pipeline connections of three station buildings; The global status panel displays the number of online devices, operating devices, total system gas production, main pipeline pressure, and comprehensive gas electricity ratio; Real-time Alarm scrollbar, energy efficiency dashboard, equipment status matrix, trend curve;
Station building Real-time monitoring: Display all equipment status, key parameters (pressure/temperature/power/loading rate), running/standby/fault/offline status color codes according to the dimensions of the station building;
• Device details panel: Depth details of a single device (parameter list, Real-time curve, cumulative running/loading time, maintenance records, alarm history);
• Network topology diagram: segmented pressure, pressure loss rate, key valve and gas storage tank status of the network;
Video linkage monitoring: integrated with on-site video cameras, automatic pop-up linkage in case of fault alarm;
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b9/b9385423b02554b8.jpg)
**1.2 Remote Control Center (Manual Remote Centralized Control)**
This platform adopts the "manual remote control" mode, where operators remotely control all equipment in the three station buildings through the central control room screen or web management backend. The control instructions are issued by the central platform to the edge Gateway, and then passed through by the edge Gateway[Modbus](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=Modbus&zhida_source=entity) /Hardwired transmission to on-site equipment. The control panel and typical operation process are described as follows:
Operator login → Select target device → Select control command → Platform secondary confirmation → Edge Gateway execution → Device status confirmation feedback → Operation log recording;
High risk operations (startup/uninstallation/parameter adjustment) require dual person review (operator+shift leader), and the platform implements this through permission grading;
If no execution feedback is received within 30 seconds after the instruction is issued, it will automatically roll back and raise an alarm.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/17/1726f071aab386ce.jpg)
**1.2.1 Safety interlock mechanism for manual remote control**
| protection mechanism | implementation method | Explanation |
| --- | --- | --- |
| Secondary confirmation of operation | Front end pop-up window+double confirmation of high-risk operations | Prevent misoperation |
| Permission tiering | Operator/Engineer/Administrator Level 3 Permissions | The operations that can be executed at different levels are different |
| Security interlock | Edge Gateway hard logic protection | Repeated startup and delayed shutdown after uninstallation are prohibited during operation |
| Operation timeout protection | No response within 30 seconds of instruction issuance → Automatic rollback | Prevent command suspension caused by communication interruption |
| Batch operation restrictions | Select up to N devices at a time | Prevent widespread misoperation |
| Full process audit | Full record of operator, time, instructions, and results | Traceability and recoverability |
**1.2.2 Data Acquisition IoT Edge Gateway End Security Interlocking Logic**
• Power outage maintenance: Edge Gateway loses power → The air compressor maintains its current state;
• Prohibition of reverse operation: devices in operation are prohibited from starting again, and devices in shutdown are prohibited from stopping again;
• Fault self-protection: Automatic locking of control instructions in case of equipment failure, only allowing shutdown operation;
• Load protection: Wait at least 3 minutes after uninstallation before reloading (to protect the motor);
• Low pressure protection: When the pipeline pressure is below the safety threshold, an alarm will be triggered and the operator will manually intervene;
Limit protection: Parameters such as target pressure and speed can only be set within a safe range.
**1.2.3 Comparison of Three Level Control Modes**
| Control method | Operation position | Applicable scenarios |
| --- | --- | --- |
| Platform remote control | Central control room web | Daily operation scheduling (main method) |
| Edge on-site control | Touch screen at the edge of the station building Gateway | Backup operation during network interruption |
| Equipment body control | Air compressor/dryer on-site | Maintenance, debugging, emergency response |
**1.3 Control Strategy Management**
Although control commands are manually issued, theShanghai DAQ-IoTplatform provides strategy configuration functions to assist in operational decision-making, including sequence/rotation strategies, primary and backup machine strategies, frequency conversion priority strategies, dryer linkage strategies, etc. The configuration interface displays the current operating queue and equipment status in a graphical manner (refer to Figure 2-3 and Figure 2-4).
The platform Real-time displays the power, loading rate, and gas electricity ratio of each device, allowing operators to determine the optimal unit combination based on this information; The pressure trend chart of the main pipeline assists in determining the timing of loading/unloading; The energy efficiency ranking panel guides operators to prioritize the use of high-efficiency units; When the system detects abnormalities (such as low/high pressure, equipment failure, etc.), it will automatically pop up a window to remind the operator to handle them.
Design principle: The platform provides data, status, trends, and suggestions, but does not replace human judgment. The final control decision is made by the operator, and the platform is responsible for safety interlock and command issuance.
**1.4 Data collection IoT[Intelligent O&M Center](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E8%BF%90%E7%BB%B4%E4%B8%AD%E5%BF%83&zhida_source=entity)**
The intelligent O&M center focuses on equipment ledger, covering maintenance plans, predictive maintenance, fault alarms, spare parts management, and knowledge base. Its main capabilities include:
Equipment ledger management: Record basic equipment information (brand, model, serial number, commissioning date, rated parameters) full lifecycle;
• Maintenance plan and reminder: Develop regular maintenance, filter element replacement, and lubricant replacement plans based on operating time/cumulative loading and unloading times, and automatically push them;
Predictive maintenance: Identify equipment performance degradation based on indicators such as specific power, loading rate, and vibration trend, and provide early warning;
• Fault alarm and root cause analysis: graded alarms (urgent/important/general), combined with knowledge base to provide root cause suggestions;
• Spare parts management: spare parts inventory, minimum inventory warning, procurement recommendations;
• O&M knowledge base: SOP for common fault handling, emergency operation tickets, equipment files.
**1.5 Report and Decision Center**
Provide daily, weekly, monthly, annual, and custom report tools, supporting the generation of operational reports, energy efficiency reports, and cost reports by equipment, station building, and system dimensions. Export formats support Excel and PDF.
**1.6 System Management**
Basic capabilities such as user and permission management, device model management (version management), alarm rule configuration, system log auditing, system configuration and backup recovery ensure the maintainability and auditability of the platform.
---
**2 [Energy consumption monitoring and analysis](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E8%83%BD%E8%80%97%E7%9B%91%E6%B5%8B%E4%B8%8E%E5%88%86%E6%9E%90&zhida_source=entity)system**
**2.1 Design Concept**
The energy consumption monitoring and analysis based on data collection and IoT is the core differentiating ability of this platform from traditional centralized control systems. The design goal is to upgrade from "passive control" to "active energy conservation": Data Acquisition → indicator calculation → diagnostic analysis → optimized control → effect verification to form a complete energy efficiency management loop. The comparison of pressure control effects before and after the transformation can be seen in Figure 7-1, which shows the effect of narrowing the pressure band from 1.0 bar to 0.4 bar before and after the centralized control is put into operation, as well as the significant difference in air compressor power (loading 150 kW/unloading 45 kW) under loading/unloading conditions.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d9/d968585334e87bac.jpg)
**Figure 7-1 Comparison of pressure data before and after the operation of iControl centralized control system (replaced by data acquisition IoT centralized control system)**
Figure 7-1 is from the Ingersoll Rand New iControl centralized control scheme (which can be replaced by the low-cost centralized control scheme of Shanghai DAQ-IoT). Operation case: Before operation, the system pressure band was 6.5~7.5 bar (fluctuation 1.0 bar), and after operation, it stabilized at 6.2~6.6 bar (fluctuation 0.4 bar); The pressure band is reduced by 0.3 bar, and the system energy-saving rate can reach 2.1%. On the basis of using iControl's pressure control capability, this platform further achieves quantitative evaluation through indicators such as gas electricity ratio, specific power, and loading rate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ad/ada97e0516402793.jpg)
**Figure 7-2 Comparison of Air Compressor Loading/Unloading Power (Loading 150 kW/Unloading 45 kW)**
Figure 7-2 visually illustrates the power difference between the loading and unloading states of the air compressor (typical values of loading 150 kW and unloading 45 kW). The higher the loading rate and the lower the no-load rate, the better the gas to electricity ratio. This comparison provides a quantitative basis for our platform's energy-saving strategies such as reducing frequent loading and unloading and improving loading rates.
**2.2 Data Acquisition System**
**2.2.1 Add Sensor and Instrument Deployment**
To build a complete energy consumption data foundation, the following Sensor and measuring instruments need to be added to the existing system:
| Serial number | Instrument type | Installation location | quantity | Collect parameters | Interface type |
| --- | --- | --- | --- | --- | --- |
| 1 | smart electricity meter | Each air compressor inlet end | 13 units | Voltage, current, active power, power factor, cumulative electricity consumption | Modbus RS485 |
| 2 | smart electricity meter | Each dryer inlet end | 9 units | Same as above (small range) | Modbus RS485 |
| 3 | smart electricity meter | Main entrance line of station building | 3 units | Total power and electricity consumption of the station building | Modbus RS485 |
| 4 | gas flowmeter | Each air compressor outlet | 13 units | Instantaneous flow rate, cumulative flow rate, medium temperature | 4–20 mA / RS485 |
| 5 | gas flowmeter | Main exhaust pipe of station building | 3 units | Total gas production of the station building | 4–20 mA / RS485 |
| 6 | gas flowmeter | Gas branch pipes for each workshop | N units | Workshop gas consumption | 4–20 mA / RS485 |
| 7 | Pressure transmitter | Manage Gateway key node | 6 of them | Segmented pipeline network pressure | 4–20 mA |
| 8 | Temperature Transmitter | Air compressor exhaust port | 13 units | exhaust gas temperature | 4–20 mA |
| 9 | dew point meter | Drying machine outlet | 6 units | Dew point temperature of compressed air | 4–20 mA |
| 10 | Cooling water flow meter | Cooling water pipeline | 3 units | Cooling water flow rate (optional) | 4–20 mA |
**2.2.2 Data Acquisition Frequency and Storage Strategy**
| data type | sampling frequency | storage strategy |
| --- | --- | --- |
| Real-time Control data (pressure/temperature/power) | 1 s | Edge memory+platform timing library (1 s raw value) |
| Accumulated energy consumption data (electricity/gas) | 5 s | Platform timing library |
| Calculation of energy efficiency indicators | 1 min | Time series library+relational library |
| statistics[aggregated data](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E8%81%9A%E5%90%88%E6%95%B0%E6%8D%AE&zhida_source=entity)(Hour/Day/Month) | Quasi aggregation ofReal-time | Relationship library (permanently saved) |
| Event data (alarm/start stop/fault) | event trigger | Relationship library+search engine |
**2.3 Energy Efficiency Index System**
**2.3.1 Core Energy Efficiency Indicators**
| indicator | unit | Calculation formula | Application hierarchy |
| --- | --- | --- | --- |
| Input specific power | kW/(m³/min) | P\_input / Q\_output | stand-alone |
| gas-to-electricity ratio | kWh/m³ | ΣE\_elec / ΣV\_air | Single machine/station building/full system |
| Comprehensive gas electricity ratio | kWh/m³ | (ΣE\_comp+ΣE\_dry+ΣE\_aux) / ΣV\_net | Station building/entire system |
| Loading rate | % | T\_loaded / T\_total × 100% | stand-alone |
| Empty load rate | % | T\_unloaded / T\_total × 100% | stand-alone |
| Volumetric efficiency | % | Q\_actual / Q\_rated × 100% | stand-alone |
| Pipeline pressure loss rate | % | (P\_station − P\_end) / P\_station × 100% | pipeline network |
| Dew point qualification rate | % | T\_data in-range / T\_total × 100% | post-processing |
| leakage rate | % | Q\_no load/Q\_full load (non production period) | pipeline network |
| Waste heat recovery rate | % | E\_recovered / E\_heat\_total × 100% | Station building (optional) |
**2.3.2 Economic indicators**
| indicator | unit | Explanation |
| --- | --- | --- |
| Daily electricity bill | ¥/day | Time of use electricity price calculation for peak and valley |
| Unit gas cost | ¥/m³ | Total electricity cost ÷ Total gas production |
| Monthly/Annual Energy Consumption Cost | ¥ | Trend analysis and year-on-year month on month comparison |
| energy-saving benefits | ¥ | Savings compared to the baseline |
| carbon emission reduction | tCO₂ | Converted based on grid emission factors |
| ROI/investment payback period | year | Analysis of investment recovery in renovation |
**2.3.3 Energy Efficiency Level Benchmarking**
The platform automatically benchmarks GB 19153-2019 based on the measured input specific power values《[Energy efficiency limit values and energy efficiency grades for volumetric air compressors](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E5%AE%B9%E7%A7%AF%E5%BC%8F%E7%A9%BA%E6%B0%94%E5%8E%8B%E7%BC%A9%E6%9C%BA%E8%83%BD%E6%95%88%E9%99%90%E5%AE%9A%E5%80%BC%E5%8F%8A%E8%83%BD%E6%95%88%E7%AD%89%E7%BA%A7&zhida_source=entity)》：
Level 1: Highest energy efficiency (advanced level of energy conservation);
Level 2: Energy saving evaluation level;
Level 3: Energy efficiency limit value (market entry threshold).
When it is below level 3, the platform will automatically trigger a warning. It is recommended to arrange a special energy efficiency assessment and rectification.
**2.4 Energy consumption analysis function module**
**2.4.1 Real-time Energy Efficiency Monitoring**
Energy efficiency heat map: Display the Real-time gas electricity ratio of each station building and equipment with a heat map, and issue a red warning for exceeding the standard;
Energy Efficiency Ranking: Horizontal comparison ranking of energy efficiency of multiple units of the same model, guiding operators to prioritize the use of high-efficiency units;
• Power Stacking Diagram: Analysis of Power Proportion of Air Compressor+Drying Machine+Auxiliary Equipment;
• Electricity consumption structure analysis: pie chart of the proportion of electricity consumption during peak/off peak/off peak periods.
**2.4.2 Energy Efficiency Trend Analysis**
Gas electricity ratio trend curve: supports multi granularity of hours/days/weeks/months/years, including moving averages;
Energy efficiency attenuation analysis: Identify the trend of equipment performance degradation (such as monthly increase in specific power → rotor wear warning);
• Same period comparison: Energy efficiency comparison with the same period last year and the same period last month;
Baseline management: Set energy efficiency baselines and continuously track deviations.
**2.4.3 Abnormal Energy Consumption Diagnosis**
| Exception Type | trigger condition | Diagnostic Logic |
| --- | --- | --- |
| Abnormal increase in gas to electricity ratio | Actual value>benchmark value × 120% | Association check: loading rate ↓/leakage ↑/filter blockage |
| High no-load energy consumption | Empty load rate>30% and duration>30 minutes | Suggestion: Reduce the number of operating units/lower the target pressure |
| Low loading rate | Loading rate<50% | Suggestion: Reduce the number of operating units |
| Excessive pressure loss in the pipeline network | Pressure loss rate>5% | Related inspection: Filter/dryer/pipeline blockage |
| Compressed air leakage | Non production period traffic>benchmark | Initiate the leak detection process and estimate the amount of leakage |
| Poor cooling effect | Exhaust temperature>rated value+15 ° C | Related inspection: Cooling water/air cooling system |
| Low power factor | PF < 0.85 | Suggest installing reactive power compensation |
**2.4.4 Energy saving optimization suggestions**
Based onData Analyticsand threshold rules, automatically identify energy-saving opportunities and push them to operators for reference:
Pressure optimization: Can the current target pressure be lowered (reducing 1 bar ≈ saving 7% energy);
• Quantity optimization: The optimal operating quantity under the current gas demand;
• Suggestions for frequency conversion renovation: Identify power frequency units suitable for installing frequency converters;
Post processing optimization: evaluation and optimization suggestions for the regeneration gas consumption of the dryer;
Leakage control: Estimate the electricity cost loss corresponding to the leaked gas volume and promote maintenance;
• Waste heat recovery: evaluation[Waste heat recovery of air compressor](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E7%A9%BA%E5%8E%8B%E6%9C%BA%E4%BD%99%E7%83%AD%E5%9B%9E%E6%94%B6&zhida_source=entity)Potential (for heating/hot water/process heating);
Peak valley electricity optimization: Develop off peak operation strategies based on the capacity of gas storage tanks.
**2.5 Carbon Emission Accounting**
Automatically calculate carbon emissions based on national/local power grid emission factors; Benchmarking industry benchmarks for carbon quota management, showcasing carbon emission surplus/shortfall; Track and compare the carbon reduction effects before and after the renovation, and support the construction of green factories/carbon management systems.
**2.6 Energy Efficiency Reporting System**
| Report Type | Content | frequency | push method |
| --- | --- | --- | --- |
| Energy consumption daily report | Summary of daily gas electricity ratio, electricity consumption, gas volume, and anomalies | Every day at 08:00 | Enterprise WeChat/DingTalk/Email |
| Energy Efficiency Weekly Report | Weekly trends, ranking changes, anomaly analysis | every Monday | Enterprise WeChat/DingTalk/Email |
| Energy Efficiency Monthly Report | Monthly comprehensive energy efficiency, cost, carbon emissions, year-on-year and month on month comparison | 1st day of each month | Email+platform archiving |
| Equipment energy efficiency file | Energy efficiency curve of a single device full lifecycle | Real-time Update | Platform View |
| Energy saving Effect Verification Report | Comparison before and after renovation, ROI analysis | on demand | Platform export |
---
**3 Software Hardware Configuration Checklist**
**3.1 Edge Intelligence Gateway**
| Category | equipment | quantity | Remark |
| --- | --- | --- | --- |
| edge | Shanghai DAQ-IoT Edge Intelligence Gateway DAQ-GP-GWRTU | 4 units | 1 unit is shared between station buildings 1 and 2, 1 unit is used for station building 3, and 1 unit is reserved |
| Protocol adaptation | Air compressor Protocol conversion Gateway (Ingersoll Rand adaptation version) DAQ-GP AMmodbus | 4 units | 1 trailer, 5 covers 10 ML350s |
| Protocol adaptation | Air compressor conversion fromProtocoltoGateway（[Atlas](https://zhida.zhihu.com/search?content_id=281282985&content_type=Article&match_order=1&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF&zhida_source=entity)DAQ-GP AMmodbus adapted version | 1 unit | Covering 3 GA315 units |
| Protocol adaptation | Wireless communication management machine/intelligent terminal | 3 units | Modbus RTU master station, Ethernet upstream |
**3.2 Sensing and Measuring Instruments**
| Category | equipment | quantity | Remark |
| --- | --- | --- | --- |
| sensing | Data acquisition IoT intelligent power monitoring instrument | 26 of them | Air compressor 13+dryer 9+main inlet 3 |
| sensing | gas flowmeter | 16 of them | Air compressor outlet 13+main pipe 3 |
| sensing | Pressure transmitter DAQ-IoT | 5 of them | Manage Gateway key node |
| sensing | Dew point meter DAQ-IoT | 5 of them | Drying machine outlet |
| sensing | Temperature Transmitter | 17 of them | Air compressor exhaust 13+environment 3 |