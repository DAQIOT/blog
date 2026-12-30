<https://zhuanlan.zhihu.com/p/664163002>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/80/80ed5482a8148a76.jpg)
The data shows that:
1、 Original inverter display function data:
1. Output voltage.
2. Battery load capacity.
3. Grid voltage frequency.
4. Inverter voltage frequency.
5. Charging current and voltage.
6. Battery voltage.
2、 Additional feature display data:
1. PV Board's daily cumulative total power generation.
2. The cumulative total daily electricity consumption output of energy storage batteries.
————————————————————————
PV[Control inverter integrated machine](https://zhida.zhihu.com/search?content_id=235720696&content_type=Article&match_order=1&q=%E6%8E%A7%E5%88%B6%E9%80%86%E5%8F%98%E4%B8%80%E4%BD%93%E6%9C%BA&zhida_source=entity)The reverse control integrated machine (hereinafter referred to asPV) is a new type of device that combines the charging controller and inverter organically[PV power generation device](https://zhida.zhihu.com/search?content_id=235720696&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E5%8F%91%E7%94%B5%E8%A3%85%E7%BD%AE&zhida_source=entity)It consists of a charging controller, inverter, and protection circuit, and outputs a pure sine wave voltage. It has the advantages of small total installation space, few connecting wires, and safety and reliability.
PV The charging controller is a high-performance step-down device that uses MPPT (Maximum Power Point Tracking) algorithm to fully utilize[Solar Energy PV](https://zhida.zhihu.com/search?content_id=235720696&content_type=Article&match_order=1&q=%E5%A4%AA%E9%98%B3%E8%83%BD%E5%85%89%E4%BC%8F&zhida_source=entity)Energy. The PV input voltage range is wide and can charge various types of batteries, and three-stage charging effectively improves the battery life.
Equipment related parameters
|  |  |
| --- | --- |
| output frequency | The current output frequency of the machine |
| Mains voltage | Input voltage of mains or diesel generator |
| Mains voltage | Input frequency of mains or diesel generator |
| Output current | Current output current of the machine |
| Load capacity | Current load percentage |
| Inverter temperature | Inverter radiator temperature |
| Fault code | When there is a fault, a fault code is displayed, and the current fault can be determined based on the fault code; When there is no fault, it displays as 0. |
| PV Current | PV Controller output current |
| PV Voltage | PV Input voltage |
| Charging Temperature | Controller radiator temperature |
| Device address | Set the physical address of the device |
| language | Set the interface language of the machine |
| buzzer | Users can set the buzzer to enable or disable |
| Uniform charging voltage | Set the average charging voltage of the 12V battery as a reference; Set range 13.6V-14.6V, default value is 14.2V |
| Floating voltage | Set the float charging voltage of the 12V battery as a reference; Set range 13.0V-14.0V, default value is 13.5V |
| cut-off voltage | Using a 12V battery as a reference, set the battery discharge cut-off voltage when there is no bypass input; Set range 10.0V-12.0V, default value is 10.5V |
(1)、
: Flashing light indicates[PV Controller](https://zhida.zhihu.com/search?content_id=235720696&content_type=Article&match_order=2&q=%E5%85%89%E4%BC%8F%E6%8E%A7%E5%88%B6%E5%99%A8&zhida_source=entity)Charging the battery, if the light goes out, it indicates that it has not been charged;
(2)、
The light on indicates that the mains power is normal and the inverter voltage is abnormal, while the light off indicates that the mains power is abnormal or the output is in inverter mode;
(3)、
The light on indicates that the inverter output voltage is normal; The light off indicates that the inverter voltage has not been established;
(4)、
The light on indicates that the machine is in a fault state, and the output will switch to the bypass output; The light off indicates that the machine is currently functioning properly; The machine will automatically restart after 3 minutes of fault recovery, except for inverter short circuit faults.
(5)、
The flashing light indicates that the battery is under voltage, and the buzzer will sound at intervals of 1 second. If the light goes out, it indicates that the battery voltage is normal; The light on indicates a battery undervoltage fault;
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/2660c5e8fbbbd55f.jpg)![图片](https://picx.zhimg.com/v2-50fb9e993d42fe244cbdd942bf1f369d_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9a/9afa94823004be7f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ab/ab53bc5be89403e3.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/14e0e745abf16515.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/8540c4772feb1272.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fc/fc398d26ee35a363.jpg)