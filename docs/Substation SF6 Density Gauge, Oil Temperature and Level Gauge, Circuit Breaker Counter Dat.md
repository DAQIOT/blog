<https://zhuanlan.zhihu.com/p/6654535530>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d7/d7cd8f6c0ca00221.jpg)
Regarding SF6 density gauge, oil temperature and level gauge for substations[Circuit breaker counter](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=%E6%96%AD%E8%B7%AF%E5%99%A8%E8%AE%A1%E6%95%B0%E5%99%A8&zhida_source=entity)The following scheme can be adopted forData Acquisition:
1、 Overview ofData AcquisitionScheme
1. Collection objects: SF6 density meter, oil temperature and level gauge, circuit breaker counter.
2. Collection method: Using a combination of wired and wireless methods to achieve[Remote Real-time monitoring](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=%E8%BF%9C%E7%A8%8B%E5%AE%9E%E6%97%B6%E7%9B%91%E6%8E%A7&zhida_source=entity)。
3. Data transmission: transmitting data through a dedicated communication network to[Monitoring Center](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=%E7%9B%91%E6%8E%A7%E4%B8%AD%E5%BF%83&zhida_source=entity)。
2、 Specific implementation plan
1. SF6 Density Table Data Acquisition
(1) Install Sensor: Install the corresponding Sensor on the SF6 density meter to convert analog signals into digital signals. (2) Data transmission: via wired means (such as[RS485 communication cable](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=RS485%E9%80%9A%E4%BF%A1%E7%BA%BF&zhida_source=entity)）Transfer the data to the Data Acquisition device. (3) Data Acquisition device: configured with[ModbusProtocol](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=Modbus%E5%8D%8F%E8%AE%AE&zhida_source=entity)TheReal-timedevice is used to collect SF6 density data.
1. Oil temperature and level gauge Data Acquisition
(1) Install Sensor: Install the oil temperature Sensor and[Oil level Sensor](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=%E6%B2%B9%E4%BD%8D%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Convert analog signals into digital signals. (2) Data transmission: Data is transmitted to the Data Acquisition device through wired means (such as RS485 communication line). (3) Data Acquisition device: equipped with Modbus Protocol device, to achieve Real-time collection of oil temperature and level data.
1. Circuit breaker counter Data Acquisition
(1) Install counter: in[Circuit breaker operating mechanism](https://zhida.zhihu.com/search?content_id=250353354&content_type=Article&match_order=1&q=%E6%96%AD%E8%B7%AF%E5%99%A8%E6%93%8D%E4%BD%9C%E6%9C%BA%E6%9E%84&zhida_source=entity)Install a counter to record the number of circuit breaker actions. (2) Data transmission: Data is transmitted to the Data Acquisition device through wired means (such as RS485 communication line). (3) Data Acquisition device: Configure a Data Acquisition device with Modbus Protocol to achieve Real-time collection of the number of circuit breaker actions.
3、 Data transmission and processing
1. Data transmission: Establish a dedicated communication network between the Data Acquisition device and the monitoring center, which can use transmission methods such as fiber optics and dedicated wireless networks.
2. Data processing: The monitoring center is equipped with data receiving and processing servers to process, analyze, and store the collected data.
3. Monitoring software: Develop or purchase professional monitoring software to achieve functions such as Real-time monitoring, alarm, and historical data query for substation equipment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
4、 Precautions
1. Ensure the stability and reliability of theData Acquisitiondevice to guarantee its accuracy.
2. Considering the environmental factors on site, protective measures such as dust prevention, waterproofing, and shock resistance should be taken for the Data Acquisition device.
3. Regularly maintain and inspect theData Acquisitionsystem to ensure its normal operation.
4. According to actual needs, the Data Acquisition scheme can be optimized and adjusted.