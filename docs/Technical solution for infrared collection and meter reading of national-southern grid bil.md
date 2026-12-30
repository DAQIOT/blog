<https://zhuanlan.zhihu.com/p/394016232>
## **1** **Background of the Proposal**
Background of the plan: The electricity sales company needs to collect electricity data from the factory's billing table, with the aim of using financial models to allow customers to purchase electricity bills in advance and at a lower price. Similar to the concept of futures in the financial sector.
## **2** **Scheme requirements**
**Requirement 1.1 Data Acquisition**
The types of data collected from the energy meter are: 1. current, 2. voltage, 3. power factor, 4. total power, 5. total no power information, 6[Maximum demand](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E6%9C%80%E5%A4%A7%E9%9C%80%E9%87%8F&zhida_source=entity)7. Electricity consumption (sharp, sharp, flat, valley)
**1.2 Database Requirements**
It is best to provide an example of the names of the tables in the database corresponding to 1 current, 2 voltage, 3 power factor, 4 total power, 5 total no power information, 6 maximum demand, 7 and electricity.
It is recommended to use SQLserver database for On-Premise, which can synchronize three times within ten minutes[cloud database](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E4%BA%91%E7%AB%AF%E6%95%B0%E6%8D%AE%E5%BA%93&zhida_source=entity)data
**1.3 Platform Requirements**
(1) Can the power data in the platform correspond to the statistical power of the "infrared collector" after setting the transformer multiplier.
(2) Can the devices in the software group automatically summarize the total power consumption of the group and display the group name on the right side.
(3) Can the software display statistical information for the three indicators of "total electricity consumption for the day", "total electricity consumption for the month", and "total electricity consumption for the year"
(4) View on the mobile terminal. For example, after entering the WeChat official account, click "Monitor" to display all the collectors, which can be more displayed in groups. If the number of installations increases in the future, hundreds of collectors will be listed on the mobile terminal. It is impossible to determine that three of them are collectors of designated users, which is inconvenient for viewing and statistics.
## **3** **Data Acquisition scheme**
This time Data Acquisition uses a 4G wireless infrared meter reader, utilizing[Infrared communication](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E7%BA%A2%E5%A4%96%E9%80%9A%E4%BF%A1&zhida_source=entity)Send and receive data, and finally push it to the platform through a wireless module.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/61/61a3a784347e8e8f.jpg)
Wireless infrared meter reader
## **4** **Database solution**
Establish a database (data) as requested by the customer, create a data table (data) containing keys (data number, organization code, company, equipment name, equipment number, update date, total energy, positive tip, etc.),[Positive peak](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E6%AD%A3%E5%90%91%E5%B3%B0&zhida_source=entity)Positive flat, positive valley,[Phase A voltage](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=A%E7%9B%B8%E7%94%B5%E5%8E%8B&zhida_source=entity)， B-phase voltage, C-phase voltage,[Phase A current](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=A%E7%9B%B8%E7%94%B5%E6%B5%81&zhida_source=entity)， B-phase current, C-phase current,[power factor](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E5%8A%9F%E7%8E%87%E5%9B%A0%E6%95%B0&zhida_source=entity)Total active power, total reactive power.
The server is deployed in the cloud and uses[Alibaba Cloud servers](https://zhida.zhihu.com/search?content_id=175689703&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)(Provided by the customer), able to perform Data Acquisition and send it to the database within five minutes (as requested by the customer). Upload to the big screen through the database.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fd/fdb31052ae6fa30f.jpg)
Database display
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fa/fac0970d2d21631c.jpg)
Hunan Coal Group Large Screen Display Interface
## **5** **O&M Cloud Platform Computer Mobile Data Display Solution**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/ca493c08aedd860a.jpg)
Computer interface diagram
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/09/0908c60240134a5c.jpg)
Schematic diagram of mobile interface
## **6** **Actual installation effect**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cc/ccdd758392189307.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7d/7d8122f1b8e136b6.jpg)