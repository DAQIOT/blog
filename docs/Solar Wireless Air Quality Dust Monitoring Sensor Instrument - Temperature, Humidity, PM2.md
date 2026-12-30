<https://zhuanlan.zhihu.com/p/2102071720714704643>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/44/447b001fc2c7baf2.jpg)
**Solar wireless air quality dust monitor**
Solar-Powered Wireless Air Quality & Particulate Monitor
**DAQ-SP-4GPM2.5**
## 1 Product Overview
### 1.1 Product Introduction
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/87/87c1aaa9c7eb81e1.jpg)
DAQ-SP-4GPM2.5 is a solar wireless air quality and dust monitoring instrument independently developed byShanghai DAQ-IoTTechnology Co., Ltd. The product is designed for outdoor monitoring scenarios without mains power or wired network coverage. It includes a multi parameter environmental sensing unit, a low-powerData Acquisitioncontroller, and 4G/WiFi connectivity/[LoRaWAN](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=LoRaWAN&zhida_source=entity) The wireless communication module, solar charging management, and lithium battery energy storage are integrated into an integrated rainproof housing, which automatically wakes up and completes the Data Acquisition and reporting according to the set cycle.
The equipment comes standard with temperature, humidity, PM2.5, PM10, CO ₂[TVOC](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=TVOC&zhida_source=entity)The eight parameters of formaldehyde and ozone can be expanded according to project requirements, including PM1.0, noise, light, atmospheric pressure, carbon monoxide, hydrogen sulfide, ammonia, and combustible gases. After filtering, temperature compensation, and unit conversion, the collected data is uploaded as JSON messages to the IoT cloud platform via 4G or LoRaWAN networks. Users can view Real-time values, historical curves, and alarm information through a mobile app or computer browser.
The whole machine adopts a low-power mechanism of "sleep wake" and is supplemented with solar power supply: it can still work continuously for more than ten days without continuous sunlight relying on the built-in lithium battery; In areas with normal sunshine conditions, maintenance free operation can be achieved throughout the year. Device support [MQTT](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)、 HTTP/HTTPS, TCP and other mainstream Protocol, can be directly accessed[Data acquisition IoT cloud platform](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)It can also be connected according to the physical model and interface specifications of third-party platforms, suitable for dust and air quality monitoring scenarios such as construction sites, mines, yards, parks, roads, etc.
### 1.2 Main functional features
• **Self powered by solar energy,**[Monocrystalline silicon solar panel](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E5%8D%95%E6%99%B6%E7%A1%85%E5%A4%AA%E9%98%B3%E8%83%BD%E6%9D%BF&zhida_source=entity)cooperate [MPPT](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=MPPT&zhida_source=entity) Charging management, daytime charging and nighttime discharging, no need to lay mains power, installation location is not limited by power supply conditions.
• **Built in lithium battery energy storage,**3.7 V/5000 mAh lithium-ion battery, with optional expansion to 10000 mAh, equipped with overcharge, overdischarge, overcurrent, and reverse polarity protection.
• **4G/LoRaWAN dual standard,**Standard 4G LTE Cat.1 full network, optional LoRaWAN (CN470/EU868/US915, Class A, supports OTAA and ABP network access).
• **Multiple Protocol open docking,**Supports MQTT 3.1.1 (including TLS 1.2), HTTP/HTTPS POST, TCP/UDP, with JSON format messages, and can be integrated with third-party platforms and self built SCADA.
• **Multi parameter integration,**Eight environmental parameters are standard, and theSensormodule can be replaced on site. The range, unit, and parameter combination can be customized according to the project.
• **Laser scattering dust measurement,**Industrial grade laser particulate matter Sensor, combined with a constant current fan and louver anti radiation structure, has fast response, good consistency, and resistance to environmental light interference.
• **Remote O&M,**Support remote parameter configuration, threshold issuance Firmware [FOTA](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=FOTA&zhida_source=entity) Upgrade, device restart, and log feedback to reduce on-site maintenance workload.
• **Network disconnection cache retransmission,**When communication is interrupted, data is automatically written to the local cache, and after network recovery, it is supplemented in chronological order to ensure data integrity and continuity.
• **Threshold alarm,**Over limit data is instantly pushed to apps, SMS, WeChat, or third-party platforms, supporting multi-level thresholds, hysteresis, and alarm suppression.
• **Dual end viewing,**View Real-time values and alarms on the mobile app, and view multi device comparisons, historical curves, report exports, and permission management on the computer browser.
• **Easy installation,**Wall mounted or pole mounted installation,[gimbal mount](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E4%B8%87%E5%90%91%E6%94%AF%E6%9E%B6&zhida_source=entity)Adjustable tilt angle, complete machine protection level [IP65](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=IP65&zhida_source=entity)Adapt to long-term unattended outdoor operation.
### 1.3 Typical application scenarios
Online monitoring of dust emissions from construction sites, demolition sites, and road construction;
Open material yards such as mines, sand and gravel yards, coal storage yards, and port bulk cargo terminals;
Unorganized emission monitoring and grid based air quality distribution at the factory boundary of industrial parks;
Monitoring of air quality around urban roads, tunnel entrances, toll stations, and traffic arteries;
Smart agriculture, livestock and poultry breeding farm environment and facility agriculture greenhouse monitoring;
Publicity of air quality in public places such as schools, hospitals, scenic spots, and parks;
Emergency monitoring, temporary construction sites, field research observation points, and other scenarios without electricity or network.
## 2 Technical specifications
Unless otherwise specified, the values listed in this chapter are typical values at 25 ℃, standard atmospheric pressure, and fully charged battery state. The actual measurement results are affected by the installation environment, airflow organization, and aging degree ofSensor.
### 2.1 Measurement Parameters
Table 1 Measurement Parameters and Range
| measurement parameters | range | resolution | Accuracy/Description |
| --- | --- | --- | --- |
| temperature | -40 ~ +85 ℃ | 0.1 ℃ | ±0.3 ℃ |
| Relative humidity | 0 ~ 100 %RH | 0.1 %RH | ±2 %RH（10 % ~ 90 %RH） |
| PM1.0 | 0 ~ 1000 μg/m³ | 1 μg/m³ | ± 10% reading or ± 10 μ g/m ³ (whichever is greater), laser scattering |
| PM2.5 | 0 ~ 1000 μg/m³ | 1 μg/m³ | Ditto. |
| PM10 | 0 ~ 1000 μg/m³ | 1 μg/m³ | Ditto. |
| Carbon dioxide CO ₂ | 400 ~ 5000 ppm | 1 ppm | ± (50 ppm+5% reading), NDIR |
| Volatile Organic Compounds (TVOC) | 0 ~ 1000 ppb | 1 ppb | ± 10% reading, MEMS semiconductor |
| Formaldehyde HCHO | 0 ~ 1.000 mg/m³ | 0.001 mg/m³ | ± 5% FS, electrochemical |
| Ozone O3 | 0 ~ 10 ppm | 0.01 ppm | ± 3% FS, electrochemical |
| Carbon monoxide CO (optional) | 0 ~ 1000 ppm | 1 ppm | ± 3% FS, electrochemical |
| Noise (optional) | 30 ~ 130 dB(A) | 0.1 dB | ±1.5 dB |
| Illuminance (optional) | 0 ~ 200 000 lx | 1 lx | ±5 % |
| Atmospheric pressure (optional) | 300 ~ 1100 hPa | 0.1 hPa | ±0.5 hPa |
| Hydrogen sulfide H ₂ S (optional) | 0 ~ 100 ppm | 1 ppm | ± 3% FS, electrochemical |
| Ammonia NH3 (optional) | 0 ~ 100 ppm | 1 ppm | ± 3% FS, electrochemical |
| Combustible gas (optional) | 0 ~ 100 %LEL | 1 %LEL | ± 3% LEL, catalytic combustion |
Note: The standard parameters include temperature, humidity, PM2.5, PM10, CO ₂ TVOC、 Formaldehyde and ozone eight; The parameters, non-standard ranges, and measurement units marked as "optional" in the table can be customized according to project requirements. The specific configuration is subject to the purchase contract.
### 2.2 Communication and Protocol
Table 2 Communication Specifications
| project | Specifications |
| --- | --- |
| Wireless standard | 4G LTE Cat.1 (standard); LoRaWAN (optional) |
| 4G frequency band | FDD-LTE：B1 / B3 / B5 / B8； TDD-LTE: B34/B38/B39/B40/B41 (configurable by region) |
| LoRaWAN frequency band | CN470 / EU868 / US915 / AS923， According to the order configuration |
| SIM card | Built in industrial grade patch IoT card; Optional plug-in SIM card slot |
| antenna | Built in FPC antenna; Optional SMA external suction cup antenna |
| transmit power | LTE：Class 3（23 dBm ± 2 dB）； LoRa: Maximum 20 dBm (configurable) |
| Communication Protocol | MQTT 3.1.1 (TLS 1.2), HTTP/HTTPS POST, TCP/UDP, Modbus TCP (optional) |
| data format | JSON； Field names, data types, and message structures can be customized |
| reporting cycle | 1~1440 min can be set, default 30 min at factory |
| time synchronization | NTP or base station time synchronization, supporting time zone settings |
| platform integration | Shucai IoT Cloud Platform, Alibaba Cloud, Tencent Cloud[Huawei Cloud](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E5%8D%8E%E4%B8%BA%E4%BA%91&zhida_source=entity) IoTDA、[OneNET](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=OneNET&zhida_source=entity)Self built platform and third-party SCADA |
| configuration method | Serial port configuration, platform remote distribution configuration |
| Upgrade method | FOTA remote upgrade; Local serial port upgrade |
### 2.3 Power Supply and Consumption
Table 3 Power Supply Specifications
| project | Specifications |
| --- | --- |
| solar panel | Monocrystalline silicon 6 V/5 W (optional 8 W, external dimensions vary with power) |
| Charging Management | Built in MPPT charging controller, supporting overcharge, overdischarge, overcurrent, and reverse connection protection |
| energy storage battery | 3.7 V/5000 mAh lithium-ion battery (18.5 Wh), optional 10000 mAh |
| Static standby current | ≤ 250 μA |
| Collect and report current | Approximately 120 mA (during 4G network injection and reporting period, lasting approximately 20-30 seconds) |
| External power supply | 5 V or 12 V optional, maximum 500 mA, for external use Sensor |
| No light endurance | See Table 6 |
| working temperature | -30~+70 ℃ (battery charging temperature 0~+45 ℃) |
### 2.4 Structure and Environment
Table 4 Structure and Environmental Specifications
| project | Specifications |
| --- | --- |
| External dimensions (host) | 190 × 140 × 65 mm (excluding installation brackets and solar panels) |
| Overall dimensions (including solar panels) | About 250 × 200 × 90 mm |
| weight | About 1.3 kg (including battery and solar panel) |
| Shell material | ABS+PC flame retardant engineering plastic, white |
| Degree of protection | IP65 |
| Sensor warehouse | Shutter type radiation shield structure, natural ventilation, rain and dust protection |
| Installation method | Wall mounted installation or pole clamp installation, adjustable universal bracket inclination angle from 0 to 60 ° |
| Working environment | -30~+70 ℃, 0~95% RH, no condensation |
| storage environment | -40 ~ +85 ℃，≤ 85 %RH |
| Electromagnetic Compatibility | According to the GB/T 17626 series standards for electrostatic and radiation immunity and[Electric fast transient pulse train](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E7%94%B5%E5%BF%AB%E9%80%9F%E7%9E%AC%E5%8F%98%E8%84%89%E5%86%B2%E7%BE%A4&zhida_source=entity)design |
## 3 System composition and working principle
### 3.1 System Architecture
The whole machine consists of five parts: sensing unit, acquisition and processing unit, wireless transmission unit, solar power supply unit, and cloud platform. The system architecture is shown in Figure 1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c2/c2ef7fde25350759.jpg)
Figure 1 System Architecture
The sensing unit completes the measurement of temperature, humidity, particulate matter, and gas parameters; The acquisition and processing unit completes the Sensor driver, data filtering, unit conversion, threshold judgment, and local caching; The wireless transmission unit establishes a connection with the cloud platform through 4G or LoRaWAN; The solar power supply unit provides energy for the entire machine; The cloud platform completes Device Management, data storage, alarm push, and remote configuration, and provides data services to mobile apps, computer browsers, and third-party platforms.
### 3.2 Composition and Interface of the Whole Machine
The whole machine adopts an integrated rainproof structure, with the sensor compartment, main control board, communication module, and battery all placed in the same housing. The solar panel is connected to the host through a waterproof aviation plug, and the appearance is shown in Figure 2.
![图片](https://picx.zhimg.com/v2-a47296a8aaf027aee49aa9b562bad478_1440w.jpg)
Figure 2 Appearance of the whole machine (sensor compartment and waterproof joint)
Table 5 Component and Interface Description
| component | position | Functional Description |
| --- | --- | --- |
| solar panel | Above the host, adjustable tilt angle | Monocrystalline silicon solar panels convert light energy into electrical energy and connect it to the host through an aviation plug |
| Host shell | — | Built in acquisition control board, 4G/LoRaWAN module, lithium battery and charging management circuit |
| Sensor compartment | Front of shell | Shutter radiation protection structure, with built-in temperature, humidity, particulate matter and[Gas Sensor](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E6%B0%94%E4%BD%93%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity) |
| status indicator light | Front of shell | Two tone indicator light, indicating operation, network injection, and fault status, turned off during sleep period |
| Configure interface | Bottom of the shell | Waterproof aviation plug, used for local serial port or Bluetooth configuration, debugging and upgrading |
| Reset button | Waterproof plug at the bottom of the shell | Long press for 5 seconds to restore factory settings and restart |
| mounting bracket | Shell back | Wall mounted hole position, equipped with[universal joint](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E4%B8%87%E5%90%91%E8%8A%82&zhida_source=entity)Clamp with upright pole |
| Cables and connectors | Bottom of the shell | Sensorand solar panel connecting wire, equipped with waterproof joints and sealing rings |
### 3.3 Workflow
After the device is powered on, it runs according to the following cycle, with a single cycle duration of about 40-60 seconds, and the rest of the time is in deep sleep mode.
1. Sleep and wake-up: The controller enters deep sleep mode, and the Real-time clock (RTC) wakes up the system according to the set reporting cycle.
2. Preheating and Sampling: Power the particulate matter Sensor fan and laser module, preheat for 30 seconds, and take 5 consecutive samples. After removing outliers, take the average.
3. Data processing: Read temperature, humidity, and gas Sensor data, complete temperature compensation, unit conversion, and threshold comparison.
4. Message grouping: Organize messages in JSON format, including device number, timestamp, battery voltage, solar panel voltage, and signal strength.
5. Network reporting: 4G module is deployed to the network and connected to the platform, and data is uploaded through MQTT or HTTP POST; If the attempt fails, resend according to the retry strategy. If it still fails, write it to the local cache.
6. Return to sleep mode: Turn off the power supply of Sensor and the communication module, refresh the watchdog, and re-enter sleep mode, waiting for the next cycle.  
   **3.4 Solar power supply and endurance**  
   The solar panel has a peak output of 5 W under standard lighting conditions (AM1.51000 W/m ²). Based on an average of 3 hours of peak sunlight per day, the daily effective power generation is estimated to be about 15 Wh, which can cover the electricity demand of the entire machine from 1.0 to 2.0 Wh/day under typical configurations, achieving energy balance throughout the year. The controller adopts MPPT maximum power point tracking, which can effectively collect energy under low light and low temperature conditions.  
   Under continuous rainy or no light conditions, the endurance of the 18.5 Wh lithium battery is shown in Table 6. The data is estimated based on 4G reporting and a single reporting energy consumption of approximately 0.05 Wh. The actual battery life is affected by signal strength, reporting cycle, environmental temperature, and battery status.  
   Table 6 Typical range under no light conditions
| reporting cycle | Daily reporting frequency | Typical battery life (no light) |
| --- | --- | --- |
| 60 min | 24 times | ≥ 15 days |
| 30 min | 48 times | ≥ 8 days |
| 10 min | 144 times | ≥ 3 days |
| 5 min | 288 times | About 1-2 days |
Note: When the ambient temperature is below -10 ℃, the available capacity of lithium batteries decreases by about 30%, and the reporting period should be appropriately extended; It is recommended to use 8W solar panels or 10000mAh batteries for long-term rainy or high latitude areas.  
**3.5 Data integration betweenProtocoland the platform**  
The device supports three data upload methods: MQTT, HTTP/HTTPS, and TCP. The message format is JSON, and the fields can be customized according to platform requirements.  
(1) MQTT method. The device acts as a client connection platform broker and defaults to using the device ID as the client ID; The data release theme is/daq/{DeviceId}/data, QoS level 1; The subject of instruction issuance is/daq/{DeviceId}/cd; The alarm theme is/daq/{DeviceId}/alarm. Support username/password authentication and TLS 1.2 encryption.  
(2) HTTP method. The device submits a JSON message to the platform interface via POST, with a request header Content Type of application/json. If the platform returns a 2xx status code, it is considered a successful report.  
(3) Example message. The following is a typical JSON message reported, with fields corresponding one-to-one with the platform display.  
{  
 "deviceId": "DAQSP4GPM250001",  
 "timestamp": "2026-11-06T10:39:35+08:00",  
 "data": {  
 "temp": 20.0,  
 "humi": 51.9,  
 "pm25": 3,  
 "pm10": 4,  
 "co2": 1054,  
 "tvoc": 5,  
 "hcho": 0.00,  
 "o3": 0.00,  
 "bat": 3.98,  
 "solar": 5.60,  
 "rssi": -75  
 }  
}  
Field description: temp is temperature (℃), humi is relative humidity (% RH), pm25 and pm10 are particulate matter concentrations (μ g/m ³), CO2 is carbon dioxide concentration (ppm), TVOC is volatile organic compound concentration (ppb), HCHO is formaldehyde concentration (mg/m ³), O3 is ozone concentration (ppm), BAT is battery voltage (V), solar is solar panel voltage (V), and RSSI is signal strength (dBm).  
(4) Third party platform integration. Field names, data types, and reporting structures can be customized according to the object model, topic specifications, or HTTP interface documents provided by the platform; The data acquisition IoT provides Protocol docking documents, joint debugging support, and testing accounts to assist in completing platform side device access and data verification.  
**4 Installation and Debugging**  
**4.1 Unboxing List**  
One host (including sensing unit, acquisition control board, communication module, and lithium battery);  
One set of solar panels (including installation brackets and connecting wires);  
One set of host installation bracket and pole clamp;  
One set of waterproof aviation plug and spare sealing ring;  
One copy of quick use instructions and product qualification certificate.  
After opening the box, please check the model and quantity, and inspect the outer shell, solar panel glass, and sensor compartment for any transportation damage. If there are any missing or damaged items, please contact the supplier within 3 working days.  
**4.2 Installation location selection**  
The representativeness of sampling points directly determines the availability of data, and the following principles should be followed when selecting locations:  
The sampling points should be able to represent the true air quality of the monitoring area, avoiding proximity to exhaust outlets, ventilation openings, vehicle exhaust direct impact locations, or local pollution sources;  
The air inlet of the sensing chamber should face the dominant wind direction, and there should be no obstructions, heat sources, or strong reflective surfaces within 1 meter of it;  
The installation height of dust monitoring is generally 3-5 meters above the ground; the monitoring at the factory boundary is determined according to the requirements of the local ecological environment department, usually not less than 2.5 meters;  
The solar panel is facing due south (Northern Hemisphere), with an inclination angle adjusted according to the local latitude, generally between 20 ° and 45 °. The daily effective sunlight should not be less than 3 hours, avoiding shadows from buildings and trees;  
The installation position should have a 4G signal strength of not less than -95 dBm. If the signal is weak, the installation position should be raised or an external antenna should be selected; During LoRaWAN networking, it is necessary to confirm the coverage of Gateway;  
Avoid installing in locations with strong vibrations, strong electromagnetic interference, corrosive gases, or long-term water immersion.  
**4.3 Installation steps**
1. Determine the installation position according to the requirements of section 4.2, and mark the wall mounting hole or clamp position.
2. Fixed installation bracket: M8 expansion bolts are used for concrete or brick walls, and clamps are used for uprights to ensure that the bracket is level and firm.
3. Hang the host onto the bracket and tighten the fixing screws, adjust the universal joint so that the air inlet of the sensing compartment faces the dominant wind direction.
4. Install the solar panel and adjust the tilt angle before locking it, ensuring that the panel faces south and is unobstructed. Connect the output cable to the bottom aviation plug of the host.
5. Check whether all waterproof joints are tightened, whether the sealing rings are in place, and whether the cables are under stress or worn.
6. Record the device number, installation location, and SIM card number, and fill out the on-site installation record form.  
   **4.4 Power on and Networking**  
   Connect the solar panel or use a dedicated adapter to power on the device, and the status indicator light should indicate the working status according to Table 7. After the first power on, the device automatically searches for and registers with the network. After successful registration, it establishes a connection with the platform and completes the first data report within about 1 minute.  
   Table 7 Description of Status Indicators
| Indicate status | meaning |
| --- | --- |
| Green light always on | Running normally, connected to the platform |
| Green light flashes every 1 second cycle | Running normally, currently registering or reconnecting to the network |
| Red light flashes slowly with a 2-second cycle | Low battery level or abnormal solar charging |
| Red light flashing in 0.5 second cycle | Sensor Fault or abnormal collection |
| The indicator light is off. | Deep sleep, belonging to normal working state |
Note: To reduce power consumption, the device turns off the indicator light during sleep mode. Short press the reset button to wake up the device and turn on the indicator light for 5 minutes for on-site inspection.  
**4.5 Platform Access Configuration**  
The platform address and device number have been written into the device before it leaves the factory; When connecting to a new platform or changing platforms, follow the steps below to configure:
1. Platform registration: Create a device on the data acquisition IoT cloud platform or third-party platform, and fill in the device number（[IMEI](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=IMEI&zhida_source=entity) Or factory serial number), select the corresponding object model.
2. Communication parameter configuration: Set server address or domain name, port Client ID、 Username and password, reporting topic and reporting cycle; Upload CA certificate when TLS is enabled.
3. Threshold configuration: Set the alarm upper limit, lower limit, hysteresis, and alarm suppression time for each parameter according to monitoring requirements, and configure the alarm recipient and push method.
4. Parameter distribution: After the configuration is completed, it is distributed to the device, which will take effect in the next wake-up cycle, and the platform will display "Configuration synchronized".
5. Joint debugging confirmation: Continuously observe 2-3 reporting cycles, verify data integrity and timestamps, and confirm that the platform display values are consistent with the on-site instrument readings.  
   **4.6 Parameter Configuration Reference**  
   Table 8 Common Configuration Parameters
