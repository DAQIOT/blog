<https://zhuanlan.zhihu.com/p/18427644479>
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
1. In[Data Collection Gateway](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%BD%91%E5%85%B3&zhida_source=entity)On the website[IEC104](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=IEC104&zhida_source=entity)Configure the above parameters on the forwarding parameter configuration page. Configure each forwarding device separately for telemetry in the IEC104 forwarding queue[teleindication](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=%E9%81%A5%E4%BF%A1&zhida_source=entity)The relative position of remote control and remote adjustment.
Sort the internal relative positions of each device according to other table descriptions. The data of Huawei's self-developed equipment and supported devices such as electricity meters and environmental monitoring instruments are provided uniformly by this interface description; If third-party devices are connected in the form of custom devices, they will be provided by the on-site SmartLogger Custom Device Configuration Table.
2. When there is no configuration, only the data of the Logger array is forwarded by default. Remote signaling 1-50, telemetry 1-50, remote control 1-10, remote adjustment 1-10
All parameters of other devices default to 0~0
3. By default configuration, automatic allocation is based on the slave address. The default Logger is the same as above, while other devices default to 50 remote signaling, 50 telemetry, 5 remote control, and 5 remote adjustment. Devices with addresses exceeding 80 will no longer be assigned.
4. Calculation method for information point address:
Remote signaling: (0x0001-1)+(Starting address of remote signaling point -1)+Remote signaling serial number
Telemetry: (0x4001-1)+(telemetry point number start address -1)+telemetry serial number
Remote Control: (0x6001-1)+(Remote Control Point Starting Address -1)+Remote Control Serial Number
Remote adjustment: (0x6201-1)+(Remote adjustment point start address -1)+Remote adjustment serial number
5. The remote control command is divided into two steps, pre-set first and then executed.
6. By default, data collection Gateway supports data from 81 devices (including data collection IoT itself). When the number of devices exceeds 81, the number of point numbers for all or part of the devices needs to be reduced to make the total point number ≤ 4096. When the device address exceeds 80, manual configuration is required.
7. When the number of inverter remote signaling or telemetry information points is greater than 50, if the data acquisition default configuration forwarding table needs to be used, the remote signaling default segment interval or telemetry default segment interval needs to be modified to include the number of inverter remote signaling or telemetry information points in the remote signaling or telemetry default interval.
8. When the remote signaling status is "grid connected", if the inverter is in "inspection" or "IV scanning", the response time when receiving grid dispatch will be delayed compared to the normal grid connected state.
Telemetry and remote signaling
DC input total current system locked state
DC input total power DI1 status
Phase A current DI2 status of the power grid
State of phase B current DI3 in the power grid
State of phase C current DI4 in the power grid
Output total active power DI5 status
Output total[reactive power](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=%E6%97%A0%E5%8A%9F%E5%8A%9F%E7%8E%87&zhida_source=entity) DI6 status
[power factor](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=%E5%8A%9F%E7%8E%87%E5%9B%A0%E6%95%B0&zhida_source=entity) DI7 status
Daily power generation DI8 status
Accumulated active power dispatch instruction exception 1
Inverter efficiency active scheduling instruction exception 2
Total CO2 emission reduction active dispatch instruction exception 3
Active power regulation feedback active scheduling instruction abnormality 4
Reactive power regulation feedback reactive power scheduling instruction abnormality 1
Active power regulation upper limit and reactive power dispatch instruction abnormality 2
Reactive power regulation upper limit, reactive power dispatch instruction abnormal 3
Reactive power regulation lower limit reactive power dispatch instruction abnormal 4
Abnormal feedback of weekly electricity meter data
Monthly power generation total circuit breaker disconnected
Annual power generation cube anomaly
Daily power generation duration equipment address conflict
Fault in the rated capacity lightning arrester of the array
Matrix inverter status (Xinjiang) custom alarm 1
Matrix inverter status (Ningxia) custom alarm 2
Grid AB[line voltage](https://zhida.zhihu.com/search?content_id=252707639&content_type=Article&match_order=1&q=%E7%BA%BF%E7%94%B5%E5%8E%8B&zhida_source=entity) Custom Alarm 3
Customized alarm 4 for BC line voltage in the power grid
Customized voltage alarm for power grid BC line 5
Backup custom alarm 6
Backup custom alarm 7
Backup custom alarm 8
Backup array inverter startup
Backup array inverter shutdown
Backup 24V power supply failure