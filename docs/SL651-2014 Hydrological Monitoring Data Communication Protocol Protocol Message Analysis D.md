<https://zhuanlan.zhihu.com/p/7809401427>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
[DAQ for IIOT](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity)TheData Acquisitionsystem is a set of systems that run on theEdge Computingmachine[Industry Gateway](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E7%BD%91%E5%85%B3&zhida_source=entity)Or the device management software Data Acquisition on ordinary computers, mainly used for various industrial instruments and equipment[PLC](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=PLC&zhida_source=entity)Injection molding machine[CNC machine tool](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A&zhida_source=entity)Collect, control, store, analyze, and upload data. support[SL651](https://zhida.zhihu.com/search?content_id=250584609&content_type=Article&match_order=1&q=SL651&zhida_source=entity)Acquisition driver.
![图片](https://picx.zhimg.com/v2-af0f568cebe521b932b5125613972821_1440w.jpg)
Example of detailed message parsing:
Terminal sending (HEX encoding): uplink message
7E 7E 01 00 10 10 00 01 A0 00 32 00 2B 02 00 0C 20 07 24 17 23 49 F1 F1 00 10 10 00 01 48 F0 F0 20 07 24 17 23 20 19 00 01 30 22 19 00 00 40 39 23 00 00 05 50 38 12 12 68 03 83 97
The following is message analysis:
**Header:**
Starting symbol 7E 7E
Central Station Address 01
Remote telemetry station address 00 10 00 01
Password A0 00
Function code 32
Upward sign and text length 00 2B
Message initiator 02
**Message body:**
Serial number 00 0C
Sent on 20 07 24 17 23 49, July 24, 2020 at 17:23:49
Address identifier F1 F1
Remote telemetry station address 00 10 00 01
Remote telemetry station classification code 48
Observation time symbol F0 F0
Observation time 20 07 24 17 23 July 24, 2020 17:23
The current rainfall is 13mm
Five minute rainfall 22 19 00 00 40 Five minute rainfall of 4mm
Water level 39 23 00 00 05 50 Water level is 0.550m
Voltage 38 12 68 Voltage is 12.68V
**Message terminator** 03
**Verification code** 83 97
Downlink message
7E 7E 00 10 10 00 01 01 A0 00 32 80 08 02 00 0C 20 07 24 17 23 49 06 DB 17
**Header:**
Starting symbol 7E 7E
Remote telemetry station address 00 10 00 01
Central Station Address 01
Password A0 00
Function code 32
Message downlink flag and length 80 08
Message initiator 02
**Message body**
Serial number 00 0C
Sent on 20 07 24 17 23 49 July 24, 2020 at 17:23:49
**Message end symbol** 06
**Verification code** DB 17