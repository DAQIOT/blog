<https://zhuanlan.zhihu.com/p/2114306672609055966>
**Abstract**
**[Compressed air station building](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=1&q=%E5%8E%8B%E7%BC%A9%E7%A9%BA%E6%B0%94%E7%AB%99%E6%88%BF&zhida_source=entity)Undertaking the important task of stable gas supply for the production system. To change the Bolaite inside the station building[Atlas Copco](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=1&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF%C2%B7%E7%A7%91%E6%99%AE%E6%9F%AF&zhida_source=entity)In the situation where two types of six air compressors operate independently and their status is not visible, a biological products company in Jiaozuo has built an intelligent monitoring system for air compressors that integrates software (Hardware). The software side relies on a self built monitoring platform to complete data storage,Real-timemonitoring, and trend analysis; Hardware introduces Data AcquisitionGatewayto collect and convert private Protocol data of two types of branded devices into standard data [Modbus RTU](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity) Protocol， Seamless integration with the platform. After the implementation of the project, the operating status, process parameters, and statistical indicators of the six air compressors in the station building are all monitored by the platform. Key parameters such as oil pressure, temperature, current, vibration, and IGV opening can be traced back in minutes, providing complete data support for operation management, maintenance decision-making, and energy efficiency optimization. This project collects Hardware and Protocol adaptation services provided by[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)Provide.**
| Keywords: Air compressor monitoring · Software integration ·Hardware· Modbus RTU · Digitalization of compressed air station |
| --- |
## Project Overview
### 1.1 Project Background
In the compressed air station building of a biological product company in Jiaozuo, two types of air compressors, Bolaite and Atlas Copco, are running at the same time. The controller brands of the two types of equipment are different, the communication Protocol is different, and the operation data is scattered on each equipment panel. The station management personnel can only grasp the equipment status by inspecting the panels and reading meter data. The self built information platform cannot directly read the equipment data, forming an information island of "data on the equipment, invisible, and unusable".
With the expansion of production scale and the increasing requirements ofDevice Management, the user has decided to construct**Integrated air compressor monitoring system with softwareHardware**Not only does it solve the problem of "reading data out", but it is also necessary to establish monitoring, storage, and analysis capabilities covering all equipment on the self built platform, so that the compressed air system can move from "passive" to "data-driven".
### 1.2 Construction Objectives
Shanghai DAQ-IoT Network Technology Co., Ltd. summarizes the construction goals of this project into three points based on the concept of integrating software Hardware:
1. The 6 air compressors (1 Bolaite, 5 Atlas centrifuges) in the whole station are connected to the self built monitoring platform to achieve a one screen overview;
2. With the help of professional data acquisition Hardware (DAQ-GP AMmodbus), each device's private Protocol is converted into a standard Modbus RTU to ensure accurate data semantics and dimensions;
3. Implement minute level storage and trend presentation of key parameters to support operation monitoring, statistical analysis, and maintenance decision-making.
Based on the above objectives, the user side is responsible for the construction of the monitoring platform and application side, combined with our company's ZhihuGatewayas the Hardware side collection solution, providing Protocol adaptation and on-site debugging services, and coordinating the promotion of both sides of the software Hardware.
## Overall design of monitoring system 2
### 2.1 Software Hardware Integrated System Architecture
The monitoring system adopts a four layer architecture of "on-site equipment → acquisition Gateway → standard Modbus RTU → monitoring platform", with each software Hardware performing its own duties and connecting the top and bottom:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e4/e486a898d1680c23.jpg)
1. **Equipment layer:**Six air compressors and their respective original controllers are the data source of the monitoring system;
2. **Collection layer:**Four sets of Data Acquisition Gateway are connected to various controllers through interfaces such as CAN, and read data according to private Protocol, which is the Hardware base of the entire system;
3. **Data layer:**Gateway maps data from different brands to standard Modbus RTU registers according to a unified point table, and the platform reads and stores them in the database according to the standard address;
4. **Application layer:**The monitoring platform completes Real-time monitoring, historical storage, trend analysis, and report presentation, and is a software window for management personnel.
The core of this architecture is**Clear division of labor and standardized interface for software Hardware**TheHardwareside translates the diverse privateProtocolinto a standard language, and the software side does not need to develop separate drivers for each device. The platform and devices use standard Modbus RTU registers as the unique data contract, and any newly added device can be included in monitoring as long as it is connected according to a unified table.
### 2.2 Equipment situation of station building
The six air compressors in the station building belong to two categories of brands, as shown in the table below.
Table 1 Composition of Compressed Air Station Compressor Equipment
| Equipment category | quantity | Controller | Communication characteristics |
| --- | --- | --- | --- |
| [Bolaite air compressor](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=1&q=%E5%8D%9A%E8%8E%B1%E7%89%B9%E7%A9%BA%E5%8E%8B%E6%9C%BA&zhida_source=entity)（BLT-175A） | 1 unit | ES4000 series control panel | Private Protocol, output through the controller communication port |
| Atlas Copco centrifugal air compressor | 5 units | Elektronikon GraphicPlus | Private Protocol, supporting CAN and other interfaces |
The Bolaite BLT-175A unit adopts an ES4000 control panel, which is equipped with an emergency stop button and safety warning signs next to the panel. The controller backplane provides multiple wiring terminals and has physical conditions for data output.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5b/5ba88da7f3eb00ca.jpg)
Image: Bolaite BLT-175A air compressor panel, equipped with ES4000 controller
Atlas Copco centrifugal air compressor uses Elektronikon GraphicPlus controller. The panel Real-time displays the compressor outlet pressure, outlet temperature, IGV (inlet guide vane) opening, BOV (vent valve) status and other parameters, which is an important basis for judging the working condition of the centrifugal unit. The controller backplane also has communication and wiring interfaces.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8e/8e38b8f3a3f4d198.jpg)
Figure: Elektronikon controller panel of Atlas centrifugal air compressor, displaying outlet pressure, temperature and IGV opening
### 2.3 Construction difficulties and solutions
The main difficulty of system construction lies in**Unification of Heterogeneous Protocol**: The two types of controllers Protocol of Bright and Atlas are incompatible, and the monitoring platform only recognizes the standard Modbus RTU. If adapted one by one and developed separately, the cost is high, the cycle is long, and maintenance is difficult in the later stage; In addition, centrifugal air compressors have a large number of parameter points and are updated quickly, which puts high demands on the stability of data collection and point table planning.
In response to this, multiple serial port industrialHardwareandGatewaywere adopted as the unified collection entry points in the selection ofHardware, and the supplierShanghai DAQ-IoTNetwork Technology Co., Ltd. undertook the adaptation work ofProtocol. OneGatewaycan simultaneously connect to multiple devices of the same type, convert data from different brands into standard Modbus RTU output, and develop zero privateProtocolon the platform side, which solves the problem of heterogeneousProtocolfrom an architectural perspective.
## Deployment and Implementation ofHardware
### 3.1 Collection Gateway selection and docking plan
According to the distribution of station equipment, a total of 4 sets will be deployed for this project[Data AcquisitionGateway](https://zhida.zhihu.com/search?content_id=289220045&content_type=Article&match_order=5&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%BD%91%E5%85%B3&zhida_source=entity)The docking relationship is shown in the table below.
Table 2 Collection Gateway Docking Plan
| Number of sets ofGateway | Docking devices | quantity | Explanation |
| --- | --- | --- | --- |
| The first set | Atlas centrifugal air compressor | 3 units | One Gateway centralized collection of multiple similar devices |
| The second set | Atlas centrifugal air compressor | 1 unit | Independent collection |
| The third set | Atlas centrifugal air compressor | 1 unit | Independent collection |
| The fourth set | Bolaite air compressor (BLT-175A) | 1 unit | Independent collection |
The 4 setsGatewaycover 5 Atlas centrifugal air compressors and 1 Bolaite air compressor in total, corresponding to 6 equipment in the station building. The centralized acquisition method of "oneGatewaydocking with multiple devices" fully utilizes the multi serial port and multi-point acquisition capabilities ofGateway, reduces the investment and wiring complexity ofHardware, and also reserves interface space for subsequent expansion.
### 3.2 Collecting Hardware
The Data Acquisition Gateway selected for this project provides multiple DB9 serial ports, supports multi device access and Protocol conversion, and has a status indicator light and technical support QR code on the body for easy on-site debugging and later maintenance. It is the core equipment of the monitoring system Hardware side.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e2a1c61ed77f32f.jpg)
Image: Data Acquisition Gateway, providing multiple serial ports and supporting Protocol conversion
When the equipment arrives at the site, it is packaged according to industrial site standards, and the host and communication cables are complete, providing convenience for on-site installation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/35396156df740fe1.jpg)
Image: Gateway Host and Communication Cable Delivery Status
## 4. On site implementation
### 4.1 Equipment access and wiring
In the implementation phase, the engineering personnel completed the communication line access on the backboards of the Brett ES4000 controller and Atlas Elektronikon controller respectively. The wiring terminals involve power supply, CAN communication signal terminals, etc. They are connected one by one according to the controller terminal definition and insulated and labeled to ensure that the equipment is safely and reliably connected to the monitoring system in operation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/11/1170927e938abe9c.jpg)
Image: Communication line on the back panel of the Borate controller
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/67/67954ed09781d595.jpg)
Figure: Atlas Elektronikon controller backplane wiring and communication interface
An installation video was synchronously recorded on site, which fully documented the process of controller backplane wiring, cable organization, and Gateway power on debugging, providing a visual reference for the later replication and implementation of O&M with similar station buildings.
### 4.2 Joint debugging and data verification
After the wiring is completed, configure the communication parameters and register point table of each device on the Gateway side, and check item by item whether the collected values are consistent with the displayed values on the controller panel; Platform side synchronous verification standard Modbus RTU data parsing and storage. During debugging, the focus is on verifying the status of switch values, running statistical data, and analog measurement dimensions to ensure that what is seen on the equipment panel is completely consistent with what is displayed on the platform, laying the foundation for the formal operation of the monitoring system.
## 5 Platform Monitoring Data System
The monitoring system plans the collected data of the entire station into three categories: switch quantity, operation statistics, and analog quantity, which are uniformly mapped to Modbus RTU register addresses and read by the platform according to the addresses. The three types of data together constitute a complete indicator system for air compressor monitoring.
### 5.1 Equipment status variables
The state variables are concentrated in the register area starting from 00200, including emergency stop, remote loading, remote unloading, remote start stop, remote shutdown, pressure band selection, start feedback, motor overload and other operating and control states, used to grasp the "current working condition" of each device on the platform.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1c/1c59ae03238ae37a.jpg)
Figure: Switching Point Gauge - Status Variables such as Emergency Stop, Remote Loading/Unloading, Motor Overload, etc
### 5.2 Operational statistical indicators
The running statistics are concentrated in the register area starting from 00300, including cumulative data such as running time, loading times, loading time, and startup times. They are the direct basis for equipment running time statistics, maintenance cycle management, and maintenance plan preparation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a8/a8c86caf64b6d2fc.jpg)
Figure: Running Statistics Data Point Table - Running Time, Loading Times, Loading Time, Startup Times
### 5.3 Process and Health Parameters
The analog quantity is concentrated in the register area starting from 00000, with the most abundant parameters covering pressure, temperature, current, vibration, etc. It is the core data for process monitoring and equipment health assessment. The specific classification is shown in the table below.
Table 3 Classification of Analog Monitoring Parameters
| Category | Main parameters |
| --- | --- |
| Pressure related | Oil pressure, compressor outlet pressure, main engine 2 nozzle pressure difference, main engine 2 pressure difference, main engine 3 outlet pressure, air filter difference, oil filter difference |
| Temperature category | Cold water inlet temperature, oil storage tank temperature, non drive end/drive end bearing temperature, motor temperature, U1/V1/W1 temperature, main engine 2 inlet temperature, main engine 3 row temperature, gearbox temperature, air compressor outlet temperature |
| Electrical | motor current |
| Vibration category | Host 1 vibration, Host 2 vibration, Host 3 vibration |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/44/4495b389e4961374.jpg)
Figure: Analog point table - mapping parameters such as oil pressure, temperature, current, vibration, etc. to registers
Through the unified point table design, the data of Brett and Atlas devices are presented as consistent indicator semantics on the platform. Management personnel do not need to understand the device's private Protocol, and there is no private interface code on the platform side - this is the direct benefit brought by the integrated software Hardware architecture.
## 6 Monitoring application effects
### 6.1 Data link verification
Before the monitoring system is put into operation, the data link should be verified on the acquisition side. Taking the 13 # centrifugal air compressor as an example, measuring points such as a\_IGVOOpening (IGV opening, address 2500), a\_BOVOOpening (vent valve opening, address 2501), a\_CompressiorExpPress (compressor outlet pressure, address 179), and a\_ExTemp (outlet temperature, address 21) all display an "OK" status. The addresses, data types, variable values, and collection status of each measuring point are clear at a glance, confirming that the collection link is stable and the data is reported normally.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9c/9c6405b732d22d1a.jpg)
Figure: Data monitoring page on the collection side - addresses, types, variable values, and collection status of each measuring point
### 6.2 Platform Real-time Monitoring and Trend Analysis
After the data is connected to the monitoring platform, management personnel can query historical data by measuring points and form trend curves. Taking the IGV opening of the 13 # centrifugal air compressor as an example, the platform can not only list historical data tables sampled by minutes, but also draw interval trend curves to intuitively reflect the adjustment process of the guide vane opening between 0% and 100%, providing a basis for analyzing the load adjustment behavior of the unit.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ef/ef13c43d7d52c726.jpg)
Figure: Historical data table of IGV opening of centrifugal air compressor # 13 (sampling interval of 1 minute)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a7/a7952ea1bdf8b8a3.jpg)
Figure: Trend curve of IGV opening interval for centrifugal air compressor # 13
The IGV opening and motor current curve of the 15 # centrifugal air compressor fully reproduce the working condition switching of the unit with the fluctuation of gas demand: the current gradually increases from a low level close to 0 A, reaching a maximum of about 79.6 A, and then falls back, and the entire process of loading unloading reloading is clearly visible. The changes in working conditions that could only be observed through on-site inspections and luck in the past are now readily available and traceable on the platform.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/852454ef73b66095.jpg)
Figure: Trend curve of IGV opening of centrifugal air compressor # 15
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/141f7151816f7bbb.jpg)
Figure: Current curve of motor for centrifugal air compressor # 15, recording the loading and unloading process
## 7 Construction achievements
After the establishment of theHardwareintegrated air compressor monitoring system, the management mode of compressed air stations has undergone substantial changes:
1. **One screen overview of the entire site:**The status and parameters of 6 air compressors are uniformly connected to the self built platform, and the operation of the station building can be seen at any time, breaking away from the management mode of relying on inspection and panel viewing;
2. **Unified access of heterogeneous brands:**Two types of branded devices are connected to the standard Modbus RTU platform, with zero proprietary Protocol development on the platform side. Subsequent new devices can be quickly included according to the same point table specifications;
3. **Data traceability:**Key parameters are stored at the minute level, supporting historical queries and trend analysis, and changes in operating status are traceable;
4. **O&M Decision based on evidence:**Based on data such as running time, loading times, current, vibration, temperature, etc., maintenance plan preparation and equipment health assessment have quantitative basis;
5. **Replicable and promotable:**The deployment mode of four sets of Gateway combining "centralized collection+independent collection" provides a mature model for the construction of monitoring systems in similar station buildings.
## 8 Summary and Prospect
This project is a complete practice ofHardwareNetwork Technology Co., Ltd. in building a software integrated air compressor monitoring system. The software side relies on a self built platform to establish monitoring, storage, and analysis capabilities, while theHardwareside solves the "last mile" of heterogeneousProtocolthroughData AcquisitionandGateway. The two work together with standard Modbus RTU registers as data contracts, enabling compressed air stations to move from "device autonomy" to "data unified driving". The project collection of Hardware and Protocol adaptation services is provided by Shanghai DAQ-IoT Network Technology Co., Ltd. Its multi brand device access capability has been fully verified in the project.
On this basis, it is possible to further expand applications such as energy consumption benchmarking, abnormal alarm, equipment health management, and predictive maintenance, and to replicate and promote this software integrated monitoring mode to other station buildings, continuously releasing the value of industrial data.