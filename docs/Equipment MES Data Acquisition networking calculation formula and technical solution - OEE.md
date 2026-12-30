<https://zhuanlan.zhihu.com/p/1933533507721879959>
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
[Equipment failure rate](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E6%95%85%E9%9A%9C%E7%8E%87&zhida_source=entity) Equipment failure time/total time of equipment power on \* 100% failure time: Method 1 is calculated based on the start and end time of maintenance. Function customization:
1、 Add maintenance pause and start
2、 Abnormal category
1. Abnormal quality
2.[Plan scheduling](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E8%AE%A1%E5%88%92%E6%8E%92%E7%A8%8B&zhida_source=entity)abnormal
3. Production abnormalities
4. Equipment abnormality
(Only maintenance in this category)
The duration is only calculated in the equipment failure rate
Statistical display based on different categories (MTTR,[MTBF](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=MTBF&zhida_source=entity)Etc.)
"
[Average repair time](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E5%B9%B3%E5%9D%87%E4%BF%AE%E5%A4%8D%E6%97%B6%E9%97%B4&zhida_source=entity) Total equipment maintenance time (sum of all maintenance times)/Total number of repairs within 30 days passed[Device Management system](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Maintenance records and time can be filtered
[Equipment OEE](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87OEE&zhida_source=entity) Availability\*[Performance efficiency](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E6%80%A7%E8%83%BD%E6%95%88%E7%8E%87&zhida_source=entity)\*Quality qualification rate
[utilization rate](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E7%A8%BC%E5%8A%A8%E7%8E%87&zhida_source=entity) Equipment effective production operation time/planned operation time \* 100% "Equipment effective production operation time: the cumulative time when the equipment is in operation
Planned running time: total time for equipment to be powered on and turned on“
Performance efficiency actual output \* theoretical cycle time/equipment effective production operation time actual output, theoretical cycle time: confirm whether to manually fill based on equipment If there is no data, the performance efficiency is 1
If there is no qualified quantity, the qualified rate is 1
Energy consumption: Monthly energy consumption, 24-hour energy consumption, Real-time energy consumption
equipment[MES](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=MES&zhida_source=entity)data requirements
Energy consumption of coating machine, number of qualified products, production cycle, and number of qualified products. Energy consumption data includes monthly energy consumption, 24-hour energy consumption, and Real-time energy consumption
Energy consumption of air conditioning outdoor unit, inlet and outlet water temperature Real-time
Annealing furnace energy consumption, temperature, speed, basket operation cycle, product qualification number
Production cycle of dust removal room products, number of qualified products
UV[Spray booth](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E5%96%B7%E6%BC%86%E5%AE%A4&zhida_source=entity) Product production cycle, number of qualified products
UV/IR curing furnace energy consumption, temperature, speed, operating cycle of each workstation, number of qualified products
Production cycle and number of qualified products for anti fog spray painting room
Anti fog curing furnace energy consumption, temperature, speed, basket operation cycle, product qualification number docking method
Waste disposal equipment energy consumption docking content processing
FFU energy consumption, wind speed
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e36c4899d20f0749.jpg)
All[Device MES Data Acquisition](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87MES%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Requirement (to be done for each device)
Project Formula Remarks
Equipment failure rate Equipment failure time/Total power on time \* 100%
Equipment utilization rate: Equipment effective production operation time/planned operation time \* 100%
Average repair time: Total equipment repair time (sum of all repair times)/Total number of repairs within 30 days
Equipment maintenance interval
Equipment OEE utilization rate \* performance efficiency \* quality qualification rate
Utilization rate: effective production operation time of equipment/total time of equipment power on \* 100% operation flag
Performance efficiency Actual output \* Theoretical cycle time/Equipment effective production operation time \* 100% Processing quantity
Quality qualification rate, qualified product quantity/total production quantity \* 100% processing quantity
Energy consumption: Monthly energy consumption, 24-hour energy consumption, Real-time energy consumption. If there is, take it. If not, do not take it
Special requirements for MES data of equipment (to be collected)
[Compression machine](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E5%8E%8B%E5%90%88%E6%9C%BA&zhida_source=entity) Process parameters (file name, descent time, holding time, rise time)
[robotic arm](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E6%9C%BA%E6%A2%B0%E6%89%8B&zhida_source=entity) None
[injection molding machine](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E6%B3%A8%E5%A1%91%E6%9C%BA&zhida_source=entity) Core process parameters of injection molding machine
Temperature control parameters
Barrel temperature (segmented monitoring: feeding section/compression section/metering section/nozzle)
Mold temperature (Real-timevalue for dynamic/fixed mold partition)
Oil temperature (working temperature of hydraulic system)
Pressure and velocity parameters
Injection pressure (peak/holding pressure stage step value)
Locking force (deviation betweenReal-timevalue and set value)
Screw speed (plasticizing stage RPM)
Injection speed (mm/s, including multi-stage speed curve)
time parameter
Cooling time（[Mold Temperature Controller](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E6%A8%A1%E6%B8%A9%E6%9C%BA&zhida_source=entity)Return water temperature correlation
Opening and closing time (including buffer stage time)
Production cycle time（[Takt Time](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=Takt+Time&zhida_source=entity)）
Production data parameters
Accumulated production (classification and statistics of good/defective products)
Number of mold cavities (pressure balance among cavities in multi cavity molds)
Energy consumption data (Real-timepower curve and unit energy consumption)
status parameter
Equipment status (running/standby/fault/alarm codes)
Mold lifespan (associated with mold replacement cycle through counter)“
[Tin adding machine](https://zhida.zhihu.com/search?content_id=260968302&content_type=Article&match_order=1&q=%E5%8A%A0%E9%94%A1%E6%9C%BA&zhida_source=entity) Process parameters (soldering time, soldering iron temperature, soldering iron lifespan count, speed percentage, file name)