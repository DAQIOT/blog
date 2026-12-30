<https://zhuanlan.zhihu.com/p/2023453063881465997>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider,[Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Experts (professional households),[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)The editor daq iot would like to introduce the following content here, and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), Shanghai Data Acquisition IOT Technology Co., Ltd. editor daq-iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
**Technical and construction plan**
Table of Contents 1. Background and Requirements 3. Corresponding Collection Products 7. Implementation Collection Methods, Advantages and Considerations 83.1 Technical Solution 83.2 Implementation Advantages 83.3 Factors Influencing Installation 83.4 Data Platform Display 9. Construction Plan 104.1 Installation Process 10 Water Meter Installation 10 Electricity Meter (Gas Meter) Installation 124.2 Installation Precautions 15. Construction Safety Measures 15. 6. After sales Service 16
1. **Background and Requirements**  
   Located in Maotai Town, Renhuai City, Guizhou Province, Guizhou Lixingfa Liquor Industry Co., Ltd. was established in 2008 and invested by Amash Gedi brand enterprise. The company is located in Maotai Town, a secret sauce flavored area by the Chishui River. The total planned area is 423 acres, with an annual output of 8000 tons of high-quality Daqu Mosha sauce flavored liquor and providing more than 2000 job opportunities.  
   There have been 8 standardized liquor making workshops with a total of 384 kilns put into production, which can produce more than 3000 tons of high-quality Daqu Maotai flavor Baijiu annually, 1 standardized packaging workshop with an area of 20000 square meters, 2 starter making workshops with an area of 26000 square meters, 1 complex building with an area of 15000 square meters, and 3 liquor stores with an area of nearly 10000 tons of Maotai flavor liquor.
