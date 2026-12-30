<https://zhuanlan.zhihu.com/p/2083558731829209017>
| Scheme Name: | [oilfield chemicals](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E6%B2%B9%E7%94%B0%E5%8C%96%E5%AD%A6%E5%93%81&zhida_source=entity) IBC [Container bucket](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E9%9B%86%E8%A3%85%E6%A1%B6&zhida_source=entity)Remote liquid level[monitoring system](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E7%9B%91%E6%B5%8B%E7%B3%BB%E7%BB%9F&zhida_source=entity) |
| --- | --- |
| To customers: | [Mexico](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E5%A2%A8%E8%A5%BF%E5%93%A5&zhida_source=entity)Oilfield chemical service customers |
| Core equipment: | [Radar liquid level Sensor](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E9%9B%B7%E8%BE%BE%E6%B6%B2%E4%BD%8D%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity) +Communication management machine（[4G Edge Gateway](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=4G+%E8%BE%B9%E7%BC%98%E7%BD%91%E5%85%B3&zhida_source=entity)）+Tank level monitoring platform |
| Prepared Date: | September 2026 |
solution
**1、 Project background and requirement understanding**
Current main pain points:
* Relying on personnel to inspect and read the liquid level on site, the cycle is long and the data lags behind, making it difficult to detect material shortages in a timely manner;
* Supply vehicles are dispatched according to a fixed schedule, and there are often occurrences of "empty cans and material shortages affecting production" or "empty barrels and empty trips";
* The sites are scattered, with a large number of chemical drums, and the headquarters lacks a unified inventory view of the entire operational network.  
  Based on the customer requirements document, this solution needs to achieve the following goals:
* Sensor Real-time reports the liquid level of each storage tank, which is remotely visible 24/7 and does not require personnel to be present on site;
* Set three levels of alarm thresholds for reordering, critical, and empty tanks to anticipate supply needs in advance;
* Determine the priority of dispatching based on the actual liquid level, instead of a fixed schedule;
* Compare the expected and actual consumption of each site;
* adopt[cellular network](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E8%9C%82%E7%AA%9D%E7%BD%91%E7%BB%9C&zhida_source=entity)Transmission, no need to deploy Wi Fi or other additional infrastructure on-site;
* Provide a global map of all IBC barrels, with a single view to grasp the inventory status of the entire network.  
  **2、 Overall scheme architecture**  
  The system adopts a four layer architecture of "perception layer edge acquisition layer transport layer platform layer":
| hierarchy | Equipment/Software | main function |
| --- | --- | --- |
| perception layer | Top mounted radar liquid level Sensor, high/low[level switch](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E6%B6%B2%E4%BD%8D%E5%BC%80%E5%85%B3&zhida_source=entity) | Accurately collect the liquid level of each IBC barrel, with redundant hard contact alarms |
| Edge collection layer | Communication management machine (4G edge Gateway) | [Protocol Analysis](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E5%8D%8F%E8%AE%AE%E8%A7%A3%E6%9E%90&zhida_source=entity)Local cache, edge Rule Engine alarm |
| Transport Layer | 4G cellular network (local SIM card) | [MQTT](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TLS encrypted upload, no need for on-site network facilities |
| Platform layer | Tank level monitoring platform (Web, data transmission requires a public network server) | Real-time Liquid level, three-level threshold alarm, inventory map, consumption analysis |
**Overall data flow:**  
Radar liquid level Sensor (RS485)/ [Modbus RTU](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)）→ Communication management machine (Protocol parsing, local rule alarm, data caching) → 4G cellular network → Tank level monitoring platform (Real-time monitoring, map, alarm push, report).  
The architecture is in line with customer requirements“[Radar Sensor](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E9%9B%B7%E8%BE%BE%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity) +The four elements of UTM equipment, cellular network, and web platform correspond one-to-one.  
**3、 On site perception layer design**
* **Top mounted radar liquid level Sensor**26GHz radar ranging, range 0 1m~70m (covering standard IBC drums), accuracy ± 2mm, output 4-20mA or Modbus RTU (RS485),[PTFE](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=PTFE&zhida_source=entity) Anti corrosion antenna compatible with corrosive chemicals;
* **Redundant liquid level switch (optional)**High level (anti overflow) and low level (anti vacuum) hard contact switches, directly connected to Gateway or local sound and light alarm, can provide on-site alarm even if the network is interrupted;
* **Installation method**Sensor is directly installed on the top cover of the storage tank (magnetic suction/clamp fixation), without changing the existing process and daily operation, with one unit per barrel, ready to use immediately;
* **power supply**The communication management machine supports DC 9-39V wide voltage input; Well sites without mains electricity can be equipped with solar panels and lithium battery power supply packages;  
  **4、 Edge Collection and Communication Layer: Communication Management Machine**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fe/fe1c9015c35584b5.jpg)
