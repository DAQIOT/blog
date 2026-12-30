<https://zhuanlan.zhihu.com/p/687625833>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/50b79df54b2ec763.jpg)
[Open trigger state Sensor](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=%E5%BC%80%E5%8F%A3%E5%BC%8F%E8%A7%A6%E5%8F%91%E7%8A%B6%E6%80%81%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)By using the principle of electromagnetic induction, the large current on the primary side is converted into a small current on the secondary side, which is then used for current monitoring. ThisSensorcan sensitively detect the magnitude of the line current. It has a wide range of shapes, a wide measurement current range, high-quality magnetic core materials, and an open close structure, making it easy to install. It is used for current monitoring and collection in scenarios such as AC motors, lighting equipment, air compressors, heating and ventilation and air conditioning devices, building self-control systems, industrial urban networks, and rural network renovation projects.
Technical Specifications:
[Transformer probe](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=%E4%BA%92%E6%84%9F%E5%99%A8%E6%8E%A2%E5%A4%B4&zhida_source=entity)Structure: Open type
Main installation method: wall mounted or screw fastened transformer probe installation method: suspended installation;
Collection type: DC/AC optional;
Current range: 0~1000A Optional:
Output interface: RS485
Typical application: Shutdown monitoring system for well shutdown, equipment on/off monitoring system
[SC-GP-CT485](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=SC-GP-CT485&zhida_source=entity)Open ended current transformer is a type of device launched byShanghai DAQ-IoTTechnology Co., Ltd., which can convert AC analog signals into 485 digital signals[Current Sensor](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=%E7%94%B5%E6%B5%81%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)(Transformer), the product has built-in 32-bit[ARM series MCU](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=ARM%E7%B3%BB%E5%88%97+MCU&zhida_source=entity)A current conversion module with high-precision measurement chips and multi-point calibration. It has the characteristics of high accuracy and fast response. SC-GP-CT485 can be compared with commonly usedData AcquisitionandGatewayin the market[DTU](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=DTU&zhida_source=entity)Programmable Logic Controller (PLC)[host computer](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)Directly engage in data exchange.
This product is widely used in AC motors, lighting equipment, air compressors, heating, ventilation, and air conditioning systems, building self-control systems, equipment OEE start-up rates Industrial Internet， Current monitoring and collection scenarios for rural power grid renovation projects and other scenarios.
2. Service concept
Our company solemnly promises:
You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! ( =^\_^= )
For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
3. Product Features
Definition of Line Sequence
Red:+12V Black: GND Yellow: 485 A White: 485B
Line length: default 1 meter
Collection characteristics
Current detection range: AC 0.2A-100A, other large range transformers can be customized
Electrical Characteristics
Power supply mode: 5~24V DC
Working power consumption: 0.5W
Working frequency: 50-60Hz
Communication characteristics
Transmission method: RS485
Communication Protocol: [Modbus RTU](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)
structural characteristics
Material: ABS plastic (shell)
Installation method: snap on installation
Working environment
Temperature -20 ° C to 70 ° C
storage environment
Temperature -20 ° C to 80 ° C
4. Core advantages of the product
Using high-precision measuring chips, with high measurement accuracy
Open and close design, easy to install
Easy installation, quick deployment, helping the IoT project to land quickly
5. Modubus Communication Protocol Description
5.1 Serial Communication Parameters
Baud rate: 9600 Data bits: 8 Check: NONE Stop bit: 1
5.2 Function code definition
The upper computer reads data or receives alarm data using the 03 function code.
The upper computer controls the lower computer equipment (transformer) using the 06 function code.
5.3 Definition of Register Point Table
Serial number
register address
Parameter meaning
Read and write properties (R/W)
data format
1
0x01
Current high 16 bits
R
unsigned int
(32-bit unsigned integer)
2
0x02
Current low 16 bits
R
5.4 Example of Communication Messages
Collect current data from device 01
Host request message
1
2
3
4
5
6
7
8
address code
function code
starting address
Register number
[CRC](https://zhida.zhihu.com/search?content_id=240935705&content_type=Article&match_order=1&q=CRC&zhida_source=entity)Verification code
high byte
low byte
high byte
low byte
high byte
low byte
0x01
0x03
0x00
0x00
0x00
0x02
0xC4
0x0B
Slave response message
1
2
3
4 5
6 7
8
9
address code
function code
byte count
register data
CRC check code
high byte
low byte
high byte
low byte
0x01
0x03
0x04
0x00 0x03
0x00 0x72
0x8A
0x16
Data analysis explanation: The first bit is the device address of the response message, and the fourth, fifth, sixth, and seventh bits are the collected 32-bit current data (hexadecimal 0x00030071 equals decimal 196722 with an accuracy of 0.0001 (A), corresponding to current 19.6722 (A), and the eighth and ninth bits are CRC check bits.
6. Application Cases
Textile factory production equipment current Data Acquisition
In this case, 4G wireless open communication Sensor is used for current Data Acquisition, and the data is displayed on the cloud platform through web pages app、 Access and view data through WeChat mini programs and other means.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/9069d8920f9fc669.jpg)