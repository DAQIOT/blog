<https://zhuanlan.zhihu.com/p/720934944>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)The editor daq iot would like to introduce the following content here, and sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2c/2c061e92cc07b993.jpg)
Welding machine controller network port collection point table:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7e/7e3e8f761094b104.jpg)
The project involves welding machine models:[siv32](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=siv32&zhida_source=entity) siv31
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/82/8226afdd9ff11038.jpg)
|  |  |  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PN | AN | AD | SR | RT | ED | FK | FB | TV | BV | PH | PL | EVENT |
| TT1 |  | vgHoldEnd |  | AX | Welding completion signal | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT2 |  | vgStartUpUnderway |  | AX | Starting up | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT3 |  | vgStep |  | AX | Step increase | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT4 |  | vgStepLast |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT5 |  | vgStepEnd |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT6 |  | vgAlarmCode |  | AX | alarm code | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT7 |  | vgMonitorData |  | AX | monitoring information | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT8 |  | vgTimerAlarmNotice |  | AX | Alarm information | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT9 |  | vgTimerNormal |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT10 |  | vgGPIO |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT11 |  | vgWithCurrent |  | AX | Current mode of controller | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT12 |  | vgMonitorCode |  | AX | [Monitoring code](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=%E7%9B%91%E6%8E%A7%E4%BB%A3%E7%A0%81&zhida_source=entity) | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT13 |  | vgPressure |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT14 |  | vgTipLifeEnd |  | AX | Electrode lifespan counting completed | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT15 |  | vsSeries |  | AX | Start the series | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT16 |  | vdTimerStartUp |  | AX | Start welding | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT17 |  | vdWeldMode |  | AX | Welding enablement | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT18 |  | vdAlarmReset |  | AX | Alarm reset | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT19 |  | vdStepReset |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT20 |  | vdStepChange |  | AX |  | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT21 |  | vdStepResetAll |  | AX | Step increase full series reset | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT22 |  | vdWeldWait |  | AX | Welding waiting | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT23 |  | vdMonitorChange |  | AX | Switch monitoring[Data pulse](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E8%84%89%E5%86%B2&zhida_source=entity)bit | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT24 |  | vdGPIO\_YY |  | AX | Active output | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT25 |  | vdGPIO\_WY |  | AX | Passive output | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT26 |  | vdTipLifeReset |  | AX | Reset electrode lifespan | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
| TT27 |  | vdTipLifeResetAll |  | AX | Reset electrode lifespan | 1 | 0 | 100 | 0 | 100 | 0 | 0 |
Universal fieldbus communication components are used to expand welding controllers (such as the OBARA SIV31 series), enabling them to be easily and effectively integrated into users' industrial systems[Fieldbus network](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=%E7%8E%B0%E5%9C%BA%E6%80%BB%E7%BA%BF%E7%BD%91%E7%BB%9C&zhida_source=entity)With the help of the industrial fieldbus network, users can conveniently and efficiently control the welding controller, such as selecting welding processes, starting welding, handling exceptions, etc., and can obtain its operating status through Real-time. support [PROFINET](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=PROFINET&zhida_source=entity)、PROFIBUS、Ethernet/IP、[DeviceNet](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=DeviceNet&zhida_source=entity)、EtherCAT、 [POWERLINK](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=POWERLINK&zhida_source=entity)、 CC Link and so on, covering almost all mainstream industries[Fieldbus and Industrial Ethernet](https://zhida.zhihu.com/search?content_id=248338157&content_type=Article&match_order=1&q=%E7%8E%B0%E5%9C%BA%E6%80%BB%E7%BA%BF%E4%B8%8E%E5%B7%A5%E4%B8%9A%E4%BB%A5%E5%A4%AA%E7%BD%91&zhida_source=entity)
**SWAQ welding Data Acquisition network interface**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ba/ba2f0b53fa16b1d2.jpg)
Average current value 0-102.3 kA 0.1 kA
The current value of the first section is 0-102.3 kA and 0.1 kA
The current value of the second section is 0-102.3 kA and 0.1 kA
The current value of the third section is 0-102.3 kA and 0.1 kA
4 peak current values 0-102.3 kA 0.1 kA
\*Note:
During welding, the voltage value ranges from 0 to 1023 V and the intermediate frequency control defaults to (0)
6 flow ratio 0-100% 1%
7 power on time 0-1023 cyc 1 cyc \* note
8 Startup Series 01~255 1
The current value of the fourth segment is 0-102.3 kA and 0.1 kA
The current value of the 5th segment is 0-102.3 kA and 0.1 kA
Section 6: Current Value 0-102.3 kA 0.1 kA
The current value of the 7th section of 12 is 0-102.3 kA and 0.1 kA
The current value of the 8th section of 13 is 0-102.3 kA and 0.1 kA
The current value of the 9th section of 14 is 0-102.3 kA and 0.1 kA
The current value of the 10th segment is 0-102.3 kA and 0.1 kA