<https://zhuanlan.zhihu.com/p/509773808>
1. **Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bb/bb8d07b782ab3068.jpg)
DAQ-GP-SF6 is a product launched byShanghai DAQ-IoTTechnology Co., Ltd[sulfur hexafluoride](https://zhida.zhihu.com/search?content_id=201415320&content_type=Article&match_order=1&q=%E5%85%AD%E6%B0%9F%E5%8C%96%E7%A1%AB&zhida_source=entity)Detection instrument, sulfur hexafluoride is an artificial inert gas mainly used in the power industry. This gas has good electrical insulation performance and excellent arc extinguishing performance, but with long-term use, gas leakage may occur; To prevent gas leakage, a sulfur hexafluoride transmitter has been designed, which uses the NDIR principle for detection, imported high-quality infrared light source, and calibrated with standard gas. It has the characteristics of rapid and sensitive response, strong anti-interference ability, long life, high repeatability, and high stability.
The device adopts 485 signal output, standard Modbus RTU communication Protocol, ModBus address can be set, and baud rate can be changed.
1. **service idea**
**Our Zhengzhou company promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
1. **Product Features**
**wire sequence**
**red** +10-30V **black**：GND **Yellow**：A **white**：B
**Collection characteristics**
1. Range: 0-1000ppm;
2. Communication baud rate: 1200~115200 bps,
3. SF6 resolution 1ppm
4. SF6 maximum allowable error ± 10%
5. SF6 range 0~1000ppm
6. Temperature accuracy ± 0.5 ℃ (25 ℃)
7. Humidity accuracy ± 3% RH (60% RH, 25 ℃)
8. Temperature measurement range -40 ℃~+80 ℃
9. Humidity measurement range 0~100% RH
10. [zero drift](https://zhida.zhihu.com/search?content_id=201415320&content_type=Article&match_order=1&q=%E9%9B%B6%E7%82%B9%E6%BC%82%E7%A7%BB&zhida_source=entity) ±3ppm
**Electrical Characteristics**
1. Power supply mode: 10-30V DC power supply
2. Working power consumption: 0.95w
**Communication characteristics**
1. Transmission method: 485
2. Baud rate: default 4800
3. Stability ≤ 2% signal value/month
4. Response time ≤ 30 seconds
5. Preheating time ≥ 30 minutes
6. Repeatability ≤ 3%
**Working environment**
1. Working temperature -20~50 ℃
2. Working humidity 15~95% RH (non condensing)
3. Pressure range 90~110Kpa
4. **Modbus Protocol Description**
Register address:
Single SF6 equipment (other registers are the same)
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| register address | PLC or configuration address | Content | operation | Definition Description |
| 0000 H | 40001 | SF6 concentration value | read-only | actual value |
| 0002 H | 40003 |
SF6 temperature and humidity integrated equipment
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| register address | PLC or configuration address | Content | operation | Definition Description |
| 0000 H | 40001 | Humidity value | read-only | 10 times the actual value |
| 0001 H | 40002 | temperature value | read-only | 10 times the actual value |
| 0002 H | 40003 | SF6 concentration value | read-only | actual value |
| 0032 H | 40051 | Temperature calibration value | read and write | 10 times the actual value |
| 0035 H | 40054 | Humidity calibration value | read and write | 10 times the actual value |
| 0038 H | 40057 | SF6 calibration value | read and write | actual value |
| 07D0 H | 42001 | Device address | read and write | 1~254 (factory default 1) |
| 07D1H | 42002 | Device baud rate | read and write | 0 represents 2400 1 represents 48002 represents 9600 |
1. **Conversion relationship between SF6 measurement units ppm and mg/m3**
(1) Two units can be converted to each other using the following formula:
C=C'\*M/22.4
In the formula: C is represented by[mg/m³](https://zhida.zhihu.com/search?content_id=201415320&content_type=Article&match_order=1&q=mg%2Fm%C2%B3&zhida_source=entity)The concentration of gas pollutants represented; C 'is the concentration of gas pollutants expressed in ppm; M is the molecular weight of the pollutant; 22.4 is the average molar volume of air at standard conditions (0 ℃, 101.325Kpa).
However, it should be noted that this conversion relationship is only applicable to the calculation of air under standard conditions and has limitations.
(2) Concentration unit ppm and[mg/m3](https://zhida.zhihu.com/search?content_id=201415320&content_type=Article&match_order=2&q=mg%2Fm3&zhida_source=entity)Conversion:
C=C'\*M/22.4\*273/(273+t)\*Pa/101325
In the formula, C, C ', M, and 22.4 are detailed in (1); Ta is the atmospheric ambient temperature, ℃; Pa is the current atmospheric pressure, Pa。