<https://zhuanlan.zhihu.com/p/716565016>
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/14225d97fbf2d3f3.jpg)![图片](https://picx.zhimg.com/v2-2c4f5cb162b854b3e74795dd4ae3b117_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/eb/ebceba54cb3d4d2a.jpg)![图片](https://picx.zhimg.com/v2-3a242ccce6f48f5697f8fbc717da637e_1440w.jpg)![图片](https://picx.zhimg.com/v2-7fb003298627831a0a8affd87c3844b3_1440w.jpg)
The software includes[IEC104Protocol](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=IEC104%E5%8D%8F%E8%AE%AE&zhida_source=entity)Complete functionality.[Remote signaling, remote control, remote adjustment, and telemetry](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=%E9%81%A5%E4%BF%A1%E9%81%A5%E6%8E%A7%E9%81%A5%E8%B0%83%E9%81%A5%E6%B5%8B&zhida_source=entity)Wait. This Protocol domestic code[DL/T634.5104-2002](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=DL%2FT634.5104-2002&zhida_source=entity)IEC104 protocol, abbreviated as Q&A protocol, based on[TCP/IPProtocol](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=TCP%2FIP%E5%8D%8F%E8%AE%AE&zhida_source=entity)Application environment（[substation](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=%E5%8F%98%E7%94%B5%E7%AB%99&zhida_source=entity)The network data communication between the control center and the control center generally adopts a balanced mode, and the frame format (U format frame[S-format frame](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=S%E6%A0%BC%E5%BC%8F%E5%B8%A7&zhida_source=entity)Format frame) Network port number (2404)
IEC104[Message analysis](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=%E6%8A%A5%E6%96%87%E5%88%86%E6%9E%90&zhida_source=entity)Example:
68 startup frame
）E Data Length - Control Domain+Application Service Length: 14
0 Control domain 1- LSB sends sequence number N (s) bit1~bit7. bit0:0
Double point remote control message 08 Control domain 2- MSB sends sequence number N (s): 2056) 0 Control domain 3- LSB receives sequence number N (s) bit1~bit7. bit0:0
2 Control Domain 4- MSB Receiving Serial Number N (s): 4608
680E100800122E01060001002E Type Identification: 46
01 Variable Structure Qualifier VSQ - Number of Information=1 SQ: 0 Non sequential (e.g. Address 1 Data 1, Address 2 Data 2.)
016000810600 Reason for transmission - [T bit7:0] [P/N bit6-0] [Reason bit5~bit0:6]: Activation 01 00 Application address low front high back: 1
[remote control command](https://zhida.zhihu.com/search?content_id=247366668&content_type=Article&match_order=1&q=%E9%81%A5%E6%8E%A7%E5%91%BD%E4%BB%A4&zhida_source=entity)Restrictive word format:+++++++++++++++++++++++++--- Remote control selection: Activate
S/E QU (D6-D2) DCS (D1-D0) 016000 Information object address: 2457731 Dual command DC0-S/E: 1 selection, QU (0: short pulse time), DCS (1 on) Description: S/E:=0: execute - Data frame: 1 frame------
=1: Select (preset) 68 startup frame
DCS=0: Cannot allow 0E data length - Control domain+Application service length: 14
0 Control domain 1- LSB sends sequence number N (s) bit1~bit7. bit0:0
=1: Control domain 2-MSB sends sequence number N (s): 2056
=2: Control domain 3- LSB receiving sequence number N (s) bit1~bit7, bit0:0
=3: Not allowed
2 Control Domain 4- MSB Receiving Serial Number N (s): 4608
64 Type Identification: 100
）1 Variable structure qualifier
Total Summon Message VSQ - Number of Messages=1SQ: 0 Non sequential (e.g. Address 1, Data 1, Address 2, Data 2, etc.)) 6 00 Reason for Transmission - [T bit7:0] [P/N bit6-0] [Reason bit5~bit0:6]: Active) 100 Application Address Low Front, High Rear: 1
680E10080012640106000100++++++++++++++++++++++0000 00 Information Object Address: 0
000000 1414 Call Qualifier Q01:20
---
[IEC104 Detailed Software and Data Links](https://link.zhihu.com/?target=https%3A//item.taobao.com/item.htm%3Fspm%3Da1z09.8149145.0.0.abb25eafMRXSBS%26id%3D798320754869%26_u%3Dq2022f9lume156)
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)