![图片](https://picx.zhimg.com/v2-a7e8671aa59c30d2e0d3fb12ff33f589_1440w.jpg)
According to the research, there are approximately 15 water meters, 35 electricity meters, and several gas and steam meters. The distribution of meters in the factory area is relatively scattered, which is not conducive to centralized meter reading (as shown in the table below). The statistical analysis of energy consumption data for water, electricity, steam, gas, and other energy sources in the factory area is based on traditional methods that rely on manual meter reading, which result in high labor costs and cumbersome recording. The data is often recorded incorrectly or unclearly. Through on-site research, it was found that most of the meters are mechanical meters (mechanical roller water meters, electric meters) that do not have communication interfaces, and the conventional Data Acquisition method (which collects data through a data interface) does not have the conditions. Due to objective factors on site, there are significant difficulties in Data Acquisition.
| class | location description | Installation scope of control equipment | Remark |
| --- | --- | --- | --- |
| No.1 Liquor Making Workshop | 4 classes, 4 wine steamers | Distance between devices is 80 meters |  |
| class | position | Installation scope of control equipment |  |
| Boiler room |  |  |  |
Table 1 Statistics of Steam and Gas
| class | Water meter location | Water type | Water meter location |
| --- | --- | --- | --- |
| General contractor: Houshan construction site and living | Riverbank -201 # | tap water |  |
| Construction site in front of the general contractor | Ten thousand ton wine storage front -202 # | tap water |  |
| Construction site after general contracting | After 10000 tons of wine storage -203 # | tap water |  |
| Construction site after general contracting | Weighing Scale -204 # | tap water |  |
| Decoration unit water meter | Third floor of the comprehensive building (including water meters in the area) -205# | tap water |  |
| 3 # Wine Storage | Water Purification Room -206 # | tap water | 3 # Wine Storage Water Purification Room |
| packaging workshop | Water Purification Room -207 # | tap water | Packaging Building Parking Lot Water Purification Room |
| 1st floor well -208 # | tap water | The first floor of the packaging building is adjacent to the toilet, water and electricity well |
| Comprehensive Building | Gaoqu -2019 # | tap water | The water and electricity well next to the elevator on the 2nd floor |
| Low area -210 # | tap water | The water and electricity well next to the elevator on the 2nd floor |
| Kitchen Cold Water -211 # | Purified water (from packaging workshop) | Main water pipe room of the dining hall (towards the Flower Packaging Building) |
| Boiler room | Tap water -212 # | tap water | At the main water pipeline on the side of the boiler room |
| New pit mud pool | Received from Class 19 (included in the Class 19 meter) -213 # | tap water | From the pit mud room towards the basketball court, at the narrow passage behind Class 19 |
| Sewage treatment plant summary table -214 # | tap water | Pipeline well by the river opposite the sewage tank |
| General Table of Guard Room -215 # | tap water | Front guard, homeowner, pipeline well |
| Total | 15 |  |  |
Table 2 Water Meter Statistics
| class | Location of electricity meter | Mutual inductance ratio | Location of electricity meter |
| --- | --- | --- | --- |
| packaging workshop | Old production line-101 # | 80 | Inside the distribution cabinet of the old packaging line on the third floor of the packaging |
| New Production Line-102 # | 60 | Inside the transformer distribution cabinet of the high-voltage distribution room |
| Air conditioner 1-103 # | 80 | Inside the transformer distribution cabinet of the high-voltage distribution room |
| Air conditioner 2-104 # | 60 | Inside the transformer distribution cabinet of the high-voltage distribution room |
| Air conditioner 3-105 # | 60 | Inside the transformer distribution cabinet of the high-voltage distribution room |
| Elevator 1-106 # | 1 | Packaging rooftop elevator room (towards workshop 1-3 direction) |
| Elevator 2-107 # | 1 | Packaging rooftop elevator room (towards the direction of the administrative building) |
| Emergency Box -108 # | 1 | In the emergency distribution cabinet of the high-voltage distribution room |
| Water purification room -109 # | 80 | Packaging Building Parking Lot Water Purification Room |
| Outdoor Greening -110 # | 1 | Outdoor box by the river (next to the barbecue observation deck) |
| Lighting and socket -111 # | 50 | Inside the electrical box on the wall of the high-voltage distribution room (towards the direction of the fan room) |
| Fire Control Room -112 # | 1 | Inside the main electrical box of the fire control room |
| Boiler Room Table 1 | Boiler 1 # -113 # | 80 | Inside the electrical box of the boiler room duty room |
| Boiler Room Table 2 | Boiler 2 # -114 # | 40 | Inside the electrical box of the boiler room water laboratory |
| Boiler Room Table 3 | (including sewage pumping, old workshop luminous characters, front gate) -115 # | 60 | Inside the electrical box of the boiler room water laboratory |
| 1 # Wine Warehouse | Electricity Meter -116 # | 30 | Inside the electrical box of the distribution room on the first floor of the 1 # wine cellar |
| 3 # Wine Storage | 3 # Box Transformer -117 # | 120 | 630KVA transformer box transformer interior |
| Concentrated pit mud pool | Electricity Meter -118 # | 50 | Electric box in the pit mud room |
| China Construction Fifth Engineering Bureau | No.3 Box Transformer -119 # | 120 |  |
| Zhongding Five Pieces | Dormitory Building -120 # | 1 |  |
| Zhongsheng Fifth Bureau | 8 # liquor making workshop (newly added) -121 # | 120 |  |
| Decoration unit electricity meter | Third floor of the comprehensive building (including the comprehensive building) -122 # | 60 | Electric well box on the 3rd floor of the administrative building |
| Comprehensive Building | Comprehensive Building Kitchen -123 # | 60 | Canteen, kitchen, distribution well, room electrical box |
| Roof air conditioning -124 # | 30 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Public area lighting -125 # | 1 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| 2-3 floors air conditioner 1 (electric well) -126 # | 80 | Electric well box on the 3rd floor of the administrative building |
| 2-3 floors air conditioner 2 (electric well) -127 # | 120 | Electric well box on the 3rd floor of the administrative building |
| 3-5 floor summary table, negative first floor (including general contractor) | 60 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Construction electricity) -128 # |
| Summary Table of Floors 6-8-129 # | 60 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Summary table of floors 9-11, booster pump-130 # | 60 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Table 12-15-131 # | 60 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Comprehensive rooftop water heater -132 # | 80 | Distribution box in the partition of the elevator room on the administrative rooftop |
| Integrated rooftop elevator No.3-133 # | 80 | Distribution box in the elevator room of the administrative building |
| Outdoor lighting domestic sewage -134 # | 1 | Distribution room on the first floor of the administrative building (next to the elevator entrance) |
| Total | 35 |  |  |
Table 3 Electricity Meter Statistics  
We have adapted corresponding products and provided implementation plans to address the difficulties in energy consumption collection for water, electricity, steam, gas, and other sources mentioned above. Effectively collect energy consumption data usingReal-time, providing convenience for enterprise energy management. According to the existing requirements, implement the Data Acquisition of the instrument by installing a collection device and using wireless transmission to collect data from various energy consumption measuring instruments and remotely transmit it to the data platform.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/78/7807caee54834c35.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/35e498e837bb90c3.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/74/7483064e5c804a07.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/3001868231d8d360.jpg)
Main instrument types
1. **Corresponding collection products**  
   The data acquisition product that matches the corresponding meter is our company's image recognition cloud photography product: low-power wireless camera meter reader（[SC-LP-CAM](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=SC-LP-CAM&zhida_source=entity)）Main parameters and functions of the product:
