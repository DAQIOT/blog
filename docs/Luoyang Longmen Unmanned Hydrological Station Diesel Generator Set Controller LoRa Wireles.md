<https://zhuanlan.zhihu.com/p/2094114651994956204>
Project location: Longmen Hydrological Station, Luoyang City, Henan Province
Implementing unit:[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)（DAQ-[IOT](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=IOT&zhida_source=entity)）
Communication method:[LoRa](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=LoRa&zhida_source=entity) Wireless transparent transmission (no wiring required)
Upper platform: General Industrial Data Acquisition system [SCADA](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=SCADA&zhida_source=entity)
Collection object: Zhongling CLE8180N2 diesel generator controller+ [ATS](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=ATS&zhida_source=entity) Dual power switch cabinet
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/44/446e8b53c520c00e.jpg)
**1、 Project Background**
[hydrometric station](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=2&q=%E6%B0%B4%E6%96%87%E7%AB%99&zhida_source=entity)It is a key node of the water conservancy monitoring system, which relies on the daily operation of the municipal power supply. However, the municipal power supply at stations in mountainous and reservoir areas is unstable, and the risk of power outages is high,**[Diesel generator set](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=%E6%9F%B4%E6%B2%B9%E5%8F%91%E7%94%B5%E6%9C%BA%E7%BB%84&zhida_source=entity)It is the core guarantee for emergency power supply at the site**。
There are two real pain points on site at Longmen Hydrological Station:
* The control cabinet is located in the distribution room, and the distance between the central control room is relatively far, separated by walls and corridors,**The re laying of RS485 communication cables requires breaking walls, threading pipes, and excavating wiring, which involves a large amount of construction and affects the normal operation of the station**；
* The standby unit has been in a "standby dependent on human observation" state for a long time, and O&M personnel cannot remotely monitor the health status of the unit. Whether the unit can start automatically, whether ATS is successfully switched on and off, and whether water temperature and oil pressure are normal in the event of a power outage all rely on on-site visits to know.
The customer needs a set**No wiring, no downtime, quick installation**The wireless acquisition scheme connects the full operation data of the unit to the upper SCADA system, achieving Remote Monitoring, historical traceability, and abnormal alarm.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/3535bfb78c7418d7.jpg)
**2、 On site equipment and collection plan**
**2.1 On site controlled equipment**
On site is the Zhongling ZHONGLING unit controller+ATS integrated control cabinet, with the main control board model **CLE8180N2**Integrated diesel unit control and dual power automatic switching function, with built-in RS485 communication port, supporting standard **[Modbus-RTU](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=Modbus-RTU&zhida_source=entity)** Protocol Output unit parameters.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/24/24025e2a81dcf9be.jpg)
On site: Front of Zhongling CLE8180N2 unit+ATS integrated control cabinet
**2.2 Wireless Collection Hardware**
Our self-developed supporting equipment **SC-GP-485LORA** Wireless data transmission terminal (data acquisition IoT), directly connected to the RS485 bus of the controller, LoRa wireless transparent transmission to the data center side Gateway,**It can be installed without changing the original unit control logic or stopping the machine**。
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3c/3c1be3ce464fd888.jpg)
Installation inside the cabinet: SC-GP-485LORA wireless data transmission terminal, connected to the nearest 485 bus in parallel
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0c/0c785564288d8493.jpg)
Close up of the CLE8180N2 wiring terminals on the controller motherboard (R/S/T/N mains input, U/V/W power output, B+/B - battery, etc.)
**2.3 Collecting monitoring points**
Through Modbus RTU Protocol, the complete collection of unit status, electrical parameters, and main operating conditions is carried out, with a total of 17 monitoring points:
| Monitoring category | Collect parameters | Purpose |
| --- | --- | --- |
| switch status | Automatic operation status, ATS operation status, mains power status | Determine the current operating conditions of the unit/dual power supply |
| Electrical parameters | Power generation frequency, A/B/C three-phase current, active power, reactive power, power factor, battery voltage | Evaluate load capacity and power supply quality |
| Unit operating conditions | Water temperature, oil pressure, liquid level, and rotational speed | Early warning of water shortage, oil shortage, overheating and other faults |
| Cumulative statistics | Accumulated timing and startup times of oil engine operation | Maintenance cycle management and emergency availability analysis |
**2.4 System Architecture**
| CLE8180N2 unit controller (Modbus RTU) → SC-GP-485LORA wireless terminal → LoRa wireless link → LoRa Gateway on the machine room side → General industrial Data Acquisition SCADA upper platform |
| --- |
The communication link is **Modbus-RTU over LoRa**The physical layer is wireless transparent, while the application layer Protocol remains unchanged, and the upper computer does not need to make special adaptations for the wireless link.
**3、 Technical advantages of the solution**
**3.1 LoRa wireless wiring free, extremely convenient for on-site modification**
This is the core value point of this project. LoRa operates in the Sub GHz frequency band, with strong diffraction ability and good wall penetration effect, making it very suitable for hydrological stations, pump stations, and field base stations**Scattered, obstructed, and inconvenient for wiring**On site. This time, connect the wires from inside the cabinet to Gateway for power on,**Half a day to complete debugging, without touching a single communication cable or stopping the machine throughout the entire process**Compared to the traditional RS485 conduit wiring scheme, the construction period has been compressed from "calculated by day" to "calculated by hour".
**3.2 Industrial grade stability, suitable for unmanned outdoor scenarios**
LoRa adopts spread spectrum modulation, which has much better anti-interference ability than ordinary 433MHz transparent transmission modules; The data transmission terminal is equipped with wide voltage DC power supply and industrial grade temperature width design, suitable for high temperature and humid environments inside the distribution cabinet. At the Longmen Hydrological Station storage area, after several months of continuous operation, the online data rate has remained stable.
**3.3 Full parameter acquisition, O&M changes from "on-site running" to "screen viewing"**
No longer relying on manual cabinet climbing to view panels. The status of the mains power, whether the ATS switch is successful, whether the unit starts automatically, and whether the water temperature and oil pressure are abnormal are all displayed on one screen in the central control room; When there is an abnormality, the system will automatically sound an alarm, and O&M personnel will shift from "passive firefighting" to "active warning".
**3.4 High compatibility, the solution can be copied in batches**
The entire collection scheme is compatible with mainstream generator controllers such as Zhongling, Deepsea, and Kaixun,**Any unit control screen with a standard Modbus RTU port can be connected**LoRa Gateway side standard Modbus TCP/RTU output, can interface with third-party systems such as SCADA, EMS, and water conservancy business platforms without the need for redevelopment.
**4、 SCADA monitoring effect of upper computer**
Our self-developed data access**General Industrial Data Acquisition System**Provide complete functions such as device Real-time monitoring, historical data query, alarm management, statistical analysis, etc
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2a/2aaab24b411723d8.jpg)
[host computer](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=3&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity): Device Monitoring Real-time Panel (generator device 17 monitoring points Real-time values and timestamps)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9e/9e18d684214a57c9.jpg)
Upper computer: Historical data query (retrieve all collection points by time period, support export)
* **Real-time Monitoring**All collection points Real-time are refreshed, and the status variables are displayed as enumerated values (such as automatic running status 2=power on/no delay). The analog variables are marked with the latest update timestamp;
* **Historical Tracing**All data is archived and stored by timestamp, supporting querying, flipping, and exporting at any time period for easy fault tracing and electricity/oil analysis;
* **Alarm Management**Thresholds can be set for key parameters such as water temperature, oil pressure, and battery voltage, with automatic pop ups/sound and light alarms when exceeding the limit;
* **Platform Open**support [MQTT](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)、Modbus TCP、[OPC](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=OPC&zhida_source=entity) UA and other standard uplink Protocol, capable of secondary docking[Water Conservancy Group](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=%E6%B0%B4%E5%88%A9%E9%9B%86%E5%9B%A2&zhida_source=entity)Level platform or EMS [Energy Management System](https://zhida.zhihu.com/search?content_id=285499756&content_type=Article&match_order=1&q=%E8%83%BD%E6%BA%90%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)。
**5、 Project Value and Promotion Scenarios**
After the implementation of this project, the diesel generator set of Longmen Hydrological Station has been realized**Unmanned Remote Monitoring**At critical nodes such as power outage, unit self start, ATS switching, etc., O&M personnel obtained data and alarms in a timely manner, solving the three major pain points of "difficult inspection, blind status, and delayed failure" of backup power supply in field stations, ensuring the reliability of power supply for hydrological monitoring equipment.
This LoRa wireless acquisition solution can be replicated in batches to the following scenarios:
* Monitoring of standby diesel units at water conservancy and hydrological stations, reservoir gate pumping stations;
* Generator/UPS monitoring for communication base stations, border outposts, and mountainous substations;
* Wireless data acquisition of dispersed distribution cabinets, air compressors, and chiller units within the factory park;
* Industrial sites such as oil fields, mines, and agricultural greenhouses where wiring is inconvenient Data Acquisition.
**About Us:**Shanghai DAQ-IoTNetwork Technology Co., Ltd. (DAQ-IoT) specializes in industrial equipment and SCADA monitoring, providing PLC acquisition, generator monitoring, energy consumption monitoring, LoRa/NB IoT wireless data transmission, and integrated upper computer platform (solution).