<https://zhuanlan.zhihu.com/p/16718585526>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the data acquisition and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
1、 Overview of the Plan
The purpose of this plan is to achieve the networking of laboratory testing and measuring instruments andData Acquisition, ensuring stable equipment operation and accurate and reliable data. The following are solution for different device types:
Equipment List: Metal Tensile Testing Machine Tensile Strength Testing Machine [LCD digital display conductor resistance intelligent tester](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E6%B6%B2%E6%99%B6%E6%95%B0%E6%98%BE%E5%AF%BC%E4%BD%93%E7%94%B5%E9%98%BB%E6%99%BA%E8%83%BD%E6%B5%8B%E8%AF%95%E4%BB%AA&zhida_source=entity) High temperature pressure tester [Seismic pressure gauge](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E8%80%90%E9%9C%87%E5%8E%8B%E5%8A%9B%E4%BB%AA&zhida_source=entity) Semi conductive shielding resistivity tester, low-temperature automatic winding instrument [Transformer temperature rise test bench](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E5%8F%98%E5%8E%8B%E5%99%A8%E6%B8%A9%E5%8D%87%E8%AF%95%E9%AA%8C%E5%8F%B0&zhida_source=entity) Special locking buckle stretching device [Universal on/off resistor clip](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E9%80%9A%E7%94%A8%E5%AF%BC%E5%81%9C%E7%94%B5%E9%98%BB%E5%A4%B9%E9%87%8C&zhida_source=entity) Digital projector [Wire winding torsion testing machine](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E7%BA%BF%E6%9D%90%E5%8D%B7%E7%BB%95%E6%89%AD%E8%BD%AC%E8%AF%95%E9%AA%8C%E6%9C%BA&zhida_source=entity) Temperature rise current generator manufacturing platform [Electric voltage regulator controller](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%A8%E8%B0%83%E5%8E%8B%E6%8E%A7%E5%88%B6%E5%99%A8&zhida_source=entity) Thickness gauge, insulation resistance tester, no partial discharge test device
1. System architecture
(1) Equipment layer: various detection and measurement instruments, such as metal tensile testing machines, tensile strength testing machines, etc.
(2) Data Acquisition layer:[Data Acquisition Device](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%99%A8&zhida_source=entity)、Sensor、 Transmitters, etc., used for Real-time to collect device data.
(3) Communication network layer: wired/wireless network, realizing data transmission between devices and monitoring centers.
(4) Monitoring Center: servers, monitoring software, databases, etc., used for Remote Monitoring and data storage.
2、 Specific implementation plan
1. Equipment renovation and integration
(1) Equip each device with a correspondingData Acquisition, such as PLC[Data Acquisitioncard](https://zhida.zhihu.com/search?content_id=252365734&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%8D%A1&zhida_source=entity)Wait.
(2) InstallSensorand transmitter for the device to monitor parameters such as temperature, pressure, and resistance.
(3) Configure wired/wireless network modules for devices to achieve communication with the monitoring center.
1. Data Acquisition and Transmission
(1) Metal tensile testing machine, tensile strength testing machine, etc.: Collect force values, displacement and other data through theReal-timeinstrument.
(2) LCD digital display conductor resistance intelligent tester, insulation resistance tester, etc.: collect resistance value data.
(3) High temperature pressure tester, shock resistant pressure gauge, etc.: collect pressure, temperature and other data.
(4) Other devices will perform Data Acquisition based on specific parameters.
(5) The data is transmitted to the monitoring center through wired/wireless networks.
1. Remote Monitoringand Data Processing
(1) The monitoring center server receives and stores device data.
(2) The monitoring software Real-time displays the device's operating status, parameter curves, etc.
(3) Set alarm threshold to achieve abnormal situation Real-time alarm.
(4) Data statistical analysis, generating reports, providing a basis for equipment maintenance and management.
1. Safety and Maintenance
(1) Ensure the security of communication networks by adopting technologies such as encrypted transmission and firewalls.
(2) Regularly check the operation status of the equipment to ensure the accuracy and reliability of Data Acquisition.
(3) Regularly upgrade and maintain monitoring software.
3、 Advantages of the plan
1. Real-timecollects device data to facilitate timely detection of issues.
2. Efficiency: Remote Monitoring, reducing the workload of on-site inspections.
3. Security: Adopting encrypted transmission to ensure data security.
4. Scalability: The system is scalable, making it easy to add and upgrade devices in the future.
5. Usability: User friendly interface, easy to operate, and convenient for management personnel to use.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)