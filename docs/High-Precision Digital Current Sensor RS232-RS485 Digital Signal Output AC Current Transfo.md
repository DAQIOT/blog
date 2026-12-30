<https://zhuanlan.zhihu.com/p/1899903641680314547>
as [IoTData Acquisition](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)  solution Professional provider, data acquisition IoT *Editor daq iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c8/c8c1cf3018934278.jpg)
DAQ-GP-CT485 split-core [Current transformer](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=%E7%94%B5%E6%B5%81%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity)  is a current sensor (transformer) launched by Shanghai DAQ-IoT Technology Co., Ltd. that can convert AC analog signals into 485 digital signals. The product has a built-in 32-bit ARM series MCU and [high-precision metering chip](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=%E9%AB%98%E7%B2%BE%E5%BA%A6%E8%AE%A1%E9%87%8F%E8%8A%AF%E7%89%87&zhida_source=entity) , a current conversion module calibrated at multiple points. It features high accuracy and fast response. SC-GP-CT485 can work with common data acquisition gateways,[DTU](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=DTU&zhida_source=entity) The programmable logic controller (PLC) and the upper computer directly exchange data.
This product is widely used in AC motors, lighting equipment, air compressors, heating, ventilation, and air conditioning systems, building self-control systems, equipment OEE start-up rates Industrial Internet， Current monitoring and collection scenarios for rural power grid renovation projects and other scenarios.
**Ordering specifications and selection**
**model**
**Feature Description**
DAQ-GP-CT4G
4G transmission, conventional 220V/12V power supply, default measurement range 0~100A, accuracy 0.01A. Suitable for situations with convenient power supply and high acquisition frequency
DAQ-LP-CT4G
4G transmission, powered by long-life lithium batteries, with a range of 1-3 years depending on the acquisition frequency, suitable for occasions with low acquisition frequency and inconvenient power supply.
DAQ-GP-EM4G
4G transmission, monitoring the line voltage and current of single-phase and three-phase equipment, and capable of calculating active power [apparent power](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity)  And power factor, operating frequency, active energy, etc
DAQ-GP-CTLoRa
No external power supply required, CT self powered, starting current 1A,[Lora wireless transmission](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=lora%E6%97%A0%E7%BA%BF%E4%BC%A0%E8%BE%93&zhida_source=entity)
**service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services **！！！(**=^\_^=**)**
For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
**Product Features**
**Definition of Line Sequence**
**red**:+12V  **black**：GND **Yellow**：485A **white**：485B
**Line length** Default 1 meter
**Collection characteristics**
* Current detection range: AC 0.2A-100A, other large range transformers can be customized
**Electrical Characteristics**
* Power supply mode: 5~24V DC
* Working power consumption: 0.5W
* Working frequency: 50-60Hz
**Communication characteristics**
* Transmission method: RS485
* Communication Protocol: [Modbus RTU](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)
**structural characteristics**
* Material: ABS plastic (shell)
* Installation method: snap on installation
**Working environment**
* Temperature -20 ° C to 70 ° C
**storage environment**
* Temperature -20 ° C to 80 ° C
**Core advantages of the product**
* Using high-precision measuring chips, with high measurement accuracy
* Open and close design, easy to install
* Easy installation, quick deployment, helping the IoT project to land quickly
**Modubus Communication Protocol Description**
**Serial communication parameters**
Baud rate: 9600 Data bits: 8 Check: NONE Stop bit: 1
**Function code definition**
The upper computer reads data or receives alarm data using the 03 function code.
The upper computer controls the lower computer equipment (transformer) using the 06 function code.
**Definition of Register Point Table**
**Register table:**
Serial number
register address
Explanation
Read/Write
data type
1
0x01
Device address (default 1)
Read/Write
16 bits
2
0x02
Sensor Data high 16 bits
read
16 bits
3
0x03
Sensor Data low 16 bits
read
16 bits
4
0x04
Baud rate
Read/Write
16 bits
5
0x05
retain
16 bits
6
0x06
retain
16 bits
7
0x07
retain
16 bits
**Example of Communication Message**
Example:
Host reads Sensor value:
1
2
3
4
5
6
7
8
Device address
function code
Register address high 8 bits
Register address low 8 bits
Read the top 8 bits of the register number
Read the lower 8 bits of the register number
CRC high 8 bits
CRC low 8 bits
0x01
0x03
0x00
0x01
0x00
0x02
0x95
0xCB
Return data from the machine:
1
2
3
4
5
6
7
8
9
Device address
function code
byte count
Register value [31:24]
Register value [23:16]
Register value [15:8]
Register value [7:0]
CRC high 8 bits
CRC low 8 bits
0x01
0x03
0x04
0x00
0x00
0x27
0x10
0xE0
0x0F
The register value is 0x000002710, represented in decimal as 10000. Assuming [Communication Transformer](https://zhida.zhihu.com/search?content_id=257065881&content_type=Article&match_order=1&q=%E4%BA%A4%E6%B5%81%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity)  If the range is 0-100A, the current at this time is 100A.
**Modify device address:** (Change 0x01 to 0x02)
Host sends:
1
2
3
4
5
6
7
8
Device address
function code
Register address high 8 bits
Register address low 8 bits
Register value high by 8 bits
Register value high by 8 bits
CRC high 8 bits
CRC low 8 bits
0x01
0x06
0x00
0x00
0x00
0x02
0x08
0x0B
Return data from the machine:
Return the current device address from the opportunity, and the new address will only take effect after the slave replies.
1
2
3
4
5
6
7
8
Device address
function code
Register address high 8 bits
Register address low 8 bits
Register value high by 8 bits
Register value high by 8 bits
CRC high 8 bits
CRC low 8 bits
0x01
0x06
0x00
0x00
0x00
0x01
0x48
0x0A
**Modify baud rate:** (Change 9600 to 1200)
Host sends:
1
2
3
4
5
6
7
8
Device address
function code
Register address high 8 bits
Register address low 8 bits
Register value high by 8 bits
Register value high by 8 bits
CRC high 8 bits
CRC low 8 bits
0x01
0x06
0x00
0x04
0x00
0x02
0x49
0xCA
Return data from the machine:
1
2
3
4
5
6
7
8
Device address
function code
Register address high 8 bits
Register address low 8 bits
Register value high by 8 bits
Register value high by 8 bits
CRC high 8 bits
CRC low 8 bits
0x01
0x06
0x00
0x04
0x00
0x02
0x49
0xCA
(Note: The baud rate set will only take effect after the device is powered on again. Change back to 9600 host and send 01 06 00 04 00 05 08)
**Baud rate register (0x04) value description:**
register address
register value
Attribute (baud rate)
0x04
0x00
300
0x01
600
0x02
1200
0x03
2400
0x04
4800
0x05 (factory default value)
9600
0x06
19200
0x07
38400
0x08
43000
0x09
56000
0x0a
57600
0x0b
115200
If the baud rate is set beyond the range, the slave will return the current register value without changing the baud rate.
**Application Cases**
Textile factory production equipment current Data Acquisition
In this case, 4G wireless open communication Sensor is used for current Data Acquisition, and the data is displayed on the cloud platform through web pages app、 Access and view data through WeChat mini programs and other means.