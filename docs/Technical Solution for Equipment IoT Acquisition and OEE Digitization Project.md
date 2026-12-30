<https://zhuanlan.zhihu.com/p/2108523150661179305>
**Project Background**
To help businesses build into[Lean Digitalization](https://zhida.zhihu.com/search?content_id=288148309&content_type=Article&match_order=1&q=%E7%B2%BE%E7%9B%8A%E6%95%B0%E5%AD%97%E5%8C%96&zhida_source=entity)Benchmark factory, deeply promote the construction of lean digital factory. Integrating daily management, lean production, and digitization to collect data on products, equipment, personnel, output, quality, processes, warehousing, etc., tracking order progress, improving production efficiency, optimizing bottleneck processes, solving production problems, creating a transparent and efficient digital factory, and creating practical and effective value. Build an excellent operational enterprise that satisfies customers, provides comfort to employees, and reassures managers.
In the digital age,[OEE digitalization](https://zhida.zhihu.com/search?content_id=288148309&content_type=Article&match_order=1&q=OEE%E6%95%B0%E5%AD%97%E5%8C%96&zhida_source=entity)of**value**Mainly reflected in the following aspects:
* Improve production efficiency: OEE can quantify various equipment losses, including time waste, downtime due to malfunctions, defective products, etc., thereby helping enterprises identify bottlenecks and problems in production efficiency. By improving these issues, enterprises can increase production efficiency, reduce waste, lower costs, and enhance competitiveness.
* Promoting digital transformation: With the advancement of Industry 4.0, digital transformation has become an inevitable trend in the manufacturing industry. OEE digitalization can help enterprises achieve digital management and monitoring of production equipment, collect and analyze production data, and provide strong support for the digital transformation of enterprises.
* Optimizing Device Management: OEE digitization can help enterprises establish equipment archives, record equipment operation data, maintenance records, fault information, etc., thereby achieving comprehensive management and maintenance of equipment. This can not only extend the service life of the equipment, but also reduce the impact of equipment failures on production.
* Improving production quality: OEE digitization can help companies monitor quality issues in the production process, promptly identify and resolve defective products, and improve product quality levels. Meanwhile, by analyzing production data, enterprises can also identify key factors that affect product quality and take more effective quality control measures.
OEE data collection in actual Device Management operations**pain point**It mainly includes the following aspects:
* Difficulty in data acquisition: Factories need to obtain production data of equipment or integrate data from different sources, but traditional equipment may lack the necessarySensoror connectivity to provideReal-timedata, requiring data integration work.
* Inaccurate and untimely data: Accurate and timely data collection is crucial for calculating OEE. However, organizations may face challenges in continuously and reliably collecting data, such as manual data input, reliance on operator input, or insufficient data tracking systems.
* Insufficient understanding of OEE indicators: Interpreting OEE indicators and understanding their meanings may be challenging for organizations. Lack of appropriate training and knowledge makes it difficult to identify the root causes of low OEE, prioritize improvement work, and implement effective measures.
* Low recognition of OEE within the organization: Implementing OEE improvement requires a culture of organizational coordination and support for continuous improvement. However, some organizations may face a culture of resistance to change, lack of employee identification, or prioritizing short-term productivity over long-term efficiency, which may hinder the implementation of OEE programs.
This project plans to implement an OEE Data Acquisition collection system, which will connect all key process equipment, production lines, etc. to the network and associate equipment processing data with MES production task data to achieve full tracking of OEE for batch/single product processing. At the same time, it will combine 3D visualization and data dashboards to provide dynamic quality data for on-site production management personnel, providing data support for product quality control and analysis.
## Project Requirements Analysis
### Phase I project requirements
Through research and planning, the implementation scope of this project includes four branches: stamping and welding factory, machine scoring factory, assembly factory, and gear factory. The entire plan includes 4 modules and 28 functions, including device IoT acquisition, device OEE monitoring, device 3D information visualization, etc.
| Serial number | module | function | Deployment Area | Reference expected effect |
| --- | --- | --- | --- | --- |
| 1 | Data Acquisition | Equipment status | Four workshops | Equipment data collection |
| 2 | Equipment output | Four workshops | Equipment data collection |
| 3 | process parameters | Four workshops | Equipment data collection |
| 4 | Equipment OEE digitalization | Basic data | Four workshops | Efficiency of device O&M |
| 5 | Product Management | Four workshops | Efficiency of device O&M |
| 6 | Time marriage rate | Four workshops | Efficiency of device O&M |
| 7 | Performance marriage rate | Four workshops | Efficiency of device O&M |
| 8 | yield | Four workshops | Efficiency of device O&M |
| 9 | Analyze the report | Four workshops | Efficiency of device O&M |
| 10 | 3D visualization | 3D modeling | Four workshops | Abnormal response speed |
| 11 | data connection | Four workshops | Abnormal response speed |
| 12 | Kanban system | Four workshops | Abnormal response speed |
| 13 | Value-added services | Four workshops | Abnormal response speed |
| 14 | Notification Module | SMS, email | Four workshops | visualization |
| 15 | WeChat, DingTalk | Four workshops | visualization |
| 16 | Digital Signage | Four workshops | visualization |
### Equipment IoT collection requirements
At present, the production units and process equipment in each workshop have not yet implemented equipment Data Acquisition. There are a total of 62 devices within the scope of this project, and the network collection information is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cd/cd6381431cf3a349.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/03/0334868b4fb50a08.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c0a30cf620f9f9cb.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d1/d1882853df7cdfcf.jpg)
### Data Analytics Requirement
After the device is connected to the network Data Acquisition, the processing data of batch products will be associated with the OEE production task order. By setting different indicator parameters, visual statistical analysis data will be provided for workshop site management personnel to improve the product quality of the production process.
The project implementation phase will include but not limited to the following types of analysis reports:
| Serial number | Name | field |
| --- | --- | --- |
| 1 | Equipment Historical Monthly Operating Rate Report (Year/Month/Day) Level 3 Status | Workshop, equipment, month, equipment operating rate, total equipment operating time, and operating rate after abnormal maintenance and handling |
| 2 | Equipment performance utilization rate report | Workshop, equipment, month, performance rate, theoretical beat, actual beat |
| 2 | Alarm Information Statistics Report | Workshop equipment abbreviation, alarm number, alarm text, alarm start time, alarm end time, cumulative time |
| 3 | Production order category | Workshop, order number, equipment abbreviation, personnel, order processing start time, order processing end time, cumulative time |
| 4 | Daily Status Time Statistics Report (24 Hours) | Workshop, unit, production line, equipment abbreviation, date, operating time, standby time, maintenance time, shutdown time, operating rate, standby rate, maintenance rate, shutdown rate |
| 5 | production yield | Total production quantity, number of good products |
### 3D visualization requirements
By installing a display screen on site and a digital command center in the production management center, the workshop, equipment, production lines, etc. in the production process are presented through electronic dashboards. At the same time, the equipment production data, lighting system, and OEE information are mapped to the dashboard, providing a three-dimensional scene display of workshop production business. Management personnel can understand the current status of workshop equipment through the display screen.
1. **OEE digitalization requirements**
The maintenance, upkeep, and repair system for production and equipment systems is based on a comprehensive preventive maintenance system, employee behavior norms, and the participation of all personnel. It ensures the normal operation of equipment, improves its operational efficiency, overall efficiency, and overall productivity.
The comprehensive efficiency of equipment is a core indicator for measuring the efficiency level of manufacturing processes, used to represent the ratio of actual production capacity to theoretical capacity. In recent years, with the development process ofIndustrial Internet, OEE has gradually become popular, and Hefei Meiqiao also attaches great importance to OEE indicators. However, at the specific application level, there are difficulties and inconsistent standards inData Acquisition, which cannot effectively guide enterprises to provide data support for equipment and production operations.
Around the production of Hefei Meiqiao products, the overall goal of data-driven product quality improvement will be achieved through the construction of equipment networking acquisition systems, OEE digitization, 3D visualization, etc. At the same time, after the implementation and operation of the specific system, the following specific goals will be achieved:
1) Device Data Acquisition: Complete the networking of key devices within the project scope Data Acquisition, and analyze and display the status information of all devices through the data dashboard Real-time.
2) OEE digitalization: Based on TPM, theDevice Managementsystem aims to improve OEE and is based on technical management. Provide a complete platform for optimizing and improving business processes and on-site management. The system consists of three parts: technical management platform, business management platform, and on-site improvement and knowledge management platform. The problems exposed in the OEE indicators can be used as annual continuous improvement targets.
3)Data Visualization: By using 3D modeling to collect production data and optimize the status of production equipment, it can reduce the extra work that operators have to do to check production progress or investigate the reasons for unplanned downtime.
## System construction plan
This project communicates with various non-standard devices and physical entities through key technologies such as heterogeneous network information transmission and interconnection, universal interfaces and interoperability,Real-timecommunication,IoTdata reliability and security,Real-time、 Accurately collect various types of data from devices to achieve analysis and display of device layer data.
### System architecture
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/69/69a77e6746dd4f2c.jpg)
Figure - Platform Architecture
(1) Collection layer
The collection layer is mainly responsible for directly communicating with various devices, collecting data including device status and parameter data, process parameter data, product quality data, material usage, personnel operation, fixture data, environmental and safety monitoring data, etc., and converting them into a unified and standardized machine language. The manufacturing information collection and analysis platform provides standardized solutions, supporting the construction of corresponding access drivers for different types of devices. The access drivers for new devices will not affect the stability and reliability of the collection platform and other access drivers.
(2) Platform layer
The platform layer is responsible for device monitoring, system authorization, and cleaning and converting standard device dataEdge Computing、 Data management and storage provide standard data interfaces and two-way communication channels for third-party application systems at the application layer, as well as data support for scientific decision-making.
(3) Application layer
The application layer is a management and analysis function provided for end users and managers, combined with the manufacturing information collection and analysis platform to provide them with standard device data interfaces for device display and analysis, such as device status, device parameters, production progress, production output, etc., providing support for improving the utilization rate of workshop management equipment.
### data architecture
The device Data Acquisition system uses device networking, barcode collection IOTSensor、 Wireless network communication, voice and video systems, and other technologies link manufacturing plans with information on manufacturing resources such as "people, machines, materials, methods, and environment" to identify, locate, track, monitor, and manage manufacturing resources, thereby meeting the management requirements of enterprise command and dispatch, environmental monitoring, and other aspects.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5c/5c0b7a89c9325ef9.jpg)
Through the system platform, multiple system data are aggregated to achieve the deconstruction of data and business, customized data display on demand, and cross system process applications.
### Device Data Acquisition
TheData Acquisitionsystem has multiple methods to collect production task information such as work orders, parts, processes, and personnel. The system can adopt differentHardwareschemes based on factors such as different underlying control systems, storage data types, application scenarios, andHardwareconditions.
This plan categorizes and analyzes the mainstream equipment control systems that may be encountered based on past experience as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e5/e5aca4924e294d13.jpg)
Figure - Multiple Data Acquisition and display methods
| Serial number | Device type | Related equipment (example) | Collection plan (to be determined) |
| --- | --- | --- | --- |
| 1 | Non-standard equipment | Ordinary processing and production equipment, ordinary inspection equipment | By loading various types of Sensor, acquisition cards, or industrial control devices for Data Acquisition, such as through various PLC controllers, PCI cards, RS232 and 485 interfaces USB、 Implementing data acquisition through Ethernet I/O interfaces, CNC instruments, and other methods |
| 2 | Online inspection equipment | Experimental equipment (such as Zeiss, Brown, Sharpe, etc.), optical inspection, flying needle inspection, high and low temperature testing, vibration testing, vacuum testing, magnetic particle inspection, test bench, etc | Collect data separately based on the score control and non numerical control categories of different devices. Generally, numerical control devices will automatically generate detection reports or database files, Excel/TXT files, etc., which can be analyzed and collected through file recognition. Non numerical control devices need to add collection devices |
| 3 | Video and multimedia equipment | Utilizing multimedia cameras and camera equipment to capture images and videos of key workstations | It is necessary to integrate with the video capture system to obtain relevant files or images, and ensure synchronous collection of video image files with the system through the development of camera driver programs |
| 4 | Upload and collect files or attachments | Record various on-site measured values in tables or files, and collect information through Excel import or attachment upload. The system provides a custom Data Acquisition function for configuring and collecting on-site inspection measured value data. Specific Data Acquisition rules need to be set for a certain process or inspection item, including related fields, character types, collection content, etc. Complex operations can be calculated through expressions. | Process documents, quality documents, production plans, material matching, processing records, record sheets, etc |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a4/a46344d3f92e3c4b.jpg)
Workshop Site Data Acquisition Plan
Different technical means are required to achieve network connection and device Data Acquisition for different devices, control systems, and on-site working conditions. These technologies include:
* **TCP/IPProtocol**  
  The TCP/IP Protocol stack is the sum of a series of networks Protocol and is the core backbone of network communication. It defines how electronic devices connect to the Internet and how data is transmitted between them. TCP/IP Protocol adopts a four layer structure, namely the application layer, transport layer, network layer, and link layer. Each layer calls the Protocol provided by its next layer to fulfill its own requirements.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aafd566aa33c639d.jpg)
