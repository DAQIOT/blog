<https://zhuanlan.zhihu.com/p/615506801>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/cabbd245519a5d91.jpg)
The collected parameter items are as follows:
1. Infrared meter reading (for State Grid and Southern Grid electricity meters)
2、DLT645 [Protocol decoding](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=1&q=%E5%8D%8F%E8%AE%AE%E8%A7%A3%E7%A0%81&zhida_source=entity)
3. 4G upload, TCP/UDP/[MQTT](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/http Protocol
4.Gatewaymeets remote OTA upgrade and automatic reconnection requirements
5、[data packet](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%8C%85&zhida_source=entity) The JSON format is as follows: (or supports JSON format customization)
"Fflat":0, //Positive flat electricity quantity
Fpeak ": 28.91./forward peak power
"Fsharp": 105.6, //Positive peak power
"Ftotal":105.15, /Positive total electricity consumption
"Fvalley": 23.29, //Positive valley electricity
ID":"865650045071202”， ///Wireless infrared meter reader ID
"Rflat":0, /Reverse flat electricity quantity
"Rpeak":0, //Reverse peak electricity consumption
"Rsharp":0, //Reverse peak power
"Rtotal":0, //Reverse total electricity consumption
Rvalley ": 0,//reverse valley level electricity
ActPower: 13.715,//total active power
ActPowerA ": 4.524,//A-phase active power
ActPowerB ": 0,//B-phase active power
ActPowerC ": 9.191.///C phase active power
Current A ": 40,//Phase A current
CurrentB ": 70,//B-phase current
CurrentC ": 50,//C-phase current
"fac":0.414, //Overall[power factor](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=1&q=%E5%8A%9F%E7%8E%87%E5%9B%A0%E6%95%B0&zhida_source=entity)
FacA ": 0.707,/A-phase power factor
FacB ": 0,//B-phase power factor
FacC ": 0.707,//C-phase power factor
"reactPower":13.715, //Overall[reactive power](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=1&q=%E6%97%A0%E5%8A%9F%E5%8A%9F%E7%8E%87&zhida_source=entity)
ReactPowerA ": 4.524.//A reactive power
ReactPowerB ": 0,//B-phase reactive power
ReactPowerC ": 9.191//C reactive power
VolA ": 210,//Phase A voltage
"volB": 221,//B [phase voltage](https://zhida.zhihu.com/search?content_id=224910806&content_type=Article&match_order=2&q=%E7%9B%B8%E7%94%B5%E5%8E%8B&zhida_source=entity)
VolC ": 217//C phase voltage