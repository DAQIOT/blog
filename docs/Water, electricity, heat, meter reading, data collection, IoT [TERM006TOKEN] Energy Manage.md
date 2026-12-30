<https://zhuanlan.zhihu.com/p/2020570149246223695>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition field, daq iot, the editor of Shanghai DAQ-IoT website, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq - iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
Data collection IoT[DAQ-IoT Energy Management EMS System](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=DAQ-IOT%E8%83%BD%E6%BA%90%E7%AE%A1%E7%90%86EMS%E7%B3%BB%E7%BB%9F&zhida_source=entity)Remote Monitoring scheme
1. System Overview  
   The energy management EMS system includes: circulating water system, compressed air system, air conditioning, lighting, etc. The projects currently being implemented by the organization are[circulating water system](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=2&q=%E5%BE%AA%E7%8E%AF%E6%B0%B4%E7%B3%BB%E7%BB%9F&zhida_source=entity)The webpage.  
   circulating water[Remote Monitoring system](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity)The branch includes three stations: 104 factory building, 103 factory building, and Zone 1 circulating water. There is a PLC on site to achieve information collection and automatic and manual control. The website server communicates with each PLC through multiple Ethernet networks to achieve Data Acquisition status and send user control commands.
2. General Requirements  
   1. The website must be based on[http://ASP.NET](https://link.zhihu.com/?target=http%3A//ASP.NET)Platform development, using C language for backend, no requirements for frontend development tools.
2. Require code to be standardized and tidy, with certain comments, and provided upon delivery[source code](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=%E6%BA%90%E4%BB%A3%E7%A0%81&zhida_source=entity)。
3. Ensure smooth system operation and reasonable server CPU utilization.
4. Allow concurrent access by multiple users.
3、 Communication
1. Based on the relationship between the server and each PLC[Modbus TPC](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=Modbus+TPC&zhida_source=entity)Communicate.
2. The communication content of each site is different, and it is divided into two parts: reading and writing. The specific content will be provided after the site renovation is completed
3. The scheduled scanning cycle is 1 second, and the server uses multi-threaded synchronization to scan each site.
4. The control command is triggered and sent.
5. Check the status of network communication and issue an alarm in case of network communication failure.
4、 Front end webpage
1. Set user permissions for website login, divided into two types of user permissions: a. Administrator - has the highest operational authority; b. Browser - only has page browsing permission, no control operation permission, and all control input controls are disabled.
2. The front-end interface requires a clear framework, simple and beautiful graphics, and the specific design process must be communicated with the client.
3. The front-end interface is designed in the form of a total score. The overall page displays the system's overall indicators and key parameter information; Display the trend of parameter changes in pagination, detailed video surveillance page (large image), display abnormal data in reverse color, sound and light alarm (with alarm output interface), alarm mute, and alarm reset. The voice playback and alarm confirmation of different user terminals do not affect each other.
4. Each site is equipped with cameras on site, and the three-layer interface should be able to preview multiple images, while the fourth layer interface should display panoramic views.
5. The system monitoring interface has an overview diagram of the circulating water system structure, which graphically displays the water flow and pump working status.
6. The third layer control interface has control command settings for starting, stopping, resetting (or other control requirements) for each pump and fan.
7. Circulating water working mode - three modes: remote manual, automatic, and local manual.
8. The three-layer interface allows for frequent viewing of current alarms, with no less than 5 alarms. And all alarm information can be queried in the fourth layer interface.
9. The equipment operation data should display real-time data on the three-layer interface, and the trend chart of each data should be displayed on the fourth layer interface. The working status and data should be collected every minute. Including daily (24-hour) trend charts, monthly trend charts, and data trend charts that can be traced back to the past year, displayed in monthly trend charts
10. The power consumption is the most special data, which displays the total power consumption in the data box of the third layer interface, and the daily and monthly power consumption in the fourth layer interface. And it can export the database for viewing as shown in the following figure
5、 Backend services
1. Use[SQL Serve](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=SQL+Serve&zhida_source=entity)As a database, it is necessary to design a reasonable data structure and use clear text to record data (without encryption).
2. Regularly (every minute) record running data to the database, and users can remotely view historical data (with a traceable period of no less than 1 year).
3. Count the cumulative running time of each device, record it in the database, and make it available for query in the front-end. The cumulative time has a reset function.
4. Provide the function of querying the changing trends of various data within a specified time interval and displaying data values in the form of a form.
5. The backend service program sends the total electricity consumption to the designated remote database once a day at a fixed time.
6、 Debugging and Deployment
Party B shall send designated personnel to my site for on-site debugging and verification work, and complete website deployment.
2. The circulating water system shall be renovated once per site. If a site renovation is not completed, Party B shall add the Remote Monitoring page and corresponding functions of the site within one month, complete debugging and verification, and redeploy the website.
3. The energy management EMS system is an overall planned system that targets all energy related facilities and equipment in the area, including electricity, water, air, air conditioning, etc.[Web architecture](https://zhida.zhihu.com/search?content_id=272066482&content_type=Article&match_order=1&q=%E7%BD%91%E9%A1%B5%E6%9E%B6%E6%9E%84&zhida_source=entity)Should meet the interface and conditions for adding control web pages and new features at any time.
7、 Service
Both Party A and Party B shall plan and design the content within the scope specified in the contract. After passing the acceptance inspection and confirming that the software has the conditions for use, Party B shall provide technical support for the deliverables for no less than 6 months. To improve the normal functions and conditions of the system.
Attachment:
Monitoring interface framework (layer diagram)
Data query and monitoring screen
Overview map
Monitoring main page
Login interface
First floor, second floor, third floor, fourth floor
**First Floor Overview**
**Second floor map view**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c2/c2dd6c744055d8e1.jpg)
The alarm box on the top has been removed, and the system entrances on the right are: 103 circulating water, 104 circulating water, Zone 1 circulating water, Zone 2 air system, Zone 1 air system, Zone 2 air conditioning system, Zone 2 lighting system, Zone 2 power system, and Zone 1 power system. The remaining selection boxes are reserved for backup.
**Three layer map view**
Alarm silence, alarm reset
Alarm prompt box
Water pressure, water temperature, flow rate, and total power data display Real-time
Real time data display
Video Surveillance Preview 3
Video Surveillance Preview 2
Video Surveillance Preview 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/43/43656631893d974a.jpg)
The first phase of data includes water supply pressure, water supply temperature, flow rate, total power, water tank level, operating room temperature and voltage, current, grid frequency, and total electricity consumption.
The second phase data includes (pump room) water supply pressure, water supply temperature, flow rate, total power, water tank level, operating room temperature, voltage, pump 1 current, pump 2 current, pump 3 current, pump 4 current, pump room electricity, (cooling tower) water level, water temperature, voltage, current, and cooling tower electricity.
Note: The first four items are highlighted as key observation data in the upper left corner, while the rest are placed in the Real-time data display box.
The fourth layer is data query