Transmission Process of Four Layer Network Based on TCP/IP  
Most of the devices in this project have open network interfaces (100/1000M), which can be directly connected through on-site network switches to form the enterprise's industrial control network. Relevant data is transmitted and exchanged through the switches.
* **RS232/485 serial port**  
  The RS-232-C interface (also known as EIARS-232-C) is currently the most commonly used serial communication interface. Due to the serial transmission method used in RS-232 and the conversion of the TTL level of the microcomputer to RS-232C level, its transmission distance can generally reach 30M. It is widely used in applications such as printers, industrial computers, and some data acquisition boards and network equipment interconnection. RS485 communication Protocol is an extension of RS232, which includes functions such as integration and multi-threaded transmission.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d8d8f260fa6cfc2.jpg)
RS232、 485 serial communication card and Data Acquisition route  
This communication method can be used for some equipment in this project, such as electronic scales for weighing, pressure Sensor, temperature and humidity Sensor, industrial cameras, endoscopes, etc. Transfer the corresponding Sensor information to the network switch by loading the serial server, and then connect to the on-site terminal through the switch for data exchange.
* **PLC/OPC Server Communication**  
  PLC (Programmable Logic Controller) is an electronic system designed specifically for industrial applications that involves digital operations. It adopts a type of programmable memory for storing programs internally, executing user oriented instructions such as logical operations, sequential control, timing, counting, and arithmetic operations, and controlling various types of machinery or production processes through digital or analog input/output. General industrial robots, CNC equipment, online detection equipment, etc. are controlled and action distribution, execution, etc. are carried out through PLC controllers.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ec9324bdd2027032.jpg)
