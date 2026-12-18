<https://zhuanlan.zhihu.com/p/2115827115115530004>
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data acquisition, the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
Mail:export@daq-iot.com
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6e/6e83aff2a45391e8.jpg)
Product Overview
* Principle:[CT Open Transformer](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=CT+%E5%BC%80%E5%8F%A3%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity)Electromagnetic induction power supply+built-in lithium battery dual power supply, the battery maintains operation under no-load/low current conditions; Open and close type, installed with electricity, no need for power outage.
* signal communication:[LoRa](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)(Data annotation 433 MHz, differentiation standard) [LoRaWAN](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=LoRaWAN&zhida_source=entity)）, paired with the receiving host/Gateway, and then converted [Modbus‑RTU](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=Modbus%E2%80%91RTU&zhida_source=entity)、 Cloud migration or integration of MQTT, TCP, HTTP, etc [SCADA](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=SCADA&zhida_source=entity)、MES。
* Positioning: Distribution circuit, motor, air compressor, HVAC, lighting, switchgear, cable joint current+temperature monitoring, electrical hazards, equipment operation status, energy consumption collection.
* Brand:[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)（DAQ‑IOT）
## III[SC‑LP‑CTLoRa](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=SC%E2%80%91LP%E2%80%91CTLoRa&zhida_source=entity)(Single Channel Version) Parameters
* Current: AC, AC 1 A～400 A； Accuracy ± 1% FS; CT minimum starting current 0.5-1 A; short-term overload of 150% for 1 minute.
* Temperature (optional): Contact temperature measurement, -40~+150 ℃, accuracy ± 2 ℃.
* Power supply: CT magnetic field power supply+replaceable lithium battery 540 mAh; Power consumption ≤ 0.1 W; CT takes about 5 seconds to collect data when powered on, and battery mode takes about 3 minutes.
* Wireless: LoRa, 433 MHz; The open distance for public information is 50 meters (there may be differences in the caliber of different information).
* Shell: PC; Protection IP42; Main body size 65 × 36 × 63 mm; wall mounted/screw fixed; Transformer buckle suspension.
* EMC: meets the corresponding level of GB/T 17626; Insulation impedance>100 M Ω (primary/secondary).
* Working environment: -25~75 ℃, humidity 0~95% RH, no condensation.
## 4、 SC-LP-3CTLoRa (three-way version)
* Current: Three channels; Secondary input of 100 mA; accuracy ≤ 1% FS; variable ratio 1~9999 software adjustable.
* Temperature: Built in ambient temperature along the way; -20～85 ℃； Accuracy ± 2 ℃; Resolution of 0.1 ℃.
* Wireless: 433 MHz, external rod antenna (suction cup optional); Marking an open distance of 150 meters; transmission cycle: CT powered for 20 seconds, battery powered for 5 minutes.
* Power supply: CT power supply+built-in lithium battery, battery life of 3-5 years.
* Installation: Strong magnetic adsorption/screw fixation; IP42； The insulation resistance terminal to the shell is greater than 500 M Ω.
* Optional transformer (open type):
+ CTK‑16：100 A / 100 mA，Φ16
+ CTK‑22：200 A / 100 mA，Φ22
+ CTK‑36：600 A / 100 mA，Φ36
+ Accuracy level 0.5, default line length of 0.5 meters.
## 5、 Receive Gateway/Host matching
The receiving end is mostly Modbus RTU output, some with network port, 4G, color screen:
* Small guide rail host: up to 64 Sensor can be connected;
* Screen host: supports 128 Sensor;
* Output: RS485, RJ45, 4G; Can be forwarded to cloud platforms, configurations, and proprietary servers; Support custom heartbeat/registration package and FOTA remote upgrade.
## 6、 Core advantages
1. Uninterrupted installation with electric snap fasteners;
2. Dual power supply adaptive, low maintenance;
3. Multi range open type transformers are optional and suitable for different cables;
4. Unified collection of receiving hosts for batch power distribution monitoring;
5. Support docking with Private Cloud, Alibaba Cloud, etc. Protocol can be customized through negotiation.
## 7、 Message Example (JSON)
```
{"A":56.7,"B":55.8,"C":49.3,"D":1.2,"deviceID":"860344048491162"}
```
A/B/C/D corresponds to current, and DeviceID is the device number; Temperature can also be output according to demand.
### **key word:**
### Open current temperature Sensor; LoRa current acquisition terminal; Non invasive current monitoring; Industrial IoT current acquisition; Electrical contact temperature monitoring; Electricity consumption monitoring; Motor current detection; HVAC monitoring; Rural and urban power grid renovation Sensor; CT power supply Sensor; Live installation current Sensor; Wireless Transformer
## 1 Product Overview
The SC-LP-CTLoRa wireless current and temperature acquisition Sensor terminal is equipped with a low-power and high-sensitivity open type transformer. Through the principle of electromagnetic induction, the high current on the primary side is converted into a low current on the secondary side, which is then used for current monitoring. It can sensitively detect the magnitude of the line current. When the monitoring circuit current is greater than the product starting current, Sensor enters normal working mode, collects temperature, current, and other related data, and uploads them to the acquisition device through wireless communication. If the line is under no-load or the load current is less than the starting current, Sensor will use internal battery power to maintain the working state.
The Sensor terminal supports GPRS/4G/NB IOT/LoRa/WiFi communication methods (GPRS communication is used by default for external power supply, NB IoT/LoRa communication is used by default for battery power supply), overcoming wireless communication obstruction caused by special on-site environments, greatly simplifying on-site deployment time and reducing construction costs. Wide range of current measurement, using high-quality magnetic core materials, open and closed structure, easy to install, used for current monitoring and collection in scenarios such as AC motors, lighting equipment, air compressors, heating, ventilation and air conditioning devices, building self-control systems, industrial urban networks, and rural network renovation projects.
## 3 Product Features
## 3.1 Current acquisition characteristics
Collection type: Communication
Current range: AC1A~400A
Maximum input: 100% (continuous)/150% (1 minute)
Current accuracy level: ± 1% FS
Energy source: Power frequency magnetic field or internal replaceable lithium battery (540mAh)
Maximum power consumption: ≤ 0.1W
Minimum starting current for CT power supply: 0.5A~1A, AC
Minimum starting current cold start time: ≤ 4min
Acquisition frequency: Power frequency Magnetic field: 5s Battery: 3min
## 3.2 Temperature acquisition characteristics (optional)
Collection type: Electrical contact point temperature
Temperature range: -40 ℃ to+150 ℃
Temperature accuracy level: ± 2 ℃
## 3.3 Electrical Characteristics
Power supply method: Battery powered or 12V DC/220V AC
Insulation impedance:>100M Ω (primary/secondary)
## 3.4 Communication characteristics of transformers
Wireless frequency: 433MHz
Transmission distance: 50m in open space
Wireless transmission method: LoRa
## 3.5 Gateway Communication Characteristics
Communication interface: default RS485
Wireless transmission method: GPRS/NB IOT/LoRa/WiFi
Communication Protocol: MQTT/TCP/UDP/HTTP/SSL/ModBus RTU, customizable with other Protocol
Data forwarding: Any public network server
Gateway Number of server centers: Supports reporting data to up to 7 cloud servers simultaneously.
Heartbeat Package: Supports custom heartbeat packages that can be set to signal strength.
Registration Package: Supports custom registration packages that can be set as IMEI codes.
Positioning: Supports LBS base station positioning, making it convenient to query device location.
## 3.6 Structural Characteristics
Material: PC plastic (shell)
Main protection level: IP42
Main dimensions: 65mm × 36mm × 63mm
Transformer probe structure: open type
Main installation method: wall mounted or screw fastened
Installation method of transformer probe: suspended installation
Installation method of temperature probe: cable tie binding installation
## 3.7 Electromagnetic compatibility
[Electrical Fast Transient Pulse Swarm Immunity Test](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=%E7%94%B5%E5%BF%AB%E9%80%9F%E7%9E%AC%E5%8F%98%E8%84%89%E5%86%B2%E7%BE%A4%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)
Implement standard GB/T 17626.4; IEC 61000-4-4
Level: IV (communication port 2kV, other ports 4kV)
[Electrostatic discharge immunity test](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=%E9%9D%99%E7%94%B5%E6%94%BE%E7%94%B5%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)
Implement standard GB/T 17626.2; IEC 61000-4-2
Grade: Grade III (Contact discharge 6kV, Air discharge 8kV)
Radio frequency electromagnetic field radiation immunity test
Implement standard GB/T 17626.6; IEC 61000-4-3
Grade: Grade III (10V/m)
[Power frequency magnetic field immunity test](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=%E5%B7%A5%E9%A2%91%E7%A3%81%E5%9C%BA%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)
Implement standard GB/T 17626.8; IEC61000-4-6
Level: IV
## 3.8 Working environment
Environmental temperature -25 ° C to 75 ° C, humidity 0 to 95% (non condensing)
## 4 Core advantages of the product
* Easy installation, quick deployment, helping the IoT project to land quickly
* Support live and non-destructive installation, user equipment does not need to be powered off or shut down during installation
* Gatewaysupports custom registration and heartbeat packages, making it easy for the platform to distinguish devices
* Gatewaysupports any privateIoTcloud platform and configuration software, providing data integration withProtocol
* Non invasive measurement that does not affect the normal operation of the equipment
* Gatewaysupports remote parameter configuration and FOTA remote upgrade, minimizing personnel costs for on-site construction and maintenance
## 5 Data Reporting Communication Protocol
## 5.1 Protocol Analysis Explanation
Multiple push methods such as UDP/TCP/MQTT/HTTP require users to provide the public IP (or domain name) address and port number of the cloud server when receiving data.
Example of JSON format data message:
{“A”:56.7,“B”:55.8,“C”:49.3,“D”:1.2,“deviceID”:“860344048491162”}
Message parsing:
{
“A”: 56.7, //The first current value
“B”: 55.8, //Second current value (optional)
“C”: 49.3, //4th current value (optional)
“D”: 1.2, //4th current value (optional)
Device ID ":" 860344048491162 "//Device ID
}
## 5.2 Protocol Customization
If you need to customize other communication Protocol, you can contact the business personnel for communication. This product offers free customized communication Protocol for orders over 1000 yuan.
## 6 Platform docking
## 6.1 Default Platform
The product is connected to our designated industrial IoT platform by default when it leaves the factory.
## 6.2 User specified platform
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=289478835&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating a product and adding a device, the user needs to provide a triplet: {ProductKey, DeviceName, DeviceSecret} and the MQTT topic to be published.
For example, the values of a triplet are:
ProductKey = b0FMK1Ga5cp
DeviceName = 862991419835241
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q
## 7 Installation and Maintenance
## 7.1 Battery replacement
Sensoris powered by high-performance lithium batteries, with a lifespan of up to 5 years. Please replace the battery when it reaches its expiration date.
Explanation: When the measured current is greater than the starting current by 1A, Sensor enters normal working mode, collects temperature, current, and other related data at regular intervals, and uploads them wirelessly to the Gateway device. If the circuit is under no-load or the load current is less than the starting current, Sensor uses internal battery power to maintain low-power operation.
## 7.2 Indicator lights
Sensor provides an indicator light that flashes during wireless communication.
Possible question
Possible reasons
Possible solution
The indicator light does not flash after power on
Low battery level
Check if the button battery is charged, wait for 180 seconds for the indicator light to flash only when powered by the battery
The measured current is less than the starting current
Check if the measured current is greater than the starting current.
After adding the signal, the measurement data is inaccurate or displayed as 0
Incorrect temperature measurement
Check if the temperature Sensor is in close contact with the tested cable and if the temperature measurement signal is within the device's measurement range
Inaccurate current measurement
Check if the transformer buckle is securely fastened and if the current measurement signal is within the measurement range of the equipment
Incorrect charged state
The distance between the charged detection electrode and the tested cable is far
Check if the tested cable is electrified and if the electrode pads are in contact with the cable
Sensor cannot communicate with the receiving device
Communication parameters are incorrect
Check if the communication address is correct
Communication link is affected
Check if the signals on both sides of the transmission and reception are shielded by metal. Also, check if the distance between the two sides is too far