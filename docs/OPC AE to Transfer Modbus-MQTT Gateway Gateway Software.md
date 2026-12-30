<https://zhuanlan.zhihu.com/p/2071289695712162613>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data acquisition solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
========================================
## [OPC AE](https://zhida.zhihu.com/search?content_id=281277367&content_type=Article&match_order=1&q=OPC+AE&zhida_source=entity) MQTT Gateway - Instructions for Use
### Version Information
If you need the official version of OPC AE to MQTT Gateway - TEST VERSION (Expires: 2026-05-10), please contact technical support.
### Functional Description
This program serves as an OPC AE client and connects to an OPC AE Server (such as [KEPServerEX](https://zhida.zhihu.com/search?content_id=281277367&content_type=Article&match_order=1&q=KEPServerEX&zhida_source=entity)）Receive alarm events, convert them to JSON format, and publish them to the Broker through MQTTProtocol.
### Runtime environment
[Operating System] Windows 10/Windows 11 (64 bit)
This program requires connecting to an OPC AE Server, for example:
* KEPServer EX V5/V6 (recommended)
* Other servers that support OPC AE interface
OPC Core Components are already installed (usually automatically installed when KEPServer EX is installed), and there is no need to register additional DLLs or copy files
An MQTT Broker is required to receive data, for example:
* [Mosquitto](https://zhida.zhihu.com/search?content_id=281277367&content_type=Article&match_order=1&q=Mosquitto&zhida_source=entity)(Recommended)
* Other MQTT Brokers（[EMQX](https://zhida.zhihu.com/search?content_id=281277367&content_type=Article&match_order=1&q=EMQX&zhida_source=entity)、 VerneMQ, etc.)
### Program parameters
Usage:
```
ae2mqtt.exe [AEServerName] [AEServerIP] [MQTTHost] [MQTTPort]
```
Parameter description:
```
AEServerName   - OPC AE Server 的 ProgID
AEServerIP     - OPC AE Server 所在机器的 IP 地址
MQTTHost       - MQTT Broker 的 IP 地址或域名
MQTTPort       - MQTT Broker 的端口号
```
Default parameters (automatically used when running without parameters):
```
AEServerName = Kepware.KEPServerEX_AE.V6
AEServerIP   = 127.0.0.1
MQTTHost     = 127.0.0.1
MQTTPort     = 1883
```
Example:
```
# 使用默认参数（直接双击运行）
ae2mqtt.exe
# 指定参数
ae2mqtt.exe "Kepware.KEPServerEX_AE.V6" 127.0.0.1 192.168.1.100 1883
```
### MQTT Theme
The theme of the program release message is:
```
opcae/events
```
The message format is JSON, for example:
```
{
    "source": "Channel1.Device1.Temperature",
    "message": "温度过高报警",
    "severity": 500,
    "eventType": 4,
    "active": 1,
    "timestamp": "2026-04-22T14:30:00"
}
```
Field Description:
```
source    - 报警来源
message   - 报警消息
severity  - 严重等级 (0-1000)
eventType - 事件类型 (1=简单,2=跟踪,4=条件)
active    - 是否激活 (1=激活,0=已恢复)
timestamp - 事件发生时间
```
### log file
The program will generate log files during runtime:
```
opcae_mqtt.log
```
The log file and exe are located in the same directory, recording the running status and error information.
### Key configuration points for KEPServer EX
1. Ensure that the AE interface is enabled: Project → Properties → OPC AE → Check "Enable Alarms and Events (AE) Interface"
2. Create Alarm Condition: Create Area → Source → Condition in Alarms&Events, bind a Tag and set the trigger threshold
3. Start Runtime Service: The KEPServer EX icon in the system tray should be green
### Frequently Asked Questions (FAQ)
Q: Prompt "Failed to connect to OPC AE Server" A: Check if KEPServer EX is running and if the AE interface is enabled
Q: Prompt "MQTT connection failed" A: Check if MQTT Broker is running and if the address and port are correct
Q: The program can connect but cannot receive event A: Check if a valid Condition is configured in KEPServer EX and trigger an alarm
### Technical support
This program is a beta version and is valid until September 10, 2026. If you have any questions, please contact technical support.
========================================