The communication management machine plays the role of the "UTM device" in this solution, connecting the on-site Sensor with the cloud platform. According to the product manual, its core capabilities are as follows:
* **Multiple Protocol access**: Supports 19+industrial standard communications Protocol (including Modbus RTU/TCP, etc.), 4 RS485/RS232 serial ports+dual Ethernet ports, can manage multiple acquisition channels simultaneously, and one Gateway collects all IBC buckets of one site;
* **Multi channel reporting**Support 34 types of reporting Protocol (MQTT, HTTP, OPC UA slave, etc.), which can be reported to multiple platforms simultaneously; Support the combination of scheduled reporting and change reporting, taking into account both Real-time performance and 4G data costs;
* **Unrestricted location, fully functional open**The number of collection points is only related to the Hardware resource and has no authorization restrictions; Support OEM brand customization for easy delivery by integrators.  
  **5、 Local Data Acquisition software:[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)**  
   **DAQ for IIOT Universal Industrial Data Acquisition System:**
* Run on Windows/Linux (. NET6), browser (Edge/Chrome) access management page;
* Connect the liquid level Sensor through a four level configuration of "driver+link+device+factor"; Use the expression function to convert the original height value of the radar into a liquid level percentage or remaining liters (such as {self}/1000), and use numerical conversion to map the switch value to status texts such as "standby/measuring";
* Supports SQLite, MySQL, and SQL Server databases, and can store historical data at intervals or fixed points for consumption verification and reconciliation;
* The device monitoring page Real-time displays the liquid level and data time of each barrel, and supports enabling/disabling devices and reverse control.
* Support custom configuration dashboards. Customized configuration screens can be created according to customer needs.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e1/e1779db670487db5.jpg)
**6、 Platform Function Design**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/16/165d0870dc862b16.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/93/93f5ae2c1990d3f0.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1d/1d32cfb4753d43c3.jpg)
| Customer requirements | Platform implementation |
| --- | --- |
| Real-time Liquid level inquiry | Display the liquid level percentage and remaining liters of each IBC barrel on a 7 × 24 basis, without the need to physically visit the site |
| Level 3 threshold alarm | Flexible configuration of reorder/critical/empty threshold lines for each site, color change and alarm push for exceeding limits |
| Consumption forecast | Estimate the time to reach the critical low liquid level based on the downward trend of liquid level, and indicate the optimal replenishment window |
| Global inventory map | All IBC drums at the site are marked with color status on the signboard (green normal/red critical low liquid level), and a single view is used to monitor the inventory of the entire network |
| Route planning | The field team arranges vehicles according to the priority of remaining liquid level, and first replenishes the station with the least inventory. The supply route is shorter and more efficient |
| Consumption verification | Compare the expected and actual consumption of each site, and automatically prompt for abnormal fluctuations (leakage, unplanned usage) |
**7、 Example of alarm strategy (adjustable according to chemical consumption rate)**
| threshold | Typical setting | trigger action |
| --- | --- | --- |
| High liquid level (anti overflow) | ≥90% | Platform alarm |
| Reorder (minimum order) | ≤30% | Generate a replenishment plan and include it in the next vehicle dispatch |
| Critical | ≤15% | Platform red alarm, increase dispatch priority |
| Empty (empty tank) | ≤5% | Urgent notice to avoid material interruption and production stoppage |
**8、 Implementation Plan**
| stage | Job content | period |
| --- | --- | --- |
| Plan confirmation | On site investigation, Sensor and threshold selection confirmation | 1 week |
| Prototype validation | Single site prototype installation, point-to-point communication testing, platform integration debugging | 1-2 weeks |
| Platform Configuration | Site/map/threshold/alarm rule configuration, account activation | 1 week |
| trial run | 2-week trial operation of a single site to calibrate the consumption prediction model | 2 weeks |
| Batch deployment | Rolling installation and operation training by site | Scheduling based on the number of sites |
During the implementation process, we provide free remote guidance and remote configuration and debugging services.
**9、 Supply List (Example of 8 Barrels per Single Site)**
| Serial number | Equipment/Software | quantity | Explanation |
| --- | --- | --- | --- |
| 1 | Top mounted radar liquid level Sensor (Modbus RTU, anti-corrosion) | 8 units | 1 unit per barrel |
| 2 | Communication management machine (4G) | 1 unit | Site aggregation+edge alarm |
| 3 | High/low liquid level switch (optional) | 16 pieces | 1 high and 1 low per barrel, redundant alarm |
| 4 | 4G antenna and local operator SIM card | 1 set | [Cellular Data](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E8%9C%82%E7%AA%9D%E6%95%B0%E6%8D%AE&zhida_source=entity)Upload |
| 5 | Tank level monitoring platform account | 1 set | Cloud based web monitoring |
| 6 | Power adapter, installation clamp, cable accessories | 1 set | DC 9-48V wide voltage |
**10、 Service and Guarantee**
* Free remote guidance, remote configuration and debugging, data can be accessed to the customer's designated cloud platform;
* The communication management software is permanently upgraded for free, with full functionality available and support for OEM brand customization;
* Provide English[Technical Documentation](https://zhida.zhihu.com/search?content_id=283690972&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E6%96%87%E6%A1%A3&zhida_source=entity)For remote training, a Spanish version solution and interface support can be provided separately.