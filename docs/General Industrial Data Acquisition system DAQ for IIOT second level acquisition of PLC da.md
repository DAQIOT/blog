<https://zhuanlan.zhihu.com/p/2025262865502749340>
Shanghai Data Acquisition DAQ for IIOT[General Industrial Data Acquisition System](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E9%80%9A%E7%94%A8%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)|Second level PLC Data Acquisition High Concurrency write[InfluxDBTime Series Database](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=InfluxDB%E6%97%B6%E5%BA%8F%E6%95%B0%E6%8D%AE%E5%BA%93&zhida_source=entity) Empowering the digital transformation of industry IoT
at[Industry 4.0](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A4.0&zhida_source=entity)Today, with the deep implementation ofSmart Manufacturing, industrial data has become the core production factor driving production optimization, equipment lean, and intelligent management decision-making. As the starting point of the industrial data value chain, the Real-time performance and stability of PLC Data Acquisition, as well as the High Concurrency storage capacity of time-series data, directly determine the effectiveness of digital transformation in industrial enterprises.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/36/361de38ff6801bd5.jpg)
Currently, the vast majority of manufacturing enterprises still face pain points that are difficult to crack in the industrial Data Acquisition process: the workshop PLC brands and models are complex, and the communication Protocol is heterogeneous and incompatible, forming a serious \* \* data island \* \*; The traditional collection scheme Real-time has insufficient performance, and the minute level collection delay cannot support the monitoring and early warning requirements of the production line Real-time; When massive amounts of high-frequency time-series data flood in, traditional databases experience write lag and frequent data packet loss, making them unsuitable for industrial grade High Concurrency scenarios;[Integration of OT and IT networks](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=OT%E4%B8%8EIT%E7%BD%91%E7%BB%9C%E8%9E%8D%E5%90%88&zhida_source=entity)Difficulty, the collected data cannot be efficiently integrated with upper level business systems, ultimately resulting in over 70% of industrial equipment data not being effectively utilized.
Shanghai DAQ-IoTTechnology Co., Ltd., as a technology service provider deeply engaged in the field of industrial data acquisition and possessing core independent research and development capabilities, focuses on the core pain points of digital transformation of industrial enterprises and has launched the \* \* General Industrial IoT system DAQ for IIOT \* \*. The system has the core capabilities of \* \* second level full brand PLC Data Acquisition, InfluxDB Time Series Database native deep adaptation, industrial grade High Concurrency writing, and zero loss of full link data \* \*. It connects the entire process of industrial field equipment Data Acquisition - edge preprocessing - time sequence data storage - business system docking in one stop, creating a stable, efficient, and scalable industrial data base for all industries such as discrete manufacturing, process industry, new energy, and public utilities, helping enterprises quickly break down data barriers and unleash the core value of industrial data.
##1、 Core technological advantage: Targeting the pain points of industrial data acquisition and building a solid foundation of data value
### 1. All brands of PLCs are fully compatible withProtocol, with second level precision collection and no dead corners
In response to the core pain points of heterogeneous and difficult access of industrial field equipment Protocol, the system is equipped with an industrial grade Protocol parsing engine, which is natively compatible with 99% of mainstream PLC brands and[Industrial Communication Protocol](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity)\*\*Thoroughly solve the problem of data silos.
-Full brand coverage: Supports Siemens, Mitsubishi, Omron, Huichuan, Beifu[Rockwell AB](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E7%BD%97%E5%85%8B%E9%9F%A6%E5%B0%94AB&zhida_source=entity)The full range of PLC equipment such as Delta, Xinjie, etc. can be connected without the need for additional customized development;
-Full Protocol adaptation: Native support for S7, Modbus TCP/RTU[Profinet](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=Profinet&zhida_source=entity)、 EtherNet/IP, MC Protocol, FINS Protocol, Host Link, and hundreds of other industrial standards Protocol and private Protocol enable plug and play device acquisition;
-Second level high-frequency acquisition: Supports high-precision periodic acquisition of \* \* 100ms~1s \* \*, and can flexibly configure the acquisition frequency according to business needs. The edge end has a built-in data preprocessing module, andReal-timecompletes dirty data filtering, format standardization, and threshold verification to ensure the accuracy and effectiveness of upstream data, meeting the strict requirements of industrial site monitoring and closed-loop control.
2. Native deep adaptation InfluxDB, High Concurrency writes with zero loss
OPCoNrA ">As a collection system designed specifically for industrial IoT timing data, we have conducted \* \* kernel level deep optimization \* \* for InfluxDB Time Series Database, perfectly matching the full version features of InfluxDB 1. x/2. x/3.0, completely solving the industry problems of write lag, data timing disorder, and low storage efficiency in traditional solutions High Concurrency.
-Industrial grade High Concurrency capability: Adopting a distributed multi-threaded write architecture, a single node supports \* \* million data points High Concurrency write per second \* \*, which can stably support synchronous data storage for thousands of devices and hundreds of thousands of measurement points. The data collected in seconds can be stored in milliseconds Real-time without delay or accumulation;
-Zero loss of full link data: built-in[WAL pre write log mechanism](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=WAL%E9%A2%84%E5%86%99%E6%97%A5%E5%BF%97%E6%9C%BA%E5%88%B6&zhida_source=entity)With local caching strategy, in case of network abnormalities or database disconnections, data will be automatically cached to local edge nodes. After network recovery, data will be automatically resumed and historical data will be completed, ensuring that every piece of industrial data is complete and traceable in a 24/7 operating state;
-Ultimate storage optimization: Optimized write strategies and compression algorithms for InfluxDB temporal data characteristics, achieving a maximum data compression ratio of 10:1, saving more than 70% of storage space compared to traditional solutions. At the same time, it supports automated management of data lifecycle and adapts to the long-term storage and fast query needs of industrial massive temporal data.
3. Industrial grade high reliability architecture, flexible deployment and adaptation for all scenarios
The system adopts an industrial grade High Availability architecture design, deeply adapting to the complex operating environment of industrial sites, balancing stability, flexibility, and scalability, and meeting the digital construction needs of enterprises of different scales.
-Multi mode deployment flexible adaptation: supports edge localization deployment, industrial computer standalone deployment, server cluster deployment, cloud edge collaborative deployment and other modes, perfectly adapting to various operating environments such as Windows/Linux/domestic operating systems/Edge ComputingGateway, etc. The deployment method ofContainerizationachieves out of the box use, greatly reducing the threshold for project implementation;
-Industrial grade stable operation: Hardware level anti-interference design, can adapt to the harsh industrial environment of high temperature, high humidity, and strong electromagnetic interference in the workshop. The system supports configuration hot updates, and can modify collection points, collection cycles, and database configurations without restarting services, without affecting the normal operation of the production line;
-High scalability seamless upgrade: The system adopts a modular design, supporting linear expansion of the number of measurement points and equipment scale. From small-scale single device collection to centralized collection of tens of thousands of measurement points across the entire factory, it can be smoothly upgraded without the need to reconstruct the system architecture, protecting the enterprise's early investment.
4. Ready to use one-stop capability, bridging the entire data loop of OT/IT
The system is designed with the core concept of reducing the digital threshold for enterprises, providing one-stop capabilities fromData Acquisitionto business applications. Without complex programming, it can quickly achieve full link connectivity and value implementation of industrial data.
-Code free visualization configuration: Built in web visualization configuration interface, through drag and drop operations and graphical point mapping, PLC device access, collection rule configuration, InfluxDB database docking can be completed in just a few steps, without the need for professional programming skills. Electrical engineers can quickly complete deployment and debugging;
-Full state Real-time monitoring alarm: Equipped with a data monitoring dashboard, Real-time can visually view the device's online status, collection rate, data writing success rate, and measurement point Real-time values. It supports threshold alarms and abnormal status alarms, and alarm information can be synchronized to the management platform through SMS, API, and other methods to achieve rapid fault response;
-Seamless integration of upper level business systems: providing standardized RESTful API interfaces and[OPC UA Data Service](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=OPC+UA%E6%95%B0%E6%8D%AE%E6%9C%8D%E5%8A%A1&zhida_source=entity), can seamlessly connect[MES](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=MES&zhida_source=entity)、SCADA、EMS、[Device full lifecycle Management](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E5%85%A8%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E7%AE%A1%E7%90%86&zhida_source=entity)Platform, BI visualization system[Predictive maintenance system](https://zhida.zhihu.com/search?content_id=272749427&content_type=Article&match_order=1&q=%E9%A2%84%E6%B5%8B%E6%80%A7%E7%BB%B4%E6%8A%A4%E7%B3%BB%E7%BB%9F&zhida_source=entity)By using various upper level industrial software, we can completely break down the data barriers between OT and IT, and directly convert the collectedReal-timedata into the core driving force for production optimization, cost reduction, and efficiency improvement.
2、 Covering all industry scenarios and adapting to diversified industrial data acquisition needs
The Shanghai Data Acquisition DAQ for IIOT General Industrial Data Acquisition system, with its core advantages of high compatibility, stability, and scalability, has been implemented on a large scale in multiple industrial fields, providing customized industrial data acquisition solution for customers in different industries
-Discrete manufacturing industry (automotive parts, 3C electronics, mechanical processing, machine tool equipment): realizing equipment OEE Real-time calculation, production process parameter traceability, equipment failure warning, and production capacity data Real-time statistics, helping enterprises improve production efficiency and reduce unplanned downtime;
-Process industries (chemical, pharmaceutical, food and beverage, metallurgy): achieve high-frequency collection of production process parameters, refined energy consumption management, and monitoring of safety and environmental protection indicators, meet industry compliance control requirements, help enterprises optimize production processes, and reduce safety risks;
-New Energy Industry (PV, Wind Power, Energy Storage, Lithium Battery Manufacturing): Achieve the collection ofRemote Monitoringequipment and energy storage system charging and discharging data, closed-loop control of production line process parameters, improve equipment utilization, and ensure safe and stable system operation;
-Public utilities (water, environmental protection, municipal, gas): achieve remote monitoring of pipeline equipment Data Acquisition, monitoring of pump station operation status Real-time, and online control of environmental emission indicators, significantly reducing on-site O&M costs and improving operational management efficiency.
##3、 Choose Shanghai DAQ-IoT website daq iot to make industrial Data Acquisition simpler and more reliable
Shanghai DAQ-IoTNetwork Technology Co., Ltd. has always focused on the research and implementation of industrialIoT,Data Acquisition,Edge Computing, and industrial digitizationsolution. We have a core technology team that has been deeply involved in the field of industrial automation for many years, with full stack technology capabilities from bottom layerProtocolanalysis to upper layer application development. We have served hundreds of industrial enterprises across the country to complete digital transformation and landing, and have a deep understanding of the core industrial data acquisition needs of different industries and scales of enterprises.
We always adhere to the service concept of "technology as the core and customer needs as the guide". We not only provide standardized products for customers, but also provide customized function development and project implementation services according to the personalized business needs of enterprises. At the same time, we are equipped with a localized technical service team to provide one-stop services from solution design, deployment and debugging to after-sales O&M. We respond quickly to customer needs 24/7 and solve the worries of enterprise digital transformation.
If you are looking for a stable, efficient, and cost-effective industrial PLC Data Acquisition system \* \* and want to achieve \* \* second level Data Acquisition, High Concurrency InfluxDB Time Series Database storage \* \*, breaking down industrial data silos and unleashing the core value of device data, please feel free to contact Shanghai DAQ-IoT Network Technology. We will provide you with exclusive industrial IoT data acquisition solution, helping your enterprise accelerate Smart Manufacturing digital transformation and seize development opportunities in the era of Industry 4.0.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/91/9153ddaa63c553df.jpg)
C locallost:16001/scada/
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c3/c35320509a5a9662.jpg)
General Industrial Data Acquisition System
data monitoring
Circular equipment monitoring
alarm monitoring
Upload monitoring
Central Statistical Analysis
Message log
System Message
Circular collection message
6 Anti control messages
1. Upload message
8 Storage messages
Storage driver
InfuxDB time triggered storage
MySQL data change triggers storage
MySQL command storage
Yan triggers storage in MysQL
SQLlte data change triggers storage
SQLite command storage
SQLite time triggered storage
SQL Server data change triggers storage
SQL Server Command Storage
SQL Server time triggered storage
Running
126
17.1
1.1.2
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ec34704352bdfc33.jpg)
161
112
162
17.1
112
17.1
The database uses nfuxDB to store data at intervals or specified times.
The database uses MySQL and stores data when it changes.
The database uses MySQL to execute specific SQL commands
The database uses MySQL and is stored at intervals or specified times, with one table per device
The database uses SQLLTE to store data when it changes.
The database uses SQLite to execute specific SQL commands.
The database uses SQLite and is stored at intervals or specified times, with one table per device
The database uses SQL Server and stores data when it changes.
The database uses SQL Server to execute specific SQL commands.
The database uses SQL Server and is stored at intervals or specified times, with one table per device
admin
Upload
eye
eye
Oral drive management
Yu Storage Driver