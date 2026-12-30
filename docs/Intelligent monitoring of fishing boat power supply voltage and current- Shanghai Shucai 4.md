<https://zhuanlan.zhihu.com/p/2040752016939607191>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
1、 Industry pain points: Three major bottleneck problems in fishing boat power monitoring
In fishery production, the ship's power supply system is the "heart" of the entire ship, and the operating status of generators, battery packs, and distribution boards directly affects navigation safety and operational efficiency. However, traditional fishing boat power monitoring has long faced three major pain points that are difficult to solve:
1. The efficiency of manual inspection is low, and the detection of faults lags behind
The traditional method of relying on crew members to schedule meter readings not only consumes a large amount of manpower, but also poses risks of missed or false detections. Overloading of generators, short circuits in power lines, and battery depletion are often discovered only after causing serious consequences, leading to equipment damage, operational interruptions, and even maritime safety accidents.
2. There is no 4G signal at sea, and data cannot be transmitted through Real-time
When fishing boats go out to sea for operations, they stay away from land base stations and the 4G/5G signals are completely interrupted. Traditional monitoring devices directly connected to the cloud are completely ineffective in this environment, unable to record power operation data during navigation, and unable to trace the cause of the failure after returning to port.
3. The harsh marine environment makes it difficult for ordinary equipment to adapt
The marine environment is characterized by high salt spray, strong vibration, wide temperature variation, and large voltage fluctuations. Ordinary industrial Sensor is easily damaged in this environment, with a short service life and high maintenance costs.
In response to the pain points in the above industries,[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)Based on years of industrial experience,IoThas launched a 4G wireless voltage and current intelligent monitoring system specifically designed for fishing boat scenarios. The innovative architecture of "edge local storage+automatic transmission back to port" perfectly solves the problem of no signal environment at sea[Power data](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E6%95%B0%E6%8D%AE&zhida_source=entity)Collection difficulties.
2、 solution: Intelligent monitoring system for "storage at sea and transmission back to port"
This scheme is based on the DAQ-GP-EM4G multi loop AC wireless voltage and current Sensor and DAQ-LP-CT4G low-power 4G wireless current Sensor independently developed by Shanghai Shucai, and constructs a complete "perception transmission storage display" integrated monitoring system.
Core working principle
plaintext
Offshore operation phase (without 4G signal):
Sensor Real-time collects voltage, current, power and other data → local large capacity Flash storage → Edge Computing abnormal warning
Return phase (restoration of 4G signal):
Sensor Automatically detect network recovery → Supplement all cached data in chronological order → [Cloud platform](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E4%BA%91%E7%AB%AF%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrated display
System architecture
Perception layer: deployed at key locations such as the main distribution board of the fishing boat, the output end of the generator, and the battery pack [4G wireless voltage and current Sensor](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=4G+%E6%97%A0%E7%BA%BF%E7%94%B5%E5%8E%8B%E7%94%B5%E6%B5%81%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Adopting a non-invasive open type transformer design, it can be quickly installed without power outage.
Edge layer: Sensor is equipped with a high-performance ARM processor and large capacity local storage, supporting local caching of data when the network is disconnected, and can store historical data for up to 1 year.
Transport layer: using industrial grade 4G Cat.1 communication modules, supporting full network connectivity of the three major operators, automatically resuming transmission after network recovery, ensuring zero data loss.
Platform layer: Shanghai DAQ-IoT is a cloud platform that provides functions such as data storage, analysis, alarm, and reporting. It supports access to PC web pages and mobile mini programs.
Application layer: Shipowners and management personnel can view the power operation status of fishing boats and receive abnormal alarm information anytime and anywhere through mobile mini programs or computer browsers.
3、 Core product: Shanghai Shucai Industrial 4G Wireless Power Monitoring Series
1. DAQ-GP-EM4G multi loop AC wireless voltage and current Sensor
Specially designed for monitoring the main distribution board of fishing boats, it can simultaneously monitor three-phase voltage, three-phase current, active power, reactive power[apparent power](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity)Eight electrical parameters, including power factor, frequency, and active energy.
Core features:
Voltage measurement range: 110~250VAC, accuracy ± 0.1%
Current measurement range: 0~120A (customizable 0~600A), accuracy ± 0.5%
Built in 8GB large capacity Flash, supports local storage of data for over 1 year when disconnected from the internet
Industrial grade wide temperature design: -40 ℃~+85 ℃, suitable for extreme sea temperatures
[IP65 protection level](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=IP65+%E9%98%B2%E6%8A%A4%E7%AD%89%E7%BA%A7&zhida_source=entity), anti salt spray, waterproof, dustproof
Support live and non-destructive installation,[Open type transformer](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E5%BC%80%E5%8F%A3%E5%BC%8F%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity)No need to power off
Built in watchdog, device automatically restarts in case of abnormal conditions, stable operation for 7 × 24 hours
2. DAQ-LP-CT4G low-power 4G wireless current Sensor
Specially designed for monitoring battery packs and branch lines, using[Ultra low power consumption technology](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E8%B6%85%E4%BD%8E%E5%8A%9F%E8%80%97%E6%8A%80%E6%9C%AF&zhida_source=entity)It can be powered by the tested circuit itself or by a built-in lithium battery, without the need for additional wiring.
Core features:
Current measurement range: 0~100A, accuracy 0.01A
Built in large capacity lithium battery, with a range of 1-3 years according to the collection frequency
Support timed collection and abnormal triggering collection to maximize power savings
Also supports offline local storage and automatic transfer upon returning to port
Compact size, flexible installation, suitable for deployment in small spaces
4、 Key technological advantage: solving the special needs of fishing boat scenarios
1. Industry leading "network interruption and continuation" technology
Shanghai Data Collection 4G [Wireless Sensor](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E6%97%A0%E7%BA%BF%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Adopting an original approach[Edge caching+cloud based continuation technology](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E8%BE%B9%E7%BC%98%E7%BC%93%E5%AD%98+%2B+%E4%BA%91%E7%AB%AF%E7%BB%AD%E4%BC%A0%E6%8A%80%E6%9C%AF&zhida_source=entity)Completely solved the problem ofData Acquisitionin the absence of signal environment at sea:
When the network is interrupted, Sensor automatically switches to local storage mode, and all collected data is saved with accurate timestamps
After network recovery, Sensor automatically detects and retransmits all cached data in chronological order, without duplication or omission
Support breakpoint retransmission, even if the network is interrupted again during the retransmission process, the next time it is restored, the transmission will resume from the breakpoint
Local storage adopts a circular overwrite mechanism to ensure that the latest data is never lost
2. Industrial grade reliability design
For the harsh marine environment, the product has undergone comprehensive reliability optimization:
Adopting imported high-precision Hall elements, with strong anti-interference ability and stable measurement accuracy
Fully sealed waterproof design, IP65 protection level, can be directly installed in the cabin
Wide voltage input: DC 9~36V, suitable for the characteristics of large voltage fluctuations in ships
Anti vibration design, according to GB/T 2423.10 vibration test standard
Anti salt spray corrosion treatment, the circuit board adopts three anti paint spraying
3. Non invasive quick installation
All Sensor adopt an open type switching transformer design:
No need to disconnect the tested line, no need for power outage, and the installation process does not affect the normal operation of the fishing boat
Ordinary workers can complete the installation without the need for professional electricians
Short installation time, single unit Sensor installation only takes 5 minutes
Can be disassembled and replaced at any time, easy to maintain
4. Convenient access through multiple terminals
Mobile Mini Program: No need to download the app, scan the code on WeChat to view Real-time data and historical curves
PC web page: richer functions, supporting data export, report generationDevice Management
WeChat alarm: Immediately push WeChat messages for abnormal situations such as voltage exceeding limit, current overload, and equipment offline
Multi user management: supports permission allocation for different roles such as ship owner, captain, and maintenance personnel
5、 Feature highlight: Comprehensive guarantee of fishing boat power safety
1. Real-time Monitoring and Historical Tracing
Real-time Display parameters such as voltage, current, and power for each circuit
Support historical data query, and view trend curves by day, week, and month
Data is permanently stored in the cloud, with the ability to trace the operational status at any point in time
Support data export to Excel format for easy analysis and archiving
2. Intelligent abnormal alarm
Customizable alarm thresholds for voltage upper and lower limits, current upper and lower limits, power factor, etc
Alarm methods: WeChat push, SMS, email, platform pop-up window
Automatic saving of alarm records for easy fault analysis and handling
Support graded alarms, sending alarms of different severity levels to different personnel
3. Remote management of equipment
Remote configuration of Sensor parameters, such as collection frequency, upload cycle, alarm threshold, etc
Remote monitoring of device operating status, including signal strength, battery level, storage capacity, etc
support [FOTA](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=FOTA&zhida_source=entity) Remote FOTA, device functions can be updated without on-site operation
Equipment offline automatic reminder, timely detection of equipment faults
4. Unified management of multiple ships
Support one account to manage multiple fishing boats and view the power status of all vessels on one platform
[electronic map](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E7%94%B5%E5%AD%90%E5%9C%B0%E5%9B%BE&zhida_source=entity)Display all vessel locations and operational status
Ship grouping management facilitates the classification and management of different fleets
Statistical analysis function, comparing the electricity consumption of different ships, optimizing energy management
6、 Application value: To safeguard fishery production
1. Improve navigation safety
Monitor through Real-time[Operation status of power system](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E7%B3%BB%E7%BB%9F%E8%BF%90%E8%A1%8C%E7%8A%B6%E6%80%81&zhida_source=entity)Timely detect potential faults such as generator overload, line short circuit, and battery depletion, provide early warning, avoid maritime accidents caused by power failures, and ensure the safety of crew members' lives and property.
2. Reduce the cost ofO&M
Reduce manual inspection workload and lower labor costs
Early detection of equipment malfunctions to prevent small problems from escalating into major ones and reduce maintenance costs
Extend the service life of equipment, reduce equipment losses through reasonable electricity management
Reduce job interruption losses caused by equipment failures
3. Improve management efficiency
Shipowners can monitor the power operation status of all fishing vessels at any time without boarding the ship
Historical data can be used to analyze equipment operation patterns and develop scientific maintenance plans
Unified management of multiple ships to improve fleet management efficiency
Data management provides scientific basis for decision-making
4. Meet industry regulatory requirements
With the continuous strengthening of fishery safety production supervision,[Ship power system](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E8%88%B9%E8%88%B6%E7%94%B5%E5%8A%9B%E7%B3%BB%E7%BB%9F&zhida_source=entity)Monitoring will become an essential requirement. This plan can help ship owners meet regulatory requirements in advance and avoid penalties for non-compliance with regulations.
7、 Typical application cases
A coastal fishing company owns 20 fishing vessels and has been using manual inspection to monitor the power system, which has resulted in problems such as delayed fault detection and inability to trace data. In March 2025, the company adopted Shanghai Shucai 4G wireless voltage and current monitoring solution, and installed 3 DAQ-GP-EM4G Sensor and 2 DAQ-LP-CT4G Sensor for each fishing boat, respectively monitoring the main generator, emergency generator, main distribution board, and two sets of storage battery groups.
Application effect:
The fault detection time has been shortened from an average of 24 hours to less than 1 minute
The number of work interruptions caused by power failures has decreased by 85%
Equipment maintenance costs have been reduced by 60%
The workload of manual inspection has been reduced by 90%
All historical data is traceable, providing a scientific basis for fault analysis and equipment maintenance
8、 Service guarantee: ensuring you have no worries
Shanghai DAQ-IoT Network Technology Co., Ltd. adheres to the concept of "you not only purchase products, but also provide meticulous and thoughtful technical support services", providing customers with comprehensive service guarantee:
Free solution design: Provide personalized solution design based on specific customer needs
Free remote guidance: providing remote installation guidance and debugging services to ensure the normal operation of equipment
Free cloud platform usage: All devices are free to access the Shanghai DAQ-IoT cloud platform
24/7 technical support: Our professional technical team is always ready to solve your problems
One year free warranty: All products come with a one-year free warranty and lifetime maintenance
Customized development services: Special features and integration with third-party platforms can be customized according to customer needs
9、 Conclusion
Shanghai Shucai 4G wireless voltage and current intelligent monitoring solution, with its core technology advantage of "no loss of data when the network is disconnected" and industrial grade reliability design, perfectly solves the problem of power Data Acquisition in the absence of 4G signal environment for fishing boat operations at sea. This scheme is not only suitable for monitoring the power supply of fishing boats, but can also be widely applied to other maritime scenarios such as ocean going transport vessels, inland waterway vessels, and offshore platforms.
Shanghai DAQ-IoTNetwork Technology Co., Ltd. will continue to focus on the research and innovation of industrialIoTandData Acquisitiontechnologies, providing stable, reliable, and easy-to-useIoTandsolutionfor more industries, and helping enterprises achieve digital transformation.
Keywords: fishing boat power monitoring, 4G wireless current Sensor, voltage and current acquisition, network interruption and transmission, local storage, offshore power monitoring, ship power monitoring, open type transformer, non-invasive measurement[Industrial grade 4G Sensor](https://zhida.zhihu.com/search?content_id=275277398&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E7%BA%A7+4G+%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Mini program viewing, cloud platform, fishery safety production, ship power monitoring, DAQ-GP-EM4G, Shanghai DAQ-IoT network