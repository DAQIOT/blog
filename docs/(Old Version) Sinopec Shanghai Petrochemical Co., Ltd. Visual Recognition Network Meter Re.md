<https://zhuanlan.zhihu.com/p/12200880473>
# 1**Project background and requirements**
## **1.1 Implementation location:**
The project is located at[Sinopec Shanghai Petrochemical Co., Ltd](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=%E4%B8%AD%E5%9B%BD%E7%9F%B3%E5%8C%96%E4%B8%8A%E6%B5%B7%E7%9F%B3%E6%B2%B9%E5%8C%96%E5%B7%A5%E8%82%A1%E4%BB%BD%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)Production line:[1500 ton carbon fiber plant](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=1500%E5%90%A8%E7%A2%B3%E7%BA%A4%E7%BB%B4%E8%A3%85%E7%BD%AE&zhida_source=entity)Spinning machine lines 1-4.
## **1.2 Project Background and Requirements:**
There are difficulties in usingData Acquisitionas a supporting mechanical instrument for the workshop production line. For the mechanical pressure gaugeData Acquisition, the instrument does not have a specific external communication interface, and the corresponding environment is corrosive, making construction difficult. Need to implement Real-timeData Acquisitionto achieve effective monitoring of production line data indicators. Based on the project background and implementation difficulty, as the supplier of products and supporting solutions, we will cooperate with the implementation party（[Changjiang Institute](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=%E9%95%BF%E6%B1%9F%E9%99%A2&zhida_source=entity)）Customize wireless timed camera image recognition solution to achieve data collection[Pointer pressure gauge](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=%E6%8C%87%E9%92%88%E5%BC%8F%E5%8E%8B%E5%8A%9B%E8%A1%A8&zhida_source=entity)The numerical values are recorded, and the camera can read meters through image analysis, enabling analysis and traceability of historical data. The internal network environment is required to implement Data Acquisition and transmission.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2f/2f4255e0d88a1149.jpg)  
# II**Technical parameters and implementation plan**
## **2.1 Technical methods and routes:**
Regarding this matter[Intelligent meter reading](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E6%8A%84%E8%A1%A8&zhida_source=entity)We plan to use camera photography and wireless data transmission for the pointer meter and detecting environmental factors,[Visual recognition](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=%E8%A7%86%E8%A7%89%E8%AF%86%E5%88%AB&zhida_source=entity)The method of reading, storing, and analyzing pointer table data; Use one or two cameras to capture a row of 5 tables.
## **2.2 Implementation of Hardware product and implementation technical solution**
Hardware product, as required, needs to be implemented in an internal network environment, using our company's matching timed camera（[SC-GP-CAM](https://zhida.zhihu.com/search?content_id=251463121&content_type=Article&match_order=1&q=SC-GP-CAM&zhida_source=entity)）POE power supply version enables signal power supply to share the same network cable, reducing the complexity of construction wiring. Considering the on-site corrosion situation, Changjiang Institute has customized a protective shell for the product.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df2c3f716a848838.jpg)
Technical Implementation Plan
## **2.3 Technical indicators:**
(1) The recognition accuracy is ≥ 99.5% while ensuring that the dial is free from dirt, water mist, glass breakage, etc; The photos taken must be clear, with instrument scales and numbers clearly distinguishable;
(2) Meter reading frequency ≤ 1 minute/time, adjustable collection frequency;
(3) The stable operation cycle of the system is ≥ 60 days; The single fault handling time is less than 24 hours, and the downtime rate caused by software problems is less than 1% (Hardware depending on the situation);
(4) Data storage time ≥ 6 months;
(5) Protection level IP65, working environment temperature -10 ° C~50 ° C, humidity 0~95% (non condensing);
# III**On site implementation and debugging**
According to the on-site instrument layout, a total of 4 sets of cameras will be provided, including 2 sets of cameras covering 2 pointer gauges and 2 sets of cameras covering 3 pointer gauges. There is a corrosive environment on site to ensure that the cameras are not corroded. Changjiang Institute will follow up with the actual environment and add heatstroke shields to the cameras (refer to the installation legend in the figure below)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8e/8ead679ae33054be.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/46/4613d34f1e1c04ce.jpg)  
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a1/a1fbf01325a2fc4e.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/eab436aa1ea0ecb3.jpg)
on-site installation
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a9/a922ae9cd2764212.jpg)  
Docking and debugging
On site docking and debugging, cooperating with the implementation party to fine tune the camera position, cleaning the camera dial (ensuring dial clarity, etc.), and eliminating influencing factors one by one: removing dial labels, avoiding protective cover water mist, changing installation positions to avoid light source reflection, etc.
# 4**Implementation results**
According to the requirements of the project party, after the successful image recognition method Data Acquisition, the data is stored in the database and a one-to-one correspondence between the image path and the recognition result is achieved.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cc/ccb01f56623cb0f7.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e2/e2192aced48445a1.jpg)
Image storage path and corresponding recognition values