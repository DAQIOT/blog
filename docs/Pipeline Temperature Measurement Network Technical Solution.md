<https://zhuanlan.zhihu.com/p/2029595721381201339>
## 1**Background and Requirements**
16 points need to collect temperature data. The outer diameter of the pipe is 38 millimeters, and the superheated steam inside the pipe is made of 12Cr1MoVG material at 500 ℃. The temperature is collected once per second, and the data is collected from the internal network and then transferred to the modbustcp docking customer platform.
This plan aims to build a stable Data Acquisition and monitoring system based on the internal network for temperature collection requirements of hot steam pipelines. The system adopts“[Temperature measurement Sensor](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%B5%8B%E6%B8%A9%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)+Intelligent collection terminal+local area network[switch](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E4%BA%A4%E6%8D%A2%E6%9C%BA&zhida_source=entity)+The architecture of the "data platform" enables high-frequency collection, local storage, and internal network transmission of pipeline temperature once per second, ensuring data security and reliable integration with the customer's upper computer/SCADA system.
## II**Corresponding plan**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d2/d263d918fc543293.jpg)
Technical Proposal[topology diagram](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%8B%93%E6%89%91%E5%9B%BE&zhida_source=entity)
**perception layer**：[High temperature PT100 temperature measurement Sensor](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E9%AB%98%E6%B8%A9%E5%9E%8BPT100%E6%B5%8B%E6%B8%A9%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)(Supports temperature measurement from -200 ℃ to+600 ℃), outputs RS485 MODBUSRTU Protocol data, and directly collects on-site temperature data.
**transfer layer**：[Ethernet DTU Gateway](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E4%BB%A5%E5%A4%AA%E7%BD%91DTU%E7%BD%91%E5%85%B3&zhida_source=entity)Convert Sensor MODBUSRTU data to MODBUSTCP Protocol to achieve[Serial port data](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%95%B0%E6%8D%AE&zhida_source=entity)Transparent transmission of Ethernet data.
**Transport Layer**：[wireless router](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%97%A0%E7%BA%BF%E8%B7%AF%E7%94%B1&zhida_source=entity)&Switch, building a local area network, supporting Ethernet/WiFi dual-mode access, providing a stable network environment for DTU devices.
**Platform layer**The customer has their own data platform that directly reads temperature data forwarded byGatewaythrough MODBUSTCP, enabling data monitoring, storage, and analysis.
|  |  |  |
| --- | --- | --- |
| hierarchy | Device Name | Core technical parameters |
| perception layer | High temperature PT100 temperature measurement Sensor | Temperature measurement range: -200 ℃~+600 ℃; Accuracy: ± 0.1 ℃; Output signal: RS485 MODBUS RTU; Power supply: DC 12-24V; Protection level: IP65 (optional) |
| transfer layer | Ethernet DTU Gateway | Interface: 1 x RS485, 1 x Ethernet port; Protocol Conversion: MODBUS RTU to TCP; Power supply: DC 9~36V; Network mode: Ethernet/WiFi optional; Protection level: Industrial grade |
| Transport Layer | Wireless router&switch | Interface: ≥ 4 x 100Mbps Ethernet port; Supports WiFi 2.4G; Concurrent connections: ≥ 32; Power supply: DC 12V |
| Platform layer | Customer owned data platform | Support MODBUS TCP Protocol access; Configurable IP address, port number, and[register address](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E5%AF%84%E5%AD%98%E5%99%A8%E5%9C%B0%E5%9D%80&zhida_source=entity)Support data storage and visual display |
Intelligent collection terminal using our wifi/network port intelligent collection terminal[DAQ-GP-LAN](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=DAQ-GP-LAN&zhida_source=entity)The product related legends and Hardware parameters are as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b2/b2413de43fdadf6d.jpg)
|  |  |
| --- | --- |
| parameter | Description |
| Basic parameters | power supply | Power supply range 7V~30V, recommended value 12V/1A |
| operating current | Average 21mA~40mA, maximum 54mA (12V) |
| status indicator light | PWR: Power status indicator light, normally on |
| NET: Network status indicator light, constantly on after searching for a network; Blinking when no network is found |
|  |
| LINK: Server connection indicator light, constantly on after server connection |
| USB port | TYPE-C interface, USB2.0Highspeed |
| UART interface | Serial port 1: RS485 terminal interface,[Baud rate](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%B3%A2%E7%89%B9%E7%8E%87&zhida_source=entity)1200～460800（bps） Serial port 2: RS485/RS232 terminal interface, baud rate 1200-460800 (bps) (The second serial port can be selected for one use and cannot be used simultaneously) |
| Ethernet interface | [RJ45 port](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=RJ45%E6%8E%A5%E5%8F%A3&zhida_source=entity)：10Mbps/100Mbps |
| Overall dimensions | Size (mm) | 83\*85.5\*27 |
| Weight (g) | 200 |
| Software features | configuration mode | [host computer](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=2&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)Visual configuration of LAN and cloud platforms |
| Network Protocol | TCP/UDP/[MQTT](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/ARP/[ICMP](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=ICMP&zhida_source=entity)/DHCP/DNS/HTTP |
| Number of network channels | 6 |
| Featured Features | Working mode | [Transparent transmission mode](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E9%80%8F%E4%BC%A0%E6%A8%A1%E5%BC%8F&zhida_source=entity) Modbus TCP<=>Modbus RTU (Modbus RTU/TCP interconversion) Modbus RTU<=>JSON (automatically read/write, convert Modbus Protocol to JSON for upload) DL645/698<=>JSON |
| user parameters | Custom user parameters can be added[data packet](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%8C%85&zhida_source=entity)Upload, Supports magic values such as ${ts}, ${date}, ${imei}, ${iccid}, ${csq}, etc |
| IP acquisition method | Static IP, DHCP |
| Heartbeat packet mechanism | Support customization[heartbeat packet](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=2&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity) |
| Registration package mechanism | Support custom registration packages/Support[imei](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=2&q=imei&zhida_source=entity)、muid、[imsi](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=imsi&zhida_source=entity)、 Iccd, csq registration package |
| OTA update | support |
| [domain name resolution](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E5%9F%9F%E5%90%8D%E8%A7%A3%E6%9E%90&zhida_source=entity)DNS | support |
| [intranet penetration](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E5%86%85%E7%BD%91%E7%A9%BF%E9%80%8F&zhida_source=entity) | Implementing device serial port and PC data transmission through MQTT connection |
| cloud platform | Alibaba Cloud, Tencent Cloud OneNET、[Huawei Cloud](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E5%8D%8E%E4%B8%BA%E4%BA%91&zhida_source=entity) JetLinks、[UniLink](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=UniLink&zhida_source=entity)、Private Cloud、P2P |
## III**Corresponding expenses**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/92/92a713e372b6f67e.jpg)
## 4**[Construction safety measures](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%96%BD%E5%B7%A5%E5%AE%89%E5%85%A8%E6%8E%AA%E6%96%BD&zhida_source=entity)**
1. Tools should be checked for effectiveness before use, and if they are ineffective, they should be replaced immediately.
2. When carrying out homework, a dedicated person should be assigned to supervise and be responsible for quality and safety throughout the entire process of the operators.
3. Operators engaged in engineering should be equipped with necessary labor protection equipment, such as wearing work clothes, shoes, gloves, hats, etc.
4. Power outage before homework[Voltage testing](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E9%AA%8C%E7%94%B5&zhida_source=entity)The next step of work can only be carried out after confirming the power outage status.
5. In[Circuit breaker](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%96%AD%E8%B7%AF%E5%99%A8&zhida_source=entity)Or hang a warning sign or padlock on the side of the switch that reads "Someone is working, do not close"; and[busbar](https://zhida.zhihu.com/search?content_id=273443516&content_type=Article&match_order=1&q=%E6%AF%8D%E7%BA%BF&zhida_source=entity)Side hung grounding wire.
6. Install isolation barriers in the work area to prevent walking at the wrong interval.
7. Construction work can only proceed after all safety measures have been taken.
8. When conducting cross work, it is strictly prohibited to have two work surfaces on the same work surface at the same time. And pay attention to the time arrangement of cross operation between habitual operation errors and installation work of "three no harm".
9. After completing the homework, conduct insulation inspection, clean up the site, remove and transport any waste, garbage, and temporary tools that are no longer needed from the site, and ensure that the work is completed, the materials are clean, the site is clean, and civilized construction is carried out.
10. Do not engage in fatigue warfare. Personnel who are not suitable for their positions should be transferred in a timely manner. It is strictly prohibited for those who are drunk or physically ill to work in the well.
11. After the construction is completed, self inspection shall be carried out first. After the self inspection is correct, the relevant person in charge of Party A shall inspect and confirm. Only after confirming that there are no errors can the power be turned on for debugging.
## 5**After-sales service**
Our company promises: to ensure the quality of after-sales service, the company requires after-sales service personnel to be enthusiastic, sincere, patient, meticulous, and thoughtful in serving customers. Our company responds to after-sales service 24 hours a day. On the same day, I received a call and immediately arranged for a liaison to solve various problems. Urgent or special services: Receive service calls on the same day and ensure a response within 2 hours to ensure the normal use of the user's product.