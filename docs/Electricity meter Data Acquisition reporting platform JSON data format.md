<https://zhuanlan.zhihu.com/p/2031097865272083981>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Technology Company, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. Can handle the following common communication interfaces: CAN/RS485/[Mbus](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=Mbus&zhida_source=entity)/4~20mA/[profibus](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=profibus&zhida_source=entity)/CC-Link/[HART](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=HART&zhida_source=entity)/IO switch quantity and other industrial Protocol:
[modbus RTU](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=modbus+RTU&zhida_source=entity) TCP/[HJ212](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=HJ212&zhida_source=entity)/IEC104/DLT645/[DLMS](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=1&q=DLMS&zhida_source=entity)/IEC61850/MQTT, etc
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data [acquisition](https://zhida.zhihu.com/search?content_id=273730306&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor of Shanghai Data Acquisition IoT (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee5580955285637c.jpg)
The first package:
{"data":[{"tp":1747966718995,"point":[{"id":0,"val":"00050535050209"},{"id":1,"val":220},{"id":2,"val":220.1},{"id":3,"val":220},{"id":4,"val":381.1},{"id":5,"val":381.1},{"id":6,"val":381},{"id":7,"val":5},{"id":8,"val":5.01},{"id":9,"val":5},{"id":10,"val":-0.549},{"id":11,"val":-0.549},{"id":12,"val":-0.549},{"id":13,"val":-1.648},{"id":14,"val":-0.954},{"id":15,"val":-0.953},{"id":16,"val":-0.953},{"id":17,"val":-2.861},{"id":18,"val":1.1},{"id":19,"val":1.1},{"id":20,"val":1.1},{"id":21,"val":3.301},{"id":22,"val":0.499},{"id":23,"val":0.499},{"id":24,"val":0.499},{"id":25,"val":0.499},{"id":26,"val":49.99},{"id":27,"val":23},{"id":28,"val":32.54},{"id":29,"val":1},{"id":30,"val":56.45},{"id":31,"val":1.74},{"id":32,"val":0},{"id":33,"val":"89860830092370051997"},{"id":34,"val":1},{"id":35,"val":1}]}]}
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/54/549d11a66525fe90.jpg)
Second package:
{"data":[{"tp":1747966718995,"point":[{"id":0,"val":"00050535050209"},{"id":36,"val":0},{"id":37,"val":0},{"id":38,"val":0},{"id":39,"val":0},{"id":40,"val":0},{"id":41,"val":0},{"id":42,"val":10.84},{"id":43,"val":0.33},{"id":44,"val":18.81},{"id":45,"val":0.57},{"id":46,"val":10.84},{"id":47,"val":0.32},{"id":48,"val":18.81},{"id":49,"val":0.57},{"id":50,"val":10.84},{"id":51,"val":0.33},{"id":52,"val":18.81},{"id":53,"val":0.57},{"id":54,"val":0},{"id":55,"val":0},{"id":56,"val":0},{"id":57,"val":0.6},{"id":58,"val":0.19},{"id":59,"val":0},{"id":60,"val":0.219},{"id":61,"val":0},{"id":62,"val":0.381},{"id":63,"val":0.04},{"id":64,"val":0.19},{"id":65,"val":22},{"id":66,"val":1.65},{"id":67,"val":1.65},{"id":68,"val":1.64},{"id":69,"val":56.45},{"id":70,"val":0},{"id":71,"val":1.74},{"id":72,"val":0},{"id":73,"val":21},{"id":74,"val":1.65},{"id":75,"val":1.65},{"id":76,"val":1.64},{"id":77,"val":1},{"id":78,"val":0},{"id":79,"val":0},{"id":80,"val":0},{"id":81,"val":1.65},{"id":82,"val":0},{"id":83,"val":1.65},{"id":84,"val":0},{"id":85,"val":1.65},{"id":86,"val":0},{"id":87,"val":1.65},{"id":88,"val":0}]}]}
3) Data content and data type
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| ID Number | Data item name | type | unit | Remark |
| 0 | Equipment Number | String |  | Unique serial number of the device |
| 1 | Phase A voltage | voltage | V |  |
| 2 | B-phase voltage | voltage | V |  |
| 3 | C-phase voltage | voltage | V |  |
| 4 | The voltage of line AB | voltage | V |  |
| 5 | BC line voltage | voltage | V |  |
| 6 | CA line voltage | voltage | V |  |
| 7 | Phase A current | electric current | A |  |
| 8 | Phase B current | electric current | A |  |
| 9 | C-phase current | electric current | A |  |
| 10 | A-phase active power | power | kW |  |
| 11 | B-phase active power | power | kW |  |
| 12 | C-phase active power | power | kW |  |
| 13 | Total Active Power | power | kW |  |
| 14 | A-phase reactive power | power | kvar |  |
| 15 | B-phase reactive power | power | kvar |  |
| 16 | C-phase reactive power | power | kvar |  |
| 17 | Total reactive power | power | kvar |  |
| 18 | A-phase apparent power | power | kVA |  |
| 19 | B-phase apparent power | power | kVA |  |
| 20 | C-phase apparent power | power | kVA |  |
| 21 | Total apparent power | power | kVA |  |
| 22 | A-phase power factor | power factor |  |  |
| 23 | B-phase power factor | power factor |  |  |
| 24 | C-phase power factor | power factor |  |  |
| 25 | Total Power Factor | power factor |  |  |
| 26 | frequency | frequency | Hz |  |
| 27 | signal strength | operating condition | dBm |  |
| 28 | Positive active total energy indication | Electric energy indication value | kWh |  |
| 29 | Reverse active total energy indication | Electric energy indication value | kWh |  |
| 30 | Positive reactive power total energy indication | Electric energy indication value | kvarh |  |
| 31 | Reverse reactive power total energy indication | Electric energy indication value | kvarh |  |
| 32 | Current active demand | demand | kW |  |
| 33 | ICCID | operating condition |  | Forced boot up and only up once |
| 34 | PT | Voltage conversion ratio |  |  |
| 35 | CT | electric current |  |  |
| 36 | Phase A temperature |  | ℃ |  |
| 37 | B-phase temperature |  | ℃ |  |
| 38 | C-phase temperature |  | ℃ |  |
| 39 | N-phase temperature |  | ℃ |  |
| 40 | residual current |  | A |  |
| 41 | 4-channel DI status | DI status | bit0:DI1 bit1:DI2 bit2:DI3 bit3:DI4 |  |
| 42 | A-phase positive active total energy indication | Electric energy indication value | Kwh |  |
| 43 | A-phase reverse active total energy indication | Electric energy indication value | Kwh |  |
| 44 | A-phase positive reactive total energy indication | Electric energy indication value | kvarh |  |
| 45 | A-phase reverse reactive power total energy indication | Electric energy indication value | kvarh |  |
| 46 | B-phase positive active total energy indication | Electric energy indication value | Kwh |  |
| 47 | B-phase reverse active total energy indication | Electric energy indication value | Kwh |  |
| 48 | B-phase positive reactive total energy indication | Electric energy indication value | kvarh |  |
| 49 | B-phase reverse reactive power total energy indication | Electric energy indication value | kvarh |  |
| 50 | C-phase positive active total energy indication | Electric energy indication value | Kwh |  |
| 51 | C-phase reverse active total energy indication | Electric energy indication value | Kwh |  |
| 52 | C-phase positive reactive total energy indication | Electric energy indication value | kvarh |  |
| 53 | C-phase reverse reactive power total energy indication | Electric energy indication value | kvarh |  |
| 54 | A-phase harmonic voltage total distortion rate | harmonic content | % |  |
| 55 | B-phase harmonic voltage total distortion rate | harmonic content | % |  |
| 56 | Total distortion rate of C-phase harmonic voltage | harmonic content | % |  |
| 57 | Total distortion rate of A-phase harmonic current | harmonic content | % |  |
| 58 | B-phase harmonic current total distortion rate | harmonic content | % |  |
| 59 | Total distortion rate of C-phase harmonic current | harmonic content | % |  |
| 60 | Current reverse active power demand |  | kw |  |
| 61 | Current positive reactive power demand |  | kvar |  |
| 62 | Current reverse reactive power demand |  | kvar |  |
| 63 | Voltage imbalance |  | % |  |
| 64 | Current imbalance degree |  | % |  |
| 65 | Total active energy during peak periods |  | Kwh |  |
| 66 | Total active energy during peak hours |  | Kwh |  |
| 67 | Total active energy during normal periods |  | Kwh |  |
| 68 | Total active energy during valley periods |  | Kwh |  |
| 69 | Reactive energy in the first quadrant |  | kvarh | 56.1 |
| 70 | Reactive energy in the second quadrant |  | kvarh | 0 |
| 71 | Reactive energy in the third quadrant |  | kvarh | 0 |
| 72 | Reactive energy in the fourth quadrant |  | kvarh | 0 |
| 73 | Current positive active peak period electrical energy |  | Kwh |  |
| 74 | Current positive active peak period electrical energy |  | Kwh | 1.65kwh |
| 75 | Current positive active electricity during normal periods |  | Kwh | 1.65kwh |
| 76 | Current positive active valley period electric energy |  | Kwh | 1.64kwh |
| 77 | Current reverse active peak period electrical energy |  | Kwh |  |
| 78 | Current reverse active peak period electrical energy |  | Kwh |  |
| 79 | Current reverse active power consumption during normal periods |  | Kwh |  |
| 80 | Current reverse active valley period electrical energy |  | Kwh |  |
| 81 | Current positive active power during deep valley periods |  | Kwh | 1.65kwh |
| 82 | Current reverse active power valley period electric energy |  | Kwh |  |
| 83 | Current positive active F6 period electrical energy |  | Kwh | 1.65kwh |
| 84 | Current reverse active F6 period electrical energy |  | Kwh |  |
| 85 | Current positive active F7 period electric energy |  | Kwh | 1.65kwh |
| 86 | Current reverse active F7 period electrical energy |  | Kwh |  |
| 87 | Current positive active power F8 period electric energy |  | Kwh | 1.65kwh |
| 88 | Current reverse active power F8 period electric energy |  | Kwh |  |