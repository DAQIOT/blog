<https://zhuanlan.zhihu.com/p/410586559>
1、 Main functional design
1.1 Power Supply Design
The device motherboard provides two power supply modes, namely DC12V power supply interface and lithium battery power supply interface. DC12V is the external power supply interface, and the lithium battery power supply interface is[low power mode](https://zhida.zhihu.com/search?content_id=179371688&content_type=Article&match_order=1&q=%E4%BD%8E%E5%8A%9F%E8%80%97%E6%A8%A1%E5%BC%8F&zhida_source=entity)The battery interface and device motherboard should be designed for low power consumption.
1.2 Analog input channel
Equipped with 1 channel of 4-20mA current signal analog data input, with an accuracy of 13 bits, supporting two-wire acquisition[Pressure transmitter](https://zhida.zhihu.com/search?content_id=179371688&content_type=Article&match_order=1&q=%E5%8E%8B%E5%8A%9B%E5%8F%98%E9%80%81%E5%99%A8&zhida_source=entity)Temperature transmitter data, providing external DC24V power supply.
1.3 RS485 communication channel
Equipped with one RS485 downlink communication channel, it can communicate with standard RS485 communication devices. This channel is both a device communication interface and a device configuration interface, and can complete parameter configuration through RS485.
1.4. External power supply capability of equipment
Provide 1 independent external power supply interface, which can be configured to provide 5~24V power supply to external devices.
1.5 Communication interface
Equipped with NB-[IOT](https://zhida.zhihu.com/search?content_id=179371688&content_type=Article&match_order=1&q=IOT&zhida_source=entity)The communication interface, communication module, and acquisition motherboard are designed separately and can be replaced with 4G or 5G communication modules.
1.6 Display screen interface
The motherboard should reserve a display interface.
1.7 Safety Protection
To modify device parameters, a username and password login are required.
2、 External power supply working mode (supporting MODBUS RTU and[MQTT](https://zhida.zhihu.com/search?content_id=179371688&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)Protocol）
The device network communication Real-time is online, and the communication cycle with the center can be set within 1-60 minutes. The Data Acquisition cycle can be independently set according to the Hardware requirements. The data upload method supports active data upload (MQTT Protocol) and passive call data upload (MODBUS RTU Protocol TCP connection), and the central software can interact with the device during the operation process. Active data upload method: When the terminal is powered externally, it adopts the Real-time online mode to upload data to the main station at regular intervals, with an upload cycle of 1-60 minutes that can be set.
3、 Lithium battery working mode (supports MQTT Protocol)
The communication method adopts intermittent sleep mode, and the data upload mode adopts two modes: timed active upload and alarm active upload. The device should have external wake-up function, and after wake-up, it can start data upload once.
3.1. Scheduled active upload mode
The upload time interval can be set, and the device completes data upload at a fixed time interval. The device should have its own clock module, which can achieve hourly data upload. After the device wakes up, it starts external power supply and supplies power to external pressure transmitters, flow meters, and other devices to complete Data Acquisition.
3.2. Abnormal Active Upload Mode
Alarm upper and lower limits can be set for the collected data. If abnormal data is detected during the Data Acquisition process, communication can be actively awakened to complete data upload. The device Data Acquisition cycle and device data upload cycle can be flexibly set.
4、 Other requirements
The device should support remote parameter modification and support RS485FOTA.
MQTT Protocol should support access[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=179371688&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)。