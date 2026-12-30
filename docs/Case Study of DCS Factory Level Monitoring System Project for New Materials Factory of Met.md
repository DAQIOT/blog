<https://zhuanlan.zhihu.com/p/2080747670109418430>
### 1、 Completed development content:
### 1. Large screen[Data collection IoT](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94&zhida_source=entity)Kanban development
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dd/dd26f010b26a79ac.jpg)
1-1: After logging in to the account (different data needs to be displayed according to the login role, refer to the environmental protection data requirements in the document; the environmental protection specialist logs in to the account to display the filtered data according to the formula, while other roles display the actual data), enter the data acquisition and material assembly screen, and the tabs are Home, Water Environment, Gas Environment, 1st Generation Line, 2nd Production Line, Film Coating Production Line 1 (Printing Line 1), Film Coating Production Line 2 (Printing Line 2). It is necessary to consider adding production lines in the later stage.
The default tab is the homepage, displaying data for the current date. Click on different tabs, and the large screen dashboard will switch to display the corresponding environmental and production data (refer to Attachment 1).
1-2: The homepage displays environmental data (such as water temperature, smoke, etc.)[HMI temperature](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=HMI%E6%B8%A9%E5%BA%A6&zhida_source=entity)）Overview of production data (such as equipment operating status) and visualization of charts and graphs;
Clicking on the chart or title will bring up a separate page displaying various data items corresponding to the current day's time point (refer to Attachment 1). The generation of data details requires a curve chart to analyze the trend. The page can be filtered by date, with a maximum filtering interval of 1 year. Can export Excel spreadsheets.
Environmental data requirements:
The temperature HMI setting, temperature reading, and feedback temperature of production line 1, as well as the combustion chamber temperature 1-9, temperature 1, and temperature 2 of production line 2, require formula filtering according to the following filtering rules:
Display 0 for values less than or equal to 100, display 760 directly for values greater than 100 and less than or equal to 760, and display actual values for values greater than 760.
The filtered values from the formula are stored separately from the actual values in the database. The environmental protection specialist account displays filtered values, while other role accounts display actual values.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ac/ac747008f513b406.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1b/1b5126dec06cceec.jpg)
Production Line 1 and Production Line 2
Precautions:
The data should be stored for at least one year, and the faster the production frequency of Data Acquisition, the better (100-500ms). Specific adjustments should be made according to the actual development and database, as well as the carrying capacity of Hardware. If only some production data needs to be displayed on Real-time, you can list which data it is.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/7790d55b09b3b19c.jpg)
The above 10 data are displayed as Real-time and do not need to be stored.
Support importing data into tables.
Environmental data requires the ability to query one year of historical data.
### 2. Mobile APP development
Display the required content as required.
Attachment 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ecc899bb2498bc1a.jpg)
water environment
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e5/e5fa4503d322edbd.jpg)
Gas environment of Line 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3a/3a41fa941d3e4d06.jpg)
Gas environment of Line 2
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2c/2c8605b3e624a7d2.jpg)
Production data of Line 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e7/e75291e557e3c5ae.jpg)
Production data of Line 2
### 3. Report display
The display of content parameters for each production line is chaotic, for example, data on water environment is displayed on the waste gas production line report.
| Water treatment hourly report (no need for secondary calculation) |
| --- |
| Order (from left to right) | Display point name | data identifier | unit | Remark |
| 1 | PH value | phhour | None |  |
| 2 | [COD](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=COD&zhida_source=entity)cr | codhour | mg/l |
| 3 | NH3-N | nh3nhour | mg/l |
| 4 | Hourly traffic | tduhour | m³ |
| 5 | cumulative flow | tduhour | m³ |
| 6 | water temperature | wthour | ℃ |
|  |  |  |  |  |
|  |  |  |  |  |
| Water Treatment Daily Report (No need for secondary calculation) |
| Order (from left to right) | Display point name | data identifier | unit | Remark |
| 1 | PH value | phday | None | Just display directly, there is no need to calculate the average daily |
| 2 | CODcr | codday | mg/l |
| 3 | NH3-N | nh3nday | mg/l |
| 4 | cumulative flow | tduday | m³ |
| 5 | water temperature | wtday | ℃ |
|  |  |  |  |  |
|  |  |  |  |  |
| Report on Abandoned Coating No.1 (Same as Hour and Day) (Second Calculation) |
| Order (from left to right) | Display point name | data identifier | unit | Remark |
| 1 | Non methane total dry basis value | nmhcd | mg/m³ | We need to calculate the average value before displaying it |
| 2 | operating flow rate | operatingFlow | m³/h |
| 3 | Standard flow rate | standardFlow | m³/h |
| 4 | Flue gas temperature | fluet | ℃ |
| 5 | Flue gas pressure | fluep | KPa |
| 6 | [Instantaneous value of smoke velocity](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=%E7%83%9F%E6%B0%94%E6%B5%81%E9%80%9F%E7%9E%AC%E6%97%B6%E5%80%BC&zhida_source=entity) | fluev | m/s |
| 7 | Smoke humidity | flueh | % |
|  |  |  |  |  |
|  |  |  |  |  |
| Report on Abandoned Coating No. 2 (Same as Hour and Day) (Second Calculation) |
| Order (from left to right) | Display point name | data identifier | unit | Remark |
| 1 | Methane wet basis value | ch4we | mg/m³ | We need to calculate the average value before displaying it |
| 2 | Total hydrocarbon wet basis value | thcwe | mg/m³ |
| 3 | NMHC | nmhcwe/（100-haustOW）\*100 | mg/m³ |
| 4 | NMHC wet basis value | nmhcwe | mg/m³ |
| 5 | Flow velocity | haustS | m/s |
| 6 | temperature | haustT | ℃ |
| 7 | Humidity | haustW | % |
| 8 | Standard flow rate | haustBV | m³/h |
Nmhc of exhaust gas（[Dry basis value of non methane total hydrocarbons](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=%E9%9D%9E%E7%94%B2%E7%83%B7%E6%80%BB%E7%83%83%E5%B9%B2%E5%9F%BA%E5%80%BC&zhida_source=entity)）To display it
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/76/763b08a4b379e132.jpg)
### 4. Alarm function
Alarm if the dry basis value (minute data) of non methane total hydrocarbons in exhaust gas No.1 and No.2 is greater than 20.
Alarm if the COD (minute data) of the water environment is greater than 20. NH3-N (minute data) greater than 2 alarms
Alarm method: DingTalk notification.
### 2、 Completed development content
Collection, secondary calculation, and display of exhaust gas data for Printing No.1 and Printing No.1
1. **Explanation of Minor Deviation in Report Data**
### 1、 Phenomenon description
During theData Acquisitionprocess, there were slight differences between the data collected by theGatewaysystem and the data displayed on the on-site data acquisition instrument screen. Taking the relevant data as of January 15, 2026 as an example:
* [Measurement value of operating flow rate](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=%E5%B7%A5%E5%86%B5%E6%B5%81%E9%87%8F%E6%B5%8B%E9%87%8F%E5%80%BC&zhida_source=entity)The on-site screen displays the time period value (such as 37862.1561 from 15:00-16:00) and the daily cumulative value of Gateway 37861.3531, with only a deviation in decimal or single digits
* Other indicators: The overall trend and magnitude of data such as flue gas temperature, standard flow rate measurement values, and non methane total hydrocarbon dry basis values are completely consistent, with only differences in decimal or single digits
All key indicators showed no deviation in magnitude, only differences in decimal or single digits.
### 2、 Cause analysis
**1. Collection frequency delay**
There is a millisecond level delay between the acquisition cycle ofGatewayand the instantaneous frequency of internal data updates in the data acquisition instrument. This results in Gateway obtaining the information from a certain moment in time“[Snapshot data](https://zhida.zhihu.com/search?content_id=283157127&content_type=Article&match_order=1&q=%E5%BF%AB%E7%85%A7%E6%95%B0%E6%8D%AE&zhida_source=entity)”And the on-site screen displays the dynamic value of Real-time changing. For example, dynamic parameters such as instantaneous flue gas velocity and measured operating flow rate may still undergo slight changes in a very short period of data transmission, resulting in decimal deviations.
1. **Transmission accuracy processing**
During the transmission of data from the data acquisition instrument to Gateway, it will undergo Protocol conversion and encoding processing, and the parsing results of floating-point data may not be completely consistent among different devices. Some parameters may be rounded or precision truncated, which can result in slight differences between the final presented values and the original values on site.
### 3、 Impact assessment
The current deviation is only reflected in decimal or single digits, and the overall trend and magnitude of all key indicators (such as non methane total hydrocarbon dry basis value, flue gas temperature, CODcr, NH3-N, etc.) are completely consistent, which does not affect the judgment of environmental conditions and the validity of data.