Connect devices to terminals using OPC communication Protocol  
OPC (OLE for Process Control) technology refers to establishing an interface standard for communication between industrial control system applications, and establishing a unified data access specification between industrial control equipment and control software. It provides a standard data access mechanism for the industrial control field, effectively separatingHardwarefrom application software. It is a set of vendor independent software data exchange standard interfaces and procedures, mainly solving the data exchange problem between process control systems and their data sources, and providing transparent data access between various applications.  
Overall, PLC is for control, while OPC is for standard communication Protocol. In this project, some equipment (such as high and low temperature test chambers) are controlled by PLC technology for various operations of the testing equipment. Due to the need for remote control, OPC communication Protocol is used to connect the terminal computer with the PLC controller (industrial control computer) of the device, enabling the issuance of device instructions, parameter transmission, and instruction execution (actions, switches, acquisition).
* **Perform Data Acquisition through barcode scanning**  
  In the process of informatization transformation, materials, semi-finished products, finished products, equipment, tools, etc. in the workshop can all be labeled with corresponding barcode recognition information. On this basis, in order to simplify human errors and improve efficiency. The corresponding data can be entered through handheld devices such as wired/wireless scanners, inventory machines, etc.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cc/cc111e3cf2deba72.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/89/897d38625cecb5c5.jpg)
