<https://zhuanlan.zhihu.com/p/2093357943731368600>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c96244ff44020d82.jpg)
1. **Installation plan and system operation logic for meter reading**  
   Installation Equipment Diagram:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3a/3a973fa9801ec00a.jpg)
Collect 1:2 total incoming electricity meters (arrange for replacement with new ones)[State Grid Smart Meter](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E5%9B%BD%E7%BD%91%E6%99%BA%E8%83%BD%E7%94%B5%E8%A1%A8&zhida_source=entity)Infrared reading. ）Read the power and energy of Real-time for statistical analysis of demand and energy consumption, displaying and making charging and discharging decisions.  
Collection location 2: Three blocks at the bottom of the connected 2 # TR2 2 # TR4 transformers[Energy storage grid connected cabinet](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E5%82%A8%E8%83%BD%E5%B9%B6%E7%BD%91%E6%9F%9C&zhida_source=entity)Newly installed State Grid electricity meters. (Infrared reading.) Read the power and electrical energy of Real-time for statistical analysis, display, and decision-making of charging and discharging energy.  
Collection location 3: [PV Grid connected cabinet](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E5%B9%B6%E7%BD%91%E6%9F%9C&zhida_source=entity)Six State Grid meters (supporting infrared reading) are used to read the power and energy of Real-time for statistics, display, and comprehensive prediction of station power. They do not participate in demand calculation, but participate in Real-time control decision-making.  
Equipment architecture diagram:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/12/12bde5b3fe8221a5.jpg)
Communication topology diagram:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5f/5f72926878a81fdd.jpg)
Local raw data aggregation office:  
Microgrid control cabinet
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/71/7141c580812a4163.jpg)
**2、 Raw demand Data Acquisition method**  
Two State Grid meters are installed in the main transformer, and after replacing with new smart meters, infrared acquisition equipment is installed.  
Six PV grid connected cabinets with State Grid electricity meters installed in the station, equipped with infrared acquisition devices.  
Install 3 State Grid meters and infrared acquisition equipment in the newly installed energy storage grid connected cabinet.  
Read the value data of all State Grid electricity meters every 10 seconds, (the bottom layer collects data every 10 seconds, and the backend summarizes and stores it at a 1-minute granularity.).[Modbus polling communication](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=Modbus%E8%BD%AE%E8%AF%A2%E9%80%9A%E8%AE%AF&zhida_source=entity)The smaller the collection interval, the better. The minimum interval for on-site working conditions should be 10 seconds to achieve stable collection. Therefore, a 10 second interval is taken. ）[EMA microgrid control cabinet](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=EMA%E5%BE%AE%E7%BD%91%E6%8E%A7%E5%88%B6%E6%9F%9C&zhida_source=entity)After collecting data, generate curves and scheduling data for the current data,[Local EMS](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=Local+EMS&zhida_source=entity)Receive the scheduling instructions calculated by the EMA microgrid control cabinet system, verify the anti backflow of the multifunctional table under the 2 # and 4 # sub cabinets, execute the instructions, and transmit the actual charging and discharging data of the executed instructions back to the EMA microgrid control cabinet. At this time**After collecting all the raw data in the microgrid control cabinet, save it locally**，[Data collection IoT](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94&zhida_source=entity)Only then can data be viewed directly on the device or extracted from the device network.  
Local EMS extracts raw data from the EMA microgrid control cabinet and organizes it in the background according to**The principle of comparing data collected by the power grid at the same time and within the same 15 minute window**Create clear and intuitive comparison charts and distribute them to various receiving platforms. The final platform release[Maximum demand](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E6%9C%80%E5%A4%A7%E9%9C%80%E9%87%8F&zhida_source=entity)Whether there are differences in billing with the power grid can be compared and verified during the system trial operation process. The final data will be summarized and presented on the Local EMS data delivery platform.  
**2.1 Verification cycle**  
Third party calibration once a year.  
**2.2 Data storage period**  
The raw data of the EMA microgrid control cabinet is stored locally for 3 years and summarized and stored at a 1-minute granularity. The local storage device has sufficient space configuration to meet the two-year local storage requirements of the factory area. Local EMS data Real-time is uploaded to the cloud platform, including breakpoint resume function. Cloud data can be stored for up to 10 years with a retention period of 10 years. All collected data in the backend are tamper proof, exportable, and auditable.  
**2.3 Data Exception Handling Rules**  
**The local EMS management machine stores data with breakpoint resume function. Data exception handling rules: When the data is interrupted or the table is damaged, historical data from the same period should be used for calculation, and the responsibility should be borne by the energy storage party.**  
**2.4 Handling methods for special situations such as meter replacement and maintenance**  
**During the process of replacing or repairing equipment, on-site maintenance should be carried out within 30 minutes, and return to the factory for 3-7 days of maintenance. The device needs to temporarily stop running, and historical data must be saved before the old table is shut down (cannot be deleted or tampered with)**  
**The new meter starts accumulating measurements from 0**  
**The missing data during the table replacement period shall be supplemented by a weighted average of the historical same period/recent 3-7 days within the same time period. The supplementary data can only be included after being reviewed and signed by both parties.**  
**The accounting risks caused by data loss, table replacement, and anomalies shall be borne by the energy storage party.**  
**All relevant data will be saved locally/in the cloud before the suspension of the table, and will be updated after the new table is installed[Data starting point](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E8%B5%B7%E7%82%B9&zhida_source=entity)Reset to ensure the accuracy and consistency of subsequent operations. Before installing the meter, adjust the accuracy uniformly and provide a unified data starting point for the next stage of measurement.**  
The necessity of PVData Acquisition:  
EMA collects the electricity operation data of all power generation and consumption equipment in the station to accurately predict the subsequent power generation and load consumption trends of the station; Based on the predicted results, optimize the energy storage charging and discharging scheduling strategy to achieve full consumption of new energy on site and the lowest comprehensive electricity cost. PV data is the core collection item of the EMA platform.  
ThePVdata is an important input for EMA prediction optimization, as demand control is a comprehensive calculation of the generation and consumption of electricity within the site, with minimizing the consumption of electricity as one of the control objectives.  
**[PV Data](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=4&q=%E5%85%89%E4%BC%8F%E6%95%B0%E6%8D%AE&zhida_source=entity)Only used for decision-making in EMA control system, controlling the entire system without increasing the total demand due to the operation of energy storage, and not participating in the final demand calculation.**  
3、 Calculation formula for factory demand  
The core formula is that the total power (demand) absorbed by the factory from the power grid is equal to the actual electricity load of the factory[Energy storage power](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E5%82%A8%E8%83%BD%E5%8A%9F%E7%8E%87&zhida_source=entity)The vector sum:  
**(Total demand):** Measured by the State Grid electricity meter Real-time installed at the top of the two main incoming lines.  
**(Energy storage power):** Recorded by the State Grid electricity meter of the energy storage grid connected cabinet.**Discharge is positive (+), charge is negative (-)**。  
**(Factory pure load):** This is the derived 'if there is no energy storage, the original power consumption of the factory'.
1. **The judgment logic**  
   The new plan no longer attempts to restore the curves of the entire day, but instead precisely locks in**Maximum demand moment**Review:
| Step | Operation content | purpose |
| --- | --- | --- |
| Step 1: Lock the peak value | Find the moment when the total power of the entire month (or billing cycle) is at its maximum from the main incoming electricity meter data, and record the demand value at this time. | Determine the key time points for settlement demand. |
| Step 2: Verify energy storage | Check the state (value) of the energy storage system at the moment. | Understand whether energy storage provides power to the grid or draws power at critical moments. |
| Step 3: Calculate the impact | Calculate the pure load of the factory. | Compare the power difference with and without energy storage. |
1. **judgment result**
* **Scenario A: Energy storage is charging ()**
+ **Conclusion:** demand**Increased by energy storage**。
+ **calculation:** Increase amount=.
+ **Logic:** At this time, some of the electricity taken by the factory from the power grid is given to the production line, and some is given to[Energy storage charging](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E5%82%A8%E8%83%BD%E5%85%85%E7%94%B5&zhida_source=entity)If there is no charging, the demand will be lower.
* **Scenario B: Energy storage during discharge ()**
+ **Conclusion:** demand**Not only did it not increase, but it was actually reduced by energy storage**。
+ **Logic:** At this time, energy storage is supplying power to the factory, reducing the pressure of taking electricity from the grid. If there were no energy storage and discharge, the demand of the factory would be higher than it is now.
* **Scenario C: Energy storage standby ()**
+ **Conclusion:** energy storage**No impact on demand**。
+ **Logic:** The maximum demand at this time is entirely caused by the factory's own production load.
This plan no longer requires the installation of the DAQ-GP-PM8000 multifunction meter.
The main transformer does not need to be powered off, and two transformers in the substation and distribution room are expected to experience a 3-5 hour power outage in rotation. (including redundant time)
APVgrid connected cabinet is located in the confidential workshop and requires coordination to enter the internal area for construction (without power outage).
1. Original data collection IoT[data acquisition](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E8%8E%B7%E5%8F%96&zhida_source=entity)
**4.1 Original[data interface](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%8F%A3&zhida_source=entity)How to obtain it**
In order to meet the requirements of internal audit, financial review, and operational analysis of data acquisition IoT, the EMA microgrid control cabinet system opens standardized data interfaces to customers for obtaining unprocessed raw measurement data, including but not limited to:
Energy storage charging and discharging circuit meter 1-minute power and electricity data
1 minute active power data of the factory's total electricity meter
Data timestamp, meter number, sampling status identification (normal/missing/supplementary)
The data interface format can adopt RESTful API
1. The communication Protocol is:[modbus tcp](https://zhida.zhihu.com/search?content_id=285336615&content_type=Article&match_order=1&q=modbus+tcp&zhida_source=entity)
2. The data fields include: mains power, mains energy, PV power, PV energy, energy storage power, and energy storage energy
3. Call frequency limit: greater than or equal to 1 minute (same frequency as the original summary Data Acquisition rate). ）
4. The historical data stored in the microgrid control cabinet is for three years and is available for local viewing. The forwarded data is stored by the recipient, and the format is customized by the recipient after parsing the message.
5. API Open Permissions: Configure the IP address inside the microgrid control cabinet that needs to receive and forward data, and only forward it to the specified IP address configured.
**4.2 Data acquisition frequency and range**
The data acquisition IoT can be accessed through an API with a granularity of 1 minute or more (if the frequency of calls during the testing phase affects data transmission, both parties agree to adjust the frequency to ensure that all parties obtain consistent raw data). Pulling historical and Real-time data supports batch export on a daily/monthly basis, which is used for internal demand restoration, reconciliation, and recalculation interfaces to provide data with no less than the most recent 24 months of historical raw data
**4.3 Independent Calculation and Verification Mechanism**
The data collection IoT can be based on the raw meter data obtained from the API, and the 15 minute demand calculation method consistent with this instruction can be used to complete the following calculations on its own:
### Independent calculation of the maximum demand for the current month
### Comparison of demand before and after energy storage intervention
### Calculation and verification of incremental demand
When there is a discrepancy between the independent calculation results of the data acquisition IoT and the calculation results of the energy storage party/EMA/Local EMS, both parties should verify based on the original meter data, confirm the data caliber or calculation boundary before settling, and support recalculating the monthly 15 minute demand curve based on all original data for review.
### 4.4 Data Priority in Dispute Resolution
### In settlement disputes or audit verification scenarios, all data shall be prioritized as follows:
### 1. State Grid electricity invoice and power supply bureau measurement data
### 2. Meter level raw data (obtained through API)
### 3. EMA/Local EMS calculation results