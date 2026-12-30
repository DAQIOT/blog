<https://zhuanlan.zhihu.com/p/2093423891314226777>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT [data acquisition](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/70fb75f029fca303.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/82/824d4b6bf8b12b21.jpg)
## 1 Product Overview
[DAQ-LP-wifiRTU](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=DAQ-LP-wifiRTU&zhida_source=entity) It is a battery powered WiFi low-power acquisition terminal (RTU) developed byShanghai DAQ-IoT, aimed at industrial sensor acquisition scenarios where there is no mains power and wiring is difficult. The device is designed with ultra-low sleep power consumption as its core, powered by a large capacity lithium-ion battery pack, and supports RS485 Modbus Sensor/peripheral access. It collects data at regular intervals and uses WiFi network to[mqttProtocol](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=mqtt%E5%8D%8F%E8%AE%AE&zhida_source=entity)Or http Protocol, uploaded to the cloud in JSON format, supports local serial port configuration, device O&M[OTA remote upgrade](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=OTA+%E8%BF%9C%E7%A8%8B%E5%8D%87%E7%BA%A7&zhida_source=entity)Suitable for low-frequency acquisition applications such as industrial measuring points, pipeline monitoring, environmental monitoring, warehouse sensing, and equipment auxiliary status collection.
The core control motherboard of this product is the DAQ-IoT low-power acquisition motherboard, which integrates WiFi wireless communication, RS485 bus, debugging serial port, and 12V boost output circuit, balancing long battery life and industrial Sensor adaptability.
## 2 System Architecture
1. **Power supply unit**：[ER34615 lithium-ion battery](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=ER34615+%E9%94%82%E4%BA%9A%E7%94%B5%E6%B1%A0&zhida_source=entity) + [SPC1520 supercapacitor](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=SPC1520+%E8%B6%85%E7%BA%A7%E7%94%B5%E5%AE%B9&zhida_source=entity)Combination power supply, 3.6V primary power supply; The built-in boost circuit can output 12V to the external Sensor for power supply.
2. **Collect main control**DAQ-IoT Low power acquisition motherboard, responsible for bus scheduling, data parsing, sleep wake-up, and reporting logic control.
3. **Connect to the bus**RS485 interface, connected to RS485 Sensor[Modbus instrument](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=Modbus+%E4%BB%AA%E8%A1%A8&zhida_source=entity)、 RS485 peripherals; Independently debug serial port for local configuration interaction.
4. **communication link**WiFi wireless network, supporting intranet configuration and public network reporting; support [REST HTTP Protocol](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=REST+HTTP+%E5%8D%8F%E8%AE%AE&zhida_source=entity) Upload JSON message.
5. **Docking object**
* Business Cloud Platform: Regularly submit and collect JSON data, optional abnormal alarms (Sensor no response, communication failure, etc.)
* Device O&M Platform: WiFi public network online status tracking, OTA Firmware remote upgrade
* Desktop configuration software: local parameter configuration, serial port debugging, WiFi intranet distribution network
## 3 Electrical and power consumption indicators
* Power supply: 3.6V lithium-ion battery pack (ER34615)+SPC1520 supercapacitor
* Sleep standby current:<10 μ A (3.6V power supply, sleep state)
* Working peak: 12V maximum output 100mA, working power consumption depends on external Sensor power consumption and WiFi signal quality
* Work logic: Low cycle wake-up collection, automatically enters deep sleep mode after collection is completed, greatly extending battery life; Short term peak power consumption is not the main contradiction
* External interfaces: RS485 bus interface, TTL debugging serial port, 12V Sensor boost output
* Communication standard: WiFi 2.4G
* Default parameters for serial port: baud rate 9600, N 8 1 (no checksum, 8 data bits, 1 stop bit)
## 4 Function Description
### 4.1 Data Acquisition Function
Compatible with standard Modbus RTU Protocol, can configure multiple RS485 slave devices: supports configuring slave host ID, register start address, data length, data type, and custom data key name; Automatically poll and collect Sensor data on the bus. Support exception recognition: When there is no response or bus failure during collection, an exception report can be opened and uploaded to the cloud platform as needed.
### 4.2 Wireless reporting function
* Protocol: MQTT (s), HTTP REST, JSON format for submitting data, supports anonymous HTTP access
* Independent configuration of reporting strategy:**sampling cycle**and**Separation of reporting cycles**
> Example: The collection cycle is 12h/time, the reporting cycle is 24h/time, and the collection of 2 times is combined and reported once to further reduce WiFi wake-up frequency and save power
* Report content: raw collected data of measuring points, equipment number, timestamp; Optional abnormal alarm message
### 4.3 Configuration management function
Two configuration methods:
1. Local desktop configuration software: serial port direct connection configuration, WiFi intranet distribution network, visual modification of all parameters
2. Remote O&M (WiFi public network): device online status tracking, OTA remote FOTA, no on-site disassembly maintenance required
### 4.4 Distribution network parameter items
* WiFi parameters: WiFi SSID, WiFi account, WiFi password
* Cloud platform parameters: mqttt, HTTP REST reporting address, exception reporting switch
* Bus parameters: serial port baud rate, checksum, slave ID, register list, measurement point identification key
* Timing parameters: collection wake-up cycle[data reporting](https://zhida.zhihu.com/search?content_id=285357561&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)period
## 5 Typical Application Scenarios
* Monitoring of pipeline pressure and liquid level without mains electricity
* Temperature, humidity, and gas collection in outdoor, underground, and storage environments Sensor
* Old equipment renovation, inconvenient wiring and power supply for Modbus instrument acquisition
* PV Auxiliary equipment, air compressor auxiliary measuring points, mold negative pressure monitoring and other low-frequency secondary industrial monitoring
* Project pilot, temporary monitoring points, rapid deployment plan without wiring
## 6 Installation and usage instructions
1. **Power supply installation**Connect the ER34615 battery and SPC1520 supercapacitor according to the identification, pay attention to the positive and negative poles, and prohibit reverse connection;
2. **Sensor Wiring**RS485 A/B bus is connected to Modbus Sensor, and multi device hand-in-hand bus wiring is used;
3. **Local distribution network**Use the accompanying desktop configuration software, connect the terminal via serial port, and fill in WiFi information, cloud platform address, and collection register parameters;
4. **Power on operation**After the configuration is saved, the device enters sleep mode and automatically wakes up during the collection cycle. It collects Sensor data, connects to WiFi to upload, and once the upload is complete, it enters sleep mode again;
5. **O&M Investigation**You can check your online status through theO&Mplatform and support OTA upgrades; When the bus is abnormal, the cloud platform will receive a fault reminder after enabling the exception report.
## 7 Precautions
1. This device is designed for low cycle sleep and is not suitable for high-frequency second level acquisition and reporting scenarios. High frequency acquisition will significantly shorten battery life;
2. The strength of WiFi signal directly affects the working power consumption, and deployment should prioritize ensuring stable WiFi signal. Signal difference will increase the duration of power on connection and accelerate power consumption;
3. RS485 bus wiring follows industrial bus specifications, with added terminal resistance for long lines to avoid bus interference and unresponsive data collection;
4. The battery is a disposable lithium-ion battery that is not rechargeable; On site battery replacement requires power-off operation;
5. The 12V boost output is only compatible with low-power RS485Sensorand is prohibited from connecting to high-power loads.
## 8 Product Models
DAQ-LP WiFi RTU (DAQ-IoT) Low Power WiFi RTU Collector
**Brand: Shucai IoT | R&D: Shanghai DAQ-IoT Network Technology Co., Ltd**