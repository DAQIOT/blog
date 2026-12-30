<https://zhuanlan.zhihu.com/p/1985012965930469081>
## 1**Background and Requirements**
3 sets of PLCs (Omron, Mitsubishi, etc.), 4 temperature instruments (already in use on site)[485 bus](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=485%E6%80%BB%E7%BA%BF&zhida_source=entity)The method of networking requires data collection, and after collecting data in the internal network environment,[host computer](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)Display of data acquisition software.
## II**Corresponding collection products**
2.1 Collection[Temperature Instrument](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=2&q=%E6%B8%A9%E5%BA%A6%E4%BB%AA%E8%A1%A8&zhida_source=entity)
Using our WiFi/Ethernet intelligent collection terminal DAQ-GP-LAN, the product related legend and Hardware parameters are as follows
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b9/b9ab230048a78b3d.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1c/1c3632056eccbc66.jpg)
2.2 Collecting PLC
Use us[Industrial Protocol Conversion Data Acquisition Gateway](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%BD%91%E5%85%B3&zhida_source=entity)IOT Gateway, The product related legend and support Protocol are as follows
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3b/3bf10de4d9671190.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f8a00a775d4ffa14.jpg)
## III**Implementation of collection methods, advantages of installation, and implementation considerations**
## **3.1 Technical Proposal**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c91bc04379a09e93.jpg)
The 485 communication interfaces of 4 temperature instruments (refer to terminals 15 and 16 corresponding to 485A and 485B in the figure below) are wired through the handle 485 bus method[WiFi/Ethernet intelligent collection terminal](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=WiFi%2F%E7%BD%91%E5%8F%A3%E6%99%BA%E8%83%BD%E9%87%87%E9%9B%86%E7%BB%88%E7%AB%AF&zhida_source=entity)Connect to the upper unit network through WiFi/Ethernet cable. Finally converged to the local server industrial Data Acquisition software（[DAQ FOR IIOT](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=DAQ+FOR+IIOT&zhida_source=entity)）
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b8/b8fad34c74f48a26.jpg)
Omron/Mitsubishi PLC connects to IOT Gatway via the Hardware interface (serial or network port), and connects to the upper computer through an internal network cable or WiFi networking method**General Industrial Data Acquisition Software**（DAQ FOR IIOT）
## **3.2 Implementation advantages**
\*Easy installation, quick deployment, and assistance in the rapid implementation of theIoTproject.
\*Support custom registration and heartbeat packages for easy device differentiation.
\*Support external multiple channels Sensor.
\*Support remote parameter configuration to minimize personnel costs for on-site construction and maintenance.
## **3.3 Factors affecting installation implementation**
1) The collected power instruments can be disassembled and wired (not affected by sealing, etc.), and the 485 interface of the instrument is not occupied.
2) Signal impact (such as using WiFi communication method): Whether the instrument or PLC is in an environment with WiFi signal (no signal, unable to transmit).
3) Power supply: The site requires access to 220VAC AC or 12VDC DC power.
4) Internal communication document for temperature instruments Protocol (point table, such as standard)[modbus RTUProtocol](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=modbus+RTU%E5%8D%8F%E8%AE%AE&zhida_source=entity)Document and PLC equipment point table information
5) The prerequisite for remote technical support is that on-site construction personnel need to bring necessary connectivity tools (laptops (which can be remotely connected for debugging), relevant weak current construction tools, etc.)
6) The IP address of the network where the PLC is located needs to be allocated in advance.
7) The local server can open a temporary public network port (remote debugging capability) to deploy data acquisition software on the upper computer.
## 4**corresponding product**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | PRODUCT NAME Name | MODEL Product model | DESCRIPTION Product brief description | unit | NOTE Remark |
| 1 | Intelligent collection terminal | DAQ-GP-LAN | Supports Modbus RTU Protocol. 12V power supply, WiFi/Ethernet transmission. Equipped with a 220V to 12V power adapter. Support direct data transmission to third-party platforms, default free method: TCP/UDP Protocol, JSON format, quotation includes one to four debugging fees (collecting data from four temperature instruments) | Tai |  |
| 2 | PLC acquisition Gateway | TOT Gatway | WiFi/Ethernet communication method, supporting[Siemens](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=%E8%A5%BF%E9%97%A8%E5%AD%90&zhida_source=entity)Mainstream PLCs such as Mitsubishi, Omron, Huichuan, and Xinjie Data Acquisition. Supports Modbus conversion [MQTT](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)+JSON。 Support MQTT connection to cloud servers, interface configuration, and autonomous collection of Modbus instruments/DLT645 The data of smart meters can be converted into JSON format and uploaded to cloud servers. It also supports as a regular transparent transmission[serial port server](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)and Modbus Gateway。 Supports one Ethernet interface. RS232/485/422 three types of serial ports. | Tai |  |
| 3 | [Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=267828678&content_type=Article&match_order=3&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)software | DAQ FOR IIOT | For various industrial instruments and equipment PLC、 Collection, storage, statistics, and uploading of data for injection molding machines, CNC machine tools, etc., software permanent licensing fees, software deployment to designated computers or servers, remote operation | item |  |
| 4 | Data integration with third-party platforms | (Optional) | Specific requirements for third-party platform integration (transmission of Protocol and integration data format) need to be provided, and a quotation will be provided after evaluation | item |  |
| 5 | Remote technical support |  | Free remote technical support and installation guidance provided | item |  |
## 5**Construction safety measures**
1. Tools should be checked for effectiveness before use, and if they are ineffective, they should be replaced immediately.
2. When carrying out homework, a dedicated person should be assigned to supervise and be responsible for quality and safety throughout the entire process of the operators.
3. Operators engaged in engineering should be equipped with necessary labor protection equipment, such as wearing work clothes, shoes, gloves, hats, etc.
4. Power off and check the electricity before starting work, and only proceed to the next step after confirming the power outage status.
5. Hang warning signs and padlocks on the side of the circuit breaker or switch that read 'Working, No Closing'; And hang a grounding wire on the busbar side.
6. Install isolation barriers in the work area to prevent walking at the wrong interval.
7. Construction work can only proceed after all safety measures have been taken.
8. When conducting cross work, it is strictly prohibited to have two work surfaces on the same work surface at the same time. And pay attention to the time arrangement of cross operation between habitual operation errors and installation work of "three no harm".
9. After completing the homework, conduct insulation inspection, clean up the site, remove and transport any waste, garbage, and temporary tools that are no longer needed from the site, and ensure that the work is completed, the materials are clean, the site is clean, and civilized construction is carried out.
10. Do not engage in fatigue warfare. Personnel who are not suitable for their positions should be transferred in a timely manner. It is strictly prohibited for those who are drunk or physically ill to work in the well.
11. After the construction is completed, self inspection shall be carried out first. After the self inspection is correct, the relevant person in charge of Party A shall inspect and confirm. Only after confirming that there are no errors can the power be turned on for debugging.
## VI**After-sales service**
Our company promises: to ensure the quality of after-sales service, the company requires after-sales service personnel to be enthusiastic, sincere, patient, meticulous, and thoughtful in serving customers. Our company responds to after-sales service 24 hours a day. On the same day, I received a call and immediately arranged for a liaison to solve various problems. Urgent or special services: Receive service calls on the same day and ensure a response within 2 hours to ensure the normal use of the user's product.