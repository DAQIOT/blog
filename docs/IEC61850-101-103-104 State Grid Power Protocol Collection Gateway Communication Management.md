<https://zhuanlan.zhihu.com/p/9800535269>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)*editor[daq-iot](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=1&q=daq-iot&zhida_source=entity)*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
101 protocol:《[IEC-870-5-101](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=1&q=IEC-870-5-101&zhida_source=entity)1995 "103 Regulations:《[IEC-870-5-103](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=1&q=IEC-870-5-103&zhida_source=entity):1997》
104 protocol:《[IEC-870-5-104](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=1&q=IEC-870-5-104&zhida_source=entity):2000》
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f3/f373671328cb6173.jpg)
Message example: 6804830000003
&&&&&&&&&&&&&&&The first frame message&&&&&&&&&&&&&&&&
------Data frame: U frame: Test confirmation------
68 initiator
04 Data Length - Control Domain+Application Service Length 4
83 [Control domain](https://zhida.zhihu.com/search?content_id=250982987&content_type=Article&match_order=2&q=%E6%8E%A7%E5%88%B6%E5%9F%9F&zhida_source=entity)1--TestCon:1,TestAct:0,StopCon:0,StopAct:0,StartAct:0,bit1:1,bit0:1
00 Control Domain 2- should be 0
00 Control Domain 3- should be 0, bit0:0
00 Control Domain 4- should be 0
&&&&&&&&&&&&&&&Frame 2 message&&&&&&&&&&&&&&&&
The header of the 03 data message is incorrect!!!
——————————————————————————————
68 0E 06 00 02 00 64 01 07 00 01 00 00 00 00 14
&&&&&&&&&&&&&&&The first frame message&&&&&&&&&&&&&&&&
------Data frame: I-frame------
68 initiator
0E Data Length - Control Domain+Application Service Length 14
06 Control domain 1- LSB sends sequence number N (s) bit1~bit7, bit0:0
00 Control Domain 2-MSB sends serial number N (s): 3
02 Control domain 3- LSB receiving sequence number N (s) bit1~bit7, bit0:0
00 Control Domain 4- MSB Receiving Serial Number N (s): 1
64 Type Identification: 100
01 Variable Structure Qualifier VSQ - Number of Information=1 SQ: 0 Non sequential (e.g. Address 1, Data 1, Address 2, Data 2.)
07 00 Reason for transmission - [T bit7:0] [P/N bit6-0] [Reason bit5~bit0:7]: Activation confirmation
01 00 Use low front and high back addresses
++++++++++Call of Duty++++++++++
00 00 00 Information Object Address: 0
14 Summoning Qualifiers QOI: 20
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9d53fe11bcfdd03b.jpg)