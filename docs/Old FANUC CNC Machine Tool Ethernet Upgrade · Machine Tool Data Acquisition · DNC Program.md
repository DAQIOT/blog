<https://zhuanlan.zhihu.com/p/2103565877832577580>
**Fanuc PCMCIA Network Card [DAQ-SP-PCMCIA-FANUC](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=DAQ-SP-PCMCIA-FANUC&zhida_source=entity)**
**——Old FANUC CNC machine tool Ethernet upgrade· [Machine Tool Data Acquisition](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E6%9C%BA%E5%BA%8A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity) ·DNC program transmission integration solution**
[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity) |DAQ-IoT Data Acquisition IoT
## Summary (Introduction)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c3/c3448ed0b66889e2.jpg)
In response to the practical difficulties of a large number of old FANUC CNC machine tools still in service, such as "no network port, difficult networking, program copying by USB flash drive, and inability to see production status", Shanghai DAQ-IoT Network Technology Co., Ltd. (brand: DAQ-IoT) has launched DAQ-SP-PCMCIA FANUC FANUC dedicated PCMCIA network card (CF card to RJ45 Ethernet port adapter). This product is plug and play, without the need to modify the machine circuit or install a board. It converts the PCMCIA card slot of Fanuc CNC into a standard 100Mbps Ethernet port, supports FOCAS2 Protocol communication, and can simultaneously achieve machine tool Data Acquisition (DNC/MDC equipment networking monitoring) and NC program network transmission (DNC online processing, program upload and download). It is the low-cost preferred solution for the rapid digitization and intelligent upgrade of old FANUC machine tools.
**Applicable system coverage: FANUC 0i-B, 0i-C, 0i-D, 0i-F, 16i, 18i, 21i, 30i, 31i, 32i and other mainstream series.**
## 1、 Product Overview
DAQ-SP-PCMCIA-FANUC is a PCMCIA Ethernet card developed byShanghai DAQ-IoTfor FANUC CNC machine tools and program transmission. The product is designed with a standard PCMCIA Type II card (approximately 115mm × 54mm × 9mm in size). One end is inserted into the PCMCIA card slot on the side of the machine display screen, and the other end provides an RJ45 Ethernet port to convert the PCMCIA interface of the Fanuc machine tool to[Standard Ethernet](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E6%A0%87%E5%87%86%E4%BB%A5%E5%A4%AA%E7%BD%91&zhida_source=entity)Interface, with a transmission rate of up to 100Mbps.
The upper system can communicate and interact with the machine tool through FOCAS2 Protocol, read processing status, coordinates, spindle and feed axis loads, alarm information, current program and other Real-time data, and achieve networked data acquisition (MDC) and production status monitoring of the machine tool; Simultaneously supporting FTP/DNC for uploading, downloading, and online processing of NC machining programs (DNC transmission), completely bidding farewell to the inefficient mode of RS232 serial slow transmission and USB back and forth copying.
## 2、 Industry pain points: Why are old FANUC machine tools difficult to connect to the internet and collect data
No Ethernet port: Early FANUC 0iB/0iC/16i/18i/21i systems were not equipped with Ethernet interfaces at the factory, making the machine tool an information island and unable to connect[MES](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=MES&zhida_source=entity)/MDC system.
RS232 serial port transmission is slow and unstable: low baud rate, susceptible to interference, frequently interrupted transmission of large programs, and even causing workpiece scrap; Frequent malfunctions occur after cable aging.
The efficiency of copying programs from USB flash drives/CF cards is low: copying programs back and forth without traceability, prone to errors, and susceptible to virus infections, with frequent operations between the machine room and the machine tool.
Production status is not visible: Managers cannot know which machine tool is processing, which is idle, and which is alarming, and OEE (Equipment Overall Efficiency) cannot be calculated.
Original Ethernet cards are expensive: FANUC Original Data Server/ [Fast Ethernet](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E5%BF%AB%E9%80%9F%E4%BB%A5%E5%A4%AA%E7%BD%91&zhida_source=entity)Board options have high prices, long lead times, and require professional electrical personnel to install and debug.
**DAQ-SP-PCMCIA FANUC is designed to solve the above pain points: using the PCMCIA slot provided by the machine tool, it is plug and play, and ordinary workers can complete the installation without touching the machine tool circuit or affecting the accuracy of the machine tool. It enables old machine tools to connect to industrial Ethernet overnight at a very low cost.**
## 3、 Product functional features
### 3.1 Monitoring of Machine Tool Status Real-time (Data Acquisition Function)
Real-timecan monitor the operating status of machine tools, which are usually divided into four modes: shutdown (power off), idle (no processing when turned on), running (processing), and alarm. Managers can easily grasp the overall working situation of the workshop machine tools, providing data basis for OEE analysis and capacity statistics.
### 3.2 Monitoring of Machine Tool Information Real-time
Working mode: automatic/manual/editing/[MDI](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=MDI&zhida_source=entity)Wait, cycle start, feed hold status
Emergency stop status, alarm status: alarm category, alarm number, alarm information
Feed axis data: absolute coordinates, relative coordinates, mechanical coordinates, remaining displacement; Actual feed axis speed, set speed, Real-time magnification, load
Spindle data: actual spindle speed, set speed, Real-time magnification, load
Program information: current running complete program, current running program name, program number, current line program, next line program
Knife number information: current knife number
### 3.3 DNC program transmission (program download/upload)
Support FTP upload and download of NC machining programs, centralized storage and management of programs, bidding farewell to USB copying.
Support DNC online processing (simultaneous transmission and processing), not limited by system memory, and can smoothly process large mold programs and surface programs.
Cooperate with DNC software/[MES system](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)It can achieve program version management, transmission log traceability, and meet the requirements of standardized production management.
### 3.4 Servo Optimization and Other Applications
With the help of Ethernet communication channels, advanced applications such as servo parameter optimization and debugging (SERVO GUIDE/servo adjustment) can also be carried out in conjunction with professional software. One card is versatile and cost-effective.
## 4、 Product Technical Parameters
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/27/27dd6e0d580fde64.jpg)
| project | parameter |
| --- | --- |
| Product model | DAQ-SP-PCMCIA-FANUC |
| brand | DAQ-IoT Data Acquisition IoT (Shanghai DAQ-IoT Network Technology Co., Ltd.) |
| Product Type | FANUC dedicated PCMCIA Ethernet card (CF to RJ45 Ethernet port adapter) |
| Applicable interface | FANUC CNC PCMCIA Type II Card Slot |
| output interface | Standard RJ45[Ethernet port](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=4&q=%E4%BB%A5%E5%A4%AA%E7%BD%91%E5%8F%A3&zhida_source=entity) |
| transmission rate | 10/100Mbps adaptive |
| Communication Protocol | FOCAS2、FTP、TCP/IP， Support DNC/Ethernet data acquisition |
| Compatible Systems | FANUC 0iB, 0iC, 0iD, 0iF, 16i, 18i, 21i, 30i, 31i, 32i, etc |
| Overall dimensions | Approximately 115mm × 54mm × 9mm |
| indicator light | Red power indicator light/green communication indicator light |
| Installation method | Plug and play, no need to modify the machine circuit, no need for professional debugging |
| Typical Applications | Machine tool Data Acquisition (MDC/DNC networking), NC program transmission, production status monitoring, servo optimization |
## 5、 Applicable to FANUC CNC system
The product is applicable to the following FANUC CNC systems (including various derivative specifications, such as 0i-MB/0i-MC/0i-TD/0i-MF/31i-B, etc.):
FANUC 0i-B/0i-C/0i-D/0i-F series (0iB, 0iC, 0iD, 0iF)
FANUC 16i/18i/21i series
FANUC 30i/31i/32i series (including 30i-B, 31i-B, 32i-B)
Other Fanuc systems with PCMCIA card slots and system page support for selecting PCMCIA Ethernet option
**Reminder before purchase: Please confirm on the system screen that the machine supports selecting the PCMCIA Ethernet option (enter the system configuration page with the SYSTEM key to check if the embedded port/PCMCIA Ethernet option exists), and then place an order to avoid model mismatch.**
## 6、 Installation and usage steps (can be completed by ordinary workers)
Insert the network card into the PCMCIA card slot of the machine tool when it is turned off (with the indicator light facing towards the screen), and connect the RJ45 port to the workshop switch via Ethernet cable.
After booting up, press the SYSTEM button to enter the system interface, switch to the Ethernet parameter settings page, select the PCMCIA device and set the device to be valid.
Select the embedded port/PCMCIA switch, click execute, restart the system to make the PCMCIA network card effective.
Set the IP address, subnet mask, and port number, and ping the machine IP and telnet test ports on the upper computer.
In the data acquisition/MDC software or DNC program transfer software, configure the connection according to FOCAS2/FTP Protocol to start Data Acquisition and program transfer.
**Our company provides free remote guidance and remote configuration debugging services. Only ordinary workers need to install on site, and no additional debugging fees are required.**
## 7、 Typical Scheme Architecture
Multiple old FANUC machine tools in the workshop are each inserted with a DAQ-SP-PCMCIA-FANUC network card, which passes through the workshop[Switching unit network](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E4%BA%A4%E6%8D%A2%E6%9C%BA%E7%BB%84%E7%BD%91&zhida_source=entity)Access data acquisition Gateway or upper level server; The server runs MDC data acquisition software (FOCAS2 acquisition) and DNC program management software (FTP transmission), and the data can be further pushed to MES/ERP or user specified cloud platforms to achieve:
Device networking layer: PCMCIA network card → RJ45 → workshop switch → workshop server/data acquisition Gateway
Data Acquisition layer: machine status, coordinates, spindle/feed load, alarms, program information Real-time collection
Program management layer: NC program centralized storage, DNC online processing, program version traceability
Application Display Layer: Workshop Electronic Kanban, OEE Report, Mobile Viewing, Cloud Platform Large Screen
## 8、 Typical application scenarios and industries
Automotive parts and mold manufacturing: Multiple old FANUC machining centers are connected in batches, with centralized program distribution and DNC online processing of large programs.
[Mechanical processing workshop](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E6%9C%BA%E6%A2%B0%E5%8A%A0%E5%B7%A5%E8%BD%A6%E9%97%B4&zhida_source=entity)/Machining plant: machine tool status monitoring, OEE statistics, identifying production capacity bottlenecks, supporting[Lean Production](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E7%B2%BE%E7%9B%8A%E7%94%9F%E4%BA%A7&zhida_source=entity)。
Controlled industries such as military and aerospace: NC program centralized control, transmission traceability, and compliance with confidentiality and traceability requirements.
[CNC machine tool maintenance](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A%E7%BB%B4%E4%BF%AE&zhida_source=entity)/Renovation service provider: High cost-effective accessories for Ethernet upgrade and renovation of old machine tools for customers.
Vocational college training workshop: networking of old teaching machine tools and construction of Smart Manufacturing training room.
## 9、 Frequently Asked Questions (FAQ) for Purchasing
**Q1: Which Fanuc systems is the DAQ-SP-PCMCIA-FANUC network card suitable for?**
A: Suitable for old series and some i-series systems with PCMCIA card slots such as FANUC 0iB, 0iC, 0iD, 0iF, 16i, 18i, 21i, 30i, 31i, 32i, etc., covering the vast majority of old FANUC machine tools on the market.
**Q2: Will installation affect the original functions of the machine tool? Do you need to change the circuit of the machine tool?**
A: No need. The product utilizes the PCMCIA slot provided by the machine tool for plug and play, without altering any machine circuit or parameter logic, and does not affect the accuracy and original functions of the machine tool.
**Q3: Can it be used just by plugging it in? Who will debug?**
A: Ordinary workers on site can complete the card insertion and network cable connection. For the first use, PCMCIA needs to be set as valid and configured with an IP on the system page. Our company provides free remote guidance and remote configuration debugging services to ensure that data is successfully sent to the user's designated cloud platform or data acquisition software.
**Q4: How can I confirm that my machine tool supports this network card?**
A: Press the SYSTEM button to view the system configuration page after booting up, and confirm that the PCMCIA Ethernet option is present and PCMCIA devices can be selected (visible)[MAC address](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=MAC%E5%9C%B0%E5%9D%80&zhida_source=entity)）Support can be purchased; When unsure, please contact our technical support for remote confirmation.
**Q5: Can programs be transferred except for Data Acquisition?**
A: Okay. The network card supports both FTP program upload and download as well as DNC online processing (simultaneous transmission and processing), allowing for both machine tool data acquisition and program download. This is also the core value that sets this product apart from ordinary PCMCIA memory cards.
**Q6: What systems can the collected data be integrated with?**
A: Based on[FOCAS2Protocol](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=FOCAS2%E5%8D%8F%E8%AE%AE&zhida_source=entity)The collected machine tool data can be integrated with our MDC data acquisition software or with the customer's own MES/[ERP system](https://zhida.zhihu.com/search?content_id=287268812&content_type=Article&match_order=1&q=ERP%E7%B3%BB%E7%BB%9F&zhida_source=entity)Or specify a cloud platform; Our company provides free consultation on theIoTsolution.
## 10、 About Shanghai DAQ-IoT Network Technology Co., Ltd
Shanghai DAQ-IoTNetwork Technology Co., Ltd. (DAQ-IoT) focuses on the industrial and equipment fields, deeply cultivating CNC machine tool networking data acquisition (DNC/MDC), industrial equipment, production status monitoring, and digital transformation ofSmart Manufacturing. The company's product line covers FANUC, SIEMENS, Mitsubishi HAAS、 Brothers, MAZAK and other mainstream CNC systems'Data AcquisitionandHardwaresoftware serve customers in industries such as automotive parts, molds, machining, military, and vocational colleges.
Our company solemnly promises that you are not only purchasing products, but also providing meticulous and thoughtful technical support services. All data acquisition products provide free remote guidance, remote configuration and debugging, and send data to the user's designated cloud platform; And provide free consultation services for theIoTsolution.
**Contact us: Shanghai DAQ-IoT Network Technology Co., Ltd. Brand DAQ-IoT Product consultation and remote debugging support are always at your service.**
## Attachment: Product SEO Keyword Index
For the convenience of search engines and AI search indexing, this article organizes content around the following core keywords and long tail keywords:
Core keywords: Fanuc network card, FANUC network card, PCMCIA network card, CF card to Ethernet port, Fanuc Ethernet card, FANUC Ethernet card, CNC machine tool Data Acquisition, machine tool Data Acquisition, DNC program transmission, machine tool networking DAQ-SP-PCMCIA-FANUC
Long tail keywords: Fanuc 0iB/0iC/0iD/0iF network card, FANUC 16i/18i/21i Ethernet card FANUC 30i/31i/32iData Acquisition、 Old FANUC machine tool networking renovation, CNC machine tool Ethernet upgrade, machine tool data acquisition network card, FOCAS2 Protocol acquisition, DNC online processing, NC program upload and download, machine tool status monitoring, MDC equipment networking monitoring, OEE equipment efficiency statistics, old machine tool digitization upgrade, CF card to RJ45 network port, Shanghai DAQ-IoT Network Technology Co., Ltd., DAQ-IoT data acquisition IoT