| Serial number | Product Name | Functional Description | Parameter Configuration | advantage |
| --- | --- | --- | --- | --- |
| 1 | Micro Power Wireless Camera Meter Reader (SC-LP-CAM) | The camera meter reading terminal series is a battery powered wireless timed camera meter reading terminal designed for fast meter reading of traditional old mechanical instruments (such as water meters, electricity meters, gas meters, pressure gauges, etc.) or instruments that cannot communicate directly. The camera terminal takes photos at set time intervals and uploads them to the server for analysis and recognition, obtaining instrument readings. Users can view the original images and recognition result data. The terminal is equipped with a long-life lithium battery that supports data collection[NB-IOT communication method](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=NB-IOT%E9%80%9A%E4%BF%A1%E6%96%B9%E5%BC%8F&zhida_source=entity)It can overcome wireless communication obstruction caused by special on-site environments, greatly simplifying on-site deployment time and reducing construction costs. | 1. Instrument photo collection characteristics Image format type: jpg Image pixel: Maximum support 640 \* 480 Collection frequency: 10 minutes~24h, supports remote configuration Wake up mode: Interval Wake up; Timed wake-up; Alarm clock wake-up 2 Electrical characteristics Power supply method: 3.6V long-life lithium battery (non rechargeable) Battery capacity: 8500mAh Power consumption: current less than 200mA Standby current: less than 5uA3 Structural characteristics Material: PC plastic (shell) Main protection level: IP65 Water meter size: 135mm × 95mm × 55mm Electric meter size: 120mm × 110mm × 50mm Main installation method: adhesive or narrowband clamp fastening 4 Working environment temperature -25 ° C~75 ° C, humidity 0~95% (non condensing) | 1. Powered by lithium batteries, it supports about 3000 photo taking times and can last for about 7 years once a day; 2. Built in telecom IoT NB card, with nationwide signal coverage; 3. Multiple appearance forms (square, circular, convex), quickly adaptable to on-site industrial instruments; 4. Supporting cloud platform, capturing images and regularly pushing recognition results, providing free API interface. 5. The image quality is clear, the recognition accuracy is greater than 99%, and the installation is simple, reducing construction trouble and costs. |
|  |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fb/fb7c2cfb1d705908.jpg)
The product corresponds to Data Acquisition, which defaults to reporting (updating) the data platform based on a daily collection frequency and supports remote modification of the collection frequency.
1. **Implementation of collection methods, advantages of installation, and implementation considerations**  
   **3.1 Technical Proposal**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/74/74d783a426242bd6.jpg)
