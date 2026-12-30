<https://zhuanlan.zhihu.com/p/2075982792257695760>
**1、 Project Background**
In recent years, with the continuous increase in policy and financial support from the government forSmart Manufacturing, the Xinjiang region has[Digital workshop](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E6%95%B0%E5%AD%97%E5%8C%96%E8%BD%A6%E9%97%B4&zhida_source=entity)The construction is in full swing. Cotton textile enterprises are eagerly preparing to improve production efficiency, stabilize product quality, optimize user experience through technological means, and ultimately achieve a magnificent transformation from "traditional manufacturing" to "Smart Manufacturing", firmly establishing a foothold in the fierce market competition.
However, ideals are full and reality is tough - many textile factories eagerly bought them [MES](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=MES&zhida_source=entity) On the big screen, I looked down and saw that the equipment in the workshop was still "fighting on its own", and the data couldn't come out at all.
Through policy and financial support, Xinjiang Digital Workshop is committed to improving production efficiency, product quality, and user experience, ultimately achieving intelligent transformation and high-quality development of the manufacturing industry, and enhancing enterprise competitiveness.
**2、 Project requirements and on-site investigation**
Project requirements:
• **Full parameter acquisition:**Collect all the process parameters, operating status, and output information of the equipment, without missing any of them
• **Real-time chemical analysis ：**Data cannot be slept in on the device, it needs to be collected and analyzed byReal-time
• **MES Deep Fusion:**Existing with the company *ME**S*Seamless integration of the system, jointly creating an intelligent and digital workshop
• **cost reduction and efficiency improvement ：**Improve production efficiency, reduce operating costs, and achieve efficient, intelligent, and customized production modes
Collect equipment process parameters, operating status, and output information. Data Real-time collection and analysis, and [MES system](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)Build intelligent and digital workshops together, improve production efficiency, reduce operating costs, and achieve efficient, intelligent, and customized production modes.
Current situation of the factory:
Isolation devices, lack of information exchange, rely on manual management of devices, result in serious waste of human resources and low production efficiency. The equipment brands are diverse, the time span is large, and the communication Protocol is varied. The information is not connected to each other, forming a series of *"*[Data chimney](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E7%83%9F%E5%9B%B1&zhida_source=entity) *"*
1. Process step: cleaning cotton, equipment type: cotton gripper
2. Process step: Clearing, Equipment type: Fiber machine
3. Process step: Sorting, Equipment type: Carding machine
4. Process steps: merging, equipment type: head merging
5. Process link: Roving, Equipment type:[roving frame](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E7%B2%97%E7%BA%B1%E6%9C%BA&zhida_source=entity)
6. Process link: fine yarn, equipment type:[spinning frame](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E7%BB%86%E7%BA%B1%E6%9C%BA&zhida_source=entity)(1568 spindles/129 spindles/503 spindles multi model mixed line)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0f/0f1e98e73b5f6786.jpg)
1. Cotton Catcher
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/868f4acae95f337d.jpg)
2. Cross fiber machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d1/d1c63cc389d42cd1.jpg)
3、carding machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/12/122d1ca23e9f5a26.jpg)
List of data acquisition equipment:
1. Equipment Name: Cotton Grabbing Car, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Do Authorization Required: No
2. Equipment Name: Qinghua, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Do Authorization Required: No
3. Equipment name: Fiber machine, System type: PC, Brand/Manufacturer:/, Model:/, Available communication interface: RJ45, Do you need authorization: No
4. Equipment Name: Carding Machine, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Do Authorization Required: No
5. Equipment name: Head parallel, System type: PLC, Brand/Manufacturer:[Delta](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E5%8F%B0%E8%BE%BE&zhida_source=entity), Model: DVP60, available communication interface: serial port occupied, do you need to open authorization: No
6. Equipment Name: Roving, System Type: Board, Brand/Manufacturer:/, Model:/, Available Communication Interface: Serial Port Occupation, Do Authorization Required: No
7. Equipment Name: Fine Yarn 1568, System Type: PLC, Brand/Manufacturer: Delta (Black), Model: DVP24, Available Communication Interface: Serial Port, Authorization Required: No
8. Equipment Name: Fine Yarn 1568, System Type: PLC, Brand/Manufacturer: Delta (White), Model: DVP24, Available Communication Interface: Serial Port Occupation, Authorization Required: No
9. Equipment Name: Fine Yarn 129, System Type: PLC, Brand/Manufacturer: Hexin, Model: CTSC, Available Communication Interface: Serial Port Occupation, Do Authorization Required: No
10. Equipment Name: Fine Yarn 503, System Type: Old Equipment, Brand/Manufacturer:/, Model:/, Available Communication Interface: None, Do Authorization Required: No
**3、 Data acquisition architecture**
Through the intelligent Gateway and Shanghai DAQ-IoT[serial port server](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Transfer the Data Acquisition of four device types, namely PLC, PC, board, and old equipment, to the edge server through [MQTT](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) Forward to the cloud platform, MES system from[cloud platform](https://zhida.zhihu.com/search?content_id=282229524&content_type=Article&match_order=2&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Extract the data, analyze and process it, and display it on a large screen.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/80/8079485c8d302ff4.jpg)
**4、 On site implementation**
**PLC：**
**1** **Mitsubishi** **PLC** **Delta (White) PLC** **Comes with a built-in serial port, But the serial port is** **HMI** **Occupation, data acquisition, IoT intelligence Can Gateway be connected to it through a specially designed serial port monitoring cable (without affecting the original communication) ）， Then use WiFi again Connect the workshop network to achieve Data Acquisition;**
**2** **Delta (Black) PLC** **There is an idle serial port, and the intelligent Gateway communication is available Connect to it through a serial port, and then use WiFi Connect the workshop network to achieve Data Acquisition;**
**3** **Hoshen** **PLC** **Comes with a serial port, but the serial port is blocked by HMI** **Occupation, the serial server monitors through a specially designed serial port Listen to the cable and connect it (without affecting the original communication) ）， Connect to the workshop network via WiFi to achieve data According to the collection.**
**PC: Fiber machine** **PC， The wireless bridge is connected to it through a network port, and then Connect to the workshop network through WIFI, Implement Data Acquisition.**
**Board: Roving equipment board comes with a serial port, but the serial port is blocked by HMI** **Occupation, the serial server is customized Serial port monitoring cable and its connection (does not affect the original communication) ）， Through again WiFi Connect the workshop network to achieve data According to the collection.**
**Old equipment: Fine yarn old equipment, serial server collects equipment status through speed Sensor run Parameters, then passed through WiFi Connect the workshop production network and implement equipment Data Acquisition.**
**5 Data Acquisition、 Storage and Display**
**Gateway Collecting Mitsubishi** **PLC** **data**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1b/1b21b4bb54339198.jpg)
**Gateway collects data from Delta** **PLC** **data**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3d/3d53c29e2e84a9ca.jpg)  
**6、 Equipment connectivity status**  
1. Equipment Name: Cotton Grabbing Car, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Data Collection Method: Wireless, Machine Connected: Yes
2. Equipment Name: Qinghua, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Acquisition Method: Wireless, Machine Connected: Yes
3. Device Name: Fiber Optic Machine, System Type: PC, Brand/Manufacturer:/, Model:/, Available Communication Interface: RJ45, Data Collection Method: Wireless, Connected: Yes
4. Equipment Name: Carding Machine, System Type: PLC, Brand/Manufacturer: Mitsubishi, Model: FX3U, Available Communication Interface: Serial Port Occupation, Data Collection Method: Wireless, Machine Connected: Yes
5. Equipment Name: Head and Neck, System Type: PLC, Brand/Manufacturer: Delta, Model: DVP60, Available Communication Interface: Serial Port Occupation, Acquisition Method: Wireless, Machine Connected: Yes
6. Equipment Name: Roving, System Type: Board, Brand/Manufacturer:/, Model:/, Available Communication Interface: Serial Port Occupation, Data Collection Method: Wireless, Machine Connected: Yes
7. Equipment Name: Fine Yarn 1568, System Type: PLC, Brand/Manufacturer: Delta (Black), Model: DVP24, Available Communication Interface: Serial Port, Acquisition Method: Wireless, Machine Connected: Yes
8. Equipment Name: Fine Yarn 1568, System Type: PLC, Brand/Manufacturer: Delta (White), Model: DVP24, Available Communication Interface: Serial Port Occupation, Acquisition Method: Wireless, Machine Connected: Yes
9. Equipment Name: Fine Yarn 129, System Type: PLC, Brand/Manufacturer: Hexin, Model: CTSC, Available Communication Interface: Serial Port Occupation, Collection Method: Wireless, Machine Connected: Yes
10. Equipment Name: Fine Yarn 503, System Type: Old Equipment, Brand/Manufacturer:/, Model:/, Available Communication Interface: None, Data Collection Method: Wireless, Machine Connected: Yes
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5a/5a29dcbff7138143.jpg)
**7、 Project implementation results**
**Summary of project value in one sentence: This set** **IoT+MES** **Combination Fist Not only did it help customers improve production efficiency In terms of product quality, it has also effectively reduced production costs and resource consumption - digital transformation is not just a cost The concept of buying with money is actually about improving the efficiency of real gold and silver.**