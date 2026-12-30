<https://zhuanlan.zhihu.com/p/697945851>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/05/0510e99ced622393.jpg)
**Overview**
[SC-GP-CT485](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=SC-GP-CT485&zhida_source=entity)Open type current transformer is[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)A current transformer (Sensor) has been launched that can convert AC analog signals into 485 digital signals. The product comes with a built-in 32-bit converter[ARM series MCU](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=ARM%E7%B3%BB%E5%88%97+MCU&zhida_source=entity)A current conversion module with high-precision measurement chips and multi-point calibration. It has the characteristics of high accuracy and fast response. SC-GP-CT485 can be compared with commonly usedData AcquisitionandGatewayin the market[DTU](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=DTU&zhida_source=entity)The programmable logic controller (PLC) and the upper computer directly exchange data.
This product is widely used in AC motors, lighting equipment, air compressors, heating, ventilation, and air conditioning systems, building self-control systems, equipment OEE start-up rates Industrial Internet， Current monitoring and collection scenarios for rural power grid renovation projects and other scenarios.
**2. Service concept**
**Our company solemnly promises:**
* You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
* For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
* Free consultation service forIoTsolution!
**3. Product Features**
**Definition of Line Sequence**
**red**:+12V **black**：GND **Yellow**：485 A **white**：485B
**Line length**Default 1 meter
**Collection characteristics**
* Current detection range: AC 0.2A-100A, other large range transformers can be customized
**Electrical Characteristics**
* Power supply mode: 5~24V DC
* Working power consumption: 0.5W
* Working frequency: 50-60Hz
**Communication characteristics**
* Transmission method: RS485
* Communication Protocol: [Modbus RTU](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)
**structural characteristics**
* Material:[ABS plastic](https://zhida.zhihu.com/search?content_id=243229390&content_type=Article&match_order=1&q=ABS%E5%A1%91%E6%96%99&zhida_source=entity)(Shell)
* Installation method: snap on installation
**Working environment**
* Temperature -20 ° C to 70 ° C
**storage environment**
* Temperature -20 ° C to 80 ° C
**4. Core advantages of the product**
* Using high-precision measuring chips, with high measurement accuracy
* Open and close design, easy to install
* Easy installation, quick deployment, helping the IoT project to land quickly
**5. Modubus Communication Protocol Description**
5.1 **Serial communication parameters**
Baud rate: 9600 Data bits: 8 Check: NONE Stop bit: 1
5.2 **Function code definition**
The upper computer reads data or receives alarm data using the 03 function code.
The upper computer controls the lower computer equipment (transformer) using the 06 function code.
5.3 **Definition of Register Point Table**
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Serial number | register address | Parameter meaning | Read and write properties (R/W) | data format |
| 1 | 0x01 | Current high 16 bits | R | Unsigned int (32-bit unsigned integer) |
| 2 | 0x02 | Current low 16 bits | R |
5.4 **Example of Communication Message**
Collect current data from device 01
|  |
| --- |
| Host request message |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| address code | function code | starting address | Register number | CRC verification code |
| high byte | low byte | high byte | low byte | high byte | low byte |
| 0x01 | 0x03 | 0x00 | 0x00 | 0x00 | 0x02 | 0xC4 | 0x0B |
|  |
| --- |
| Slave response message |
| 1 | 2 | 3 | 4 5 | 6 7 | 8 | 9 |
| address code | function code | byte count | register data | CRC check code |
| high byte | low byte | high byte | low byte |
| 0x01 | 0x03 | 0x04 | 0x00 0x03 | 0x00 0x72 | 0x8A | 0x16 |
Data analysis explanation: The first bit is the device address of the response message, and the fourth, fifth, sixth, and seventh bits are the collected 32-bit current data (hexadecimal 0x00030071 equals decimal 196722 with an accuracy of 0.0001 (A), corresponding to current 19.6722 (A), and the eighth and ninth bits are CRC check bits.
6、 **Application Cases**
**​**Textile factory production equipment current Data Acquisition
In this case, 4G wireless open communication Sensor is used for current Data Acquisition, and the data is displayed on the cloud platform through web pages app、 Access and view data through WeChat mini programs and other means.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/9069d8920f9fc669.jpg)