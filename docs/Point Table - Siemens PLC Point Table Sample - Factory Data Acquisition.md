<https://zhuanlan.zhihu.com/p/1413868503>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=249304878&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
Point table, as the name suggests, is the internal variable address table of PLC.
[Siemens PLC](https://zhida.zhihu.com/search?content_id=249304878&content_type=Article&match_order=1&q=%E8%A5%BF%E9%97%A8%E5%AD%90PLC&zhida_source=entity) S7-200 Smart Point Table Sample
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d2/d2f26390bca52dbf.jpg)
PV SV TIME OP STATEOUT STEP STATE
Current value, set value range, running time, current power meter status, current step meter status
Zone 1 VD1000 VD1100 VD1200 VB1300 VB1310 VW1400 VW1500
Zone 2 VD1004 VD1104 VD1204 VB1301 VB1311 VW1402 VW1502
Zone 3 VD1008 VD1108 VD1208 VB1302 VB1312 VW1404 VW1504
Zone 4 VD1012 VD1112 VD1212 VB1303 VB1313 VW1406 VW1506
Zone 5 VD1016 VD1116 VD1216 VB1304 VB1314 VW1408 VW1508
Zone 6 VD1020 VD1120 VD1220 VB1305 VB1315 VW1410 VW1510
Zone 7 VD1024 VD1124 VD1224 VB1306 VB1316 VW1412 VW1512
State=0 instrument operation
State=1 instrument stops
State=2 instrument maintenance
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f8358812b8503d6f.jpg)
StateOUT=96. The instrument is normal
StateOUT=65 instrument overheating
StateOUT=34 instrument under temperature
StateOUT=81 instrument disconnection
|  |  |  |  |
| --- | --- | --- | --- |
| Name | register | address | data type |
| I0.0 | I input register | 0 | BIT0 |
| I0.2 | I input register | 0 | BIT2 |
| Q0.0 | Q output register | 0 | BIT0 |
| Q0.2 | Q output register | 0 | BIT2 |
| Q0.7 | Q output register | 0 | BIT7 |
| V0.1 | V variable storage area | 0 | BIT1 |
| V0.2 | V variable storage area | 0 | BIT2 |
| V4452.5 | V variable storage area | 4452 | BIT5 |
| VB1 | V variable storage area | 1 | INT8 |
| VW2 | V variable storage area | 2 | INT16 |
| VD4 | V variable storage area | 4 | INT32 |
| VD8 | V variable storage area | 8 | FLOAT32 |
| DB1.DBX0.0 | DB block register | 1.0 | BIT0 |
| DB1.DBX0.2 | DB block register | 1.0 | BIT2 |
| DB1.DBX1234.2 | DB block register | 1.1234 | BIT2 |
| DB1.DBW2 | DB block register | 1.2 | INT16 |
| DB1.DBW2345 | DB block register | 1.2345 | UINT16 |
| DB1.DBD4 | DB block register | 1.4 | INT32 |
| DB1.DBD8 | DB block register | 1.8 | UINT32 |
| DB1.DBD235 | DB block register | 1.235 | FLOAT32 |
| M0.0 | M-bit register | 0 | BIT0 |
| M1.2 | M-bit register | 1 | BIT2 |
| M5.0 | M-bit register | 5 | BIT0 |
| M5.6 | M-bit register | 5 | BIT6 |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
**Afterword: We provide various brand models[PLC point table](https://zhida.zhihu.com/search?content_id=249304878&content_type=Article&match_order=1&q=PLC%E7%82%B9%E8%A1%A8&zhida_source=entity)Detecting and cracking services, providing PLC Data Acquisition project implementation docking[MES system](https://zhida.zhihu.com/search?content_id=249304878&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)Business. Welcome to consult, negotiate and communicate**
Tiktok: shucai.wulian