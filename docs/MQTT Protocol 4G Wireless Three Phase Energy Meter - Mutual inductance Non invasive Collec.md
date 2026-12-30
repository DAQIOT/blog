<https://zhuanlan.zhihu.com/p/2093001867261433451>
**1 Product Overview**
![图片](https://picx.zhimg.com/v2-0113b50099cf697aef2a236df9b0f19c_1440w.jpg)
[DAQ-GP-EM4G](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=DAQ-GP-EM4G&zhida_source=entity) It is an industrial grade 4G/WiFi three-phase mutual inductance electric energy monitoring meter launched byShanghai DAQ-IoTTechnology Co., Ltd. It integrates three-phase electrical parameter acquisition and 4G full network wireless transmission. It uses an open type transformer for non-invasive acquisition, does not modify the original primary circuit, does not require on-site wiring and networking, and can be installed on rails or walls.
The device is equipped with a built-in 4G CAT-1 or WiFi communication module and supports northbound communication **[MQTT](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) / MQTTS、HTTP、[MODBUS-TCP](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=MODBUS-TCP&zhida_source=entity)**, can directly report electrical parameter data to**User owned third-party cloud platform and private MQTT server**Support custom registration packages[heartbeat packet](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Customize the JSON field format for reporting, adapt to the data requirements of different project platforms, widely used in energy consumption monitoring, smart parks, factory power distribution, smart HVAC, etc[Smart Environmental Protection](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E6%99%BA%E6%85%A7%E7%8E%AF%E4%BF%9D&zhida_source=entity)Scenes such as smart agriculture.
The device can collect three-phase voltage, three-phase current, active power, reactive power[apparent power](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity)Power factor, frequency, total active power consumption; Support remote parameter configuration[FOTA](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=FOTA&zhida_source=entity) Remote FOTA, reducing on-site maintenance costs.
**2 Main functional features**
1.**[MQTTProtocol](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=MQTT+%E5%8D%8F%E8%AE%AE&zhida_source=entity)Native support (core)**: Supports standard MQTT 3.1.1, MQTT (SSL/TLS encryption), and can be integrated with Public Cloud (Alibaba Cloud, Tencent Cloud, etc.)[OneNET](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=OneNET&zhida_source=entity)Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)）It also supports direct connection to customers' self built private MQTT brokers, without the need for intermediate Gateway forwarding, and devices can be directly connected to the cloud.
2.**Customize data format**The fields of the JSON message can be trimmed and renamed as needed; Support custom registration packages and custom heartbeat package content, facilitating platform recognition and differentiation of devices, and adapting to different third-party platform object model requirements.
3.**4G full network wireless transmission**: Supports China Mobile/China Unicom/China Telecom[IoT card](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E5%8D%A1&zhida_source=entity)Support APN private network; Automatic reconnection after network disconnection ensures continuity of data reporting.
4.**Enrich the collection of electrical parameters**The mutual inductance external transformer collects three-phase U/I/P/Q/PF/energy accumulation, non-invasive collection, and does not affect the operation of the original distribution equipment.
5.**Remote O&M capability**MQTT downstream remote configuration of all parameters, FOTA remoteFOTA, without the need to operate the equipment on-site.
6.**Industrial grade environmental adaptability**Wide temperature operation, anti-static ESD protection, suitable for complex industrial sites such as distribution cabinets and factories.
7.**Fast deployment without wiring**Installation of transformer buckles, installation of host rails, and connection to power can work. Ordinary electricians can complete on-site installation.
**3 Technical specifications and parameters**
| project | parameter |
| --- | --- |
| Product model | DAQ-GP-EM4G |
| Access method | Mutual inductance type, external open type current transformer |
| power supply | AC 85-265V (AC) |
| Total power consumption | ≤3W |
| voltage measurement | AC 110-450V (three-phase four wire/three-phase three wire) |
| current measurement | 0-120A (Transformer specifications can be customized) |
| Measurement accuracy | Voltage ± 1V; Current ± 0.1A; Power ± 1W |
| Northbound communication | 4G CAT-1 Full Network |
| Northward Protocol | MQTT/MQTTS (SSL encryption) HTTP(S)、MODBUS-TCP |
| IO interface | 4-channel DI passive dry contact input; 1 relay output AC250V 5A; 1 RS485 channel |
| IoT card | Standard plug-in SIM card, full network connectivity |
| working temperature | -40℃ ～ +80℃ |
| Working humidity | ≤95%RH， No condensation |
| Overall dimensions | 110×115×60mm |
| Installation method | [DIN](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=DIN&zhida_source=entity) Rail installation/wall mounted installation |
| Upgrade method | MQTT channel FOTA remote upgrade |
**Interface and wiring instructions forHardware**
Before wiring, it is necessary to disconnect the main power supply of the distribution cabinet and have a certified electrician operate it to avoid the risk of electric shock and short circuit.
| terminal | Functional Description |
| --- | --- |
| UA、UB、UC、N | Collect three-phase voltage and use it as input for equipment power supply |
| I1+/I1-、I2+/I2-、I3+/I3- | A/B/C three-phase open type transformer input |
| A、B | RS485 debugging serial port, A/B must not be reversed |
**4.1 Installation points**
1. Open type transformers are respectively connected to A/B/C [Three phase live wire](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E4%B8%89%E7%9B%B8%E7%81%AB%E7%BA%BF&zhida_source=entity)Pay attention to the direction of the same end of the transformer;
2. The host is installed inside the distribution cabinet on DIN rails;
3. Insert the 4G IoT SIM card, tighten the antenna to avoid the antenna being completely blocked by the metal cabinet and affecting the 4G signal;
4. Power on and wait for 30-60 seconds, the device completes 4G network registration.
**5 MQTT Communication Configuration (Core Chapter)**
The device supports two configuration methods: ① RS485 local configuration tool; ② MQTT downlink remote delivery configuration parameters.
**5.1 MQTT Basic Connection Parameters**
The following MQTT parameters all support customization:
| parameter item | Explanation |
| --- | --- |
| MQTT server address | Customer's third-party platform/private broker domain name or IP address |
| port number | 1883 (TCP)/8883 (MQTTS SSL encrypted port) |
| ClientID | Client ID, customizable, each device must be unique |
| Username | MQTT login username, fill in according to platform requirements |
| Password | MQTT login password |
| Publish Theme | The device reports data and publishes topics, supporting user-defined topic paths |
| Subscribe Theme | Platform issues instructions to subscribe to topics for receiving configuration and control commands |
| reporting cycle | 10s-3600s configurable, timed reporting of electrical parameters |
| cardiac cycle | MQTT keep-alive， Customize heartbeat message content |
| Registration Package | Send custom registration messages when the device goes online for third-party platform device registration recognition |
When connecting with a customer's own third-party MQTT platform, all topics, accounts ClientID、 The content of the registration package is completely customized according to the requirements of the customer platform, without the need to modify the device Firmware.
**5.2 MQTTS encrypted transmission**
When the port is configured as 8883 and SSL/TLS encryption transmission is enabled, the certificate can be configured to ensure data transmission security and is suitable for docking with third-party platforms for corporate business.
**MQTT message format and custom data format**
**6.1 Example of Default JSON Message Submission (Publish Topic)**
json
Default reporting message
{
"deviceId": "DAQ26090001",
"ts": 1750000000,
"Ua": 223.5,
"Ub": 222.8,
"Uc": 224.1,
"Ia": 12.3,
"Ib": 11.9,
"Ic": 12.6,
"P\_total": 7850,
"Q\_total": 1250,
"PF": 0.93,
"Freq": 50.02,
"Energy\_kwh": 12568.23,
}
The device actively pushes JSON data to the configured Publish theme at regular intervals. Example:
Field Description:
* **deviceId**: Unique device number;
* **ts**Unix timestamp (seconds);
* **Ua / Ub / Uc**Three phase voltage (V);**Ia / Ib / Ic**Three phase current (A);
* **P\_total** Total active power (W);**Q\_total** Total reactive power;**PF** Power factor;**Freq** Frequency;
* **Energy\_kwh**Accumulated active power (kWh);
* **DI\_status**: 4-channel switch input status;**DO\_status**Relay output status.
**6.2 Custom Data Format Capability**
| Key point: Targeting third-party platform integration, supporting message customization, without the need for platform secondary transcoding. |
| --- |
1. **Field clipping and renaming**: Can delete fields that do not require reporting, modify JSON key names, and adapt to customer platform object model fields;
2. **Complete custom message template**Users can set a complete JSON template, and the device will fill the Real-time collection variables into the template to output message formats that fully comply with third-party platform requirements.
Example: If the customer's third-party platform requires the following format, the device can configure a template to output directly:
json  
Example of custom message template output  
{  
 "sn": "DAQ26090001",  
 "data": {  
 A-phase voltage ": 223.5,  
 A-phase current: 12.3,  
 Total active energy: 12568.23  
 }  
}
**6.3 Custom registration package and heartbeat package**
* **Registration Package**After the device is successfully connected to 4G network and MQTT, it automatically sends a user-defined registration message. The third-party platform receives the registration packet and completes the device registration and online recognition;
* **heartbeat packet**Send custom heartbeat messages periodically to inform third-party platform devices of their online status, and the heartbeat content can be fully customized.
**6.4 MQTT Downward Instructions (Subscription Topic)**
The third-party platform issues JSON instructions to subscribe to topics, which can remotely modify all MQTT parameters of the device, modify reporting cycles, control relay outputs, read Real-time electrical parameters, and trigger FOTA upgrades.
After the configuration instruction is issued and takes effect, the device automatically reconnects and connects to the third-party MQTT server specified by the client.
**7 Third party platform docking instructions**
![图片](https://picx.zhimg.com/v2-3d38ec8224e5e0048bb38c0c61865b45_1440w.jpg)
The biggest advantage of this device is:**The device is directly connected to the customer's designated third-party MQTT cloud platform, without the need for additional intermediary Gateway.**
**7.1 Supporting Platform Types**
1. Public IoT platforms: Alibaba Cloud IoT, Tencent Cloud IoT Explorer[China Mobile IoT](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E4%B8%AD%E5%9B%BD%E7%A7%BB%E5%8A%A8%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity) OneNET、 Baidu Tiangong;
2. User built private MQTT Broker (EMQX deployed on the client's own server)[Mosquitto](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=Mosquitto&zhida_source=entity) Waiting for MQTT service);
3. [configuration software](https://zhida.zhihu.com/search?content_id=285262816&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Private business backend system.
**7.2 Implementation steps for docking**
1. Obtain third-party MQTT platform connection information: server address, port, account password Topic、 Requirements for physical model fields;
2. Write MQTT connection parameters, custom reporting JSON templates, and registration packet heartbeat packet configurations into DAQ-GP-EM4G through local configuration tools or MQTT downstream commands;
3. Power on the device, 4G network connection, automatic connection to third-party MQTT services for customers;
4. The device reports custom format JSON electrical parameter data to the customer platform on a periodic basis;
5. The platform can issue instructions to remotely configure device parameters, relay control, and remote upgrades Firmware.
The manufacturer provides technical support for docking, assists in debugging MQTT messages, and adapts to customer third-party platform models.
**8 Installation and Debugging**
1. Power off, connect the transformer, voltage supply line, and DI/DO wiring;
2. Insert the 4G SIM card and tighten the 4G antenna;
3. Power on, observe the 4G indicator light on the device, and wait for 30-60 seconds to complete network registration;
4. Confirm that the 4G network is normal and the device automatically initiates an MQTT connection;
5. View the device's online status on a third-party MQTT platform and receive reported electrical parameter data;
6. Modify the reporting cycle and message format parameters, and verify the custom data format output.
Try to keep the antenna as far away from the metal casing of the distribution cabinet as possible, otherwise weak 4G signal will cause frequent disconnection and reconnection of MQTT
**9 Remote O&M**
* **Remote parameter configuration**Remote modification of MQTT server, reporting cycle, message template, and IO parameters through MQTT downlink commands;
* **FOTA Remote FOTA**Third party platforms issue upgrade instructions, and the 4G channel of the device completes the Firmware update without the need for on-site disassembly;
* **Automatic reconnection after network disconnection**4G network interruption, device automatically retries reconnecting to MQTT server, network recovery automatically resumes reporting.
**10 Troubleshooting**
| phenomenon | Troubleshooting suggestions |
| --- | --- |
| The 4G indicator light is not on | Check if the SIM card is inserted properly and confirm that the IoT card's data flow is normal; The antenna is installed in place; The power supply voltage is normal (AC 85-265V) |
| 4G network connection successful, but MQTT cannot connect to third-party platforms | Verify MQTT server IP/port, account password ClientID； Confirm that the server firewall allows device IP; pay attention to certificate configuration for MQTTS; Check Topic Configuration |
| The platform cannot receive the reported data | Confirm that the Publish topic configuration and platform subscription topics are completely consistent; Check if the custom JSON template syntax is correct; Verify the reporting cycle parameters; View registration package heartbeat package configuration |
| Collect voltage and current at 0 | Check the voltage wiring; Check if the same terminal of the transformer wiring is connected and if the transformer buckle is securely fastened to the live wire |
**11 Application Scenarios**
Smart park energy consumption monitoring, factory workshop power distribution monitoring, distribution cabinet/secondary box electricity collection, smart HVAC energy consumption, smart agricultural greenhouse power distribution, smart environmental protection monitoring, as well as office buildings, shopping malls, hotels and other projects that require direct transmission of electrical parameters to their own third-party IoT platform.
**Supporting Service Description:**Shanghai DAQ-IoT Network Technology Co., Ltd. provides MQTT docking technology support, can assist in debugging third-party platform access, supports Firmware customized development, and supports transformer range customization.
**Product Highlights Review:**Native MQTT Protocol support, custom JSON reporting format, device direct transmission to customer specified third-party MQTT cloud platform, without the need for intermediate Gateway.