<https://zhuanlan.zhihu.com/p/2062855653622800794>
## Preface
In manufacturing plants, compressed air is the core power source for production, and Atlas air compressor has become the standard configuration for most medium and large production lines due to its stability and durability. However, many factories have multiple Atlas units operating independently for a long time, causing problems such as manual inspection, manual start stop, load imbalance, fault gas cut-off, and lack of data traceability, which have been troubling the personnel ofDevice Managementand productionO&Mfor many years.
Today, based on a real project that will be implemented in early 2026, we will completely dismantle a set**Adapt to the entire range of air compressors and integrate intelligent cluster control withHardwaresoftware**From on-site pain points,Hardwarecollection, joint control logic, visualized large screen, and full process sharing of landing benefits, manufacturingO&M, automation engineers, and factory digitalization managers can directly refer to and reuse it. The specific list of supported models is as follows:
Air compressor:
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Serial number | brand | Air compressor series | Controller Model | Communication bus |
| 1 | [Ingersoll Rand](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E8%8B%B1%E6%A0%BC%E7%B4%A2%E5%85%B0&zhida_source=entity) | VSD | KT | RS-485 |
| 2 | Ingersoll Rand | V | KT | RS-485 |
| 3 | Ingersoll Rand | SG |  | RS-485 |
| 4 | Ingersoll Rand | M、R | XE70M | RS-485 |
| 5 | Ingersoll Rand | M、R | XE90M | RS-485 |
| 6 | Ingersoll Rand | V | fierce tiger | RS-485 |
| 7 | Ingersoll Rand | KOS400 |  | RS-485 |
| 8 | Ingersoll Rand | SE | IR LAN to 485 | RS-485 |
| 9 | Ingersoll Rand | VSD | KT frequency conversion new model 1 | RS-485 |
| 10 | Ingersoll Rand | VSD | XE90M/XE145M | RS-485 |
| 11 | Ingersoll Rand | VSD | SG VSD | RS-485 |
| 12 | Ingersoll Rand | M、R | XE145M | RS-485 |
| 13 | Ingersoll Rand | SMxxVSD | KT frequency conversion new model 2 | RS-485 |
| 14 | Ingersoll Rand | SMxxV | KT power frequency new model 1 | RS-485 |
| 15 | Ingersoll Rand | M、RVSD | XE90MVSD | RS-485 |
| 16 | Ingersoll Rand | SG |  | RS-485 |
| 17 | Ingersoll Rand |  | XE145M Model 2 | RS-485 |
| 18 | Ingersoll Rand | KOS500 |  | RS-485 |
| 19 | Ingersoll Rand | VSD | VSD-XE145M | RS-485 |
| 20 | Ingersoll Rand | VSD | XE145M | RS-485 |
| 21 | Pulet |  | MAM\_KY | RS-485 |
| 22 | Pulet |  | MAM\_200 | RS-485 |
| 23 | Pulet |  | MAM\_6090 | RS-485 |
| 24 | Pulet |  | MAM\_KY12S | RS-485 |
| 25 | Pulet | Variable frequency type | MAM\_VSD\_1 | RS-485 |
| 26 | Pulet |  | MAM\_YL | RS-485 |
| 27 | Pulet |  | MAM6080/6090\_2 | RS-485 |
| 28 | Pulet |  | MAM8070 | RS-485 |
| 29 | [Atlas](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=2&q=%E9%98%BF%E7%89%B9%E6%8B%89%E6%96%AF&zhida_source=entity) | MK4、MK5 | Shenzhen module | CAN/RS-485 |
| 30 | Atlas | MK4 | MK4 | CAN |
| 31 | Atlas | MK5 | MK5 | CAN |
| 32 | [Sullair](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E5%AF%BF%E5%8A%9B&zhida_source=entity) |  | Standard Type 1 | RS-485 |
| 33 | Sullair |  | Type 4 | RS-485 |
| 34 | Sullair | Oil-free machine |  | RS-485 |
| 35 | Sullair |  | Luxury Type 2 | RS-485 |
| 36 | Sullair |  | EC2000 | RS-485 |
| 37 | Sullair |  | SDS | RS-485 |
| 38 | Sullair |  | STS | RS-485 |
| 39 | Sullair |  | DS series | RS-485 |
| 40 | Sullair | vacuum pump | Luxury Type 4 | RS-485 |
| 41 | Sullair | Oil-free machine | Luxury Type 6 | RS-485 |
| 42 | Hitachi | N2 micro oil | HC\_1 | RS-485 |
| 43 | Hitachi | N2 oil-free | HC\_2 | RS-485 |
| 44 | Hitachi | N1 oil-free (using transfer PLC) | HC\_3 | RS-485 |
| 45 | Hitachi | 4G | HC\_4 | RS-485 |
| 46 | Hitachi | TH series power frequency | EPC-2000 | RS-485 |
| 47 | Hitachi | TH series frequency converter | EPC-2000 | RS-485 |
| 48 | Hitachi | Micro oil single-stage compression | HC-5 | RS-485 |
| 49 | Hitachi | Micro oil single-stage compression | HC-CP650 | RS-485 |
| 50 | Hitachi | Micro oil single-stage compression - Envision | HC-INVT | RS-485 |
| 51 | Berg |  | V120 | RS-485 |
| 52 | Berg |  | BOGE\_DC\_1 | RS-485 |
| 53 | Berg |  | BOGE\_1 | RS-485 |
| 54 | Kobelco | ALE/FE | KB\_1 | RS-485 |
| 55 | Kobelco | Kobelion | KB\_2 | RS-485 |
| 56 | Kobelco | AG75 | KB\_3 | RS-485 |
| 57 | Kobelco | AG75 | KB\_4 | RS-485 |
| 58 | Kobelco |  | KB\_5 | RS-485 |
| 59 | Kobelco | ALE\_2 | KB\_6 | RS-485 |
| 60 | Kobelco |  | KB\_7 | RS-485 |
| 61 | Kobelco |  | KB\_8 | RS-485 |
| 62 | Kobelco |  | KB\_9 | RS-485 |
| 63 | Kobelco |  | KB\_10 | RS-485 |
| 64 | Strong Time |  | QS\_1 | RS-485 |
| 65 | Strong Time | E75 | Hailipu inverter direct control | RS-485 |
| 66 | ENC frequency converter |  | EN600 | RS-485 |
| 67 | Yuan Yi refrigerated dryer |  | YY\_RD\_1 | RS-485 |
| 68 | [Fusheng](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E5%A4%8D%E7%9B%9B&zhida_source=entity) | SA | FS\_SA | RS-485 |
| 69 | Fusheng |  | FS\_MAM | RS-485 |
| 70 | Fusheng |  | FS\_1200 | RS-485 |
| 71 | Fusheng |  | FS\_MAM\_2 | RS-485 |
| 72 | Fusheng | SA | FS\_SA250 | RS-485 |
| 73 | Fusheng |  | FS\_MAM\_3 | RS-485 |
| 74 | Ingersoll Rand |  | XE145M | RS-485 |
| 75 | Ingersoll Rand |  | SE | RS-485 |
| 76 | Ingersoll Rand |  | XE145M\_5 | RS-485 |
| 77 | Ingersoll Rand |  | XE145M\_6 | RS-485 |
| 78 | Ingersoll Rand |  | XE145M\_7 | RS-485 |
| 79 | Ingersoll Rand |  | SG\_3 | RS-485 |
| 80 | Ingersoll Rand |  | S3 | RS-485 |
| 81 | Ingersoll Rand |  | XE145M\_VSD\_2 | RS-485 |
| 82 | Ingersoll Rand |  | XE145M\_8 | RS-485 |
| 83 | Ingersoll Rand |  | S1 | RS-485 |
| 84 | Inovance | inverter | cp700 | RS-485 |
| 85 | [Yunaites](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E4%BC%98%E8%80%90%E7%89%B9%E6%96%AF&zhida_source=entity) |  | EPC-2000 | RS-485 |
| 86 | Yunaites |  | EPC-2000\_2 | RS-485 |
| 87 | Yunaites |  | EPC-2000 frequency converter | RS-485 |
| 88 | Yunaites |  | EPC-2000\_3 | RS-485 |
| 89 | Yunaites | container | EPC-2000PX | RS-485 |
| 90 | Sa Zhen |  | VK070 | RS-485 |
| 91 | [Bao Si](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E9%B2%8D%E6%96%AF&zhida_source=entity) |  | ZMF02 | RS-485 |
| 92 | Ingersoll Rand |  | KT\_VSD | RS-485 |
| 93 | Ingersoll Rand |  | XE70M\_2 | RS-485 |
| 94 | Ingersoll Rand |  | [CMC](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=CMC&zhida_source=entity)\_V3\_SH300W | RS-485 |
| 95 | Ingersoll Rand | E200ie oil-free machine | XE145M\_9 | RS-485 |
| 96 | Ingersoll Rand |  | XE90M\_VSD\_4 | RS-485 |
| 97 | Erlide | dual motor | AIR\_TSFC | RS-485 |
| 98 | Erlide | Terry oxygen concentrator | AIR\_OXY | RS-485 |
| 99 | Erlide | Power frequency machine | AIR\_TSFC | RS-485 |
| 100 | Erlide | Single stage frequency converter | AIR\_TSA | RS-485 |
| 101 | Erlide | Cold dry integrated machine | AIR\_VSD | RS-485 |
| 102 | Erlide | Dual motor (new program) | AIR\_TSFC\_2 | RS-485 |
| 103 | Erlide | Single container | AIR\_IES\_1 | RS-485 |
| 104 | Erlide | Single stage frequency converter with integrated display and control | AIR\_VSD\_2 | RS-485 |
| 105 | Erlide | Single container (new program) | AIR\_IES\_2 | RS-485 |
| 106 | Omron |  | E5CC | RS-485 |
| 107 | Jierong heat recovery machine |  | JR\_1 | RS-485 |
| 108 | DeMan air compressor |  | MD8500 | RS-485 |
| 109 | Huanneng Phoenix Waste Heat Recovery Machine |  |  | RS-485 |
| 110 | Zhongfu Shenying Filter |  | ZF\_1 | RS-485 |
| 111 | Zhongfu Shenying Filter |  | ZF\_2 | RS-485 |
| 112 | DeMan air compressor |  | MD8500\_TCP | RS-485 |
| 113 | Ailide medium press machine | EBV\_8\_40 | Huichuan H2u | RS-485 |
| 114 | Universal dry contact air compressor 1 |  |  |  |
| 115 | Universal dry contact air compressor 2 |  |  |  |
| 116 | Ingersoll Rand |  | XE145M\_VSD\_3 | RS-485 |
| 117 | Ingersoll Rand |  | LM\_1 | RS-485 |
| 118 | Ingersoll Rand |  | LM\_VSD\_1 | RS-485 |
| 119 | Ingersoll Rand |  | KT\_VSD\_2 | RS-485 |
| 120 | Ingersoll Rand |  | XE145M\_VSD\_4 | RS-485 |
| 121 | Ingersoll Rand |  | LM\_VSD\_2 | RS-485 |
| 122 | Ingersoll Rand |  | LM\_2 | RS-485 |
| 123 | Ingersoll Rand |  | XE90M\_VSD\_3 | RS-485 |
| 124 | Ingersoll Rand |  | V100T | RS-485 |
| 125 | Ingersoll Rand |  | LM\_VSD\_3 | RS-485 |
| 126 | Ingersoll Rand |  | LM\_3 | RS-485 |
| 127 | Ingersoll Rand |  | LM\_VSD\_4 | RS-485 |
| 128 | Ingersoll Rand |  | LM\_VSD\_5 | RS-485 |
| 129 | Ingersoll Rand |  | LM\_VSD\_6 | RS-485 |
| 130 | Ingersoll Rand |  | KT\_VSD\_3 | RS-485 |
| 131 | Ingersoll Rand |  | SG\_4 | RS-485 |
| 132 | Ingersoll Rand |  | XE145M\_10 | RS-485 |
| 133 | Ingersoll Rand |  | LM\_VSD\_7 | RS-485 |
| 134 | Ingersoll Rand |  | LM\_4 | RS-485 |
| 135 | linguaphone |  | HD37 | RS-485 |
| 136 | [Compair](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E5%BA%B7%E6%99%AE%E8%89%BE&zhida_source=entity) |  | Delcos Ts power frequency | RS-485 |
| 137 | Compair |  | Delcos Ts frequency converter | RS-485 |
| 138 | Haituobin |  | blower | RS-485 |
| 139 | Aigle | BPM110 | Inovance PLC | RS-485 |
| 140 | Orion |  | Omron CVs | RS-485 |
| 141 | Dengfu | SAV250 |  | RS-485 |
| 142 | Dengfu | DH55VSD |  | RS-485 |
| 143 | Erlide | Single container with heat recovery | AIR\_IES\_3 | RS-485 |
| 144 | Erlide | Container dual main controller | AIR\_IES2\_M | RS-485 |
| 145 | Erlide | Container Double Unit 1 # | AIR\_IES2\_1 | RS-485 |
| 146 | Erlide | Container Double Unit 2 # | AIR\_IES2\_2 | RS-485 |
| 147 | Erlide | Container unit (Nvidian GD300) | AIR\_IES\_4 | RS-485 |
| 148 | Erlide | Container unit (Nvidian GD350) | AIR\_IES\_5 | RS-485 |
| 149 | Carter |  | KT\_VSD\_1 | RS-485 |
| 150 | Jaguar |  | JB\_1 | RS-485 |
| 151 | Jiade | container | JD\_1 | RS-485 |
| 152 | Kobelco | AG75 | KB\_11 | RS-485 |
| 153 | Kobelco | VS160+AR | KB\_12 | RS-485 |
| 154 | Baldor | BD-30GS | BD\_30GS | RS-485 |
| 155 | Ingersoll Rand |  | SVT vacuum pump | RS-485 |
| 156 | Ingersoll Rand |  | VS680 vacuum pump | RS-485 |
Centrifuge:
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Serial number | brand | Air compressor series | Controller Model | Communication bus |
| 1 | mountain opening |  |  | RS-485 |
| 2 | Ingersoll Rand | C700，C1000 | Xe145m | RS-485 |
| 3 | Ingersoll Rand | C700，C1000 | Xe145DCU | RS-485 |
| 4 | Sullair | SL400 |  | RS-485 |
| 5 | Atlas |  | MK4 | RS-485 |
| 6 | Atlas |  | MK5 | RS-485 |
| 7 | Atlas |  | MK5 | RS-485 |
| 8 | Ingersoll Rand |  | CMC BCM2.x | RS-485 |
| 9 | Fusheng |  | EDC-PLC | RS-485 |
| 10 | mountain opening |  | S7-1215 | RS-485 |
| 11 | Atlas |  | MK5 | CAN |
| 12 | Atlas | ZH630 | MK5 | CAN |
| 13 | Alfred |  | EDC | RS-485 |
| 14 | Alfred |  | R150 | RS-485 |
| 15 | Hanwha | SM4100 |  | RS-485 |
| 16 | Hanwha | SM4000 |  | RS-485 |
| 17 | Ingersoll Rand | C700 | Xe145DCU | RS-485 |
| 18 | Ingersoll Rand | NX8000 |  | RS-485 |
| 19 | Ingersoll Rand | NX8000\_2 |  | RS-485 |
| 20 | Ingersoll Rand | TA6000 |  | RS-485 |
| 21 | Ingersoll Rand | TA6000\_2 |  | RS-485 |
| 22 | Ingersoll Rand | TA6000\_3 |  | RS-485 |
| 23 | Ingersoll Rand | NX5000 |  | RS-485 |
| 24 | Ingersoll Rand | TA6000\_4 |  | RS-485 |
| 25 | Ingersoll Rand | TA6000\_5 |  | RS-485 |
| 26 | Ingersoll Rand | C700\_2 | Xe145DCU | RS-485 |
| 27 | Sullair | SL400 |  | RS-485 |
| 28 | Sullair | TRE |  | RS-485 |
| 29 | Bao Si | VT |  | RS-485 |
| 30 | Dengfu | VB1200 |  | RS-485 |
| 31 | bold and generous | HM850 |  | RS-485 |
| 32 | Wancong Thermal Heat Recovery Machine |  | CTY600 | RS-485 |
| 33 | [Ling Yu](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E5%87%8C%E5%AE%87&zhida_source=entity) |  | LY\_DB600 | RS-485 |
| 34 | [Magnetic Valley](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=%E7%A3%81%E8%B0%B7&zhida_source=entity) | CG400 | CG/A400 | RS-485 |
| 35 | Ingersoll Rand | TA6000\_6 |  | RS-485 |
| 36 | Ingersoll Rand | NX8000\_3 |  | RS-485 |
| 37 | Ingersoll Rand | TA3000 |  | RS-485 |
**Selection**
|  |  |
| --- | --- |
| model | Feature Description |
| DAQ-GP-AMmodbus-Atlas | Connect Atlas air compressor（[Atlas Copco](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=Atlas+Copco&zhida_source=entity)）MK2, MK4, MK5 computer controllers; Compatible models: Controller MK4 (RS485), MK5 (RS485/CAN), ZH630+MK5 (CAN) |
| DAQ-GP-AMmodbus-[Ingersoll](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=Ingersoll&zhida_source=entity) | Connect Ingersoll air compressor; Compatible models: C700/C1000+Xe145m (RS485)、C700/C1000/C700\_2+Xe145DCU (RS485)、CMC BCM2.x (RS485)、NX5000/NX8000 Series/TA3000/TA6000 Series (RS485) |
| DAQ-GP-AMmodbus-KAISHAN | Connect Kaishan air compressor; Compatible models: Universal model (RS485), equipped with S7-1215 controller (RS485), SL400 (RS485), TRE (RS485), EDC-PLC controller (RS485) |
| DAQ-GP-AMmodbus-Sullair | Connect the Sully air compressor; Compatible models: SL400 (RS485), TRE (RS485) |
| DAQ-GP-AMmodbus-FUSHENG | Connect the Fusheng air compressor; Compatible model: EDC-PLC controller (RS485) |
| DAQ-GP-AMmodbus-TEAI | Connect the Aird air compressor; Compatible models: EDC (RS485), R150 (RS485) |
| DAQ-GP-AMmodbus-Hanwha Power | Connect the Hanhua air compressor; Compatible models: SM4100 (RS485), SM4000 (RS485) |
| DAQ-GP-AMmodbus-BSC | Connect the Bose air compressor; Compatible model: VT (RS485) |
| DAQ-GP-AMmodbus-GD | Connect the Dengfu air compressor; Compatible model: VB1200 (RS485) |
| DAQ-GP-AMmodbus-Himile | Connect the Haomai air compressor; Compatible model: HM850 (RS485) |
| DAQ-GP-AMmodbus-LINGYU | Connect Lingyu air compressor; Compatible model: LY-DB600 (RS485) |
| DAQ-GP-AMmodbus-CIGU | Connect the magnetic valley air compressor; Compatible models: CG400 (CG/A400) (RS485) |
| DAQ-GP-AMmodbus-Wancong | Connect Wancong thermal heat recovery machine; Compatible model: CTY600 (RS485) |
## 1、 Real pain points in factories: how difficult it is to use multiple Atlas air compressors in traditional O&M
In this project, the client's factory area plans to install 4 Atlas air compressors (2 in operation initially and 2 to be expanded later), all of which will operate independently as single machines. The five core pain points on site are:
1. **Data silos, inefficient manual meter reading** Each air compressor parameter (inlet and outlet temperature and pressure, oil pressure, oil temperature, operating time) can only be manually inspected and recorded on site. The data is scattered and not summarized, and there is no one on duty during night shifts and holidays, resulting in delayed detection of abnormalities.
2. **Manual rotation operation results in uneven equipment wear and tear** The start stop and rotation of the unit are all manually operated by the operators, who often forget to switch and operate at full load for a long time, leaving the rest idle, greatly shortening the service life of the entire machine and increasing maintenance costs year by year.
3. **Pipeline pressure fluctuations and serious energy waste** No automatic pressure regulation start stop logic, the unit continues to operate without load during low gas consumption periods; Due to insufficient pressure during peak gas usage, additional manual operation is necessary, resulting in a high proportion of ineffective energy consumption.
4. **No automatic backup for faults, easy to shut down** After a single air compressor fails and shuts down, the system cannot automatically switch to a backup machine, causing a sudden drop in pipeline pressure and forcing the entire production line to stop, resulting in direct production losses.
5. **No historical data, unable to perform preventive maintenance** Lack of complete operating curves and fault records, only repairs can be carried out after damage, and it is impossible to predict filter element, oil and gas, and host losses through long-term data, resulting in frequent sudden failures.
## 2、 Customer core customization needs
Based on the current situation on site, the customer has identified five major functional objectives, which are also common requirements for multi unit air compressor centralized control:
1. **Full parameter centralized visualization** The unified large screen Real-time displays all operating indicators of 4 units: operating time, high and low pressure inlet and outlet temperature/pressure, oil pressure, oil temperature, loading/unloading status, and data refresh in seconds.
2. **Timed balanced rotation operation** Support custom rotation cycle (default 6h), automatic rotation of multiple machines, with only one machine running at the same time and the rest on standby, balancing wear and tear and extending equipment life.
3. **Adaptive start stop of pipeline network pressure** Customizable upper and lower thresholds for pipeline network pressure: if the pressure falls below the lower limit, the backup machine will automatically start to replenish air; Automatically shut down for backup after the pressure meets the standard; The host fault automatically eliminates the queue, and the remaining units continue to be jointly controlled.
4. **Automatic fault isolation to ensure uninterrupted gas supply** When a fault alarm occurs in the operating unit, the system automatically removes it from the operating queue and immediately dispatches the standby unit to be put into operation, achieving uninterrupted gas supply.
5. **Manual/automatic dual-mode free switching** Daily fully automated unmanned operation; One click manual switch for maintenance and testing scenarios, independent start stop for a single unit, flexible configuration of pressure threshold and rotation duration in the background.
## 3、 The whole set of software Hardware integrated solution disassembly
The scheme architecture is divided into three layers:**Hardware Acquisition layer → Joint control logic core layer → Visualization application layer**No need to replace the original air compressor controller, low-cost transformation, supports local offline deployment.
### 1. Hardware Interface layer: Dedicated Atlas air compressor Modbus acquisition Gateway
Core Hardware: DAQ-GP-AMModbus Atlas dedicated data acquisition Gateway
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/95/9533880bc461132b.jpg)
* Communication method: DB9-pin dedicated interface directly connected to Atlas original controller, standard Modbus RTU Protocol one to many acquisition, perfectly compatible with mainstream Atlas controllers such as PPBE0613;
* Hardware Supporting: Industrial grade power adapter, USB 485 debugging cable, supports quick on-site wiring and debugging;
* Core competencies: Protocol conversion, edge data preprocessing, remote reverse control (start stop unit), industrial wide temperature design adapted to harsh workshop environments.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/20/20680debe839361a.jpg)
### 2. Core layer of data and control logic: self-developed industrial data acquisition system
Deploy the local universal industrial Data Acquisition platform, with two core capabilities supporting the entire intelligent control system:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/39/392fae44b079443f.jpg)
1. **Full parameter second level acquisition and storage** Built in Atlas air compressor standard point table, automatically parsing hundreds of parameters such as temperature, pressure, operating status, fault codes, etc., supporting long-term storage of multiple types of databases such as MySQL and SQLite, and permanent retention of historical data.
2. **Customized joint control engine (core differentiation advantage)** Built in self-developed logic engine, natively implementing all intelligent strategies required by customers:
* Timed balanced rotation algorithm;
* Pipeline network pressure linkage start stop logic;
* Automatic removal of faulty equipment and seamless switching of standby machines;
* Manual/automatic mode permission isolation, parameter configuration persistence.
No need for additional PLC or third-party central controller, a set of software realizes dual functions of acquisition and control, significantly reducing project renovation costs.
### 3. Application Display Layer: Customized Air Compressor Configuration Monitoring Screen
Develop a visual interface specifically for air compression stations, divided into**Manual mode, automatic mode**Two sets of screens, both industrial computer and large screen can be deployed:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/27/275684cb35a5862f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/88/88db661efc7c5405.jpg)
The large screen includes six functional modules:
1. **Unit Overview Area**Four air compressors can be visually distinguished based on their three color states of operation, stop, and malfunction;
2. **Real-time Parameter Panel**The exhaust pressure, oil temperature, various levels of temperature and pressure, and cooler pressure of a single unit are clear at a glance;
3. **Joint control parameter configuration area**Online modification of pressure upper and lower limits, rotation stay duration, and one click submission for effectiveness;
4. **Manual operation panel**Single unit independent start stop, loading and unloading control, dedicated for maintenance;
5. **Historical trend curve**Traceability of temperature and pressure change curves at any time period, used for energy consumption analysis and fault tracing;
6. **Automatic alarm pop-up window**Over temperature, low pressure, and fault Real-time pop-up records for easy O&M traceability.
## 4、 Implementation Instructions for Project Landing Site
The implementation cycle of the entire solution is short, and the Gateway guide rail is installed inside the air compressor control cabinet, with simple wiring and no need to modify the original factory circuit. Implementation process: Gateway wiring → Modbus communication debugging → Point configuration → Joint control logic issuance → Large screen configuration debugging → 72 hour stable trial operation. On site engineers can complete all debugging and launch in one day.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bf856cd28203a55f.jpg)![图片](https://picx.zhimg.com/v2-8aa75295b111b41048f554feaa83f5bc_1440w.jpg)
## 5、 Five actual benefits of project implementation (quantifiable value of the factory)
### 1. Visualize management and reduce labor costs
Completely bidding farewell to manual inspection and meter reading, the on duty personnel can grasp the status of the entire station's air compressors with just one industrial computer, reducing the need for one special inspection per shift and significantly reducing manpower investment.
### 2. Run automation to avoid human errors
Automatic rotation throughout the entire process, pressure start stop, to prevent load imbalance caused by operators forgetting to switch or misoperation, uniform wear of the unit, and extended maintenance cycle of the entire machine by more than 30%.
### 3. Accurate on-demand gas supply, achieving significant energy savings
According to the dynamic increase and decrease of unit pressure in the pipeline network, the ineffective operation under no-load is eliminated. Compared with before the renovation, the overall energy consumption of the air compression station has significantly decreased, saving a large amount of electricity bills in the long run.
### 4. High reliability gas supply reduces the risk of production shutdown
The faulty unit is automatically isolated, and the standby unit is seamlessly put into operation, solving the pain point of sudden shutdown and gas interruption, greatly reducing the production losses caused by unplanned shutdown.
### 5. Digitization ofO&Mto achieve predictive maintenance
The complete historical operation database supports energy efficiency analysis and fault tracing, shifting from "post repair" to "early warning maintenance" to reduce the cost of sudden fault repairs.
## 6、 Scenario adaptation and expansion explanation of the solution
1. **Adapting devices**: A full range of Atlas Copco Atlas screw air compressors, supporting the expansion of multiple units, 4, 6 and 8 clusters can be adapted;
2. **Deployment method**Local intranet offline deployment, supporting docking [MES](https://zhida.zhihu.com/search?content_id=279474318&content_type=Article&match_order=1&q=MES&zhida_source=entity)、 SCADA、 Energy management system;
3. **Expanding ability**: Can stack value-added functions such as remote mobile phone alarm, cloud based Remote Monitoring, energy consumption statistics report, OEE analysis, etc;
4. **Compared to the original factory central controller**Under the same joint control function, the entire software Hardware has lower cost and requires less renovation work. The old Atlas unit can achieve intelligent centralized control without replacing the controller.
Multiple Atlas air compressor clusters are managed and controlled, eliminating the need for manual operation and expensive factory control equipment. This integrated solution of "dedicated data collection Gateway+self-developed joint control platform+visual large screen" solves the four core problems of data silos, energy waste, downtime risk, and low efficiency of O&M in manufacturing enterprises at low cost. It is a mature and feasible solution for the digital transformation of air compressor stations.
Do you have issues with manual rotation and unstable pressure for multiple air compressors in your factory area? Welcome to leave a message to exchange renovation experience~