| parameter | Explanation | factory default |
| --- | --- | --- |
| Equipment Number | Platform unique identifier, usually using IMEI or factory serial number | Factory write |
| reporting cycle | The time interval between two adjacent reports, 1 to 1440 minutes | 30 min |
| sampling times | The number of sampling times within a single report, used for taking the average | 5 times |
| server address | Platform domain name or IP address | According to project configuration |
| port | MQTT 1883； MQTT over TLS 8883； HTTP 80 or 443 | According to project configuration |
| Report Topic | MQTT Data Publishing Topic | /daq/{deviceId}/data |
| Protocol Type | MQTT / HTTP / TCP | MQTT |
| data format | JSON or custom format | JSON |
| time zone | Time zone used for message timestamp | UTC+8 |
| alarm threshold | Upper and lower limits, hysteresis, and suppression time of each parameter | According to project configuration |
| Low voltage alarm | Battery voltage alarm threshold | 3.50 V |
| remote upgrade | Do you allow the platform to issue the FOTA command | allow |
**5 Data Viewing and Usage**  
**5.1 Mobile APP**  
Search for "Shucai IoT" in the app store to download and install the client (supporting Android and iOS), and log in with the account assigned by the platform. The APP provides device lists, Real-time data cards, historical curves, alarm records, and message push functions. It supports scanning codes to add devices, grouping and managing multiple devices by project, and remotely modifying reporting cycles and alarm thresholds.  
After the first login, it is recommended to enable message notification permission to receive out of limit alarms in a timely manner; In multi-user scenarios, viewing and configuration permissions can be assigned according to roles to avoid parameter errors.  
**5.2 Computer Browser**  
Enter the platform access address in the browser address bar and log in to enter the "Device Monitoring" page to view the device's online status, Real-time data, and historical curves. The platform displays the current values of each measurement item in the form of cards, as shown in Figure 3; Click on any parameter to view its alarm record, Real-time curve, and historical data.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/47/471f49130bc64dfa.jpg)
Figure 3 Platform Data Viewing Interface  
The platform supports multi device screen comparison, query by time period, data export (Excel/CSV), and report printing, and can assign viewing, configuration, and export permissions to different roles. The same account can be viewed synchronously between the mobile app and the browser without the need for duplicate deployment.  
**5.3 Alarm and Historical Data**  
The platform performs Real-time judgment on the data according to the set threshold, generates alarm records when the time limit is exceeded, and pushes them to the APP, SMS, WeChat or third-party platforms according to the configuration. Alarm records support confirmation, annotation, and archiving, making it easy to trace and handle the process.  
Historical data is saved for 12 months by default and can be exported at hourly, daily, and monthly scales for dust control ledger, environmental data reporting, and trend analysis. When long-term archiving is required, data can be synchronized to the customer's own database or data center through the platform's open interface.  
**6 Maintenance and upkeep**
1. Clean the air inlet and louvers of the sensing chamber every 3 months, use a soft bristled brush or low-pressure airflow to remove dust, and prohibit direct flushing with a water gun.
2. Check the surface cleanliness and installation angle of solar panels every 6 months, remove bird droppings, fallen leaves, and snow, and inspect cables and connectors for aging and looseness.
3. Verify data accuracy every 6 months and compare it with portable standard instruments on site; When the deviation exceeds the accuracy requirements, it shall be sent for inspection or on-site calibration according to the company's calibration process.
4. After operating in high concentration dust environments (such as cement, lime, coal yards, etc.) for 12 months, it is recommended to replace the particulate matter Sensor module.
5. When not in use for a long time, keep the battery level at 50% to 60%, recharge it every 3 months, and store it in a cool and dry place.
6. Backup configuration parameters before FOTA, and do not power off during the upgrade process; After the upgrade is completed, check whether the parameters and data reporting are normal.
## 7 Troubleshooting
Table 9 summarizes common on-site faults and their corresponding handling suggestions. If the device cannot be restored after following the suggestions, please record the device number, Firmware version, and fault symptoms, and contact technical support.
Table 9 Common faults and their solutions
| phenomenon | Possible reasons | Handling suggestions |
| --- | --- | --- |
| The indicator light does not light up after power on | The battery is fully discharged; The solar panel is not connected or the polarity is reversed; Flight plug not inserted properly | Charge with adapter for 2 hours; check the voltage and polarity of the solar panel; Re insert the aviation plug tightly |
| Unable to post on the website | SIM card overdue or not activated; The antenna is not connected; Weak installation position signal | Query card status; Check the antenna connection; Adjust the installation position or install an external antenna |
| The platform displays offline | Server address or port error; Username and password incorrect; Firewall restrictions | Verify platform parameters; Verify port connectivity using testing tools; Contact the platform to open the port |
| Data not updated | The reporting cycle is set too long; The device is in deep sleep mode; Collection anomaly | Shorten the reporting cycle; Short press the reset button to wake up; View device logs |
| Significant numerical deviation | Dust accumulation or blockage in the sensing chamber; Insufficient preheating time; Long term uncalibrated | Clean the sensor compartment; Confirm preheating time; Arrange calibration |
| The battery voltage continues to drop | The solar panel is obstructed or angled improperly; Battery aging; The reporting cycle is too short | Adjust the installation angle and orientation; Replace the battery; Extend the reporting cycle |
| APP cannot receive alarm | Threshold not configured; Push permission disabled; Configuration not issued | Check the threshold configuration and reissue it; Enable APP notification permission |
| Frequent device restarts | The battery voltage is too low; Poor power supply contact; The ambient temperature is too high | Charging or replacing batteries; Check the connector; Improve installation environment |
## 8 Safety Notice
This product has a built-in lithium-ion battery and is strictly prohibited from being squeezed, punctured, short circuited, or placed in an environment above 60 ℃; If the shell is found to have bulges, odors, or abnormal heating, it should be stopped immediately and after-sales service should be contacted.
Solar panels generate voltage under illumination. Before wiring, the panel surface should be covered or the load should be disconnected. It is strictly prohibited to plug or unplug waterproof aviation plugs with power on.
Installation and maintenance should be carried out by personnel with electrician qualifications, and safety belts and qualified climbing tools must be used for high-altitude operations.
The equipment protection level is IP65 and cannot be immersed in water or washed for a long time; When cleaning, turn off the power first and use a slightly damp soft cloth to wipe.
Please do not disassemble the host without authorization, as there are no user repairable parts inside. Disassembling without authorization will void the warranty.
The equipment includes[Wireless transmission module](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E6%97%A0%E7%BA%BF%E5%8F%91%E5%B0%84%E6%A8%A1%E5%9D%97&zhida_source=entity)During operation, maintain a distance of at least 20 cm from the human body.
Scrapped equipment and batteries should be disposed of in accordance with local regulations for electronic waste and lithium battery recycling, and should not be discarded or burned at will.
## 9. Ordering Information and Document Description
### 9.1 Ordering Information
Table 10 Ordering Information
| model | Explanation |
| --- | --- |
| DAQ-SP-4GPM2.5 | Solar wireless air quality dust monitor, 4G LTE Cat.1; Standard temperature, humidity, PM2.5, PM10, CO ₂ TVOC、 Eight parameters of formaldehyde and ozone; 5 W solar panel+5000 mAh lithium battery |
| DAQ-SP-PM2.5-LoRaWAN | Same configuration LoRaWAN version, frequency band configured according to ordering requirements |
| Optional accessories | 8 W solar panel, 10000 mAh battery, SMA external antenna, pole clamp, portable calibration kit |
Please specify the model and communication system, LoRaWAN frequency band, measurement parameter combination, range and unit, platform docking method, and whether you need to provide them when placing an order[Third party Protocol](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E7%AC%AC%E4%B8%89%E6%96%B9%E5%8D%8F%E8%AE%AE&zhida_source=entity)Docking documents and joint debugging support.
### 9.2 Document Description
Table 11 Revision Record
| version | date | Explanation |
| --- | --- | --- |
| V1.0 | November 2026 | First release |
This manual is applicable to standard configuration products. As the product continues to improve, specifications may change without prior notice; The values in the text are typical and do not constitute performance guarantees. The appearance, interface position, and accompanying accessories of the product shall be subject to the actual delivered product.
## Appendix A Abbreviations
Table A.1 Abbreviations Comparison
| abbreviation | English full name/Chinese meaning |
| --- | --- |
| 4G LTE | Fourth generation mobile communication[Long term evolution technology](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E9%95%BF%E6%9C%9F%E6%BC%94%E8%BF%9B%E6%8A%80%E6%9C%AF&zhida_source=entity) |
| Cat.1 | LTE Category 1， Low speed terminal level for IoT |
| LoRaWAN | Long Range Wide Area Network， low power consumption[Wide Area Network Protocol](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E5%B9%BF%E5%9F%9F%E7%BD%91%E5%8D%8F%E8%AE%AE&zhida_source=entity) |
| MQTT | Message Queuing Telemetry Transport, Message Queue Telemetry Transmission Protocol |
| HTTP / HTTPS | Hypertext Transfer Protocol / HTTP over TLS， Hypertext Transfer Protocol |
| JSON | JavaScript Object Notation， Lightweight Data Exchange Format |
| NDIR | Non-Dispersive Infrared，[Non dispersive infrared absorption method](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E9%9D%9E%E5%88%86%E6%95%A3%E7%BA%A2%E5%A4%96%E5%90%B8%E6%94%B6%E6%B3%95&zhida_source=entity) |
| FOTA | Firmware Over The Air, Firmware aerial upgrade |
| IP65 | Protection level: dustproof level 6, waterproof level 5 (waterproof) |
| RTC | Real Time Clock, Real-time Clock |
| NTP | Network Time Protocol， Network Time Protocol |
| MPPT | Maximum Power Point Tracking， Maximum power point tracking |
| FS | Full Scale， full scale |
| LEL | Lower Explosive Limit， Lower Explosive Limit (LEL) |
| ppb / ppm | One billionth/one millionth (volume concentration) |
| TLS | Transport Layer Security，[Transport layer security Protocol](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E4%BC%A0%E8%BE%93%E5%B1%82%E5%AE%89%E5%85%A8%E5%8D%8F%E8%AE%AE&zhida_source=entity) |
| SCADA | Supervisory Control and Data Acquisition，[Data Acquisitionand Monitoring Control System](https://zhida.zhihu.com/search?content_id=287010132&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E4%B8%8E%E7%9B%91%E8%A7%86%E6%8E%A7%E5%88%B6%E7%B3%BB%E7%BB%9F&zhida_source=entity) |