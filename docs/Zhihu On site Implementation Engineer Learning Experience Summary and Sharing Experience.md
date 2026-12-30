<https://zhuanlan.zhihu.com/p/2025215406567105246>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
1. Use of DAQ for IIOT data acquisition software: Simulate data using Modbus slave, and DAQ for IIOT implements data acquisition. DAQ for IIOT is the master station, Modbus slave is the slave station, and the master station reads from the slave station. Import and export of point tables. Example of address field for point table: 1.2.xx, 1.3.xx.
2. [Modbus message structure](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=Modbus%E6%8A%A5%E6%96%87%E7%BB%93%E6%9E%84&zhida_source=entity)Using Modbus function codes, the collected data is known through messages.
3. [Data Collection Gateway](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%BD%91%E5%85%B3&zhida_source=entity)Usage: Before accessing Gateway, configure the computer IP and Gateway IP to be in the same network segment, and access Gateway.
4. Implement the Data Acquisition of the current transformer using a USB to RS485 module.
Understand the use of 8-pin relays through and[I](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=IO%E6%8E%A7%E5%88%B6%E5%99%A8&zhida_source=entity)(DI port) realizes the reading of relay switch values (data type boolean); UseGatewayand IO controller to read relay switch values.
5. Determination of equipment status points (1-running, 2-alarm, 5-idle, 7-shutdown): measurement point types das, calc, state, alarm. The measuring point type is calc, and the joint measuring point types are state and alarm. The device status is determined based on the current value. The parameter name for determining the device status in the point table must be Status and the measurement point type must be calc in order to be linked with point tables with measurement point types of state and alarm. When calculating production, the parameter name must be Count in order to calculate production. The default single device connection has only one Count point table.
6. Understand[Three-color warning light](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=%E4%B8%89%E8%89%B2%E6%8A%A5%E8%AD%A6%E7%81%AF&zhida_source=entity)How to use a simple alarm control circuit composed of power supply, relay, and equipment.
Use two intermediate relays and a three color light to collect signal information from the IO module for the three color light. The opening and closing status of relay A corresponds to the color change of the three color lights (relay lights up red when powered on and always lights up green when powered off), which in turn changes the opening and closing of relay B. The IO module determines the signal change of the three color lights by collecting the status of relay B (red light is True, green light is False).
7. Use[MQTT](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)Implement two ways of data forwarding. One approach is to package all collected data into one Topic and send it (e.g. subscribe to cAram as the Topic); Another approach is to categorize and package topics based on their device numbers (e.g. subscribing to topics such as cPram/m1, cPram/m2, etc.) before sending them.
8. Understand the alarm push function of DAQ for IIOT and use DingTalk to push device status alarm information and output messages.
9. Set up a local FTP service and learn how to use it[FTPProtocol](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=FTP%E5%8D%8F%E8%AE%AE&zhida_source=entity)Resolve the specified '. csv' file.
10. Data Acquisition During the process of data reverse writing, different data formats and data types are converted. When configuring the point table, different data types and formats are configured based on the data to be collected.
When collecting data, data types (int, uint, float) and data formats (AB, ABCD, CDAB)
One register corresponds to 2 bytes and contains 16 bits of data, while 32-bit data corresponds to two registers and 4 bytes.
When collecting data, the byte order of data in different device registers is also different
Example:
Mitsubishi, Panasonic float32 ABCD high in the top
Siemens, Rockwell float32 CDAB low in front
11. Currently used driver
Acquisition: Modbus TCP/RTU, siemens\_S7net
Forwarding: forwards MQTTJsonTopics/Json, forwards odbusTCP\_Slave
12. Understand the power system protocol IEC 101/102/103/104
1. IoT Data Acquisition Architecture
Gatewaycollects data through different interfaces (RS422/232/485), transmits it to the terminal platform via RJ45/Wi Fi/4G network, and then processes and displays it on the platform.
2. Preconditions
Device information: device type, quantity, location, interface type, communication Protocol.
Network information: wired/wireless network status.
Data requirements: parameters, frequency, and purpose that need to be collected.
PLC equipment: The customer is required to provide the equipment IP address and register point table address.
Other network port devices: Customers are required to provide the device IP address and communication document Protocol;[Modbus TCPProtocol](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=Modbus+TCP%E5%8D%8F%E8%AE%AE&zhida_source=entity)The slave station address and register address need to be provided.
No interface device: The customer needs to provide IO signal points and a 220V/24V power supply interface.
Equipment authorization: Customers need to activate authorization, support[OPCUA](https://zhida.zhihu.com/search?content_id=272733386&content_type=Article&match_order=1&q=OPCUA&zhida_source=entity)、 Modbus TCP and other standards Protocol.
On site construction: Customer cooperation is required for electrical connection, wiring, and other related work. Reserve 2-meter redundancy from the network cable to the device.
3. Networking
According to device information classification: network port direct connected devices, serial port Gateway access devices, and old devices without interfaces
Network planning: Plan independent fixed IPs for Gateway and data acquisition devices to avoid IP conflicts.
4. Device Data Acquisition and transmission
DAQ for IIOT has a local version (installation) and a Gateway version (no installation required)
1. The device itself has a network port: it can be directly connected to the switch through wired Ethernet (RJ45) or connected to the switch through the network port of data acquisition Gateway; If it is inconvenient to set up network cables, you can choose the Wi Fi version of Gateway to connect to the AP access switch.
2. The device itself does not have a network port, but it has a serial port: it can be connected to the data acquisition Gateway through RS485/232, and then connected to the switch through the network port; If wiring is inconvenient, you can also choose the Wi Fi version data acquisition Gateway.
3. The device does not have a network port or a serial port: using an IO module to collect device status signals through relays, it can be directly connected to the switch through the network port of the IO module or connected to the switch through data acquisition Gateway; Connect the Wi Fi version IO module to the switch; Use current transformers and data acquisition Gateway to collect current changes and achieve equipment status acquisition.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
1. Implement server-side and multi client communication using Go language
Understand the role of Go language in multi-threaded and multi concurrent task processing
The use of the go keyword and goroutine processing
2. Based on the device information provided by the customer, how to deploy the company's products and understand the necessary conditions before deployment.
Build a data acquisition system architecture based on the project implementation equipment and system list provided by the client, as well as the equipment data acquisition requirements. Before going to the site, thoroughly investigate the specific situation of the customer's on-site equipment.
At present, the prerequisites before on-site implementation mainly include the IP address or IO signal point and register address or point address of the collected equipment, the provision or authorization of relevant communication Protocol, the power supply/network of the equipment, installation location, and wiring conditions. On site construction safety issues. Detailed prerequisites not only enhance professionalism, but also provide advance exemption from liability and avoid disputes.