* **Manual input**  
  Due to the variety of devices, for some devices with low automation levels, production and status data can be collected through handheld scanners or manual input methods. Through barcode scanning terminals, batch or material barcodes can be scanned and quickly entered into production process and quality inspection data; Barcode collection can be achieved through both wired and wireless methods, and only wireless method is recommended in this solution.
* **Add Sensor Data Acquisition**
By adding Sensor or[Data Acquisition Device](https://zhida.zhihu.com/search?content_id=288148309&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%99%A8&zhida_source=entity)The method to complete the device Data Acquisition; For devices without network cards, the method of adding Hardware Sensor/Data Acquisition devices can be used to collect data generated during production. Through the feedback signal from the device, the Sensor/collector can convert the electrical signal into a digital signal and send it to the system for data collection. Existing robots, welding machines, cutting machines, and test bench equipment can also be monitored and collected using the Sensor method.
The additional Sensor collection refers to the installation of an external Sensor inside the device to collect data information such as current, voltage, temperature, and liquid level.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e5/e5ea2ac98e4fee97.jpg)
The method of adding Sensor is not only applicable to unit type equipment, but also to some complete sets of equipment, such as high-temperature furnaces, forging equipment, cutting equipment, etc.
The types of data collected include digital signals (switch on/off, alarm), analog signals (current, voltage), temperature and humidity, etc.
### OEE Digital Management Platform
The main goal of TPM is to achieve "full efficiency", which aims to limit and reduce the six major losses,
The six major losses referred to in TPM are:
(1) Loss of equipment downtime, caused by sudden or chronic failures
There is both a loss of time and a loss of product quantity.
(2) Prepare and adjust for downtime losses caused by tooling and mold replacement adjustments.
(3) Idle, idle, and brief downtime losses.
(4) The loss caused by the difference between the design speed and the actual operating speed of the equipment due to a decrease in speed.
(5) Losses from defects, substandard products, waste products, and defects.
(6) Production loss refers to the loss that occurs during the period from the start of production to the stable production of the product.
These six major losses directly affect the overall equipment effectiveness,
OEE）, It is used to determine the usability, performance efficiency, and authenticity rate of a certain device, and can also be used to determine
Equipment operation constraints. Improving OEE through effectiveness can enhance the stability of the production process and improve production
The predictability has also increased the completion rate of the plan. Reduction in rework rate, waste cost, and production capacity
The improvement of power can reduce the total cost. Therefore, the ultimate goal of improving equipment efficiency is to fully utilize and
Maintain the inherent capability of the equipment, that is, to maintain the optimal state of people and machines. Pursuing zero defects in equipment
The goal of "zero failures, zero accidents" and "zero defective products" is to promptly detect and eliminate equipment issues
Due to potential hazards, fully utilize equipment efficiency to achieve optimal economic benefits from equipment resources.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/da/da418f5dcded3bd9.jpg)
The Relationship between Six Major Losses and OEE
* [TPM](https://link.zhihu.com/?target=http%3A//www.chinatpm.com/)[Eight pillars](https://link.zhihu.com/?target=http%3A//www.chinatpm.com/)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/89/895dd809ed2e634c.jpg)
to achieve [TPM](https://link.zhihu.com/?target=http%3A//www.chinatpm.com/)[http://www.chinatpm.com/](https://link.zhihu.com/?target=http%3A//www.chinatpm.com/)[The purpose,](https://link.zhihu.com/?target=http%3A//www.chinatpm.com/)8 activities must be carried out, as shown in the figure, TPM activities need to be carried out:
### OEE Digital Platform
Through a large number of TPM activities, advanced management concepts are solidified into OEE digital means.
The main functions are as follows:  
1. Splitting of Equipment OEE Data:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/20/20ad5e6166d67279.jpg)
2. Influencing factors of OEE indicators
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4c/4c73da7b031618fa.jpg)
3. OEE's system architecture
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a233ad349efbb56.jpg)
4. The management data of OEE is broken down into planned and unplanned data for time occupancy rate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/65267679f4eab4e3.jpg)
5. Application indicators of OEE
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6f/6f5153d57300515b.jpg)
The calculation formula is as follows:**OEE=time utilization rate \* performance utilization rate \* product qualification rate**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9d3eefbb6bb1f3a6.jpg)
By collecting product counts, planned and unplanned shutdowns, the system automatically calculates equipment OEE, which can be monitored through apps, dashboards, job platforms, and other methods.
In conjunction with the equipment collector, collect all outputs and downtime distributions of the equipment, reduce personnel involvement, provide data accuracy, and analyze and display the six major losses of OEE. Through layer by layer exploration, identify the root cause and effectively improve the level of OEE. The OEE system architecture diagram is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/88/88826b1e0018184e.jpg)
* The PAD OEE acquisition system uses multi factor analysis of the OEE model to make equipment efficiency transparent, including where there is a loss in production and what improvement work can be done. Enterprises can easily identify bottlenecks that affect production efficiency, improve and track them, achieve the goal of improving production efficiency, and avoid unnecessary waste.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/621ec73e136cbf64.jpg)
* Hardware System Connection Diagram:  
  Collection box and other solution
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/81/812c6bd404193a16.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/06/0648cef93714da1f.jpg)
OEE digital pad page diagram:
Notification of Downtime Loss Events
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ad/ad41acf97b25a2a1.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/69/69da0723f0c4ecbd.jpg)
24-hour history record
### Equipment Data Dashboard
The Kanban module supports the classification of Kanban displays for personnel in different roles. Leadership, management, and operators provide hierarchical query and analysis of corresponding permissions, as well as the display of corresponding levels of Kanban and reports. It can provide Kanban forms including but not limited to the following:
1. Workshop level Kanban: Display comprehensive data collected by workshop equipment.
2. Team level Kanban: Used to display the current operational data of the team, equipment utilization rate, equipment status, faults, personnel status, etc.
3. Production line level kanban: used to display the status information of Real-time equipment in the production line, including equipment speed, current machining part status, operating rate, failure frequency, equipment operation Gantt chart and other data.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f3/f379d740e172bdd0.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9a/9a78edbed1002119.jpg)
Example of Factory Main Signage
Workshop level Kanban Case
---
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3f/3f05f9bba5b2da30.jpg)
Production Line and Equipment Dashboard
Accurately and comprehensively collecting production process data, utilizing the system's Data Analytics capability, can statistically analyze the workload and running time of each device in the network, and can list and graphically analyze the equipment's power on time, effective processing time, downtime, fault time, etc. according to different cycles, providing strong basis for improvement measures in production management.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e1/e16784052d3f0eae.jpg)
Comprehensive statistical analysis of equipment utilization rate
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1b/1bf529da5b38356f.jpg)
Equipment Operation Week Analysis Dashboard
1. **3D visualization**
The construction system of this project can achieve full area 3D visualization within the workshop, modeling the workshop, equipment, and production line in equal proportions, restoring them to a 3D scene, and establishing an equipment model library. The model library information supports updating and loading through system update packages.
The system supports the import of device models. By importing models in FBX format (. fbx) and Unity3D prefabricated (. perfab) format, the model position can be configured and automatically displayed in the 3D scene. The model supports movement, rotation, display/hide.
The system supports intuitive display of equipment status, processing parameters, ongoing tasks, and personnel in 3D factory scenery. Support viewpoint conversion (main view/free view), cruise control, and quick device positioning functions. Support the interaction function between 3D models and data. Through 3D scene reconstruction, the Real-time data and operating status of each device in the workshop can be intuitively seen, achieving overall linkage between the scene and data. Support Real-time to view detailed asset information of the device and provide warning reminders for equipment maintenance and upkeep due. Support the display and viewing of data dashboards and reports based on permissions in various levels of dashboards. The device status grouping view and team grouping view functions support highlighted grouping of four states in 3D scenes: running, standby, alarm, and shutdown. Team grouping supports highlighting of various statuses of each team and production line. The system group highlighting function supports custom grouping and configuration. Support interactive navigation between 3D visualization, kanban, and reports, and support data traversal and page return in 3D and kanban scenarios.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/37/378db0cc42fc134b.jpg)
Workshop level 3D visualization
The system displays the operation status of the workshop equipment by calculating the overall workshop equipment Real-time[utilization rate](https://zhida.zhihu.com/search?content_id=288148309&content_type=Article&match_order=1&q=%E7%A8%BC%E5%8A%A8%E7%8E%87&zhida_source=entity)。
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/23/23669eeec99f849a.jpg)
Equipment utilization rate dashboard
The system can perform scene virtual modeling based on the real situation of the workshop site, integrate with the underlying automation system, and obtain the operating status and parameter information of the equipment. By clicking on each device in the model, information such as whether the device is in good condition, its status, current inspection tasks, and detection parameters can be queried. Real-time can understand the production status, such as in use, pending arrangement, maintenance, and scrap; The current production task, process, current status, operators, operation time, and completion progress of the station can be displayed through color or other means Real-time.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b9/b9e0ceab0220b7ed.jpg)
3D scene equipment data display
When clicking on a single device in a 3D scene, you can be redirected to the single device status monitoring dashboard.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/17/17a1b8c7b821d4ad.jpg)
Single device operation status monitoring
3D visualization can perform equipment level modeling and associate corresponding data to physical models at four levels: enterprise level, workshop level, production line level, and equipment level. Each level has associations and mutual interactions. Users can obtain different monitoring objects and monitoring information through layer by layer selection. Timely expose and follow up on on-site issues through a visual monitoring system. The visual monitoring system has the function of statistical analysis of workshop, production line, station, equipment, materials, and environmental issues. It reflects prominent problems on the production site and provides a basis for the normal operation and monitoring scheduling of the production line.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6a/6a6b08d347fdaee7.jpg)
Overall architecture of 3D visualization monitoring system platform
Production information overview is the function of extracting relevant data and information from various management systems of a company, forming various reports, visual charts, documents, etc., and displaying and analyzing them through on-site large screen dashboards or personal computer terminals. The relevant data and information from various management systems are processed and collected into a visual dashboard for production management personnel and company leaders to view and take timely strategies. The workshop level 3D visualization model and application scenarios are shown in the following figure, which provides a detailed display of the overall operational status of the workshop.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ed/eda325a72eac593d.jpg)
Overview of Factory Production Status
For different equipment and station distributions, display the corresponding station/batch information, progress information, and status monitoring information for each station, and display the completion progress of production processes within each station in the form of progress bars and percentages (calculated by the number of processes). At the same time, display the number of on duty personnel, pulsation frequency, alarm frequency, quality problem feedback frequency, technical change frequency, and other information corresponding to each station in the production line overview interface.
![图片](https://picx.zhimg.com/v2-f4d424598e0b42d02f8c1d3fb4341695_1440w.jpg)
Production line monitoring
The system can perform scene virtual modeling based on the real situation of the workshop site, integrate with the underlying automation system, and obtain the operating status and parameter information of the equipment. By clicking on each device in the model, information such as whether the device is in good condition, its status, current inspection tasks, and detection parameters can be queried. Real-time can understand the production status, such as in use, pending arrangement, maintenance, and scrap; The current production task, process, current status, operators, operation time, and completion progress of the station can be displayed through color or other means Real-time. 3D visualization of equipment allows for interactive viewing of its operational status.
![图片](https://picx.zhimg.com/v2-1061ecc668f61886c8a056c167f33d47_1440w.jpg)
The device status monitoring has inspection functions defined according to specific routes, which can perform automatic cruising and visual switching. Through flat navigation, the three-level cruising function from workshop to production line to equipment can be achieved, supporting one click viewing of any production line, equipment, and activity point.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7d/7d058d92191efa05.jpg)
Scene roaming and automatic cruise control
Overall, based on the above multiple levels of information aggregation and display output, it can provide enterprises with a layer by layer penetration query output function from panoramic level to workshop level, and then to process level and equipment level, and integrate the data of upstream and downstream information systems through system integration.
### Basic data management
### Factory modeling
The physical model of a factory includes: enterprise, workshop, workshop, team, equipment, tooling, tools, personnel, etc. The system can quickly establish a physical model through configuration to create the basic physical architecture of the enterprise and realize the logical relationships between various physical resources and business objects.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6e/6ed3f655f4ff14cc.jpg)
The logical relationship between enterprise physical object models
### User Management
The platform supports the management of basic user information, including but not limited to user name, job number, occupation, barcode, and team affiliation, and can also expand fields to add other attribute information. At the same time, the system is equipped with and[MES system](https://zhida.zhihu.com/search?content_id=288148309&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)Integration capability, providing the ability to import user information in bulk through spreadsheets.
The platform supports creating an organizational structure tree in the system based on the existing organizational structure of the enterprise, which is used to classify personnel. In addition, the system also provides a flexible group management mechanism to create an organizational form that meets actual business needs on top of the organizational structure, achieving a flexible front-end business model.
The platform supports adding, deleting, and modifying users, adding and deleting security policies for users, and freezing and enabling accounts.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/76/76dffa05516ba427.jpg)
System User Management Page
The system supports identity authentication and password settings for different users, as well as permission management rules, to meet the basic needs of Jiangshan Heavy Industry for personnel and user security and confidentiality:
* Non plaintext transmission of username and password;
* Configurable security policies for the system: such as password complexity requirements (default password exceeding 10 characters, with at least three types of uppercase, lowercase, numeric, and special characters), password change cycle (default password change every 7 days, and cannot be the same as the last password), locking after inputting the wrong password several times (default password input error 5 times, account locked. After locking, the account must be unlocked by a security administrator), mandatory password change for the first login, etc;
* Users and administrators of the application system can log in by scanning employee codes, swiping cards, account passwords, CA authentication, and other methods, and support the Windows domain user account authorization mechanism;
* Require all pages to verify whether the current user has permission to access the page, and prohibit access to pages without permission.
### Role Management
Role and position definitions can be set according to the enterprise's permission model, based on hierarchical settings, functional menu settings, rule type settings, object settings, etc. Based on the hierarchical settings of organizational role and position personnel, different roles and positions can be granted to different objects, and role objects can be added, modified, deleted, and locked.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/943d9b3dc71d4ae5.jpg)
System personnel role and position allocation
Users can set permissions through their roles, which can control the scope of permissions including menu navigation, function operations, data access, and maintenance permissions.
Users can set permissions based on their job positions. When on duty, the system scans and enters personnel IDs, automatically matches them with job personnel information according to process document requirements, and checks whether employees meet the job requirements.
Confidentiality level permission control, the system supports personnel confidentiality level setting and data confidentiality level setting. Low level personnel cannot browse high level data, but can browse authorized data below their own confidentiality level to achieve confidentiality level permission control.
### log management
The operation log provides a record of all system operations, providing basic support for the safe and reliable operation of the system. The login log provides a record of all system logins, recording the information of logged in users IP、 Browser information, operating system, login time, etc. All login logs support exporting as Excel files.
* **Operation log**  
  The operation log provides a record of all system operations, providing basic support for the safe and reliable operation of the system. Log the login personnel and their related information, as well as record the system modules and operation time accessed by the personnel. All operation logs support exporting as Excel files.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2a/2a05a172506096bb.jpg)
