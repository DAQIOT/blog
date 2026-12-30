<https://zhuanlan.zhihu.com/p/704096648>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/03/032cd76ca3067a54.jpg)
**Version Description**
|  |  |  |
| --- | --- | --- |
| version number | date | Content |
| 1.0.0 | 2020-9-23 | Initial version released |
| 1.0.1 | 2020-9-28 | modify[heartbeat frame](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%B8%A7&zhida_source=entity)Sending logic: Change to device initiating server receiving reply, add 4 pairs of commands: report voltage data/report current data/report electricity data/report power data/respond |
| 1.0.2 | 2020-9-29 | Add current, voltage, electricity, power data reporting instructions for[CH4](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=CH4&zhida_source=entity)Protocol supports the addition of content related to device numbers |
| 1.0.3 | 2020-10-10 | Modify the heartbeat frame content, add device ID Firmware version and the latest Firmware information |
| 1.0.4 | 2021-9-17 | Modified the example explanation of the command header |
| 1.0.5 | 2021-9-24 | Explanation of adding device version number (as agreed) |
## **appointment:**
1. Unless otherwise specified, the data type of this Protocol is uniformly as follows:[HEX format](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=HEX%E6%A0%BC%E5%BC%8F&zhida_source=entity)The data arrangement is unified to the small end mode.
2. Communication between servers and devices adopts TCP long connection method
3. Equipment code annotation: Unique equipment code (H high voltage L low voltage, the first 1 after the letter represents the batch, 00000 1 represents the equipment code, and the code is calculated cumulatively)
Format: High Voltage: H1000001
Low voltage: L10000001
The calculation method for the device version number is as follows:
#define MAKE\_VERSION(majoy,minor,sub) ((majoy<<11) | (minor<<4) | sub)
**1.1.** **Command format**
2. **Command sending format**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Command Head | Command address | Parameter length | Parameter content | checksum | Command Tail |
| 8bit | 8bit | 8bit | 16bit |  | 8bit | 8bit |
| 4e | 48 | 0～255 | 0~4096 | Refer to the command content |  | AA |
3. **Command return format**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Command Head | Command address | Parameter length | Parameter content | checksum | Command Tail |
| 8bit | 8bit | 8bit | 16bit |  | 8bit | 8bit |
| 4e | 48 | 0～255 | 0~4096 | Refer to the command content |  | AA |
**Note:**
**1 . The sum check is the arithmetic sum of the frame header, address, parameter length, and parameter content, and the result is kept as one byte**
**2. Parameter length only refers to the length of the parameter content and does not include other fields**
**2.1 Command List**
|  |  |  |  |
| --- | --- | --- | --- |
| Command Name | Command address | Send and send | Recipient |
| [Device login to server](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E8%AE%BE%E5%A4%87%E7%99%BB%E5%BD%95%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity) | 0 | equipment | server |
| Confirm login to the server | 1 | server | equipment |
| heartbeat frame | 2 | equipment | server |
| [Heartbeat frame response](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%B8%A7%E5%BA%94%E7%AD%94&zhida_source=entity) | 3 | server | equipment |
| Report voltage data | 4 | equipment | server |
| [Confirmation of voltage data reporting](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E7%94%B5%E5%8E%8B%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5%E7%A1%AE%E8%AE%A4&zhida_source=entity) | 5 | server | equipment |
| Report current data | 6 | equipment | server |
| [Confirmation of current data reporting](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E7%94%B5%E6%B5%81%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5%E7%A1%AE%E8%AE%A4&zhida_source=entity) | 7 | server | equipment |
| Report electricity data | 8 | equipment | server |
| [Confirmation of Electricity Data Reporting](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E7%94%B5%E9%87%8F%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5%E7%A1%AE%E8%AE%A4&zhida_source=entity) | 9 | server | equipment |
| Report power data | 10 | equipment | server |
| [Confirmation of power data reporting](https://zhida.zhihu.com/search?content_id=244596421&content_type=Article&match_order=1&q=%E5%8A%9F%E7%8E%87%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5%E7%A1%AE%E8%AE%A4&zhida_source=entity) | 11 | server | equipment |
|  |  |  |  |
**2.1 Command Content**
l **Device login to server** **(Command address: 0)** **Length: 10)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 2 | Uint16 | software version |
| 2 | Uint16 | Hardware version |
Command example:
Frame header address length, voltage version, batch version, equipment number, software version Hardware, version verification, frame tail
Sent: 4E 48 00 0A 00 01 00 00 01 00 01 00 01 00 01 00 A4 AA
Note:
1. Due to the use of small end mode, the data is arranged in the lower order, for example, 0A 00 representing length is actually 0x000A=10 bytes, and device number 01000000 is actually 0x00000001=1. Unless otherwise specified, all fields in this Protocol are subject to this instruction
2. Subsequent commands will not be given as separate examples. If there are any issues, please refer to this example
l **Device login server confirmation** **(Command Address: 1 Length: 4)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 4 | Uint32 | Reserved bytes |
l **Heartbeat frame (command address: 2)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 2 | Uint16 | software version |
| 2 | Uint16 | Hardware version |
l **Heartbeat frame response** **(Command address: 3)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Uint8 | year |
| 1 | Uint8 | moon |
| 1 | Uint8 | day |
| 1 | Uint8 | time |
| 1 | Uint8 | minute |
| 1 | Uint8 | second |
| 2 | Uint16 | Latest software version of the server |
|  |  |  |
Note:
1. This time is the server time, which can be skipped and sent to the device at will for device synchronization with the server time
To save device traffic, heartbeat frames should not be sent too frequently, and can be temporarily set to once every 1-2 minutes
If no response is received for three consecutive heartbeat frames, the server may consider the device disconnected and kick it off
l **Upload voltage data (command address: 4)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 1 | Uint8 | year |
| 1 | Uint8 | moon |
| 1 | Uint8 | day |
| 1 | Uint8 | time |
| 1 | Uint8 | minute |
| 1 | Uint8 | second |
| 1 | Uint8 | NB signal strength: 0~99 |
| 2 | Uint16 | Current transformer coefficient N |
| 2 | Uint16 | Current transformer coefficient M |
| 1 | Uint8 | Data reporting interval 1-15 |
| 4 | Float | Line voltage |
| 4 | Float | current coefficient |
| 4 | Float | battery voltage |
| 4 | Float | system voltage |
| 4 | Float | Sensor Voltage |
| 1 | Uint8 | Channel 1 | 0 unconnected 1: HNS0350A2: HNS0500A3 Other |
| 1 | Uint8 | Channel 2 |
| 1 | Uint8 | Channel 3 |
| 1 | Uint8 | Channel 4 |
| 60 | float | Voltage data of channel 1 in the first minute |
| … | … |
| float | Voltage data of channel 1 in the 15th minute |
| 60 | float | Voltage data of channel 2 in the first minute |
| … | … |
| float | Voltage data of channel 2 at the 15th minute |
| 60 | float | Voltage data of channel 3 in the first minute |
| … | … |
| float | Voltage data of channel 3 at the 15th minute |
| 60 | float | Voltage data of channel 4 in the first minute |
| … | … |
| float | Voltage data of channel 4 at the 15th minute |
**Note:**
**The default time interval for data reporting is tentatively set at 15. In the future, additional functions will be added to change the reporting time interval. If the interval changes, the corresponding length of the reported data should also be increased or decreased**
l **Confirmation of voltage data reporting** **(Command address: 5)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 4 | Uint32 | Reserved bytes |
l **Upload current data (command address: 6)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 1 | Uint8 | year |
| 1 | Uint8 | moon |
| 1 | Uint8 | day |
| 1 | Uint8 | time |
| 1 | Uint8 | minute |
| 1 | Uint8 | second |
| 1 | Uint8 | NB signal strength: 0~99 |
| 2 | Uint16 | Current transformer coefficient N |
| 2 | Uint16 | Current transformer coefficient M |
| 1 | Uint8 | Data reporting interval 1-15 |
| 4 | Float | Line voltage |
| 4 | Float | current coefficient |
| 4 | Float | battery voltage |
| 4 | Float | system voltage |
| 4 | Float | Sensor Voltage |
| 1 | Uint8 | Channel 1 | 0 unconnected 1: HNS0350A2: HNS0500A3 Other |
| 1 | Uint8 | Channel 2 |
| 1 | Uint8 | Channel 3 |
| 1 | Uint8 | Channel 4 |
| 60 | float | Current data of channel 1 in the first minute |
| … | … |
| float | Current data of channel 1 in the 15th minute |
| 60 | float | Current data of channel 2 in the first minute |
| … | … |
| float | Current data of channel 2 in the 15th minute |
| 60 | float | Current data of channel 3 in the first minute |
| … | … |
| float | Current data of channel 3 at the 15th minute |
| 60 | float | Current data of channel 4 in the first minute |
| … | … |
| float | Current data of channel 4 at the 15th minute |
**Note:**
**The default time interval for data reporting is tentatively set at 15. In the future, additional functions will be added to change the reporting time interval. If the interval changes, the corresponding length of the reported data should also be increased or decreased**
l **Confirmation of current data reporting** **(Command address: 7)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 4 | Uint32 | Reserved bytes |
l **Upload power data (command address: 8)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 1 | Uint8 | year |
| 1 | Uint8 | moon |
| 1 | Uint8 | day |
| 1 | Uint8 | time |
| 1 | Uint8 | minute |
| 1 | Uint8 | second |
| 1 | Uint8 | NB signal strength: 0~99 |
| 2 | Uint16 | Current transformer coefficient N |
| 2 | Uint16 | Current transformer coefficient M |
| 1 | Uint8 | Data reporting interval 1-15 |
| 4 | Float | Line voltage |
| 4 | Float | current coefficient |
| 4 | Float | battery voltage |
| 4 | Float | system voltage |
| 4 | Float | Sensor Voltage |
| 1 | Uint8 | Channel 1 | 0 unconnected 1: HNS0350A2: HNS0500A3 Other |
| 1 | Uint8 | Channel 2 |
| 1 | Uint8 | Channel 3 |
| 1 | Uint8 | Channel 4 |
| 60 | float | Channel 1's 1st minute battery data |
| … | … |
| float | Channel 1's 15th minute battery data |
| 60 | float | Channel 2 1st minute volume data |
| … | … |
| float | Channel 2's 15th minute battery data |
| 60 | float | Channel 3 1st minute battery data |
| … | … |
| float | Channel 3's 15th minute battery data |
| 60 | float | Channel 4 1st minute battery data |
| … | … |
| float | Channel 4's 15th minute battery data |
**Note:**
**The default time interval for data reporting is tentatively set at 15. In the future, additional functions will be added to change the reporting time interval. If the interval changes, the corresponding length of the reported data should also be increased or decreased**
l **Confirmation of Electricity Data Reporting** **(Command Address: 9)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 4 | Uint32 | Reserved bytes |
l **Upload power data (command address: 10)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 1 | Char | Low voltage version: L High voltage version: H |
| 1 | Uint8 | Equipment Batch Version: 1-255 |
| 4 | Uint32 | Equipment Number |
| 1 | Uint8 | year |
| 1 | Uint8 | moon |
| 1 | Uint8 | day |
| 1 | Uint8 | time |
| 1 | Uint8 | minute |
| 1 | Uint8 | second |
| 1 | Uint8 | NB signal strength: 0~99 |
| 2 | Uint16 | Current transformer coefficient N |
| 2 | Uint16 | Current transformer coefficient M |
| 1 | Uint8 | Data reporting interval 1-15 |
| 4 | Float | Line voltage |
| 4 | Float | current coefficient |
| 4 | Float | battery voltage |
| 4 | Float | system voltage |
| 4 | Float | Sensor Voltage |
| 1 | Uint8 | Channel 1 | 0 unconnected 1: HNS0350A2: HNS0500A3 Other |
| 1 | Uint8 | Channel 2 |
| 1 | Uint8 | Channel 3 |
| 1 | Uint8 | Channel 4 |
| 60 | float | Power data of channel 1 in the first minute |
| … | … |
| float | Power data of channel 1 in the 15th minute |
| 60 | float | Power data of channel 2 in the first minute |
| … | … |
| float | Power data of channel 2 in the 15th minute |
| 60 | float | Power data of channel 3 in the first minute |
| … | … |
| float | Power data of channel 3 in the 15th minute |
| 60 | float | Power data of channel 4 in the first minute |
| … | … |
| float | Power data of channel 4 at the 15th minute |
**Note:**
**The default time interval for data reporting is tentatively set at 15. In the future, additional functions will be added to change the reporting time interval. If the interval changes, the corresponding length of the reported data should also be increased or decreased**
l **Confirmation of power data reporting** **(Command address: 11)**
|  |  |  |
| --- | --- | --- |
| Parameter length | parameter type | Parameter Description |
| 4 | Uint32 | Reserved bytes |