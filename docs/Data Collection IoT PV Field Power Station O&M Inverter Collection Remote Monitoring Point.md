<https://zhuanlan.zhihu.com/p/720847690>
As a professional provider ofIoT,Data Acquisition, andsolution,[Data Collection IoT](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)The editor daq iot would like to introduce the following content here, and sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7f/7fa8ecf73aa2eaa5.jpg)
Register Address Data Type Byte Length [parameter name](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%8F%82%E6%95%B0%E5%90%8D%E7%A7%B0&zhida_source=entity) Decimal unit
0x00 06 signed 16 bits, complement is taken by adding 1 or 2 high and low bytes in reverse [Instantaneous ambient temperature](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E7%9E%AC%E6%97%B6%E7%8E%AF%E5%A2%83%E6%B8%A9%E5%BA%A6&zhida_source=entity) 1 ℃
0x00 07 with a 16 bit symbol, the complement is reversed by adding 1 or 2 high and low bytes. The highest temperature of the day is 1 ℃
0x00 08 signed 16 bits, complement is taken by adding 1 or 2 high and low bytes in reverse [The lowest temperature of the day](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%BD%93%E6%97%A5%E6%9C%80%E4%BD%8E%E6%B8%A9%E5%BA%A6&zhida_source=entity) 1 ℃
0x00 09 unsigned 16 bit integer with 2 high and low bytes [Instantaneous environmental humidity](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E7%9E%AC%E6%97%B6%E7%8E%AF%E5%A2%83%E6%B9%BF%E5%BA%A6&zhida_source=entity) 1 %RH
0x00 0A unsigned 16 bit integer with 2 high and low bytes instantaneous wind speed of 1 m/s
0x00 0B unsigned 16 bit integer with 2 high and low bytes [2-minute average wind speed](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=2%E5%88%86%E9%92%9F%E5%B9%B3%E5%9D%87%E9%A3%8E%E9%80%9F&zhida_source=entity) 1 m/s
0x00 0C unsigned 16 bit integer with 2 high and low bytes [10 minute average wind speed](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=10%E5%88%86%E9%92%9F%E5%B9%B3%E5%9D%87%E9%A3%8E%E9%80%9F&zhida_source=entity) 1 m/s
0x00 0D unsigned 16 bit integer 2-digit high and low byte instantaneous wind direction 0 °
0x00 0E unsigned 16 bit integer with 2 high and low bytes [Instantaneous atmospheric pressure](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E7%9E%AC%E6%97%B6%E5%A4%A7%E6%B0%94%E5%8E%8B%E5%8A%9B&zhida_source=entity) 1 hPa
0x00 0F with signed 16 bits, complement is taken by adding 1 or 2 high and low bytes in reverse [Instantaneous backplate temperature 1](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E7%9E%AC%E6%97%B6%E8%83%8C%E6%9D%BF%E6%B8%A9%E5%BA%A61&zhida_source=entity) 1 ℃
0x00 10 unsigned 16 bit integer with 2 high and low bytes [peak sun hours](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%B3%B0%E5%80%BC%E6%97%A5%E7%85%A7%E6%97%B6%E6%95%B0&zhida_source=entity) 2 h
0x00 11 unsigned 16 bit integer 2 bits high and low byte instantaneous horizontal total radiation (measured value on the first channel) 0 W/m2
0x00 12 unsigned 16 bit integer with 2 high and low bytes [Total daily cumulative level](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E6%B0%B4%E5%B9%B3%E6%80%BB%E6%97%A5%E7%B4%AF%E8%AE%A1&zhida_source=entity) 2 MJ/m2
0x00 13 unsigned 16 bit integer with 2 high and low bytes [Monthly cumulative horizontal total](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E6%B0%B4%E5%B9%B3%E6%80%BB%E6%9C%88%E7%B4%AF%E8%AE%A1&zhida_source=entity) 0 MJ/m2
0x00 14 unsigned 16 bit integer with 2 high and low bytes [Annual cumulative level](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E6%B0%B4%E5%B9%B3%E6%80%BB%E5%B9%B4%E7%B4%AF%E8%AE%A1&zhida_source=entity) 0 MJ/m2
0x00 15 unsigned 16 bit integer 2 bits high and low byte instantaneous[Tilted total radiation (measured value of the third channel)](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E6%80%BB%E8%BE%90%E5%B0%84++%28%E7%AC%AC%E4%B8%89%E9%80%9A%E9%81%93%E5%AE%9E%E6%B5%8B%E5%80%BC%EF%BC%89&zhida_source=entity) 0 W/m2
0x00 16 unsigned 16 bit integer with 2 high and low bytes [Accumulated daily tilt](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E6%80%BB%E6%97%A5%E7%B4%AF%E8%AE%A1&zhida_source=entity) 2 MJ/m2
0x00 17 unsigned 16 bit integer with 2 high and low bytes [Accumulated monthly tilt](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E6%80%BB%E6%9C%88%E7%B4%AF%E8%AE%A1&zhida_source=entity) 0 MJ/m2
0x00 18 unsigned 16 bit integer with 2 high and low bytes [Tilted total annual accumulation](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E6%80%BB%E5%B9%B4%E7%B4%AF%E8%AE%A1&zhida_source=entity) 0 MJ/m2
0x00 19 unsigned 16 bit integer 2 bits high and low byte instantaneous horizontal radiation (collected value) 0 W/m2
0x00 1A unsigned 16 bit integer 2 bits high and low byte horizontal daily cumulative 2 MJ/m2
0x00 1B unsigned 16 bit integer with 2 bits high and low byte levels, monthly cumulative 0 MJ/m2
0x00 1C unsigned 16 bit integer with 2 bits of high and low byte levels, accumulated annually at 0 MJ/m2
0x00 1D unsigned 16 bit integer with 2 high and low bytes normal radiation (measured value on the second channel) 0 W/m2
0x00 1E unsigned 16 bit integer 2 bits high and low byte normal daily cumulative 2 MJ/m2
0x00 1F unsigned 16 bit integer with 2 high and low bytes, normal monthly cumulative 0 MJ/m2
0x00 20 unsigned 16 bit integer with 2 high and low bytes, normal cumulative annual 0 MJ/m2
0x00 21 unsigned 16 bit integer 2 bits high and low byte instantaneous horizontal scattered radiation (collected value) 0 W/m2
0x00 22 unsigned 16 bit integer with 2 high and low bytes, horizontally scattered daily cumulative 2 MJ/m2
0x00 23 unsigned 16 bit integer with 2 high and low bytes, horizontal scattered monthly cumulative 0 MJ/m2
0x00 24 unsigned 16 bit integer with 2 high and low bytes, horizontal scattered year cumulative 0 MJ/m2
0x00 CA unsigned 16 bit integer, 2 bits high and low bytes, total 2-minute horizontal average 0 W/m2
0x00 CB unsigned 16 bit integer, 2 bits high and low byte level, total 5-minute average value 0 W/m2
0x00 CC unsigned 16 bit integer, 2 bits high and low byte level, total 10 minute average value 0 W/m2
0x00 CD unsigned 16 bit integer, 2 bits high and low byte, horizontal straight for 2 minutes, average value 0 W/m2
0x00 CE unsigned 16 bit integer with 2 high and low bytes horizontally straight for 5 minutes, with an average value of 0 W/m2
0x00 CF unsigned 16 bit integer with 2 high and low bytes horizontally straight for 10 minutes, average value 0 W/m2
0x00 D3 unsigned 16 bit integer with 2 high and low bytes horizontally scattered for 2 minutes, average value (theoretical value) 0 W/m2
0x00 D4 unsigned 16 bit integer with 2 high and low bytes horizontally scattered for 5 minutes average (theoretical value) 0 W/m2
0x00 D5 unsigned 16 bit integer 2 bits high and low bytes horizontally scattered for 10 minutes average (theoretical value) 0 W/m2
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c96244ff44020d82.jpg)
Name Address Quantity Instruction Type Data Type Gain Unit Description
Model 30500 15 RO STRING N/A N/A
Serial number 30515 10 RO STRING N/A N/A
Device Firmware Version 30525 15 RO STRING N/A N/A
Rated active power 30540 2 RO U32 1000 kW
maximum[apparent power](https://zhida.zhihu.com/search?content_id=248318819&content_type=Article&match_order=1&q=%E8%A7%86%E5%9C%A8%E5%8A%9F%E7%8E%87&zhida_source=entity) 30542 2 RO U32 1000 kVa
Maximum active power 30544 2 RO U32 1000 kW
Daily output power of 30554 2 RO U32 1000 kWh
Accumulated output power 30556 4 RO U64 1000 kWh
Operating status 30578 1 RO U16 N/A N/A Refer to Appendix 1
Maximum output useful power 30579 2 RO S32 1000 kW fed into the grid
Maximum output useless power 30583 2 RO U32 1000 kVar fed into the grid
Maximum absorbable useful power 30585 2 RO U32 1000 kVar absorbed from the grid
Useful power 30587 2 RO S32 1000 kW
Useless power 30589 2 RO S32 1000 kVar
Alarm 1 30605 1 RO U16 N/A N/A Refer to Appendix 2
Alarm 2 30606 1 RO U16 N/A N/A Refer to Appendix 3
Alarm 4 30608 1 RO U16 N/A N/A Refer to Appendix 4
Rated voltage 31000 1 RO U16 10 V
Rated frequency 31001 1 RO U16 100 Hz
Grid frequency 31002 1 RO U16 100 Hz
[Inverter] Internal temperature 31003 1 RO S16 10 ℃
Output mode 31004 1 RO U16 N/A N/A "0: L/N
1: L1/L2/L3
2: L1/L2/L3/N
3: L1/L2/N"
A-B line voltage 31005 2 RO U32 100 V is not applicable when the output type is L/N, L1/L2/N, or 1/L2/N
B-C line voltage 31007 2 RO U32 100 V
C-A line voltage 31009 2 RO U32 100 V
When the output is single-phase, the parameter name is changed to "phase voltage" for A-phase voltage 31011 2 RO U32 100 V
When the output type is L/N, the B-phase voltage is 31013 2 RO U32 100 V. Not applicable in the case of L1/L2/N or L1/L2/N
C-phase voltage 31015 2 RO U32 100 V
When the output is single-phase, the parameter name is changed to "phase current" for A-phase current 31017 2 RO S32 100 A
When the output type is L/N, the B-phase current is 31019 2 RO S32 100 A. Not applicable in the case of L1/L2/N or L1/L2/N
C-phase current 31021 2 RO S32 100 A
Power factor 31023 1 RO U16 1000 N/A
Number of strings 31025 1 RO U16 1 N/A
MPPT quantity 31026 1 RO U16 1 N/A
PV1 voltage 31027 1 RO S16 10 V
PV1 current 31028 1 RO S16 100 A
PV2 voltage 31029 1 RO S16 10 V
PV2 current 31030 1 RO S16 100 A
PV3 voltage 31031 1 RO S16 10 V
PV3 current 31032 1 RO S16 100 A
PV4 voltage 31033 1 RO S16 10 V
PV4 current 31034 1 RO S16 100 A
PV power 31035 2 RO S32 1000 kW
Insulation resistance 31037 1 RO U16 1000 M Ω
Start time 31038 2 RO U32 1 s
Shutdown time 31040 2 RO U32 1 s
PV5 voltage 31042 1 RO S16 10 V
PV5 current 31043 1 RO S16 100 A
PV6 voltage 31044 1 RO S16 10 V
PV6 current 31045 1 RO S16 100 A
PV7 voltage 31046 1 RO S16 10 V
PV7 current 31047 1 RO S16 100 A
PV8 voltage 31048 1 RO S16 10 V
PV8 current 31049 1 RO S16 100 A
PV9 voltage 31050 1 RO S16 10 V
PV9 current 31051 1 RO S16 100 A
PV10 voltage 31052 1 RO S16 10 V
PV10 current 31053 1 RO S16 100 A
PV11 voltage 31054 1 RO S16 10 V
PV11 current 31055 1 RO S16 100 A
PV12 voltage 31056 1 RO S16 10 V
PV12 current 31057 1 RO S16 100 A
PV13 voltage 31058 1 RO S16 10 V
PV13 current 31059 1 RO S16 100 A
PV14 voltage 31060 1 RO S16 10 V
PV14 current 31061 1 RO S16 100 A
PV15 voltage 31062 1 RO S16 10 V
PV15 current 31063 1 RO S16 100 A
PV16 voltage 31064 1 RO S16 10 V
PV16 current 31065 1 RO S16 100 A software version mismatch
Low insulation resistance
Temperature too high
Equipment failure
System grounding abnormality
PV string voltage high
PV string reverse connection
PV string backflow
AFCI malfunction
Power grid outage
Overvoltage in the power grid
Under voltage in the power grid
Overfrequency of power grid
Underfrequency of power grid
Voltage imbalance in the power grid
The DC component of the output current exceeds the standard
Leakage DC exceeds the standard
Communication exception
Internal protection of equipment
AFCI self-test circuit fault
Off grid protection
Undefined
Temperature too high
Equipment failure
Off grid output leakage current is large
N-wire grounding fault