System operation log
* **Login logs**
The login log provides a record of all system logins, recording the information of logged in users IP、 Browser information, operating system, login time, etc. All login logs support exporting as Excel files.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/af/af94e1b72607f468.jpg)
System login log
### Menu Management
The system provides a menu configuration interface to define menu items, which can be flexibly set according to user roles. It supports adding, deleting, modifying, and querying menus based on user permissions.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04b79a80c189fcd9.jpg)
System menu definition
### Abnormal information maintenance
The system's abnormal information maintenance function allows users to define and manage abnormal alarm information, including abnormal codes, types, and descriptions. Users can add, edit, and delete abnormal information through the list of abnormal information, and can also use the search function to quickly find the desired information. The permission control and data storage mechanism ensure the security and reliability of abnormal information. This feature will improve the efficiency and accuracy of exception handling, helping users better manage abnormal situations in the system.
### Data dictionary configuration
A common issue in the system is how to handle terminology from different languages and professional fields. To solve this problem, we can consider using a dictionary to switch language versions and flexibly call professional terms. The system supports data dictionary management function, which allows flexible configuration of key fields, data objects, etc. in the system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/da/da4f2ea9ae03d77c.jpg)
System data dictionary maintenance
### List of Supporting Hardware
| Serial number | Name | Main specifications, models, and descriptions | quantity | Remark |
| --- | --- | --- | --- | --- |
| 1 | data server | 8 disks (2 \* Intel Xeon Gold 5218R (2.3GHz/16 Core/22MB/125W) processor, 2 \* regular heat sink, 4 \* 32GB memory, 1 \* SR450C-M 2G, 6 \* 1.8T SAS 10K 2.5-inch hard drive, 1 \* 3 \* x8 components, 1 \* single port 16Gb HBA card (including a multi-mode optical module), Ethernet card -1Gb electrical port (Intel I350) - dual port RJ45-PCIe 2.0 x4, 2 \* GE+2 \* 10GE (excluding optical module), 2 \* 550W AC power supply. | 1 | bring your own |
| 2 | Splicing large screens | Brand: Huahai Layout Configuration: 3 × 4 pieces layout, splicing double-sided seams ≤ 3.5mm. Single screen size: 55 inches, resolution: 1920 × 1080, including supporting host and installation and debugging costs | 1 | bring your own |
| 3 | Equipment control terminal | 10.1 "Android three proof reinforced tablet, MTK 8-core processor with optional 1D/2D barcode scanning NFC/RFID 、 ID card, fingerprint, etc. Data Acquisition module supports 4G LTE, WLAN, BT, and GNSS data communication RS232, RJ45 Ethernet, USB, HDMI I/O interface expansion, equipped with detachable large capacity battery IP67 dust and water resistance, 1.22m drop. Note: One OEE acquisition is required for each device | 62 | bring your own |
| 4 | Bluetooth Data Acquisition device | Collect production output and transmit it to a tablet for OEE calculation. The Bluetooth Data Acquisition device can collect device output and defective products, and can be Bluetooth transmitted with tablet and computer devices. It supports IO switch input and IO output, and can be integrated with MES and SCADA systems. Support cumulative counting working mode. Can collect data on production volume, defective products, etc. Supports Bluetooth BLE5.0. Note: One OEE acquisition device is required. | 62 |  |
| 5 | handheld terminal | Performance processor: Qualcomm octa core 2.0GHz Memory: 3GB+32GB, 4GB+64GB Extended memory: Micro SD (up to 128GB) Operating system: Android 11 Supplementary data recording, one per line or workshop | 10 |  |