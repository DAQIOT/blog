<https://zhuanlan.zhihu.com/p/2045170829042922585>
Shanghai DAQ-IoTNetwork Technology Co., Ltd[New Energy Station Single Machine Information Data Acquisition System](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=%E6%96%B0%E8%83%BD%E6%BA%90%E5%9C%BA%E7%AB%99%E5%8D%95%E6%9C%BA%E4%BF%A1%E6%81%AF%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Deploy in Safety Zone I, wind turbines[PV Inverter](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E9%80%86%E5%8F%98%E5%99%A8&zhida_source=entity)The standalone information data should be used[104 protocol](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=104%E8%A7%84%E7%BA%A6&zhida_source=entity)The data is transmitted to theGatewaymachine in Zone I of the station through the internal network, and then transmitted to the dispatch master station using the 104 protocol by theGatewaymachine in Zone I to achieve the collection of single machine information data.
PV Inverter status "1" represents standby state, "2" represents normal power generation, "3" represents normal shutdown, "4" represents limited output, "5" represents fault shutdown, "6" represents maintenance state, "7" represents high voltage protection action shutdown, "8" represents low voltage protection action shutdown, "9" represents abnormal shutdown of grid frequency, "10" represents abnormal shutdown of low temperature, and "11" represents[PV Board snow covered shutdown](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E6%9D%BF%E8%A6%86%E9%9B%AA%E5%81%9C%E6%9C%BA&zhida_source=entity)。
---
In terms of content collection, the information content of wind power units should include but not be limited to[Fan voltage](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=%E9%A3%8E%E6%9C%BA%E7%94%B5%E5%8E%8B&zhida_source=entity)Current, active power, pitch angle[Cabin wind speed](https://zhida.zhihu.com/search?content_id=276073718&content_type=Article&match_order=1&q=%E6%9C%BA%E8%88%B1%E9%A3%8E%E9%80%9F&zhida_source=entity)The single machine information content of PV should include but not limited to PV inverter AC/DC side voltage, current, active power, inverter status and other information such as wind turbine status.
In terms of communication protocol, the new energy single machine data is transmitted from the station end I through the 104 protocol
The district data communication Gateway is sent to the dispatch master station in Zone I.
The monitoring system of the new energy station should have the ability to transmit full new energy single machine data in seconds.
PV Inverter Single Machine Information Measurement Point Table
Signal name
DC side current g
DC side voltage
AC side current
AC side voltage
active power
reactive power
Inverter state 1 (defined as numbers 1-6 representing different states of the inverter), see Note 2
Inverter state 2 (defined as numbers 8-11 representing different states of the inverter), see Note 2
Photometric irradiance
sampling frequency
unit
Remark
Second level sampling
A (Ampere)
run
Second level sampling kV (kV) operation second level sampling A (A) second level sampling kV (kV) operation second level sampling MW (MW)
run
Second level sampling
run
MVar (megawatt depletion)
Second level sampling
Second level sampling
Second level sampling
Hua Chu
W/m2 (watts per square meter)
run
run
Optional