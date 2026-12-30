<https://zhuanlan.zhihu.com/p/2055249852611743771>
## **1、 Project Background and Requirements Analysis**
### **1.1 Current on-site working conditions**
**The on-site belt scale continuously transports urea particle materials, and various foreign objects are easily mixed in during the production process, such as metal iron blocks, plastic packaging bags, wooden sticks, stones, woven ropes, and equipment detachment parts.**
**1. Traditional pain points detection**
**1. Manual inspection: The belt runs continuously, there is a lot of dust, personnel fatigue, and a high rate of missed detections, making it impossible to be on duty 24 hours a day;**
**2. Single metal detector: It can only identify metals and cannot detect non-metallic foreign objects such as plastics, wooden blocks, and stones;**
**3. Foreign object hazards: Hard objects scratch the belt scale belt, block the discharge port, and damage the rear screening/packaging equipment; Impurities mixed into finished urea, reducing product grade and causing customer complaints; Large foreign objects require manual cleaning and shutdown, resulting in production line downtime and losses.**
**2. Core construction requirements**
**1. Collect urea conveying images of the belt scale 24/7 Real-time, and identify various mixed foreign objects in milliseconds;**
**2. Automatic sound and light alarm notification for foreign objects, retaining captured images and recognition records;**
**3. Data docking with MES in the factory area/[SCADA](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=SCADA&zhida_source=entity) The system supports querying, exporting, and tracing historical records;**
**4. The system is compatible with existing belt scale equipment, with small modification and simple deployment, relying on[CameraAIMonitor V6.0](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=CameraAIMonitor+V6.0&zhida_source=entity) AI [Visual recognition system](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=%E8%A7%86%E8%A7%89%E8%AF%86%E5%88%AB%E7%B3%BB%E7%BB%9F&zhida_source=entity)Implement a complete detection solution with industrial cameras.**
### **1.2 Overall Plan Concept**
**adoptIndustrial high-definition camera+dedicated light source+industrial control host+CameraAIMonitor V6.0 software platformIntegrated architecture, set up a visual acquisition unit above the belt scale, with built-in YOLO series software [ONNX](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=ONNX&zhida_source=entity) TheReal-timemodel distinguishes between urea particles and various foreign objects, completesReal-timerecognition, multi-level alarm, data storage, platform docking, and achieves unmanned intelligent monitoring of foreign objects in urea transportation.**
## **2、 Overall system architecture**
**The entire system is divided into four layers:**
**Image acquisition layer → AI inference recognition layer → business processing layer → docking application layerFully matching the document CameraAIMonitor V6.0 three-level pipeline architecture (collection thread pool → AI recognition engine → result processing).**
**1. Image acquisition layerIndustrial camera, dustproof light source, protective bracket, industrial computer;**
**2. AI recognition layerCameraAIMonitor software[YOLOv11](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=YOLOv11&zhida_source=entity) ONNX foreign object detection model, local SQLite database;**
**3. Business processing layerLocal sound and light alarm, SMS/phone alarm, automatic image storage, historical data cleaning;**
**4. Docking application layerBuilt in web services[MQTT](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/Modbus Protocol、 Coordinate with MES in the factory area/[PLC](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=PLC&zhida_source=entity) Central control system.**
**Data flow: Industrial camera collects urea images from belt scales → camera.ini configures collection parameters and captures images at regular intervals → DialRecognCfg.ini schedules AI inference engine to call the best.onnx model to recognize foreign objects → recognition results are stored, triggered alarms, and uploaded to the upper system of the factory through Protocol.**
## **3、 Hardware Equipment selection and deployment plan**
### **3.1 Hardware List and Parameters**
**table**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/08/08b94f7490a48505.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c4/c48467b143f1e997.jpg)
### **3.2 On site deployment plan (belt scale point location)**
**1. Installation locationThe middle section of the belt scale is a stable material conveying area, at a height of 1.2-1.5m from the surface of the belt. The camera looks down vertically at the full width of the belt, with no blind spots obstructed by materials;**
**2. Quantity configurationA single belt scale is equipped with one industrial camera, and multiple belt scales can expand to multiple cameras. The software supports simultaneous display and recognition of multiple channels;**
**3. Environmental adaptationEquipped with dust-proof blowing device, regularly clean the lens urea dust to ensure 24-hour stable imaging; The brightness of the light source can be adjusted to adapt to the changes in daytime/nighttime lighting in the workshop;**
**4. Wiring requirementsCamera network cables and power cables are threaded through explosion-proof galvanized pipes and connected to the on-site industrial control host for independent power supply to avoid interference from voltage fluctuations in the production line.**
## **4、 Core software platform: CameraAIMonitor V6.0 function adapted to urea scenarios**
**Based on the self-developed AI visual recognition system V6.0 version of Shanghai DAQ-IoT, customized configuration for foreign object detection in urea belt scales, the core modules are implemented as follows:**
### **4.1 Multi channel image acquisition module (camera. ini configuration adaptation)**
**1. Single camera independent configuration segmentation [0], set the image storage path IMGPath=D: \ UreaImage \ Scale01, manually create the path in advance;**
**2. The collection interval TIMER is 100ms (10 frames per second), matched with the conveyor speed of the belt scale, and does not miss the rapid passage of foreign objects; TimerCheck=1 enables timed capture, VideoCheck=1 continuously captures images in video streaming mode;**
**3. Support image rotation and cropping, adapt to camera installation angles, filter out ineffective areas at belt edges, and reduce computing power consumption.**
### **4.2 Urea foreign body AI recognition engine (model customization training)**
**1. Model FundamentalsThe software natively supports ONNX format YOLOv11 model, replacing best.onnx and best.name in the weights directory to achieve exclusive model adaptation for urea scenarios;**
**2. Dataset ConstructionCollect more than 500 real-life photos of urea and various foreign objects on the conveyor belt scale, labeled with categories such as metal blocks, plastics, wooden sticks, stones, and woven debris;**
**3. Model outputAfter identifying a foreign object, draw a red detection box on the screen and display the foreign object category and confidence level synchronously; Distinguish between normal urea particles and foreign objects to reduce false detections caused by dust and material stacking;**
**4. Flexible switchingMultiple belt scales can be configured with independent models, and the corresponding foreign object models can be bound through the modelName parameter in gx\_camera\_list.xml.**
### **4.3 Multi level alarm linkage (DialRecognCfg.ini alarm parameter configuration)**
**Regarding the grading alarm of urea production line, the triple warning mechanism:**
**1. Local sound and light alarm：alert\_alarm=1， Three consecutive frames of foreign object recognition triggered the horn and warning light, and on-site operators promptly dealt with it;**
**2. Alarm records are automatically stored in the database, and the original image of the foreign object is synchronously captured and saved to the local disk.**
### **4.4 Data Storage, Automatic Cleaning, and Query Export**
**1. The local SQLite database CameraAIMonitor.db stores all recognition records (recognition time, belt scale number, foreign object type, confidence level, image path);**
**2. Automatic cleaning configuration: DAY1 Limit=7, retains images and records for 7 days to prevent the hard drive from being full, and can be adjusted as needed;**
**3. Three data query methods:**
**1. Local software interface: Filter by belt scale, time, and foreign object type, and export Excel report with one click;**
**2. Web service interface: default port 9998, http://localhost:9998 Provide remote viewing of the Real-time screen and historical records for the central control computer;**
**3. Database direct reading: The database can be opened through third-party tools and connected to the factory data platform for statistical analysis.**
### **4.5+Protocol integration with existing systems in the factory area**
**DialRecognCfg.ini has built-in MQTT[Modbus TCP](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=Modbus+TCP&zhida_source=entity)、 MySQL data upload capability, compatible with existing automation equipment in urea factories:**
**1. Modbus TCPAfter identifying foreign objects, output a switch signal to link the belt scale PLC, which can be configured with a slight warning only alarm and a super large foreign object interlocking belt shutdown;**
**2. MQTT ProtocolReal-time pushes foreign object recognition data to the factory area[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)The production screen Real-time displays the foreign object detection status of the belt scale;**
**3. Web REST interface: MES system calls the interface to obtain foreign object statistics data, which is used for producing quality reports.**
### **4.6 System Supporting Configuration File Description**
**1. gx\_camera\_list.xml: Register the ID, name, trigger mode, and bound foreign object model of each belt scale camera;**
**2. CameraAIMonitor.ini: Set software startup, interface resolution, and device status detection cycle;**
**3. Log configuration: Set the LOG level to 3 (information level), automatically record camera disconnection, abnormal recognition, alarm logs, and quickly troubleshoot faults.**
## **5、 Complete workflow**
**1. System startupThe industrial computer automatically runs CameraAIMonitor V6.0 when it is turned on, executes "Open Device" to initialize the industrial camera, and loads the ONNX model of urea foreign matter;**
**2. automatic collectionClick 'Start Collection', and the camera will continuously capture the urea conveying image of the belt scale at intervals of 100ms, and the image will be saved to the designated path;**
**3. AI Real-time reasoningThe image is fed into the recognition engine to compare the characteristics of urea and foreign objects, and the detection box labeled with the foreign object Real-time is identified;**
**4. Alarm handlingAfter reaching the set continuous recognition frequency, on-site sound and light alarm+SMS/phone notification to management personnel;**
**5. Data retentionRecord the foreign object capture image, identification time, and foreign object type into the local database;**
**6. Data uploadSynchronize the push of abnormal information to the central control and MES systems through MQTT/Modbus;**
**7. Daily O&MThe software automatically cleans up expired image records and supports stopping collection, restarting devices, and exporting foreign object statistics reports at any time; When changing the type of foreign object, only the ONNX model file needs to be replaced without modifying the software program.**
## **6、 System advantages (adapted to urea belt scale scenarios)**
**1. Full coverage identification of foreign objectsDifferent from metal detectors, it can simultaneously identify all impurities such as metals, plastics, stones, wood, etc., to prevent non-metallic omissions;**
**2. Lightweight deployment with minimal modificationNo significant changes are needed to the belt scale frame, only a camera bracket is installed, the software runs natively on Windows industrial control, and no additional servers are required;**
**3. Rapid model iterationIn the future, new types of foreign objects will be added, and on-site image annotation training will be conducted to export ONNX models for direct replacement, adapting to changes in production conditions;**
**4. Full process traceabilityEach foreign object capture image is permanently retained (archived according to the set number of days) for easy analysis of the source of the foreign object and optimization of front-end feeding control;**
**5. Multiple warning guaranteesOn site+remote SMS and phone multi-level alarm, to prevent foreign objects from staying and damaging equipment for a long time during unattended periods;**
**6. Seamless integration with factory automationCompatible with SCADA, MES, and PLC, bridging data silos and integrating into existing intelligent factory systems.**
## **7、 Installation, Debugging, and O&M Solution**
### **7.1 Installation and debugging steps**
**1. Hardware Installation: Fix the camera, light source, and industrial control host, complete power supply and network cable wiring;**
**2. Preparation: Manually create an image storage folder, install the VC++2015-2022 runtime library, and check the CPU AVX2 instruction set;**
**3. Configuration file modification: Edit camera.ini, DialRecognCfg.ini, gx\_camera\_list.xml, match belt scale camera parameters, alarm phone number, upload Protocol;**
**4. Model deployment: Put the trained urea foreign objects best.onnx and best.name into the weights folder;**
**5. Trial operation: Start the software to open the device, start collection, and test the recognition accuracy of various foreign object samples on site. Fine tune the collection frame rate and alarm triggering times;**
**6. Docking and debugging: Conduct joint debugging of Modbus/MQTT to verify that the central control system can receive foreign object alarm signals normally.**
### **7.2 Daily O&M and Troubleshooting**
**1. routine maintenanceDaily cleaning of camera lens dust, weekly inspection of bracket and light source power supply; Export foreign object reports monthly for production analysis;**
**2. Common faults solution**
**1. Red broken camera icon: Check the power supply of the network cable, camera.ini camera ID, and gx\_camera\_list.xml driver configuration;**
**2. No foreign object detection box: Check the completeness of the weights model file, supplement urea foreign object samples for retraining;**
**3. Insufficient disk space: Reduce the DAY1 Limit parameter in DialRecognCfg.ini and clean up historical images;**
**4. Inference lag: Upgrade the memory of the industrial computer/enable NVIDIA CUDA graphics card acceleration to improve the recognition thread computing power.**
## **8、 Project Delivery Checklist**
**1. Hardware: Industrial camera, light source, industrial control host, protective bracket, sound and light alarm, 4G alarm module;**
**2. Software: CameraAIMonitor V6.0.0.1 main program, supporting all configuration templates, and ONNX model for urea foreign matter;**
**3. Document: This[Technical Solution](https://zhida.zhihu.com/search?content_id=277986835&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E6%96%B9%E6%A1%88&zhida_source=entity)Product user manual, on-site deployment and debugging manual, model training operation guide;**
**4. Services: On site installation and debugging, operator training, free model iteration and optimization services.**
## **9、 Summary**
**This plan relies onCameraAIMonitor V6.0 AI Visual Recognition SystemPaired with an industrial camera, customized and developed for the material conveying scenario of urea belt scales, achieving 7 × 24-hour fully automatic visual detection of foreign objects on the surface of the belt. The entire system combinesReal-timerecognition, multi-level alarm, data traceability, and production line linkage capabilities, solving industry pain points such as manual inspection omissions and narrow traditional metal detection recognition range. It effectively protects belt scale equipment, improves urea product purity, and helps workshops achieve unmanned intelligent quality control. The system has strong compatibility, easy deployment, and low maintenance costs, fully adapting to the belt conveying conditions of fertilizer enterprises.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/07/074e7a1cfc03d0d4.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/00/00dd9022495ce05d.jpg)