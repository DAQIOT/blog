<https://zhuanlan.zhihu.com/p/2077799250335895735>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data acquisition solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
Plan preparation: Shanghai DAQ-IoT Network Technology Co., Ltd
## catalogue
Project Overview
Identification and analysis of target instruments
3 Overall System Architecture
4 Hardware Selection and Explosion proof Requirements
5 Explosion proof Circuit Laying Plan
6. On site power supply scheme
7 Local identification software deployment
8 Installation Implementation Steps
9. Suggestions for identifying parameter configuration
10 Safety and Explosion Prevention Management
11 Risk Analysis and Response Measures
12 Equipment List and Budget Reference
13 Summary
---
## Project Overview
This plan is aimed at flammable and explosive scenarios such as oil and gas chemical industry, targeting on-site pointer thermometers (model example: WSS-485, range -30~100 ℃) and[Magnetic flap level gauge](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E7%A3%81%E7%BF%BB%E6%9D%BF%E6%B6%B2%E4%BD%8D%E8%AE%A1&zhida_source=entity)Two types of on-site instruments, using[Explosion proof version timed camera](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E7%89%88%E5%AE%9A%E6%97%B6%E6%8B%8D%E7%85%A7%E7%9B%B8%E6%9C%BA&zhida_source=entity)+Local[Image recognition software](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E5%9B%BE%E5%83%8F%E8%AF%86%E5%88%AB%E8%BD%AF%E4%BB%B6&zhida_source=entity)To achieve non-contact automatic reading collection. The plan focuses on solving key implementation issues such as camera power supply, signal transmission line laying, on-site power supply, and image recognition algorithm adaptation, while meeting explosion-proof safety requirements.
### 1.1 Project Background
There are a large number of on-site indicator instruments in the oil and gas chemical plant area, and traditional manual inspection readings have the following pain points: long inspection cycle, inability to enter data into DCS Real-time/[SCADA](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=SCADA&zhida_source=entity)/MES system and manual transcription are prone to errors, and personnel in high-risk areas are at high risk of exposure. By deploying the visual recognition specialized software system developed byShanghai DAQ-IoTin the explosion-proof area, local instrument readings can be automatically converted into digital signals and connected to existing production information systems to achieve automatic data collection andRemote Monitoring.
### 1.2 Design Basis
《[Design Specification for Electric Power Equipment in Explosive Hazardous Environments](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E7%88%86%E7%82%B8%E5%8D%B1%E9%99%A9%E7%8E%AF%E5%A2%83%E7%94%B5%E5%8A%9B%E8%A3%85%E7%BD%AE%E8%AE%BE%E8%AE%A1%E8%A7%84%E8%8C%83&zhida_source=entity)》GB 50058
Explosive Atmosphere Part 1: General Requirements for Equipment GB 3836.1
《[Fire Prevention Standards for Petrochemical Enterprise Design](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E7%9F%B3%E6%B2%B9%E5%8C%96%E5%B7%A5%E4%BC%81%E4%B8%9A%E8%AE%BE%E8%AE%A1%E9%98%B2%E7%81%AB%E6%A0%87%E5%87%86&zhida_source=entity)》GB 50160
Design Specification for Instrument Piping and Wiring HG/T 20512
Design Specification for Instrument Installation in Petrochemical Industry SH/T 3104
Design Specification for Instrument System Grounding HG/T 20513
### 1.3 Core components of the plan
Front end acquisition: Explosion proof 4G/WiFi wireless timed camera, equipped with explosion-proof lens, fill light, and installation bracket
Network transmission: Industrial explosion-proof router/switch, supporting wired or 4G wireless backhaul
Identification software:[Data acquisition IoT instrument recognition software](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E4%BB%AA%E8%A1%A8%E8%AF%86%E5%88%AB%E8%BD%AF%E4%BB%B6&zhida_source=entity)（On-Premise）， Support identification of pointer instruments and level gauges
Power supply system: on-site 220V power supply, converted to DC 12V for camera power supply through explosion-proof distribution box
Data application: Recognition results are integrated with DCS, SCADA, or MES through Modbus/database
## Identification and analysis of target instruments
### 2.1 Pointer thermometer
The on-site pointer thermometer to be identified is[Bimetallic thermometer](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E5%8F%8C%E9%87%91%E5%B1%9E%E6%B8%A9%E5%BA%A6%E8%AE%A1&zhida_source=entity)(Model example WSS-485), the main features are as follows:
The dial is circular, with a range of -30 ℃~100 ℃, a scale division value of 2 ℃ or 5 ℃, and an accuracy level of 1.5
The black pointer rotates from the center of the dial to indicate the current temperature, and some dials have red/green warning bands
The dial surface is made of glass or resin material, which may cause interference factors such as reflection, stains, and moisture
The installation methods are mostly radial or axial, with the body connected to pipelines or equipment, and the camera needs to be photographed from the front facing downwards
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3d/3dcfaa775dec42cd.jpg)
Identification method: Noise reduction, edge detection, and transformation detection are used to detect the pointer and scale line. The angle between the line connecting the center of the dial to the center of the pointer rotation and the 0 scale line is calculated and converted into a temperature reading. The software supports automatic correction and sub area recognition of tilted dials, which can effectively overcome installation angle deviations.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/68/686a9aa49855f2a7.jpg)
Figure 2-1 Examples of Instrument Types Supported by the Digital IoT Instrument Recognition Software (Digital Water Meter/Multi pointer Meter/Mechanical Meter/LCD Meter, etc.)
### 2.2 Magnetic flap level gauge
The magnetic flap level gauge is a vertically installed slender tubular instrument, with the main features as follows:
The main body is a stainless steel riser, with an internal magnetic float that rises and falls with the liquid level, and an external flip plate that displays the red white/yellow white boundary
The range is usually 0 to several meters, and the scale is attached to the surface of the riser. The reading needs to identify the position of the liquid level interface
Mostly installed at high altitudes outdoors, with backgrounds of sky, steel structures, and pipelines, and large variations in lighting
The installation distance of the camera is relatively far, and a suitable focal length lens needs to be selected to ensure that the overall range enters the field of view
![图片](https://picx.zhimg.com/v2-5a672f5951de9164d779b2c1be9a1a06_1440w.jpg)
Identification method: Use color/edge features to detect the red and white (or yellow and white) boundary lines of the flipping board, calibrate them with a ruler scale, and locate the liquid level height through transformation or Deep Learning object detection. For long range liquid level gauges, multiple cameras can be used for segmented coverage or a wide-angle lens can be used for overall shooting.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/70079b17d7bd8a81.jpg)
Figure 2-2 Example of Recognition Results of Digital IoT Image Recognition Software (Pointer/Number Reading and Analysis Results)
## 3 Overall System Architecture
This scheme adopts the four layer architecture of "Front end Explosion proof Camera → Network Transmission → Local FTP/Recognition Server → Database/Business System" launched byShanghai DAQ-IoTTechnology. In the explosion-proof zone of oil and gas chemical industry, the data acquisition IoT instrument recognition camera uploads timed captured photos to the local FTP server through wired or 4G wireless network. The instrument recognition software Real-time reads the pictures for recognition and writes the recognition results into the local FTP server[MySQL database](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=MySQL%E6%95%B0%E6%8D%AE%E5%BA%93&zhida_source=entity)or through[ModbusProtocol](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=Modbus%E5%8D%8F%E8%AE%AE&zhida_source=entity)Publish to the upper system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7c/7c1428fda4ad1638.jpg)
Figure 3-1 Overall architecture of explosion-proof instrument visual recognition system (deployment of isolation between explosion hazard zone and safety zone)
### 3.1 Network Architecture
Internal network mode: Explosion proof camera is connected to the on-site explosion-proof AP or switch through WiFi/Ethernet cable, and photos are uploaded to the local FTP server
4G mode: In areas where network cables cannot be laid or WiFi coverage is insufficient, the camera connects to the enterprise private network or public network through 4G wireless network
Mixed mode: Some locations use wired connections, while some remote/elevated locations use 4G, which is uniformly aggregated to the local recognition server
The following are several typical access architectures provided by the original factory:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/eed92281656d3b02.jpg)
Figure 3-2 Architecture of Intranet Identification Scheme (WiFi/Ethernet+POE, FTP Upload)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2d/2d1033393cc99ad0.jpg)
Figure 3-3 4G Wireless Access Architecture (4G Wireless Routing Feedback)
### 3.2 Data Flow Direction
The camera automatically captures instrument photos according to the set cycle (such as 5 minutes/15 minutes/30 minutes)
Upload photos via FTP to the designated directory on the local recognition server
The instrument recognition software automatically reads images and performs recognition
Write the recognition results to the MySQL database and publish them externally through Modbus Server/Client
DCS/SCADA/MES obtains Real-time data through database or Modbus interface
## 4 Hardware Selection and Explosion proof Requirements
### 4.1 Explosion proof timed camera for photography
Choose the explosion-proof version of the timing camera based on 4G/WiFi wireless timing camera, which must meet the explosion-proof level requirements for oil and gas chemical industry sites. The camera body should adopt a stainless steel explosion-proof shell, with explosion-proof wiring cavity and[explosion-proof cable gland](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%A0%BC%E5%85%B0%E5%A4%B4&zhida_source=entity)Suitable for explosive gas environments.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df7d2081e65fd3b9.jpg)
Figure 4-1 Appearance of timed camera (4G/WiFi with matching antenna, explosion-proof version with explosion-proof shell)
| parameter item | Specification requirements |
| --- | --- |
| Explosion-proof rating | Ex db IIC T6 Gb, Ex tb IIIC T80°C Db |
| power supply method | DC 12V (positive inside and negative outside, interface DC5.5 × 2.1mm) or POE power supply |
| communication method | WiFi/4G/Ethernet |
| pixel | 2 million to 8 million options, recommended 5 million |
| shot | 2.8mm/4mm/6mm optional, configured as needed |
| fill light | Built in infrared/white LED fill light, supports night photography |
| storage | Support SD card local storage and FTP server upload |
| Degree of protection | IP65 or above, rain and dust resistant |
| working temperature | -30℃~70℃ |
| Installation method | Bracket fixation or clamp fixation |
### 4.2 Lens selection suggestions
According to the installation distance and instrument size of theIoTdaq IOT camera, select the lens based on the following table:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/27/270e8c68cac8a8c7.jpg)
Figure 4-2 Comparison of lens focal length and monitoring angle/distance
| Lens specifications | Monitoring angle | Monitoring distance | Applicable scenarios |
| --- | --- | --- | --- |
| 2.8mm | 90° | 0~5m | Take close-up shots of small watch faces |
| 4mm | 80° | 0~10m | Pointer thermometer, proximity level gauge |
| 6mm | 70° | 6~20m | Overall shooting of remote magnetic flap level gauge |
### 4.3 Other supporting equipment
Explosion proof installation bracket: made of 304 stainless steel material, adjustable pitch angle and horizontal angle, suitable for different installation positions
Explosion proof distribution box: Built in AC220V/DC12V power module, circuit breaker, surge protector, wiring terminal
[Explosion proof flexible connecting pipe](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%8C%A0%E6%80%A7%E8%BF%9E%E6%8E%A5%E7%AE%A1&zhida_source=entity)Used for cables entering explosion-proof equipment from cable trays/buried pipes to avoid hard pull damage
Explosion proof gland: Cooperate with the explosion-proof shell to ensure explosion-proof joint surface and sealing
Industrial switch/[4G router](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=4G%E8%B7%AF%E7%94%B1%E5%99%A8&zhida_source=entity)According to the on-site network conditions, the selection should meet the requirements for installation in explosion-proof areas
Identify server: industrial computer or server, running Windows system, installing VS2015 running environment
## 5 Explosion proof Circuit Laying Plan
The laying of lines in the explosion-proof area of oil and gas chemical industry must meet the requirements of explosion prevention, fire prevention, corrosion prevention, and mechanical damage prevention. This plan involves two types of cables: power lines and signal transmission lines, which require separate planning of installation paths and protective measures.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f8007c79152f89ef.jpg)
Figure 5-1 Schematic diagram of explosion-proof line laying and on-site power supply (power line passing through galvanized steel pipe, signal line passing through pipe, equipment reliable grounding)
### 5.1 Power line
Power type: AC 220V (taken from on-site explosion-proof distribution box or nearby maintenance power supply) →[Explosion-proof distribution box](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=4&q=%E9%98%B2%E7%88%86%E9%85%8D%E7%94%B5%E7%AE%B1&zhida_source=entity)Internal conversion to DC 12V → Explosion proof camera
Cable selection suggestion: The power cord should use flame-retardant and fire-resistant cables (such as ZR-YJV22, NH-YJV), threaded through galvanized steel pipes or[Explosion proof flexible pipe](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%8C%A0%E6%80%A7%E7%AE%A1&zhida_source=entity)Protect
Laying method: Lay along existing cable trays, conduit columns, or buried steel pipes. It is strictly prohibited to cross or lay parallel to high-temperature pipelines or process pipelines at close range
Explosion proof wiring: All wiring must be completed in an explosion-proof junction box or explosion-proof distribution box, sealed with explosion-proof gland heads to ensure that the explosion-proof surface is intact
Grounding protection: Explosion proof distribution boxes, camera casings, and steel pipes must be reliably grounded with a grounding resistance of ≤ 4 Ω; The grounding of the instrument system should be independently set up
### 5.2 Signal transmission lines
Wired method: using Category 5e/6 shielded network cables (STP) or optical fibers, laid through galvanized steel pipes, and connected to on-site explosion-proof switches
Wireless mode: The camera transmits wirelessly through WiFi/4G, which can reduce on-site wiring, but it is necessary to ensure wireless signal coverage and network security; The antenna should be explosion-proof or installed in a safe area
Fiber optic solution: For long-distance and strong electromagnetic interference areas, it is recommended to use fiber optic and optoelectronic converters to improve transmission reliability
Network security: 4G access can use APN private network or VPN encrypted channel to avoid exposing production data to the public network
### 5.3 Precautions for Line Laying
Cable lines in explosion hazardous areas should minimize intermediate joints as much as possible. If joints are necessary, they should be located in[explosion-proof junction box](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%8E%A5%E7%BA%BF%E7%9B%92&zhida_source=entity)Internally proceed
When the line passes through different explosion hazardous areas or fire compartments, fire sealing measures should be taken
The steel pipe connection should be threaded and coated with conductive paste to ensure electrical continuity; The number of threaded engagement threads shall not be less than 5 threads
The bending radius of the cable should meet the requirements of the specifications to avoid damaging the insulation layer; Armored cables should be reliably grounded
All lines should be hung with signs indicating the starting point, ending point, voltage level, and purpose
## 6. On site power supply scheme
The explosion-proof cameraIoTrequires a stable DC 12V power supply, and on-site power supply is a key step in implementing this plan. Choose a safe, reliable, and explosion-proof power supply method based on the actual conditions on site.
### 6.1 Principles for selecting power supply locations
Prioritize selecting the explosion-proof maintenance power box, local control box, or instrument distribution box closest to the installation point
The power supply circuit should be protected by an independent circuit breaker, with a capacity that meets the power consumption requirements of the camera and fill light (it is recommended to reserve 30-50W for a single unit)
The power supply point should be located in a non explosive hazardous area or inside equipment that meets the corresponding explosion-proof level. It is strictly prohibited to pull or connect without authorization
If there is no nearby power supply on site, dedicated power lines need to be laid from the regional distribution room or cabinet room
### 6.2 Typical power supply methods
Method 1: Take AC 220V from the on-site explosion-proof maintenance power box, convert it to DC 12V power supply through the explosion-proof distribution box, suitable for most sites
Method 2: Take power from the UPS distribution circuit of the instrument to ensure that the recognition system can still work for a short time in the event of a power interruption in the mains
Method 3: In remote locations where power cannot be obtained and there is no explosion-proof power supply point, use explosion-proof lithium battery packs+solar panels for power supply (explosion-proof compliance and maintenance cycle need to be evaluated)
### 6.3 Power Capacity Calculation
Calculated based on the power consumption of a single explosion-proof camera of about 5-10W (peak value for photography and transmission) and the power consumption of the fill light of about 5W, the power consumption for single point operation is reserved at 15W, and the peak value for startup and transmission is considered at 30W. If an AC 220V to DC 12V power adapter is used, the efficiency is calculated at 80%, and the AC side power consumption of a single camera is about 19W. It is recommended to configure an independent 2A DC 12V output power module for each camera and reserve more than 20% margin.
## 7 Local identification software deployment
Adopting data collection IoT technology（[http://DAQ-IOT.com](https://link.zhihu.com/?target=http%3A//DAQ-IOT.com)）Instrument recognition dedicated software serves as a local recognition engine, which is[Green software](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E7%BB%BF%E8%89%B2%E8%BD%AF%E4%BB%B6&zhida_source=entity)Supports multiple data sources such as FTP/HTTP/CGI in local directories, and can automatically recognize pointer instruments and level gauges.
### 7.1 Software Operating Environment
Operating System: Windows 7/10/Server 2012 and above
Operating environment: VS2015 runtime library needs to be installed
Hardware Configuration: Recommended i5 or above CPU, 8GB memory, solid-state drive, adjusted according to the number of cameras connected
Database: Supports MySQL for storing recognition results and historical data
### 7.2 Software deployment method
FTP mode: The camera takes timed photos and uploads them to the server via FTP. The recognition software automatically identifies the monitoring directory
CGI mode: The software automatically connects to the camera through configuration to capture images at regular intervals and store them for recognition
Service mode: After configuration is complete, switch to service mode, start automatically, restart automatically, and run continuously in the background
### 7.3 Identification Template Configuration
For pointer thermometers and magnetic flap level gauges, identification templates need to be established separately in the software:
New data source: Configure the data source name, select a local directory or FTP path
Add recognition template: Enter the instrument name (such as "T-101 Temperature Gauge", "V-201 Level Gauge"), save the parameters
Region recognition: Select a sample image, turn on the region box selection, and select the display area of the dial or level gauge
Subregion box selection: For pointer tables, box the pointer and scale areas; For level gauges, the boundary area between the frame scale and the flip plate
Preprocessing parameters: Adjust Gaussian filtering, edge detection, binarization threshold, brightness contrast and other parameters to improve recognition rate
Recognition Test: After saving the template, click on Recognition Test to verify the accuracy of the readings, and if necessary, improve the OCR template
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e346b0b292a10823.jpg)
Figure 7-1 Software "Add Recognition Instrument/Add Template" Configuration Interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/34/34c5a70ccf05f802.jpg)
Figure 7-2 Identification Area Box Selection (Left: Area to be Identified; Right: Specific Numerical Subregion)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d1/d140a57a46894169.jpg)
Figure 7-3 Recognition Results and Preprocessing Parameter Adjustment Interface (SVM Pattern Recognition Rate Highest)
## 8 Installation Implementation Steps
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/ca802bc339d63f6f.jpg)
Figure 8-1 Installation position and shooting diagram of explosion-proof camera (front facing downward shooting of pointer gauge, horizontal alignment of liquid level gauge with full range camera)
Step 1: On site investigation: Confirm the installation location, power supply point, network access point, explosion-proof zone level, and lighting conditions of each instrument.
Step 2: Scheme design: Determine the camera installation position, lens focal length, wiring direction, and explosion-proof distribution box position based on the survey results.
Step 3: Equipment procurement: Purchase explosion-proof cameras, brackets, explosion-proof distribution boxes, cables, explosion-proof fittings, etc.
Step 4: Line laying: Lay power and signal lines according to specifications, and ensure proper grounding, fire sealing, and labeling.
Step 5: Equipment installation: Install the explosion-proof distribution box and explosion-proof camera bracket, fix the camera and adjust the angle to ensure that the instrument is facing the field of view.
Step 6: Network configuration: Configure camera IP, FTP parameters, WiFi/4G access parameters, and upload test photos.
Step 7: Software Deployment: Install the runtime environment and recognition software on the recognition server, configure data sources and recognition templates.
Step 8: Template calibration: Perform area box selection, pre-processing parameter tuning, and recognition testing on each instrument.
Step 9: Joint debugging test: Conduct interface joint debugging with DCS/SCADA/MES to verify data refresh, alarm, and storage functions.
Step 10: Training delivery: Provide operational training to O&M personnel, transfer technical materials, and enter trial operation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e8/e83891d9717ccaf6.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/99/998e7e1972494671.jpg)
Figure 8-2 Shanghai DAQ-IoT On site installation case reference (camera and local instrument fixed installation nearby)
## 9. Suggestions for identifying parameter configuration
### 9.1 Pointer thermometer
Shooting angle: The camera's optical axis should be as perpendicular as possible to the plane of the dial, with a deviation angle controlled within ± 15 °
Shooting distance: Ensure that the dial occupies 1/3~1/2 of the screen width, recommended distance is 0.3~1.0m
Fill light setting: Enable camera fill light to avoid reflection on the dial glass; Increase exposure in nighttime or backlit scenes
Recognition algorithm: Using pointer detection+scale matching mode, set the range to -30~100 ℃, and the division value is set according to the actual situation
Exception handling: Set a threshold for reading fluctuations, mark multiple consecutive exceptions as recognition failure, and issue an alarm
### 9.2 Magnetic flap level gauge
Shooting angle: Align the camera horizontally with the liquid level gauge riser to avoid height ratio distortion caused by looking up/down
Shooting distance: Select the lens based on the range to ensure that the full range of the liquid level gauge is clearly visible in the picture
Installation height: The camera installation height should be level with the middle of the liquid level gauge to reduce perspective deformation
Recognition algorithm: using edge/color detection to locate the boundary line of the flipping board, combined with the scale scale for pixel height calibration
Environmental interference: Avoid factors such as overexposure of the background sky, obstruction by steel structures, and wind shaking
## 10 Safety and Explosion Prevention Management
All electrical equipment entering the explosion-proof zone must have a valid explosion-proof certificate
Before construction, work permits for hot work, electricity, high places, confined spaces, etc. should be obtained, and safety measures should be implemented
Construction personnel should wear[Antistatic clothing](https://zhida.zhihu.com/search?content_id=282575349&content_type=Article&match_order=1&q=%E9%98%B2%E9%9D%99%E7%94%B5%E5%B7%A5%E4%BD%9C%E6%9C%8D&zhida_source=entity)Explosion proof tools are strictly prohibited from carrying non explosion proof electronic devices into the explosion-proof area
After the installation of explosion-proof equipment, the explosion-proof surface, tightening Firmware, and sealing ring should be checked for integrity, and unauthorized disassembly is strictly prohibited
Debugging and O&M should be carried out after the device is shut down or isolation measures are taken to avoid operations that may affect safety during operation
Establish equipment ledger and inspection system, regularly check the operation status and recognition accuracy of lines, grounding, cameras, etc
## 11 Risk Analysis and Response Measures
| risk point | influence | countermeasures |
| --- | --- | --- |
| No power supply on site | Unable to power the camera | Advance exploration of power supply points; If necessary, lay dedicated lines from the distribution room or adopt explosion-proof UPS/solar energy solutions |
| Poor network signal | Photo upload failed | Prioritize the use of wired networks; Install explosion-proof antennas or add base stations/APs at 4G locations |
| Reflection/stains on the surface of the instrument panel | Decreased recognition rate | Adjust the shooting angle to avoid reflection; Install a light shield; Regularly clean the dial |
| Installation angle deviation | Reading error | Through software tilt correction and template calibration; Accurately adjust the bracket on site |
| adverse weather conditions | Equipment water ingress/condensation | Select high protection level equipment; Install a rain cover; Ensure proper sealing |
| Explosion proof compliance | Inspection failed | Strictly select and construct according to GB 50058 and GB 3836; Retain explosion-proof certificates and inspection records |
## 12 Equipment List and Budget Reference
The following list is a reference for single point configuration, and the actual quantity needs to be determined based on the on-site instrument points. The price is estimated and subject to the procurement quotation.
| Serial number | Equipment/Material Name | unit | quantity | Remark |
| --- | --- | --- | --- | --- |
| 1 | Explosion proof timed camera (including lens) | Tai |  | 5 million pixels, WiFi/4G optional |
| 2 | Explosion proof camera installation bracket | cover |  | 304 stainless steel, adjustable angle |
| 3 | Explosion-proof distribution box | Tai |  | Including AC220V/DC12V power supply, circuit breaker, surge |
| 4 | Explosion proof flexible connecting pipe | Rice |  | According to the actual laying length |
| 5 | explosion-proof cable gland | individual |  | Match cable specifications |
| 6 | power cable | Rice |  | ZR-YJV22 and other flame-retardant cables |
| 7 | Network cable/fiber optic cable | Rice |  | Category 5e shielded network cable or fiber optic cable |
| 8 | Galvanized steel pipes and fittings | Rice |  | line protection |
| 9 | Industrial switch/4G router | Tai |  | Configure according to the network scheme |
| 10 | Identify servers/industrial computers | Tai |  | Run recognition software that can be shared among multiple points |
| 11 | Instrument recognition software | cover |  | Including authorization |
| 12 | Construction auxiliary materials | batch | 1 | Tie straps, identification tags, grounding wires, etc |
## 13 Summary
This solution is based on the explosion-proof timed camera and local instrument recognition software ofShanghai DAQ-IoTtechnology, providing a safe, reliable, non-contact pointer thermometer and magnetic flap level gauge automatic recognition system for oil and gas chemical industry scenes. The plan fully considers the implementation factors such as the laying of explosion-proof area lines, on-site power supply, network transmission, and identification algorithm adaptation. The camera installation method, network architecture, and power supply plan can be flexibly adjusted according to the actual conditions on site. It is recommended to conduct a detailed on-site investigation and prototype testing before formal implementation to optimize equipment selection and installation location, ensure long-term stable operation of the system, and meet safety production management requirements. Related cases can be referred to[https://www.daq-iot.com/news/](https://link.zhihu.com/?target=https%3A//www.daq-iot.com/news/)。