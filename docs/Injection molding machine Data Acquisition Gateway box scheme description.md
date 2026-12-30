<https://zhuanlan.zhihu.com/p/540985536>
DAQBOX is an intelligent Gateway that can collect process data of injection molding machines. The Gateway [MQTT](https://zhida.zhihu.com/search?content_id=208352102&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) Protocol pushes collected data.
◆ CPU ARM926EJ, main frequency 300MHz
◆ High performance memory 64MB onboard 128MB SLC Flash
◆ Onboard 2 fully industrial isolated RS485/RS232 interfaces
100M/10M adaptive network card, supports AUTO [MDI](https://zhida.zhihu.com/search?content_id=208352102&content_type=Article&match_order=1&q=MDI&zhida_source=entity)/MDIX
◆ 1 TF card interface, 1 USB HOST
Both the power inlet and RS485 interface provide 4KV lightning protection
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/eaecf536e777e439.jpg)
At present, we mainly collect Haitian series injection molding machines, which can collect injection molding machines such as Hongxun controller AK580, AK668, TECH5530, TECH5531, Keqiang T6F5, etc
**Collect data list**
**process data**
Modulus E1
Cycle time E2
Shooting starting point E3
Maximum firing rate E4
Maximum injection pressure E5
Switching pressure holding time E6
Transfer pressure E7
Transfer to pressure holding position E8
Shooting time E9
Shooting endpoint position E10
Storage time E11
Maximum storage pressure E12
Temperature T1... T10
**Process data**
Abbreviation P pressure, V speed, S position
Set temperature TS1... TS10 from stage one to stage ten
Injection pressure IP0... IP10
Injection speed IV0... IV10
Injection location IS0... IS10
Pressure holding switching time [IPT](https://zhida.zhihu.com/search?content_id=208352102&content_type=Article&match_order=1&q=IPT&zhida_source=entity)
Pressure holding switch position IPS
Pressure switching pressure IPP
Pressure holding pressure PP0... PP10
Pressure holding speed PV0... PV10
Pressure holding time PT0... PT10
Pre storage ejection distance/position SBS1 Pre storage ejection time SBT1
Storage speed PLV0... PLV10
Storage pressure PLP0... PLP10
Storage back pressure PLBP0... PLBP10
Storage locations PLS0... PLS10
Shooting speed SBV2
Shooting pressure SBP2
Shooting distance/position SBS2
Shooting retreat time SBT2
Cooling time CT
Closing speed MCV0... MCV10
Closing pressure MCP0... MCP10
Closing position MCS0... MCS10
Mold opening speed MOV0... MOV10
Mold opening pressure MOP0... MOP10
Mold opening positions MOS0... MOS10
Top entry speed EFV0... EFV3
Pushing pressure EFP0... EFP3
Top entry position endpoint EFS0... EFS3 Top exit speed EBV0... EBV3 Top exit pressure EBP0... EBP3 Top exit position endpoint EBS0... EBS3
![图片](https://picx.zhimg.com/v2-c9e8626a0dc8c9fdf0ee2d23f6858b7d_1440w.jpg)