Figure 4 Topology diagram of technical solution  
**3.2 Implementation advantages**  
Easy installation, fast deployment, and assistance in the rapid implementation of theIoTproject.   
Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with configuration software to provide data Protocol.   
Support Alibaba Cloud, Baidu Tiangong[OneNet](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=OneNet&zhida_source=entity)Tencent Cloud Mainstream Cloud Platform data docking.   
Support remote parameter configuration to minimize personnel costs for on-site construction and maintenance.  
**3.3 Factors affecting installation implementation**  
1) Collect meter images for confirmation (the camera meter reading device is suitable for mechanical water, electricity, gas meter collection, or digital display instruments with a constantly lit screen and no jumping on the page).  
2) The size of the meter display panel (whether the camera meter reader can fully cover the display panel), the appearance shape, and whether it conforms to square or circular products  
3) Single line Data Acquisition. (Generally suitable for total collection)  
4) Collection frequency (the fastest frequency for battery powered products is once every 10 minutes, which can be set between 10 minutes and 24 hours. If you want to achieve high-frequency collection (once every 5 minutes), considering battery life issues, you need to modify the device to an external power supply version).  
5) Power supply method: Conventional battery power supply (with a capacity to support about 3000 photos), can be changed to an external power supply version.  
6) NB signal (circular products typically have built-in patch antennas, and if the collected meter is in a closed environment, it is necessary to confirm whether the signal is affected. Consider modifying it to an external antenna version).
**3.4 Data Platform Display**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3f/3f14ba832d3d3c9b.jpg)
The platform provides free API interfaces, supporting the acquisition of raw images and recognized data through API interfaces, and supporting the integration with third-party platforms through API interfaces.
**Construction plan**
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d0/d0673cce800cec9a.jpg)
Example pictures of previous installations
### 4.1 Installation process
### Installation of water meter models
1. Wipe the water meter dial clean and apply a circle around it[No Nail Adhesive](https://zhida.zhihu.com/search?content_id=272523527&content_type=Article&match_order=1&q=%E5%85%8D%E9%92%89%E8%83%B6&zhida_source=entity)。
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9b/9bc58f5b90e08bd2.jpg)
1. Insert desiccant according to the installation environment of the water meter.
![图片](https://picx.zhimg.com/v2-2f7c83e5573a39ba104419ca491221fd_1440w.jpg)
1. Try to ensure that the orientation of the meter reader installation is as aligned as possible with the dial numbers.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/08/085db6e8eeccf2fa.jpg)
1. Wait for the device to automatically wake up (according to platform settings) to check if the photos taken are clear. Magnetic activation devices can also be used, and the activation is successful when the light is on.
2. After the image upload is successful, contact the technical personnel to configure the equipment and make it read normally.
### Installation of electricity meter (gas meter)
1. Tear off 3M adhesive backing
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a0/a06cc657899e2a80.jpg)
1. Open the outer cover of the meter reader.
![图片](https://picx.zhimg.com/v2-dba85a4afe37faca6f9732d89c1257ec_1440w.jpg)![图片](https://picx.zhimg.com/v2-a79e07ae871138cdd064583002c337c0_1440w.jpg)
According to the actual situation, use zip ties or adhesive methods to fix it
1. Try to ensure that the orientation of the meter reader installation is as aligned as possible with the dial numbers.
![图片](https://picx.zhimg.com/v2-84afd82d02f2599ad76ab7f8eb4b7c90_1440w.jpg)
4. Wait for the device to automatically wake up (according to platform settings) and check if the photos taken are clear. Magnetic activation devices can also be used, and the activation is successful when the light is on.
5. After the image upload is successful, contact the technical personnel to configure the equipment and make it read normally.
### 4.2 Installation precautions
1) When installing equipment, the camera should be aimed at the dial numbers as much as possible, and the flip cover should be kept in a normally closed state.
2) After installation, please do not move it again to avoid affecting recognition. If you need to adjust the position, please contact the technical personnel to reconfigure the recognition algorithm after adjustment
3) The equipment should be kept away from damp, rainy and other installation environments.
4) After the equipment installation is completed, it can be fixed with zip ties if necessary.
5) For products powered by original batteries, it is recommended that the platform set device wake-up cycle should not be too short, otherwise it may cause frequent data uploads and lead to power depletion. The device can upload photos 2000~3000 times.
6) When the iron cover of the dial rusts or the dial has dirt, be sure to clean the dial with a scraper or shovel to make its surface dry and free of dust or oil stains.
7) For outdoor equipment, attention should be paid to preventing fogging. A 1g weight pack of calcium chloride desiccant can be attached to the inner wall.
8) The power adapter for high-frequency acquisition products (220VAC to 5VDC) requires a 220V power supply (AC/DC universal) and requires on-site installation of power cords.
9) The product camera terminal is compact in size and can be directly installed on the instrument head (fixed with matching nail free adhesive or 3M adhesive backing, optional zip ties and other fixing methods). The product itself includes a flip cover design, which does not affect normal manual meter reading.
10) After installation, lead the matching suction cup antenna (if any) to an open area above ground level or outside the box to increase signal transmission strength.
11) Each product has a corresponding unique identification code that can be bound to the location of the on-site instrument (the platform can add a note indicating the location information corresponding to the device ID).
1. **Construction safety measures**  
   1. Tools should be checked for effectiveness before use, and if they are ineffective, they should be replaced immediately.  
   2. When carrying out homework, a dedicated person should be assigned to supervise and be responsible for quality and safety throughout the entire process of the operators.  
   3. Operators engaged in engineering should be equipped with necessary labor protection equipment, such as wearing work clothes, shoes, gloves, hats, etc.  
   4. When it comes to electrical work, power should be cut off and checked before the operation, and the next step of work can only be carried out after confirming the power outage status.  
   5. Hang warning signs and padlocks on the side of the circuit breaker or switch that read 'Working, No Closing'; And hang a grounding wire on the busbar side.  
   6. Install isolation barriers in the work area to prevent walking at the wrong interval.  
   7. Construction work can only proceed after all safety measures have been taken.  
   8. When conducting cross work, it is strictly prohibited to have two work surfaces on the same work surface at the same time. And pay attention to the time arrangement of cross operation between habitual operation errors and installation work of "three no harm".  
   9. After completing the homework, conduct insulation inspection, clean up the site, remove and transport any waste, garbage, and temporary tools that are no longer needed from the site, and ensure that the work is completed, the materials are clean, the site is clean, and civilized construction is carried out.  
   10. Do not engage in fatigue warfare. Personnel who are not suitable for their positions should be transferred in a timely manner. It is strictly prohibited for those who are drunk or physically ill to work in the well.  
   11. After the construction is completed, self inspection shall be carried out first. After the self inspection is correct, the relevant person in charge of Party A shall inspect and confirm. Only after confirming that there are no errors can the power be turned on for debugging.
2. **After-sales service**
Our company promises that in order to ensure the quality of after-sales service, we have formulated service procedures and after-sales service regulations, requiring after-sales service personnel to be enthusiastic, sincere, patient, meticulous, thoughtful, and provide timely service to customers. Our company responds to after-sales service 24 hours a day. General after-sales service: Upon receiving a phone call on the same day, arrange for liaison personnel to solve various problems. Urgent or special services: Receive service calls on the same day and ensure a response within 2 hours to ensure the normal use of the user's product.