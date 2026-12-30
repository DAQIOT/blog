<https://zhuanlan.zhihu.com/p/538886553>
Traditional transformers, usually with current interfaces and analog signals, are not convenient for integration with microcontrollers PLC、 Computers and other digital systems are directly connected for communication. It is urgent to increase the conversion module and design a current transformer with RS485 communication function to reduce costs and improve technical convenience.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/18/18602461d50643a6.jpg)
DAQ-GP-CT485 open-ended current transformer is a digital acquisition IoT (DAQ)-[IOT](https://zhida.zhihu.com/search?content_id=207885891&content_type=Article&match_order=1&q=IOT&zhida_source=entity)）A current transformer (Sensor) has been launched that can convert AC analog signals into 485 digital signals. The product is equipped with a 32-bit ARM series MCU and high-precision measurement chip, and a multi-point calibrated current conversion module. It has the characteristics of high accuracy and fast response. DAQ-GP-CT485 can connect with commonly usedData AcquisitionandGatewayin the market[DTU](https://zhida.zhihu.com/search?content_id=207885891&content_type=Article&match_order=1&q=DTU&zhida_source=entity)The programmable logic controller (PLC) and the upper computer directly exchange data.
Widely used in AC motors, lighting equipment, air compressors, heating, ventilation, and air conditioning systems, building self-control systems, equipment OEE start-up rates Industrial Internet， Current monitoring and collection scenarios for rural power grid renovation projects and other scenarios.
## **1** **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## **2** **Product Features**
**Definition of Line Sequence**
**red**:+12V **black**：GND **Yellow**：485A **white**：485B
**Line length**Default 1 meter
**Collection characteristics**
Current detection range: AC 0.2A-100A, other large range transformers can be customized
**Electrical Characteristics**
Power supply mode: 5~24V DC
Working power consumption: 0.5W
Working frequency: 50-60Hz
**Communication characteristics**
Transmission method: RS485
Communication Protocol: Modbus RTU
**structural characteristics**
Material: ABS plastic (shell)
Installation method: snap on installation
**Working environment**
Temperature range of -20 ° C to 70 ° C
**storage environment**
Temperature -20 ° C to 80 ° C
## **3** **Core advantages of the product**
Ø Adopting high-precision measuring chips, with high measurement accuracy
Ø Open and close design, easy to install
Easy installation, fast deployment, and assistance in the rapid implementation of theIoTproject
## **4** **Modubus Communication Protocol Description**
## **4.1** **Serial communication parameters**
Baud rate: 9600 Data bits: 8 Check: NONE Stop bit: 1
## **4.2** **Function code definition**
The upper computer reads data or receives alarm data using the 03 function code.
The upper computer controls the lower computer equipment (transformer) using the 06 function code.
## **4.3** **Definition of Register Point Table**
**Register table:**
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Serial number | register address | Explanation | Read/Write | data type |
| 1 | 0x01 | Device address (default 1) | Read/Write | 16 bits |
| 2 | 0x02 | Sensor Data high 16 bits | read | 16 bits |
| 3 | 0x03 | Sensor Data low 16 bits | read | 16 bits |
| 4 | 0x04 | Baud rate | Read/Write | 16 bits |
| 5 | 0x05 | retain |  | 16 bits |
| 6 | 0x06 | retain |  | 16 bits |
| 7 | 0x07 | retain |  | 16 bits |
## **4.4** **Example of Communication Message**
Example:
Host reads Sensor value:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Device address | function code | Register address high 8 bits | Register address low 8 bits | Read the top 8 bits of the register number | Read the lower 8 bits of the register number | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x03 | 0x00 | 0x01 | 0x00 | 0x02 | 0x95 | 0xCB |
|  |  |  |  |  |  |  |  |
Return data from the machine:
|  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| Device address | function code | byte count | Register value [31:24] | Register value [23:16] | Register value [15:8] | Register value [7:0] | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x03 | 0x04 | 0x00 | 0x00 | 0x27 | 0x10 | 0xE0 | 0x0F |
The register value is 0x000002710, represented in decimal as 10000. Assuming[Communication Transformer](https://zhida.zhihu.com/search?content_id=207885891&content_type=Article&match_order=1&q=%E4%BA%A4%E6%B5%81%E4%BA%92%E6%84%9F%E5%99%A8&zhida_source=entity)If the range is 0-100A, the current at this time is 100A.
**Modify device address:**(Change 0x01 to 0x02)
Host sends:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Device address | function code | Register address high 8 bits | Register address low 8 bits | Register value high by 8 bits | Register value high by 8 bits | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x06 | 0x00 | 0x00 | 0x00 | 0x02 | 0x08 | 0x0B |
Return data from the machine:
Return the current device address from the opportunity, and the new address will only take effect after the slave replies.
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Device address | function code | Register address high 8 bits | Register address low 8 bits | Register value high by 8 bits | Register value high by 8 bits | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x06 | 0x00 | 0x00 | 0x00 | 0x01 | 0x48 | 0x0A |
**Modify baud rate:**(Change 9600 to 1200)
Host sends:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Device address | function code | Register address high 8 bits | Register address low 8 bits | Register value high by 8 bits | Register value high by 8 bits | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x06 | 0x00 | 0x04 | 0x00 | 0x02 | 0x49 | 0xCA |
Return data from the machine:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Device address | function code | Register address high 8 bits | Register address low 8 bits | Register value high by 8 bits | Register value high by 8 bits | CRC high 8 bits | CRC low 8 bits |
| 0x01 | 0x06 | 0x00 | 0x04 | 0x00 | 0x02 | 0x49 | 0xCA |
(Note: The baud rate set will only take effect after the device is powered on again. Change back to 9600 host and send 01 06 00 04 00 05 08)
**Baud rate register (0x04) value description:**
|  |  |  |
| --- | --- | --- |
| register address | register value | Attribute (baud rate) |
| 0x04 | 0x00 | 300 |
| 0x01 | 600 |
| 0x02 | 1200 |
| 0x03 | 2400 |
| 0x04 | 4800 |
| 0x05 (factory default value) | 9600 |
| 0x06 | 19200 |
| 0x07 | 38400 |
| 0x08 | 43000 |
| 0x09 | 56000 |
| 0x0a | 57600 |
| 0x0b | 115200 |
If the baud rate is set beyond the range, the slave will return the current register value without changing the baud rate.
## **5** **Application Cases**
Textile factory production equipment current Data Acquisition
In this case, 4G wireless open communication Sensor is used for current Data Acquisition, and the data is displayed on the cloud platform through web pages app、 Access and view data through WeChat mini programs and other means.
**[Reference material download link](https://link.zhihu.com/?target=https%3A//item.taobao.com/item.htm%3Fspm%3Da2126o.success.0.0.74954831vcHCp3%26id%3D677778480049)**