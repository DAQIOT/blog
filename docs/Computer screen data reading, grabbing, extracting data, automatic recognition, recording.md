<https://zhuanlan.zhihu.com/p/717156826>
## **1** **Equipment installation**
Fix the camera with a bracket similar to this one
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/72/7212ddffb964b1bd.jpg)
## **II** **camera timer**
Four cameras, each taking timed photos of a monitored device's screen at specified time intervals and uploading them to the designated location[ftp](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=ftp&zhida_source=entity)Server.
Transfer images from 4 cameras to 4 directories respectively
Directory structure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e3356ff113ac74ec.jpg)
Keep uploaded images for a specified number of days and delete expired ones
## **2、 Identify images**
Identify the computer screen in the picture and find the icon at the bottom left corner of the window (not the second one from the left), which can be divided into the following situations:
a. Blank
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c95526f089955e3f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4e097b82c73dc7c9.jpg)
b. Yellow exclamation mark
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/300a6bc647e41341.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e9/e96590bc0104ef8d.jpg)
c. Red fork
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/41/417d87386776291a.jpg)
d. Unknown state (other situations not belonging to a, b, c)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4f/4fbc911696de7ba2.jpg)
The algorithm needs to classify each uploaded image into four states: a, b, c, and d, and write a log
## **3、 Alarm**
a. B does not sound an alarm in two states
When switching from other states to c, alarm: disconnected
When switching from other states to d, alarm: abnormal
If no pictures are received for a period of time, such as 5 minutes, an alarm will be triggered: network/power outage
Alarm method: Desktop program pop-up prompt, and send SMS to the designated phone list at the same time
Alarm information needs to be logged for easy traceability
System/Equipment/Instrument Name:[Equipment monitoring and alarm system](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E7%9B%91%E6%8E%A7%E6%8A%A5%E8%AD%A6%E7%B3%BB%E7%BB%9F&zhida_source=entity)
System/equipment/device belongs to: newly purchased and renovated
User Name: Beijing Yongtai Biological Products Co., Ltd
User department: Quality Control Department
Installation location: Laboratory Room 1, Quality Control Zone 1, 1st Floor, Building 9
1. Introduction
1.1. purpose
The purpose of this document is to define the user requirements for the Quality Control Department's equipment monitoring and alarm system, including procurement standards
Standards, testing methods, monitoring rules, user manuals, packaging, transportation, installation and debugging, etc.
1.2. scope
1.3. General description
The equipment monitoring and alarm system required in this document can replace manual monitoring of important equipment, especially
Some don't[data interface](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%8F%A3&zhida_source=entity)Old style equipment. The monitored items include work status (normal/abnormal), as well as
The screen/instrument reading of the device.
The monitoring and alarm system is composed of [WiFi camera](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=WiFi+%E6%91%84%E5%83%8F%E5%A4%B4&zhida_source=entity)Camera bracket[Monitoring server](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=%E7%9B%91%E6%8E%A7%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Image analysis alarm software
Item[4G voice SMS module](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=4G+%E8%AF%AD%E9%9F%B3%E7%9F%AD%E4%BF%A1%E6%A8%A1%E5%9D%97&zhida_source=entity)Waiting for composition.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/af/afd249ed15380199.jpg)
The working mode of the entire system is as follows:
The WiFi camera is fixed in front of the monitored device through a bracket, taking photos of the device screen/instrument, and sending the captured images to the monitoring room server through WiFi wireless network timing (time can be specified).
Installed on the monitoring room server[Image analysis alarm software](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=%E5%9B%BE%E5%83%8F%E5%88%86%E6%9E%90%E6%8A%A5%E8%AD%A6%E8%BD%AF%E4%BB%B6&zhida_source=entity)After receiving the image through the 4G voice message module,
Analyze the alarm software to automatically recognize the content in the image and determine the working condition of the equipment. If there is a problem with the device,
Then send alarm information to designated mobile phones (which can be multiple) through the 4G voice message module.
This system will be integrated into the SCADA (Data Acquisition) system planned by the company and become a part of it.
2. Regulations and guidelines
Comply with relevant regulations and guidelines, including but not limited to:
JB/T20093-2007 Pharmaceutical Machinery Industry Standard;
GB50591-2010 [Code for Construction and Acceptance of Cleanrooms](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=%E6%B4%81%E5%87%80%E5%AE%A4%E6%96%BD%E5%B7%A5%E5%8F%8A%E9%AA%8C%E6%94%B6%E8%A7%84%E8%8C%83&zhida_source=entity)；
GB-52261-2002 Mechanical safety - Electrical equipment of machinery - Part 1: General technical specifications
GB-52261-2002 Mechanical Safety Mechanical Electrical Equipment
4. User requirements
4.1. Regulatory and guideline requirements
**4.2. Functional requirements**
The products supplied must comply with relevant regulations and standards of the People's Republic of China. If there are no domestic standards, advanced current foreign standards shall be referred to.
The camera automatically takes timed photos of the screen/instrument of the monitoring device, and the photo interval can be specified.
The photographed image files are automatically transmitted to the designated server within the company's internal WiFi network using FTP Protocol.
The camera can view the footage of a designated camera on the company intranet Real-time through a mobile app.
The camera can view the footage captured by a designated camera on the company's intranet Real-time through the computer's web page.
The image analysis alarm software automatically checks the received images, identifies their working status and instrument readings based on the image content and the model of the monitoring instrument.
Image analysis alarm software needs to support monitoring Agilent xCELLigence [RTCA](https://zhida.zhihu.com/search?content_id=247498143&content_type=Article&match_order=1&q=RTCA&zhida_source=entity) MP Real-time unlabeled cell analyzer in three states: normal operation, disconnection, and abnormality
The image analysis alarm software needs to have an extension interface, which can be expanded to support more types of devices in the future
8. Image analysis alarm software can generate alarms based on user specified rules and conditions
The image analysis alarm software can notify designated mobile phones of alarm information through a 4G module via telephone
11. The image analysis alarm software retains necessary monitoring images for a period of time according to the user's set deadline, and deletes expired ones
12. The image analysis alarm software needs to monitor the overall system operation and personnel operation status
13. Record the working condition of the camera and the status/instrument readings of the monitoring equipment,
14. Save to a database or file.
15. Required
16. 13. The clocks of the server and camera need to be synchronized regularly through NTP service. necessary
17. 14. The entire system needs to be integrated with the designated SCADA software. necessary
**Hardware Specification**
WiFi camera: lens 4mm, focusing 20cm, clarity 2 million/1080P; for
Electricity 12V 2A; Monitoring angle of 80 °; Monitoring distance 0~10m; supports memory card function,
Weight 0.35Kg; Power interface: DC5.5 \* 2.1mm female socket; Internally positive and externally negative;
Built in WiFi networking; FTP server image transfer; Theme protection level IP65;
Size: 50mm × 50mm × 30mm; working environment temperature -30 ° C~70 ° C, humidity
0-95% (non condensing).
**Requirements for public systems**
The equipment has power-off protection facilities, and power-off cannot damage or lose data
2. Environmental temperature: 5-35 ℃; Environmental humidity: ≤ 75% RH. Required
3. Power supply: AC220/50Hz. necessary
4. Noise: ≤ 40dB required
5. The system does not pollute the laboratory environment. necessary
6. Ensure uninterrupted operation 24/7. necessary
## **software configuration**
## 1.1 **Program Introduction**
double-click
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c7/c7c9dd93dfbcaaab.jpg)
Start the program
The interface is as follows:
You can operate in the order of 1->2->3->4.
## 1.2 **Add data source**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/57/57acd9e1bf0056c4.jpg)
Select and fill in the information in the direction of the arrow, and click the save parameter button after filling it out.
Pay special attention to the checkbox (on/off) in the green box, which controls whether the added data sources are enabled or not. It is recommended to enable them uniformly after adding all data sources.
Data source: There are three ways to obtain data: local, FTP, and HTTP, and parameters need to be filled in according to different methods.
## 1.3 **Fault template configuration**
The configuration interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c3/c32444ce8f18a628.jpg)
Select and fill in according to the direction of the arrow. The downward arrow icon can save the configuration, just like keeping parameters.
Attention
1. Fault template configuration is specific to the selected data source, and different templates can be configured for different data sources
Special attention
1. The fault type name cannot be repeated. For example, if the fault detection template of data source (computer 1) is fault detection 1, then when adding a fault detection template for data source (computer 2), the name cannot be fault detection 1, but can be changed to fault detection 2.