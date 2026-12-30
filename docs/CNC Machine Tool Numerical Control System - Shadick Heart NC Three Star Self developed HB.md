<https://zhuanlan.zhihu.com/p/2079176557487199997>
**Control system[Data Collection IoT DAQ-IoT](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94DAQ-IOT&zhida_source=entity)Summary of Capability, Communication, and Authorization Requirements forProtocol**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee5580955285637c.jpg)
**1、 Sand[Dick](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E8%BF%AA%E5%85%8B&zhida_source=entity) Heart NC Control System**
**1. Support for data acquisition IoT DAQ-IoT Data Acquisition**: Support data collection IoT DAQ-IoTData Acquisition
**2. Data collection IoT Protocol collection Protocol and methods**
• Mainstream collection method: using proprietary TCP communication from the original factory Protocol and official SDK development package for collection, providing mainstream collection solutions as standard for the device;
• Expand collection methods: Supporting[host computer](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)EZSocket interface, can be converted to industrial Gateway**[OPC](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=OPC&zhida_source=entity) UA**[Standardization Protocol](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E6%A0%87%E5%87%86%E5%8C%96%E5%8D%8F%E8%AE%AE&zhida_source=entity)Output data;
• Hardware connection: Network docking and data collection can be completed directly through the machine's Ethernet LAN port.
**3. Authorization requirements**: Original factory authorization is required
To read the complete Real-time machining data, discharge data, and wire running data of the device, it is necessary to apply for open interface permissions from the official Shadick manufacturer and obtain exclusive interface development authorization;
Only the basic file transfer function has no authorization restrictions, and the production core status and process data acquisition IoT DAQ-IoTData Acquisitionmust complete the original factory authorization opening.
**II[Three star self-developed HB/HA series servo](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E4%B8%89%E5%85%89%E8%87%AA%E7%A0%94+HB%2FHA+%E7%B3%BB%E5%88%97%E4%BC%BA%E6%9C%8D&zhida_source=entity)CNC（[Middle walking silk](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E4%B8%AD%E8%B5%B0%E4%B8%9D&zhida_source=entity)）Control system**
**1. Support for data acquisition IoT DAQ-IoT Data Acquisition**: Support data collection IoT DAQ-IoTData Acquisition
**2. Data collection IoT Protocol collection Protocol and methods**
Universal data collection IoT [TERM006TOKEN] collection Protocol: Built in system**Modbus TCP**Protocol (most commonly used), can collect basic data such as device IO status, device operation status, fault alarm information, processing timing, etc;
• Deep data acquisition IoT [TERM006TOKEN] Data Acquisition: equipped with self-developed private TCP Protocol, supports reading high-precision deep process data such as cutting parameters and discharge waveforms;
• Old device adaptation: Supports RS485 interface Modbus RTU Protocol acquisition.
**3. Authorization requirements**No additional authorization fee required
The Modbus communication port is open by default at the factory and can directly collect basic data without the need for manufacturer intervention;
Deep Craft Private Protocol, only need to contact Three Star after-sales service to open functional permissions for free, without software license fees or additional authorization costs.
**III[Ruijun](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E7%91%9E%E9%92%A7&zhida_source=entity) 1.0/3.0 Wire Cutting CNC Control System**
**1. Support for data acquisition IoT DAQ-IoT Data Acquisition**: Support data collection IoT DAQ-IoTData Acquisition
**2. Data collection IoT Protocol collection Protocol and methods**
New version 3.0 system: Built in**Modbus TCP**Ethernet data acquisition IoT [TERM006TOKEN] acquisition Protocol, supporting networked and fast acquisition;
Old version 1.0 system: using RS232 serial port private Protocol for data acquisition, and can also be equipped with external IO acquisition modules, adapted to Modbus RTU Protocol to complete data acquisition IoT [TERM006TOKEN] [TERM0042TTOKEN];
• Auxiliary method: Supports local area network TCP file transfer and data synchronization.
**3. Authorization requirements**: No commercial authorization
The Modbus communication function is a standard feature that comes with the factory and can be used directly without the need for authorization;
The private serial port Protocol document can be obtained free of charge from brand agents, with no authorization fees or usage restrictions.
**4[Winter Celebration AutoCUT](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E5%86%AC%E5%BA%86+AutoCUT&zhida_source=entity)/HL/DF3A Fast Wire Weaving Control System**
**1. Support for data acquisition IoT DAQ-IoT Data Acquisition**: Support data collection IoT DAQ-IoTData Acquisition, with collection capability distinguishing system versions
HL/DF3A (old DOS version): only supports serial port acquisition, with limited data dimensions that can be collected;
AutoCUT (Windows new version): Supports Ethernet networked data collection, making data collection IoT more comprehensive and stable.
**2. Data collection IoT Protocol collection Protocol and methods**
• Serial port acquisition: compatible with Modbus RTUProtocoland device custom serial port instruction set;
• Network port collection (AutoCUT new version): Using a private TCP Socket Protocol, it can be converted to OPC UA standard Protocol through Gateway to interface with the upper platform.
**3. Authorization requirements**: No paid authorization
The device software has no encryption lock network collection restrictions, and the communication command set is open and transparent. Data can be collected normally without applying for any authorization from the Dongqing manufacturer.
**5、 Hanqi's self-developed K-series bus EDM CNC control system**
**1. Support for data acquisition IoT DAQ-IoT Data Acquisition**: Support data collection IoT DAQ-IoTData Acquisition
**2. Data collection IoT Protocol collection Protocol and methods**
• Basic data acquisition IoT DAQ-IoTData Acquisition: The underlying equipment is equipped with[EtherCAT bus](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=EtherCAT%E6%80%BB%E7%BA%BF&zhida_source=entity)Standard configuration for external Ethernet ports**Modbus TCP**Protocol， Adapt to the scenario of universal data acquisition IoT DAQ-IoTData Acquisition;
Precision data acquisition IoT [TERM006TOKEN] Data Acquisition: Through the original factory's private TCP Protocol, precision process data such as equipment discharge parameters, electrode losses, and machining coordinates can be read.
**3. Authorization requirements**No need for paid authorization
The Modbus basic acquisition port is open by default and plug and play;
Deep Craft Private Protocol, contact the manufacturer to activate the function for free, without any licensing fees or usage authorization restrictions.
**6、 Dimon DMNC 6th Generation Electric Spark CNC Control System**
**1. Support for data collection IoT DAQ-IoTData Acquisition**: Support data collection IoT DAQ-IoTData Acquisition
**2. Data collection IoT Protocol collection Protocol and methods**
• Basic Protocol: Based on Windows Embedded System, built-in Modbus TCP universal data acquisition IoT Protocol collection Protocol;
Standardization Protocol: The new DMNC6 system comes standard with an OPC UA server, which can directly interface with various industrial upper level platforms;
• Depth Protocol: Equipped with a private TCP interface, it supports reading core process parameters such as graphite and copper processing expert libraries.
**3. Authorization requirements**Divided by collection function, no payment cost
Modbus acquisition functions such as device operating status and basic IO data are available for free at the factory without any authorization;
OPC UA service calling and deep process data reading functions require free access permission from the manufacturer of Dimon, without separate access[software license](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E8%BD%AF%E4%BB%B6%E6%8E%88%E6%9D%83&zhida_source=entity)Cost.
**7、 Overall authorization and data collection IoT [TERM006TOKEN] collection Protocol summary**
**1. Original factory payment/commercial authorization system required**
Shadick Heart NC: proprietary SDK, Real-time production process[data interface](https://zhida.zhihu.com/search?content_id=282869338&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%8F%A3&zhida_source=entity)It must be opened through original factory commercial authorization and is the only control system among the 6 systems that requires paid authorization.
**2. No payment required, only free after-sales service to activate the deep functional system**
Three light HB/HA series, Hanqi K series, Dimon DMNC sixth generation: Basic data acquisition IoT DAQ-IoTData Acquisitionhas no restrictions, and the deep process data function requires free activation by the manufacturer without authorization fees.
**3. No authorization restrictions, out of the box procurement system**
Ruijun 1.0/3.0 series, Dongqing AutoCUT/HL/DF3A series: all acquisition functions, Protocol factory fully open, no need for manufacturer intervention, no permission restrictions.
**4. Universal standardized data collection IoT Protocol collection Protocol**
All systems can be supported through native adaptation or Gateway conversion**Modbus TCP、OPC UA**General Industry Protocol; Each manufacturer's private TCP Protocol and exclusive SDK are high-precision acquisition channels exclusive to the device manufacturer.