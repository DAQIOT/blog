<https://zhuanlan.zhihu.com/p/1932076700516190020>
---
---
ICS
Record number:
|  |
| --- |
**Q/GDW**
IoTTechnology Enterprise Standard
Q/GDW XXXX—XXXX
|  |
| --- |
Technical specifications for measuring on-site operation terminals
Part 2:[Data collection IoT mobile phone back clip](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E6%89%8B%E6%9C%BA%E8%83%8C%E5%A4%B9&zhida_source=entity)
The technical specification of measuring field operation terminal
Part 2: Mobile phone backclip
|  |
| --- |
|  |
XXXX-XX-XX release
XXXX-XX-XX Implementation
IoTTechnology Release
Table of Contents[Preface II](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1 Scope 12 Normative References 13 Terminology and Definitions 14 Technical Requirements 25 Functional Requirements 86 Safety Requirements 97 Test Requirements 98 Inspection Rules 139 Marking, Packaging, Transportation, and Storage 14 Appendix A (informative) Appearance Reference Diagram 15 Appendix B (normative) Mobile Phone and Data Acquisition IoT Mobile Phone Back Clip Cooperate to Achieve Functions 20 Appendix C (informative)[Measurement communication authentication module](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E8%AE%A1%E9%87%8F%E9%80%9A%E4%BF%A1%E8%AE%A4%E8%AF%81%E6%A8%A1%E5%9D%97&zhida_source=entity)22 Appendix D (Normative) Mobile Phone and Back Clip Communication Protocol 24
---
## As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the data acquisition and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
Technical Specification for Measurement Field Operation Terminal Part 2: Data Acquisition IoT Mobile Phone Back Clip
scope
This document specifies the requirements for the technology, functionality, safety, testing methods, inspection rules, and other aspects of the data acquisition IoT mobile phone back clip in the field of technology marketing metrology.
This document is applicable to the design, manufacturing, inspection, acceptance, and use of the back clip of the data acquisition IoT mobile phone byIoTTechnology.
Normative reference documents
The contents of the following documents constitute essential clauses of this document through normative references in the text. Among them, for referenced documents with dates, only the version corresponding to that date is applicable to this document; The latest version (including all modifications) of the referenced document without a date is applicable to this document.
GB/T 191-2008 Packaging, Storage and Transportation Symbols
GB/T 2423.1—2008 [Environmental testing for electrical and electronic products](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E7%94%B5%E5%B7%A5%E7%94%B5%E5%AD%90%E4%BA%A7%E5%93%81%E7%8E%AF%E5%A2%83%E8%AF%95%E9%AA%8C&zhida_source=entity) Part 2: Test Methods Test A: Low Temperature
GB/T 2423.2-2008 Environmental Testing for Electric and Electronic Products - Part 2: Test Methods - Test B: High Temperature
GB/T 2423.3-2016 Environmental Testing Part 2: Test Methods Test Cab: Constant Damp Heat Test
GB/T 4208-2017 Degrees of Protection Provided by Enclosures (IP Code)
GB/T 5169.11-2017 Fire hazard test for electrical and electronic products
GB/T 13384-2008 General Technical Conditions for Packaging of Mechanical and Electrical Products
GB/T 17626.2-2018 Electromagnetic Compatibility Testing and Measurement Techniques [Electrostatic discharge immunity test](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E9%9D%99%E7%94%B5%E6%94%BE%E7%94%B5%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)
GB/T 17626.3-2016 Electromagnetic Compatibility Testing and Measurement Techniques - Radio Frequency Electromagnetic Field Radiation Immunity Test
GB/T 17626.8-2006 Electromagnetic Compatibility Testing and Measurement Techniques - Power Frequency Magnetic Field Immunity Test
GB/T 22351.3-2008 Identification Cards - Contactless Integrated Circuit Cards - Adjacent Cards - Part 3: Anti collision and Transmission Protocol
GB/T 29768-2013 Information Technology RFID 800/900MHz Air Interface Protocol
Q/GDW 10205-2021 Barcode for Electric Energy Measuring Instruments
Q/GDW 10893-2018 Technical Specification for Electronic Tags for Metrology
Q/GDW 11759-2017 Technical Specification for Electronic Tags of Primary Equipment in Power Grid
ISO/IEC 18000-6 Information Technology - RFID (RFID) for item management - Part 6: Information technology - Radio frequency identification for item management - Part 6: Parameters for air interface communications at 860 MHz to 960 MHz
ISO 14443 Cards and security devices for personal identification - Contactless proximity objects
Terms and Definitions
The following terms and definitions apply to this document.
Measurement communication authentication module
An embedded module that implements key storage and encryption/decryption process control, containing a secure encryption chip, to complete identity authentication and data information encryption/decryption operations.
Measuring field operation terminal
A handheld intelligent device with embedded measurement communication authentication module, used to assist power marketing personnel in on-site operations.
Management System
Manage the information system of the measurement site operation terminal, generate electronic work orders and issue them to the measurement site operation terminal, and receive the execution results of the work orders.
Data collection IoT mobile phone back clip
Assist mobile phones to complete information security interaction with energy meters, collection terminals, agricultural waste control terminals, circuit status inspection devices, and other devices.
RFID Beidou accessories
built-in[Beidou module](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E5%8C%97%E6%96%97%E6%A8%A1%E5%9D%97&zhida_source=entity)With the ultra-high frequency module, the auxiliary back clip realizes geographic information collection and ultra-high frequency tag reading and writing functions.
Security soft algorithm
A secure program installed inside the data acquisition IoT mobile phone back clip to complete key storage, encryption and decryption process control, and achieve identity authentication and data information encryption/decryption operations between the mobile phone and the back clip.
Technical requirements
Environmental Requirements
The climate and environmental requirements are shown in Table 1.
Table 1 Climate and Environmental Requirements
| Serial number | Working climate and environment | scope |
| --- | --- | --- |
| 1 | temperature range | work | -25℃～55℃ |
| Storage and transportation | -40℃～70℃ |
| 2 | Relative humidity range | work | 40％～90％ |
| Storage and transportation | 20％～93％ |
| 3 | atmospheric pressure | 63kPa～106kPa |
| Note: If users have special requirements for the operating environment, they can be separately agreed upon in the purchase contract. |
Appearance and structural requirements
The appearance and structure should meet the following requirements:
1. There should be no obvious dents, scratches, cracks, deformations, etc. on the surface. The surface coating should be uniform, without bubbles, cracks, or detachment. Metal parts should not rust or be damaged. The appearance structure of the data acquisition IoT mobile phone back clip, RFID Beidou accessories, and the combination should refer to the requirements of Appendix A;
2. The components should be securely fastened without looseness, and all operating switches and keys should be flexible, reliable, and convenient. The locking device should not be released on its own;
3. The text, symbols, and signs that describe the functions on the surface should be clear, upright, and firm.
Mechanical performance requirements
It should be able to withstand mechanical vibrations and impacts under normal operating and conventional transportation conditions without causing failure or damage. The mechanical vibration intensity should meet the requirements of Table 2, and the impact strength should meet the requirements of Table 3.
Table 2 Mechanical Vibration Intensity
| Serial number | Name | scope |
| --- | --- | --- |
| 1 | frequency range | 10Hz～150Hz |
| 2 | Displacement amplitude | 0.075mm (frequency ≤ 60Hz) |
| 3 | acceleration amplitude | 10m/s2 (frequency>60Hz) |
Table 3 Impact Strength
| Serial number | Name | scope |
| --- | --- | --- |
| 1 | peak acceleration | 294m/s2 |
| 2 | Pulse duration | 18ms |
| 3 | Shock waveform | Half sine waveform |
Power consumption requirements for the entire machine
The overall power consumption of the machine should meet the following requirements:
1. Shutdown state: current less than 1mA;
2. Standby state: standby current not exceeding 8mA or standby time not less than 1250h;
3. Power on status: When the battery is fully charged, turn on the hotspot and modulation laser infrared functions, control the modulation laser infrared module through Bluetooth, continuously read meters without interruption, and work for no less than 24 hours.
Drop requirements
After falling, the following requirements should be met:
1. After falling from a height of 1.2m ± 0.01m onto a concrete surface while turned off, the shell has no cracks or dents, screws are not loose, the screen is not cracked, internal components are not loose or damaged, there is no abnormal noise when shaken, and it can be used normally;
2. After falling from a height of 1.2m ± 0.01m onto a concrete surface in the powered on state, the shell has no cracks or dents, the screws are not loose, the screen is not cracked, the internal components are not loose or damaged, there is no abnormal noise when shaking, there is no power failure, and it can be used normally.
Shell and its protective performance
mechanical strength
The kinetic energy of (0.2 ± 0.02) J acting on the surface of the shell should not affect its normal operation.
flame retardant performance
Non metallic shells shall comply with the requirements of GB/T 5169.11-2017.
protective performance
It should comply with the IP54 level requirements specified in GB/T 4208-2017.
anti-corrosion
Metal parts should have rust proof and anti-corrosion coatings or plating.
Electromagnetic Compatibility
Electrostatic discharge immunity
According to the test requirements of GB/T 17626.2-2018, under normal working conditions, it should be able to withstand 8kV direct electrostatic discharge applied to its casing and personnel operating parts, as well as indirect electrostatic discharge from adjacent equipment, without any erroneous operation or damage, and should work normally.
Radio frequency radiation electromagnetic field immunity
According to the test requirements of GB/T 17626.3-2016, it should be able to withstand the interference of radio frequency radiation electromagnetic fields with intensities outside the working frequency band as shown in Table 4 without any erroneous operation or damage, and work normally.
Table 4 Main parameters of RF radiation electromagnetic field test
| test project | frequency range | level | test value | Test circuit |
| --- | --- | --- | --- | --- |
| Radio frequency radiation electromagnetic field | 80MHz～1000MHz | 3 | 10V/m | complete machine |
| 1.4GHz～2GHz | 4 | 30V/m | complete machine |
Power frequency magnetic field immunity
According to the test requirements of GB/T 17626.8-2006, it should be able to withstand the influence of a power frequency magnetic field with a frequency of 50Hz and a magnetic field strength of 400A/m, without any erroneous operation or damage, and should work normally.
Basic Hardware
CPU、 Memory requirements
CPU、 The memory should meet the following requirements:
1. CPU、 The memory meets the minimum configuration requirements for the metrological communication authentication module;  
   CPU: Main frequency not less than 48MHz;  
   RAM: Capacity not less than 48KB;  
   FLASH: Capacity not less than 256KB;
2. Support TF storage card expansion with a capacity of no less than 256GB, store information for more than 10 years, and can be used as an external storage device for mobile phones.
Key requirements
The back clip button of the IoT mobile phone should meet the following requirements:
1. The buttons should be flexible and reliable, without jamming or poor contact, and all components should be tightened without looseness;
2. The characters on the keycaps should be clear and durable;
3. The lifespan of the buttons shall not be less than 2 million times.
Battery requirements
The back clip battery of the IoT mobile phone should meet the following requirements:
1. Adopting lithium polymer batteries with a capacity of not less than 10000mAh;
2. Under normal working conditions, the battery should not experience any leakage;
3. To prevent overcharging and overdischarging, stop charging when the temperature is above 55 ° C or below -10 ° C;
4. When turned off and stored, there should be no battery capacity jump greater than 20% after six months, and when in use, there should be no battery capacity jump greater than 1%;
5. There should be prominent markings on the surface of the battery indicating precautions for battery use and operation.
Display screen requirements
The back clip display screen of the IoT mobile phone should meet the following requirements:
1. Refer to Appendix A.4 for dimensions and display symbols;
2. Display color: black background with white text (fault display symbol and charge discharge display symbol are red);
3. The symbol status requirements for functional modules in the display screen are shown in Table 5.
Table 5: Requirements for Display Symbol Status of Functional Modules
| Serial number | display symbols | working status | Other statuses |
| --- | --- | --- | --- |
| 1 | power supply | 1. When turned on, the battery percentage can be viewed (0% -100%); 2. During charging or discharging, the words' charge 'or' discharge 'can be seen. | In other cases, the display symbol should be turned off. |
| 2 | Bluetooth | 1. Bluetooth is turned on normally, but there is no external device connection and the display symbol is flashing; 2. The symbol for successful external device connection remains on. | In other cases, the display symbol should be turned off (such as when the Bluetooth module fails to turn on). |
| 3 | 5G | The 5G module is turned on, and at the same time, the SIM card is inserted and the SIM card connection status is normal, with the display symbol constantly on. | In other cases, the display symbol should be turned off (such as no card detected, no signal, etc.). |
| 4 | WIFI | 1. When the hotspot module is turned on and there is no external device connection, the display symbol flashes; 2. When an external device is successfully connected, the symbol will remain lit. | In other cases, the display symbol should be turned off (such as when the hotspot module fails to turn on). |
| 5 | Modulation infrared | In modulated infrared communication, the display symbol flashes when there is data transmission. | In other cases, the display symbol should be turned off (if there is no data transmission). |
| 6 | Modulation laser infrared | In modulated laser infrared communication, the display symbol flashes when there is data transmission. | In other cases, the display symbol should be turned off (if there is no data transmission). |
| 7 | RS485/RS232 | In RS485/RS232 communication, the display symbol flashes when there is data transmission. | In other cases, the display symbol should be turned off (if there is no data transmission). |
| 8 | RFID | In the read-write tag, the symbol flashes during RFID data transmission. | In other cases, the display symbol should be turned off. |
| 9 | TF card | TF has been inserted and the hard drive is functioning properly, with the display symbol constantly on. | In other cases, the display symbol should be turned off (such as TF card not inserted or unable to read and write normally). |
| 10 | fault | The above display symbol functions are normal, but for faults (such as abnormal operation of the metrological communication authentication module), the display symbol is always on. | In other cases, the display symbol should be turned off. |
Buzzer requirements
The buzzer of the data acquisition IoT mobile phone should have a clear and noiseless sound when it is turned on and interacts with external devices.
Interface Hardware
System Requirements
The configuration of the back clip interface Hardware for IoT mobile phones should meet the requirements in Table 6.
Table 6 Interface Hardware Configuration Table
| Serial number | interface name | System Requirements |
| --- | --- | --- |
| 1 | Modulation infrared communication interface | Must be equipped |
| 2 | Modulation laser infrared communication interface | Must be equipped |
| 3 | Public network wireless communication interface | Must be equipped |
| 4 | Bluetooth communication interface | Must be equipped |
| 5 | External Expansion Interface | Must be equipped |
| 6 | Barcode scanning interface | Must be equipped |
| 7 | High frequency RFID interface | Must be equipped |
| 8 | Ultra high frequency RFID interface | optional |
| 9 | Positioning module interface | optional |
Requirements for modulated infrared communication interface
The modulated infrared communication interface should meet the following requirements:
1. The carrier center frequency of the infrared emitter tube is 38kHz ± 1kHz;
2. The infrared wavelength of the emission tube is 940nm;
3. The effective angle of the infrared emitter tube is ± 17 °;
4. The carrier demodulation center frequency of the infrared receiver tube is 38kHz ± 1kHz;
5. The effective response of the receiver tube is within the infrared wavelength range of 900nm to 1000nm;
6. The receiving range angle of the infrared receiver tube is ± 45 °;
7. The infrared reception distance should not be less than 5m;
8. The transmission baud rate supports 1200bps and 2400bps;
9. The modulated infrared Hardware module should form a -13 ° angle with the top lead hammer surface of the back clamp (flat) and meet the design requirements in Appendix A.
Requirements for modulated laser infrared communication interface
The modulated laser infrared communication interface should meet the following requirements:
1. The wavelength of the infrared laser emitting tube should be 980nm ± 15nm;
2. Optical output power not exceeding 7mW;
3. The effective laser spot should have a diameter of no more than 12cm at 1m, no more than 14cm at 3m, and no more than 18cm at 5m;
4. The auxiliary aiming red laser wavelength should be 650nm, and the distance between the center point of the aiming red spot and the center point of the laser infrared spot should not exceed 1.5cm at 1m, 2cm at 3m, and 3cm at 5m;
5. The modulation laser infrared Hardware module should form a -13 ° angle with the top lead hammer surface of the back clamp (flat) and meet the design requirements in Appendix A.
Requirements for Public Network Wireless Communication Interface
The public network wireless communication interface should meet the following requirements:
1. Meets the relevant network access inspection standards for data acquisition and IoT;
2. Support Nano SIM card or eSIM card;
3. Support hotspot function, using 2.4G/5G dual band, supporting 802.11a/b/g/n/ac Protocol, with a maximum speed of 150Mbps, communication distance greater than 10m, and no less than 4 connections;
4. Supports network standards such as TD-LTE (CAT4), FDD-LTE, NR, etc.
Bluetooth communication interface requirements
The Bluetooth communication interface should meet the following requirements:
1. Bluetooth communication Protocol supports V4.0-EDR and above versions;
2. The transmission rate shall not be less than 115200bps;
3. Power level Class 2 is less than 4dBm, and the connection distance is not less than 10m.
External extension interface requirements
The external expansion interface should meet the following requirements:
1. The form is USB Type-C, supporting USB 2.0 or higher high-speed transmission standards;
2. Equipped with anti-static circuit and external attack protection circuit;
3. The charging and discharging power shall not be less than 18W;
4. It can be converted to RS485, RS232 and other interfaces through USB interface, and the RS485 interface can communicate in an RS485 bus network with at least 128 nodes.
Barcode scanning interface requirements
The barcode scanning interface should meet the following requirements:
1. Support one-dimensional and two-dimensional professional barcode scanning;
2. The barcode scanning module Hardware should form a -13 ° angle with the top lead hammer surface of the back clamp (flat) and meet the design requirements in Appendix A;
3. The code system complies with the requirements of Q/GDW 10205-2021 standard.
High frequency RFID interface requirements
The high-frequency RFID interface should meet the following requirements:
1. The RF working field frequency is 13.56MHz;
2. The working field strength meets the requirements of the alternating electromagnetic field specified in ISO 14443;
3. Transmission Protocol supports ISO 14443 typeA Protocol or GB/T 22351.3-2008 Protocol;
4. When the reading distance is not greater than 5cm, read and write 1000 times, and the reading rate is greater than 99%;
5. Adopting a built-in antenna.
UHF RFID interface requirements
The ultra-high frequency RFID interface should meet the following requirements:
1. Supports ISO/IEC 18000-6 and GB/T 29768-2013 air interface Protocol;
2. Supports two frequency bands: 840-845MHz and 920-925MHz;
3. The transmission power range should support 0-30dBm, with adjustable step size of 1dB. Under the condition of 30dBm transmission power and a success rate of not less than 90%, the read-write distance should meet the requirements of electronic tag read-write distance in Q/GDW 11759-2017 and Q/GDW 10893-2018;
4. Support setting and querying the output power, frequency band, frequency point, application scenario, and duplicate tag filtering time of ultra-high frequency RFID;
5. Support inventory operations for EPC and TID codes of electronic tags that comply with ISO/IEC 18000-6 air interface Protocol;
6. Support reading operations on the EPC area, TID area, user data area, and reserved area of electronic tags that comply with ISO/IEC 18000-6 air interface Protocol;
7. Support writing operations to the EPC area, user data area, and reserved area of electronic tags that comply with ISO/IEC 18000-6 air interface Protocol;
8. Support locking operations on the EPC area, TID area, user data area, and reserved area of electronic tags that comply with ISO/IEC 18000-6 air interface Protocol;
9. Support the deactivation operation of electronic tags that comply with ISO/IEC 18000-6 air interface Protocol;
10. Support inventory operations on tag codes and tag information of electronic tags that comply with GB/T 29768-2013 air interface Protocol;
11. Support reading operations on the tag encoding area, tag information area, and user area of electronic tags that comply with GB/T 29768-2013 air interface Protocol;
12. Support writing operations to the tag encoding area, user area, and security area of electronic tags that comply with GB/T 29768-2013 air interface Protocol;
13. Support locking operations on the tag encoding area, tag information area, user area, and security area of electronic tags that comply with GB/T 29768-2013 air interface Protocol;
14. Support the deactivation operation of electronic tags that comply with GB/T 29768-2013 air interface Protocol.
Interface requirements for positioning module
The positioning module interface should meet the following requirements:
1. Support Beidou or Beidou/GPS dual-mode;
2. In clear, open and unobstructed environments, the positioning accuracy is better than 5m;
3. The synchronization time error shall not exceed 0.1 μ s;
4. The positioning time shall not exceed 60 seconds under cold start conditions.
Functional requirements
Function Configuration
The functions of the data collection IoT mobile phone back clip are shown in Table 7. The functions that should be completed when using a mobile phone in conjunction with a data acquisition IoT mobile phone back clip are listed in Appendix B.
Table 7: The Back Clip Function of IoT Mobile Phones
| Serial number | function item |
| --- | --- |
| 1 | hotspot |
| 2 | portable hard drive |
| 3 | power bank |
Functional item requirements
hotspot
It should be supported as a network hotspot and provide data transmission services.
portable hard drive
Should support as a mobile storage medium to store on-site video, audio, photo and other file data.
power bank
It should support charging mobile phones and other devices as a backup power source.
safety requirements
The safety of the data collection IoT mobile phone back clip should meet the following requirements:
1. Install the metrological communication authentication module that supports the national security SM1, SM2, SM3, SM4, SM7, and SM9 algorithms, as well as the secure software algorithm library that supports the national security SM4 algorithm. The size and pin definitions of the metrological communication authentication module should comply with the requirements of Appendix C;
2. The encryption chip used in the metrological communication authentication module needs to pass the testing of the Data Acquisition IoT Password Management Bureau and obtain a commercial password product model certificate;
3. The key used for the symmetric cryptographic algorithm of the metrological communication authentication module needs to be included in the management of the data acquisition IoT technology electricity information cryptographic infrastructure;
4. The digital certificate used in the asymmetric cryptographic algorithm for metrological communication authentication is a device certificate issued by the Digital Certificate Management System (CA). The digital certificate management system has passed the security review of the Digital Procurement IoT Password Management Bureau, and the root certificate of the digital certificate management system is issued by the Digital Procurement IoT Root Certificate;
5. It has the function of preventing information leakage in the back clip of IoT mobile phones for data collection;
6. It has the function of preventing attacks on the management system through the use of data collection and IoT mobile phone back clips.
Test requirements
Environmental Test
high temperature test
High temperature storage test
According to the Bb category specified in GB/T 2423.2-2008, the test sample should be placed in the center of the high-temperature test chamber in a non powered off state, heated to+70 ℃ for 16 hours, and then taken out. It should be placed under 23 ℃± 2 ℃ and 40% to 60% relative humidity conditions for 2 hours, and the program should be started up to perform performance, function, and appearance tests. The test sample should not show any damage or information changes and should be able to work normally.
High temperature working test
According to the Bb category specified in GB/T 2423.2-2008, place the test sample in the center of the high-temperature test chamber with the power on state, heat it up to+55 ℃, hold it for 2 hours, run the program, and then perform performance, function, and appearance tests. The test sample should not be damaged or have information changes and should be able to work normally.
Low temperature test
Low temperature storage test
According to the Ab class specified in GB/T 2423.1-2008, the test sample should be placed in the center of the low-temperature test chamber in a non powered off state, cooled to -40 ℃ for 16 hours, and then taken out. It should be placed for 2 hours under the conditions of 23 ℃± 2 ℃ and 40% to 60% relative humidity. The program should be started up and then tested for performance, function, and appearance. The test sample should not show any damage or information changes and should be able to work normally.
Low temperature working test
According to the Ab class specified in GB/T 2423.1-2008, the test sample should be placed in the center of the low-temperature test chamber with the power on state, cooled to -25 ℃, kept warm for 2 hours, run the program, and then perform performance, function, and appearance tests. The test sample should not show any damage or information changes and should be able to work normally.
Constant Damp Heat Test
Conduct the test according to the provisions of GB/T 2423.3-2008. The temperature inside the test chamber should be maintained at (50 ± 2) ℃ and the relative humidity should be maintained at (93 ± 3)%. The test period is 48 hours. After the test is completed, it should be restored to atmospheric conditions for 1 to 2 hours, and then performance, function, and appearance tests should be carried out. The test sample should not be damaged or the information should change, and it should be able to work normally. Check that the metal parts of the equipment are free from corrosion and rust.
Visual inspection
Visual inspection of the test sample should comply with the requirements of section 4.2 of this document.
Mechanical performance test
vibration test
The test sample without packaging or battery assembly shall be horizontally fixed on the vibration table for continuous sine oscillation and random oscillation, and shall meet the requirements of section 4.3 of this document. After the test, the appearance of the test sample shall be free of deformation, wear or other deformations and shall be able to work normally.
impact test
Turn on the test sample and apply a pulse duration of 18ms and an acceleration of 294m/s2 in three directions: forward, lateral, and downward. Perform a total of 18 impact tests in each direction, three times in the forward and reverse directions. The test should meet the requirements of section 4.3 of this document. After the test, the appearance of the test sample should not have any deformation, wear, or other deformations, and it should be able to work normally.
Whole machine power consumption test
After fully charging the test sample, turn it on, activate the hotspot and modulation laser infrared functions, control the modulation laser infrared module through Bluetooth, continuously communicate with the backend system, and continuously read the data of the testing equipment, which should meet the requirements of 4.4 in this document.
drop test
The test sample shall be dropped to a cement flat ground at the specified drop height in this document, with a landing requirement of 2 times on each corner and surface, in accordance with the requirements of section 4.5 of this document. The outer shell of the test sample shall be free of cracks or dents, and the screws shall not be loose. The test sample shall be able to work normally.
Protective testing
According to the testing requirements in standard GB 4208-2017, the IP rating test shall be conducted on the test sample, which shall comply with the requirements of 4.6.3 of this document. After the test, there shall be no accumulated water or dust deposition that affects the performance inside the test sample, and it shall not affect the electrical performance and be able to work normally.
electromagnetic compatiblity EMC
Electrostatic discharge immunity test
According to the provisions of GB/T 17626.2-2018, the test sample shall be subjected to direct and indirect discharge under the conditions of severity level 4 and test voltage of 8kV under normal working conditions. The shell and operating parts that may be touched by the operator during normal operation of the direct discharge application site; The indirect discharge application site is on each side of the sample, and the discharge frequency at each sensitive test point is 10 times for positive and negative polarities, with a discharge interval of not less than 1 second. During the test, the sample is allowed to experience short-term communication interruption and instantaneous flashing of the LCD display. Other functions and performance should be normal. After the test, the data acquisition IoT phone back clip should be able to work normally, and the stored data should not change. The functions and performance should comply with the relevant provisions of this document.
[Radio frequency radiation electromagnetic field immunity test](https://zhida.zhihu.com/search?content_id=260816807&content_type=Article&match_order=1&q=%E5%B0%84%E9%A2%91%E8%BE%90%E5%B0%84%E7%94%B5%E7%A3%81%E5%9C%BA%E6%8A%97%E6%89%B0%E5%BA%A6%E8%AF%95%E9%AA%8C&zhida_source=entity)
According to the provisions of GB/T 17626.3-2006, and under the following conditions:
a) General test level:
1. Frequency range: 80MHz to 1000MHz;
2. Severity level: 3;
3. Test field strength: 10V/m (non modulated);
4. Sine wave 1kHz, 80% amplitude modulation.
b) Test level for resistance to RF radiation from digital wireless telephones:
1. Frequency range: 1.4GHz to 2GHz;
2. Severity level: 4;
3. Test field strength: 30V/m (non modulated);
4. Sine wave 1kHz, 80% amplitude modulation.
Note: During the experiment, the test sample should not be damaged or frozen. After the experiment, the test sample should work normally and the stored data should remain unchanged.
Power frequency magnetic field immunity test
According to the provisions of GB/T 17626.8-2006 for post test testing, the test sample should be turned on and the program should be run. It should be placed at the center of a stable and continuous magnetic field with a frequency of 50Hz, a sinusoidal variation over time, and a strength of 400A/m. During the test, the test sample should not be damaged or have any erroneous actions or crashes. After the test, the test sample should work normally and the stored data should not change.
Basic Hardware Test
Button check
Use visual inspection to check the position of the keys, and manually check the on/off status of the keys, which should meet the requirements of 4.8.2 of this document. The key design position should be accurate, and the contact should be reliable and accurate.
Battery capacity test
Take out the battery of the tested sample and connect it to the testing equipment. The test results should meet the requirements of 4.8.3 of this document.
Screen inspection
The test sample should be turned on and operated, and visually inspected. The displayed results should meet the requirements of section 4.8.4 of this document.
Buzzer inspection
After the test sample is turned on, the buzzer should be turned on, and the measurement results should meet the requirements of 4.8.5 of this document.
Interface Hardware Test
Modulation infrared communication test
Activate the modulated infrared communication function on the test sample and communicate with the testing equipment at the 5m test point, which should meet the requirements of 4.9.2 of this document and be able to communicate normally.
Modulation laser infrared communication test
Activate the modulated laser infrared communication function on the test sample and communicate with the testing equipment at different testing points, which should meet the requirements of 4.9.3 of this document and be able to communicate normally.
Upstream channel wireless communication test
Insert the SIM card of the communication operator into the test sample, start the wireless communication module and connect it to the management system for data exchange, which should meet the requirements of 4.9.4 of this document, have no crashes, and upload and download data correctly.
Bluetooth communication test
Enabling Bluetooth communication function on the test sample and connecting it to other Bluetooth devices for communication should comply with the requirements of 4.9.5 of this document.
External Expansion Interface Communication Test
The test sample should be connected to the testing PC for communication and data exchange, in accordance with the requirements of 4.9.6 of this document, without any interruption or crash, and should be able to successfully download files through the computer.
Interface short circuit test
When the test sample is turned on, short-circuit the power and ground terminals of the TYPE-C interface of the test sample in accordance with the requirements of 4.9.6 of this document. After the test, the test sample should be able to work normally or recover on its own.
RS485 communication test
Enable RS485 communication function on the test sample, connect it to the testing equipment through USB interface and RS485 interface for communication, which should comply with the requirements of 4.9.6 of this document and be able to communicate normally within the communication rate range specified in the technical standards of the electric energy meter.
Barcode scanning test
Activate the barcode scanning function on the test sample, read barcode information with an accuracy of no less than 5ml 1000 times, with a recognition rate greater than 99% and a response time of no more than 1s, in accordance with the requirements of 4.9.7 of this document.
High frequency RFID Data Acquisition test
Activate the high-frequency RFID Data Acquisition function on the test sample, read and write standard labels, and read and write 1000 times at a reading distance of 5cm. The reading rate should be greater than 99% and meet the requirements of 4.9.8 of this document.
Ultra high frequency RFID Data Acquisition test
Turn on the ultra-high frequency RFID data reading and writing function of the test sample, connect it to the testing equipment, and the test results should meet the requirements of 4.9.9 of this document.
Geographic Information Collection Experiment
Enable the positioning function of the test sample and obtain positioning information in an open and unobstructed outdoor area on a sunny day, which should comply with the requirements of 4.9.10 of this document.
Basic function check
Hot spot function check
Insert the SIM card of the communication operator into the test sample, turn on the hotspot module in an open and unobstructed space, and connect it to the mobile phone for public network communication. The communication distance, communication speed, and number of connections should meet the requirements of 4.9.4 of this document, and the functions should meet the requirements of 5.2.1 of this document.
Mobile hard drive function check
Insert a TF card into the test sample, enable the portable hard drive function, connect the testing equipment for testing, the storage capacity should meet the requirements of 4.8.1 of this document, and the functionality should meet the requirements of 5.2.2 of this document.
Power bank function check
Connect different mainstream brands of mobile phones to the test samples through charging cables to check the charging status of the phones. The test results should meet the requirements of section 5.2.3 of this document.
Business function check
The test sample should be turned on and perform various functions in accordance with the requirements of Appendix B of this document.
Communication Protocol Consistency Test
Turn on the test sample and communicate with the testing equipment. The communication between the test sample and the mobile phone Protocol should comply with the provisions of Appendix D of this document.
Inspection Rules
The corresponding table of inspection items and inspection stages is shown in Table 8.
Table 8 Correspondence between Inspection Items and Inspection Processes
| Serial number | test project | Full performance test | Factory Inspection | Random inspection and acceptance upon arrival |
| --- | --- | --- | --- | --- |
| 1 | high temperature test |  | — |  |
| 2 | Low temperature test |  | — |  |
| 3 | Constant Damp Heat Test |  | — |  |
| 4 | Visual inspection |  |  |  |
| 5 | vibration test |  | — | — |
| 6 | impact test |  | — | — |
| 7 | Whole machine power consumption test |  | — |  |
| 8 | drop test |  | — | — |
| 9 | Protective testing |  | — | — |
| 10 | Electrostatic discharge immunity test |  | — |  |
| 11 | Radio frequency radiation electromagnetic field immunity test |  | — |  |
| 12 | Power frequency magnetic field immunity test |  | — |  |
| 13 | Button check |  |  |  |
| 14 | Battery capacity test |  | — | — |
| 15 | Screen inspection |  |  |  |
| 16 | Buzzer inspection |  |  |  |
| 17 | Modulation infrared communication test |  |  |  |
| 18 | Modulation laser infrared communication test |  |  |  |
| 19 | Upstream channel wireless communication test |  |  |  |
| 20 | Bluetooth communication test |  |  |  |
| 21 | External Expansion Interface Communication Test |  |  |  |
| 22 | Interface short circuit test |  | — |  |
| 23 | RS485 communication test |  |  |  |
| 24 | Barcode scanning test |  |  |  |
| 25 | High frequency RFID test |  |  |  |
| 26 | Ultra high frequency RFID test | ○ | ○ | ○ |
Table 8 Correspondence between Inspection Items and Inspection Processes (Continued)
| 27 | Geographic Information Collection Experiment | ○ | ○ | ○ |
| --- | --- | --- | --- | --- |
| 28 | Basic function check |  |  |  |
| 29 | Business Function Test |  |  |  |
| 30 | Communication Protocol Consistency Test |  |  |  |
| Note: indicates mandatory inspection items, - indicates non inspection items, ○ indicates mandatory inspection items after selection. |
Marking, packaging, transportation, and storage
sign
The nameplate should have information such as manufacturer, product model, date of manufacture, asset barcode, etc. The asset barcode should be a one-dimensional barcode or RFID electronic tag, and should comply with the provisions of Q/GDW 10205-2021.
The packaging, storage and transportation diagram markings shall comply with the provisions of GB/T 191-2008.
packaging requirements
The packaging should be carried out in accordance with the requirements of GB/T 13384-2008, and the packaging box should meet the requirements of moisture resistance, dust prevention, and shock resistance. The inner packaging box (box) should have a packing list, inspection certificate, stylus and other accessories, as well as relevant random documents.
Transportation requirements
After packaging, it shall not be loaded in open cabins or carriages during long-distance transportation, and shall not be stored in open warehouses during intermediate transportation. It is not allowed to ship flammable, explosive, or corrosive items in the same vehicle (or other transportation vehicles) during transportation, and it is not allowed to be exposed to rain, snow, or liquid substances and mechanical damage.
Storage requirements
When stored, it should be kept in the original packaging box. The warehouse should not contain any harmful gases, flammable, explosive materials, or corrosive chemicals, and there should be no strong mechanical vibration, impact, or magnetic field effects. The packaging box should be placed at least 10cm off the ground and 50cm away from walls, heat sources, cold sources, windows, or air inlets. If there are no other regulations, the storage period should generally be 6 months. If stored in the production plant for more than 6 months, batch by batch inspection should be carried out again, and delivery can only be made after passing the inspection.
---
(informative)  
Reference diagram for the appearance of the back clip of the IoT mobile phone for data collection
Schematic diagram of the appearance of the ordinary data acquisition IoT mobile phone back clip
The appearance diagram of the back clip of a regular data acquisition IoT mobile phone is shown in Figure A.1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f9/f94c515f8ee214c5.jpg)
Figure A.1 Schematic diagram of the appearance of the back clip of a regular data acquisition IoT mobile phone
---
Appearance diagram of RFID Beidou accessories
The appearance diagram of RFID Beidou accessories is shown in Figure A.2.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/74/74d0cfca5f89adb8.jpg)
Figure A.2 Schematic diagram of the appearance of RFID Beidou accessories
---
Appearance diagram of RFID Beidou back clip
The appearance diagram of the RFID Beidou back clip is shown in Figure A.3.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b1/b196e2ecc85fe938.jpg)
Figure A.3 Schematic diagram of the appearance of RFID Beidou back clip
---
Schematic diagram of the appearance of the back clip display screen of the data acquisition IoT mobile phone
The appearance diagram of the back clip display screen of the IoT mobile phone is shown in Figure A.4.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4e9a5ea5d71bee29.jpg)
Figure A.4 Schematic diagram of the appearance of the back clip display screen of the data acquisition IoT mobile phone
---
Schematic diagram of the design of the angle between the control window light strip and the data acquisition IoT mobile phone back clip
The schematic diagram of the angle design for the control window light strip of the data acquisition IoT mobile phone back clip is shown in Figure A.5.
A. Schematic diagram of the design of the angle between the control window light strip and the back clip of the IoT mobile phone for 5 data acquisition
---
(Normative)  
Mobile phone and data collection IoT mobile phone back clip cooperate to achieve functions
Mobile phone and back clip work together to achieve functionality
Function Configuration
The functions that should be completed when using a mobile phone in conjunction with a data acquisition IoT mobile phone back clip are shown in Table B.1.
Table B.1 Functions of Mobile Phone and Data Acquisition IoT Mobile Phone Back Clip Cooperation
| Serial number | function item | Serial number | function item | Serial number | function item |
| --- | --- | --- | --- | --- | --- |
| 1 | On site copying | 2 | Power outage and restoration on site | 3 | Parameter setting and verification |
| 4 | Key download | 5 | Electricity price adjustment | 6 | Clock Settings |
| 7 | barcode scanning | 8 | On site recharge | 9 | Physical ID management |
Functional item requirements
On site copying
On site copying should meet the following requirements:
1. Cooperate with mobile phones to support the correct reading of energy data, demand data, and all other variables and parameter data from the energy meter;
2. Cooperate with mobile phones to support correct reading of data from collection terminals, agricultural waste control terminals, and circuit status inspection devices.
Power outage and restoration on site
When working with a mobile phone, it should support sending control commands to successfully place the energy meter in the states of opening, closing, alarm, alarm release, power protection, and power protection release.
Parameter setting and verification
When cooperating with mobile phones, it should support the correct setting of on-site equipment parameters such as energy meters, collection terminals, agricultural waste control terminals, and circuit status inspection devices, and verify whether the on-site equipment parameters are consistent with the management system parameters.
Key download
When cooperating with mobile phones, it should support the correct updating of certificates and keys in the energy meter, collection terminal, agricultural discharge fee control terminal, circuit status inspection instrument.
Electricity price adjustment
Cooperating with mobile phones should support the correct modification of electricity price information in the energy meter.
Clock Settings
In conjunction with mobile phones, local time calibration should be supported for energy meters, collection terminals, agricultural waste control terminals, and circuit status inspection devices.
barcode scanning
When used in conjunction with mobile phones, it should support barcode scanning to read asset information from on-site devices.
On site recharge
Cooperating with mobile phones should support the successful and accurate transmission of the purchased electricity amount data after payment to the energy meter.
Physical ID management
In conjunction with mobile phones, it should support the reading and writing of physical ID tags during on-site mobile operations.
(informative)  
Measurement communication authentication module
The top-level view of the stamp hole type metrological communication authentication module is shown in Figure C1, the low-level view of the metrological communication authentication module is shown in Figure C2, and the pin definitions of the metrological communication authentication module are shown in Table C1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/68/682ad2c6c696cc18.jpg)
Figure C. Top level view of the metrological communication authentication module
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a1/a13c4c0fd96b1540.jpg)
Figure C-2 Bottom layer View of Measurement Communication Authentication Module
Table C. Pin Definition of Measurement Communication Authentication Module
| Pin name | signal | pin number | Explanation |
| --- | --- | --- | --- |
| VCC | Positive power supply | 15 | Power supply: 1.71V-3.6V |
| GND | negative power supply | 1，3，7，19，23 | power ground |
| RST | Signal input | 11 | Reset, low level effective, duration ≥ 10ms |
| TXD | Signal out | 22 | Serial output |
| RXD | Signal input | 21 | serial input |
| SPI-SSN | Signal input | 4 | SPI chip selection |
| SPI-SCK | Signal input | 12 | SPI clock |
| SPI-MOSI | Signal input | 8 | SPI master device output slave device input |
| SPI-MISO | Signal out | 6 | SPI master device input and slave device output |
| NC | Reserved | 2、5、9、10、13、14、16、17、18、20、24 | no connection |
| Note 1: Low level VL 0V ≤ VL ≤ 0.33V. Note 2: High level VH 2.6V ≤ VH ≤ 3.3V. |
(Normative)  
Mobile phone and back clip communication Protocol
physical layer
Bluetooth communication is used between the phone and the back clip.
Data Link Layer
General Requirements
This Protocol is a full duplex communication method with a master-slave structure. The mobile phone serves as the main station, while the backpack serves as the secondary station. Each back clip has its own address code. The establishment and termination of communication links are controlled by information frames sent by the main station. Each frame consists of 9 fields: frame start symbol, slave address field, data field length, frame number, control code, function code, data field, frame information vertical checksum, and frame end symbol. Each section is composed of several bytes.
The frame data follows the principle of low byte first and high byte second.
Byte format
Each byte contains an 8-bit binary code, which is transmitted with a start bit (0), an even check bit, and a stop bit (1), totaling 11 bits. The transmission sequence is shown in the following figure. D0 is the least significant bit of a byte, and D7 is the most significant bit of a byte. Pass low first, then high. Refer to Figure D.1.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
Figure D.1 Byte Format
frame format
Basic structure
97FFFFFFFFAAAAAAAAAAAA9700000140010169E9
A frame is the fundamental unit for transmitting information. The frame format is shown in Table D.1.
Table D.1 Frame Format
| explain | code |
| --- | --- |
| Frame start symbol | 97H |
| Device Function | TYPE |
| Back clip Mac address | A0 |
| A1 |
| A2 |
Table D.1 (Continued)
| explain | code |
| --- | --- |
|  | A3 |
| A4 |
| A5 |
| Frame start symbol | 97H |
| Data field length | L |
| Frame Number | SEQ |
| Control code | C |
| function code | Fn |
| data domain | DATA |
| Verification code | CS |
| end marker | E9H |
Master station request frame (downlink): a frame initiated by the master station and responded by the slave station.
Slave normal response frame (uplink): initiated by the master station, a slave normal response frame with a data field length of 0.
Slave station abnormal response frame (uplink): initiated by the master station, the slave station abnormal response frame consists of an error code ERR in the data field. The frame start symbol 97H indicates the beginning of a frame of information, with a value of 97H=10010111B.
Equipment Function TYPE
Device function, 4-byte BIN code, as shown in Table D.2.
Table D.2 Equipment Functions
| Bit byte | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TYPE0 | Ultra high frequency RFID | Beidou module | retain | retain | retain | retain | retain | retain |
| TYPE1 | RS485 | retain | retain | retain | retain | retain | retain | retain |
| TYPE2 | retain | retain | retain | retain | retain | retain | retain | retain |
| TYPE3 | retain | hotspot | SIM card | scan | High frequency RFID | Laser infrared | Ordinary infrared | Measurement communication authentication module |
The device query function uses broadcast FFFFFFFFH, which is commonly used for request initiators.
A back clip can support multiple device functions. Setting 1 indicates that the device function is valid, and setting 0 indicates that the device is not available.
Address domain A0-A5
The address field consists of 6 bytes, namely the Bluetooth Mac address on the back, and the communication address AAAAAAAAAAAAAH is the broadcast address, which is mostly used for request initiators. During address domain transmission, the low byte comes first and the high byte comes last.
Data field length L
L is the number of bytes in the data field, which is 2 bytes. L=0 indicates no data field. When transmitting data domain length, low bytes come first and high bytes come last.
data domain
The structure of the data domain changes with the function of the control code.
Frame number SEQ
Each pair of master and slave devices has an independent frame number SEQ consisting of D7-D0 bits with a counting range of 0-255, used to record the current frame number. For every frame of message sent, the counter increments by 1 and cycles from 0 to 255, increasing by 1; Resend the frame without adding 1.
The frame number SEQ of the response frame is consistent with the frame number of the request frame. If there are multiple response frames in a request frame, the frame numbers of subsequent response frames will increase by 1 on the basis of the frame number of the first response frame, with a value range of 0-255.
Control code C
Control code format
The format of the control code is shown in Table D.3.
Table D.3 Control Code Format
|  | D7 | D6 | D5 | D4 | D3～D0 |
| --- | --- | --- | --- | --- | --- |
| Downward direction | Transmission direction position | Master and slave station signs | Error flag | Encryption flag bit | reserved bit |
| Upward direction | 0: Terminal sends 1: Back clip sends | 0: Slave device 1: Master device | 0: Normal response 1: Incorrect response | 0: plaintext 1: ciphertext | Default is 0 |
Transmission direction and master-slave station identification
A transmission direction bit of 0 indicates that this frame is sent by the terminal, while a bit of 1 indicates that this frame is sent by the back clip.
A master-slave station flag of 0 indicates that the sender of this frame is acting as a slave device, while a flag of 1 indicates that the sender of this frame is acting as the master device.
The transmission direction position and the master slave station flag position should be used in conjunction.
Transmission direction bit=0, master-slave station flag=0: indicates the response of the terminal to the back clip report.
Transmission direction bit=0, master-slave station flag=1: indicates the request from the terminal.
Transmission direction bit=1, master-slave station flag=0: indicates the response of the back clamp to the terminal's request.
Transmission direction bit=1, master-slave station flag=1: indicates active reporting of the back clamp.
Error flag position
Indicates whether this frame is a normal response message.
The default value for the request frame is 0, indicating success. If there is an abnormal response, the value should be 1, and an error response code should be returned in the data field.
Encryption flag bit
Indicates whether the data domain content of this frame needs to be encrypted. When the flag is 1, decryption is required. Please refer to the appendix for the encryption process[encryption scheme](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)。
Function code Fn
Function code Fn format
Function code Fn has a data length of 2 bytes, with the low byte at the beginning and the high byte at the end. The definitions of F0 and F1 are shown in Table D.4.
Table D.4 Function Code Fn Format
| F0 | F1 |
| --- | --- |
| function code | function code |
Function code F0
The definition of function code F0 is shown in Table D.5.
Table D.5 Definition of Function Code F0
| Function code (F0) | Functional Definition |
| --- | --- |
| 01H | Query general parameters |
| 0FH | upgrade |
| B0H | back clip |
| 20H | Ultra high frequency RFID |
| C0H | Beidou module |
| Other | spare |
Function code F1
Query general parameters (F0=0x01)
The definition of the function code F1 for querying general parameters is shown in Table D.6.
Table D.6: Function Code F1 Definition for Querying General Parameters
| Function code (F1) | Function code definition |
| --- | --- |
| 01H | retain |
| 02H | Equipment status |
| 03H | retain |
| 04H-FEH | spare |
| FFH | Invalid |
Online upgrade (F0=0x0F)
The definition of the online upgrade function code F1 is shown in Table D.7.
Table D.7 Definition of Online Upgrade Function Code F1
| Function code (F1) | Function code definition |
| --- | --- |
| 01H | Request upgrade |
| 02H | File Transfer |
| 03H | Start upgrading |
| 04H-FEH | spare |
| FFH | Invalid |
Back clip (F0=0xB0)
The definition of the back clip function code F1 is shown in Table D.8.
Table D.8 Definition of Back Clip Function Code F1
| Function code (F1) | Function code definition |
| --- | --- |
| 01H | Get back clip information |
| 02H | Set the automatic closing time for the back clip |
| 03H | Obtain the power status of the module |
| 04H | Module power on/off |
| 05H | Obtain module communication parameters |
| 06H | Set module communication parameters |
| 07H | Module data forwarding |
| 08H | Set the advanced function startup status after booting up |
| 09H | Get the startup status of advanced functions after booting up |
| 0AH-18H | retain |
| 19H | Obtain Bluetooth Pin Code |
| 20H | Obtain business status and device fingerprints |
| 21H | SM4 key negotiation begins |
| 22H | SM4 key negotiation completed |
| 23H | SM4 key issuance |
| 24H-FFH | retain |
| 30H | SIM card communication parameter settings |
| 31H | SIM card communication parameter reading |
| 32H | Check the SIM card connection status |
| 33H | Configure hotspot parameters |
| 34H | Get hotspot parameters |
| 35H | Set hotspot startup and shutdown |
| 36H | Get hotspot status |
| 37H | Set the power bank function to turn on and off |
| 38H | Set the mobile hard drive function to start and turn off |
Ultra high frequency (F0=0x20)
The definition of the ultra-high frequency function code F1 is shown in Table D.9.
Table D.9 Definition of Ultra High Frequency Function Code F1
| Function code (F1) | Function code definition |
| --- | --- |
| 01H | RFID parameter query |
| 02H | RFID parameter setting |
| 03H | Stop RFID operation |
| 04H | Request support for the measurement communication authentication module (initiated by the slave station) |
Table D.9 (Continued)
| Function code (F1) | Function code definition |
| --- | --- |
| 05H | EPC inventory |
| 06H | EPC selection label |
| 07H | EPC Clearing Selection Parameters |
| 08H | EPC reads tag data |
| 09H | EPC writes label data |
| 0AH | EPC lock label |
| 0BH | EPC inactivation label |
| 0CH | GB inventory |
| 0DH | GB Select Label |
| 0EH | GB Clearing Selection Parameters |
| 0FH | GB Read Label Data |
| 10H | GB write label data |
| 11H | GB lock label |
| 12H | GB Inactivation Label |
| 13H-FEH | spare |
| FFH | Invalid |
Positioning module (F0=0xC0)
The definition of Beidou module function code F1 is shown in Table D.10.
Table D.10 Definition of Ultra High Frequency Function Code F1
| Function code (F1) | Function code definition |
| --- | --- |
| 01H | Query NTRIP configuration information |
| 02H | Configure NTRIP information |
| 03H | Obtain location information |
Data field DATA
Query general parameters (F0=0x01)
Equipment status (F1=0x02)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.11.
Table D.11 Data Unit of Normal Response Frame for Equipment Status Slave Station
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| battery level | BCD | V | 2 | Format: NN-NN, battery voltage |
| Battery Percentage | BCD | % | 1 | Percentage of battery charge |
| Reserved | BCD |  | 4 |  |
The data unit of the abnormal response frame from the slave station is shown in Table D.12.
Table D.12 Data Unit for Abnormal Response Frame of Equipment Status Slave Station
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Online upgrade (F0=0x0F)
Request upgrade (F1=0x01)
The main station requests frame data units as shown in Table D.13.
Table D.13 Request to Upgrade Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Device Model | ASCII |  | 12 | 12 bit ASCII code |
| Device ID number | HEX |  | 6 | Device ID, i.e. device address |
| Hardware version | BCD |  | 2 | Format: NN-NN, Hardware version number, such as 1.00, the corresponding Hardware version for the current new software version |
| Hardware Version Date | BCD |  | 3 | Format: YYMMDD, Year Month Day |
| New software version | BCD |  | 4 | Format: NN-NN.NN-NN, software version number, such as 1.00.00.01 |
| New software version date | BCD |  | 3 | Format: YYMMDD, Year Month Day |
| Upgrade password | BCD |  | 4 | Manufacturer upgrade password, initialized to 00000000 |
| Note: Hardware version, Hardware version date, new software version, new software version date, and upgrade password all need to be available in the upgrade package, please refer to the upgrade file format. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.14.
Table D.14 Request to Upgrade Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.1 Request to Upgrade Error Codes |
| Note: Refer to D.3.6 Back clip error coding |
File transfer (F1=0x02)
The main station requests frame data units as shown in Table D.15.
Table D.15 File Transfer Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Total number of file packages n | BIN |  | 2 | (Low byte before high byte) |
| Package i (i ≤ n) | BIN |  | 2 | (Low byte before high byte) |
| The length of the i-th package | BIN |  | 2 | 1024 byte integer multiples (low byte first, high byte second) |
| Package i data | BIN |  | N |  |
| The i-th packet data verification CRC16 | BIN |  | 2 | Using CRC16 checksum, refer to D.4.2 CRC16 checksum (low byte first, high byte second) |
| Note: 1024 bytes are sent per frame. If the last frame is less than 1024 bytes, 0xFF is automatically added, and the CRC is the CRC after 0xFF is added. |
The normal response frame data unit of the slave station is shown in Table D.16.
Table D.16 Data Unit of Normal Response Frame for File Transfer from Slave Station
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Request package number i | BIN |  | 2 | (Low byte before high byte) |
The data unit of the abnormal response frame from the slave station is shown in Table D.17.
Table D.17 Data Unit of Abnormal Response Frame for File Transfer from Slave Station
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.2 File Transfer Error Encoding |
| Request package number i | BIN |  | 2 | (Low byte before high byte) |
| Note: Refer to D.3.6 Back clip error coding |
Start upgrade (F1=0x03)
The main station requests frame data units as shown in Table D.18.
Table D.18: Starting to upgrade the main station request frame data unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Total number of file packages | BIN |  | 2 | (Low byte before high byte) |
| File total verification code CRC16 | BIN |  | 2 | Using CRC16 checksum, refer to D.4 CRC16 checksum (low byte first, high byte last) |
| Upgrade password | BIN |  | 4 | Upgrade password |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.19.
Starting from Table D.19, upgrade of slave station abnormal response frame data unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.3 to start upgrading error codes |
| Note: Other errors: refer to D.3.6 Back clip error coding |
Back clip (F0=0xB0)
Get back clip information (F1=0x01)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.20.
Table D.20 Data Unit for Obtaining Back Clamp Support Module Information in Normal Response Frame Format from the Station
| parameter name | data format | byte count | Parameter Description |
| --- | --- | --- | --- |
| Device Model | HEX | 12 | 12 bit ASCII code |
| Device ID number | HEX | 6 | Device ID, i.e. device address |
| Hardware Version number | BCD | 2 | Format: NN. NN Hardware version number, such as 1.00 |
| Hardware Version Date | BCD | 3 | Format: YYMMDD Year Month Day |
| software version number | BCD | 4 | Format: NN-NN.NN-NN, software version number, such as 1.00.00.01 |
| Software version date | BCD | 3 | Format: YYMMDD, Year Month Day |
| battery capacity | BCD | 4 | Unit: mAh |
| Supported Hardware module information | BIN | 4 | Refer to the definition of device type TYPE |
| Back clip does not interact with automatic closing time | HEX | 2 | Unit: minutes (low byte first, high byte last, such as 60 minutes equals 3c00) |
| Manufacturer Code | HEX | 24 | Manufacturer's unique identifier |
| Manufacturer name | HEX | 1+N | The first byte of the Chinese character to hexadecimal conversion of the manufacturer name represents the value of N, which is the byte length of the hexadecimal data for the manufacturer name. GBK encoding is used for converting Chinese characters to hexadecimal |
The data unit of the abnormal response frame from the slave station is shown in Table D.21.
Table D.21 Data Unit for Obtaining Back Clamp Support Module Information from Station Abnormal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Set the automatic closing time for the back clip without interaction (F1=0x02)
The main station requests frame data units as shown in Table D.22.
Table D.22: Setting the automatic shutdown time for the back clip without interaction. Main station requests frame data units
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Back clip does not interact with automatic closing time | HEX | Min | 2 | The automatic shutdown time of the back clip after no interaction, with a default value of 60 minutes (low byte first, high byte second) |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.23.
Table D.23: Setting the automatic shutdown time for the back clip without interaction. Abnormal response frame data unit from the station
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Get module power status (F1=0x03)
The main station requests frame data units as shown in Table D.24.
Table D.24: Data Unit of Master Station Request Frame for Obtaining Module Power Status
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
The normal response frame data unit of the slave station is shown in Table D.25.
Table D.25 Data Unit for Obtaining Module Power Status and Main Station Normal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| power state | HEX |  | 1 | 00H is off, 01H is on |
The data unit of the abnormal response frame from the slave station is shown in Table D.26.
Table D.26 Data Unit for Obtaining Module Power Status from Station Abnormal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Module power on/off (F1=0x04)
The main station requests frame data units as shown in Table D.27.
Table D.27 Module Power On/Off Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| control command | HEX |  | 1 | 0x00: Close, 0x01: Open |
| Note: Ordinary infrared and laser infrared cannot coexist in the on state, and the switching logic between laser infrared and ordinary infrared modules needs to be implemented inside the back clip. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.28.
Table D.28 Module Power On/Off Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Obtain module communication parameters (F1=0x05)
The main station requests frame data units as shown in Table D.29.
Table D.29 Obtaining Module Communication Parameters Main Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
Normal response frame from the slave station: see Table D.30.
Table D.30 Obtaining Module Communication Parameters Main Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| Communication baud rate | HEX |  | 2 | Communication baud rate/300; Default is 4, which is 1200bps (low byte first, high byte second) |
| Verification method | HEX |  | 1 | 0: No verification; 1: Occasional verification; 2: Odd verification |
| data bit | HEX |  | 1 | Data bits, 5, 6, 7, 8; Default 8-bit |
| stop bit | HEX |  | 1 | 0 has no stop position, 1 has one stop position, 2 has two stop positions, 3 has one and a half stop positions |
| timeout period | HEX | millisecond | 2 | Response timeout, unit: ms (low byte before high byte) |
The data unit of the abnormal response frame from the slave station is shown in Table D.31.
Table D.31 Obtaining Module Communication Parameters from Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Set module communication parameters (F1=0x06)
The main station requests frame data units as shown in Table D.32.
Table D.32 Setting Module Communication Parameters Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| Communication baud rate | HEX |  | 2 | Communication baud rate/300; Default is 4, which is 1200bps (low byte first, high byte second) |
| Verification method | BIN |  | 1 | 0: No verification; 1: Occasional verification; 2: Odd verification |
| data bit | BIN |  | 1 | Data bits, 5, 6, 7, 8; Default 8-bit |
| stop bit | BIN |  | 1 | 0 has no stop position, 1 has one stop position, 2 has two stop positions, 3 has one and a half stop positions |
| Backclip Hardware module data response timeout | HEX | Milliseconds (Ms) | 2 | Backclip Hardware module reads data response timeout (low byte first, high byte second) |
| Note: There is a situation where a separate item is set. If the communication baud rate and timeout parameters are set to 0xFF, and the values of the verification method, data bit, and stop bit parameters are set to 0xFF, the corresponding item will not be set. In addition, the back clamping party needs to perform data verification on the incoming parameters. If they are not reasonable, a failure response will be returned. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.33.
Table D.33 Setting Module Communication Parameters Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| error code | BIN |  | 1 | See D.3.6 Back clip error coding |
Module data forwarding (F1=0x07)
The main station requests frame data units as shown in Table D.34.
Table D.34 Module Data Forwarding Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| Forwarding data type | HEX |  | 1 | Refer to D.3.5 Command Types |
| Forwarding data length | HEX |  | 2 | The length of forwarded data (low bytes first, high bytes last) |
| Forwarding data (complete command) | HEX |  | N | A complete command. Measurement communication authentication module module: The command is the measurement communication authentication module request message meter interaction module (including laser infrared, ordinary infrared, serial port): the command is 698, 645, 1376.1 request message high-frequency RFID: is the electronic sealing command. |
| Note: When forwarding the data that needs to be forwarded to the corresponding module, the back clip needs to ensure that the target Hardware module is powered on. |
Normal response frame from the slave station: see Table D.35.
Table D.35 Module Data Forwarding Main Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| Response data type | HEX |  | 1 | Refer to D.3.5 Command Types |
| Response data length | HEX |  | 2 | The length of the response data (low bytes first, high bytes last) |
| Hardware module response data | HEX |  | N | A complete response data. Measurement communication authentication module module: The command is the response message of the measurement communication authentication module. The meter interaction module (including laser infrared, ordinary infrared, serial port): The command is 698, 645, 1376.1. The response message is high-frequency RFID: electronic seal response data. |
The data unit of the abnormal response frame from the slave station is shown in Table D.36.
Table D.36 Module Data Forwarding Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hardware Module Type | HEX |  | 1 | Refer to D.3.4 Back clip Hardware module type code |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
| Error response data length | HEX |  | 2 | Length of error response data (low byte first, high byte last) |
| Hardware module error response data | HEX |  | N | The back clip receives incorrect data, such as incomplete messages, garbled data, etc. |
Set the advanced function startup status after booting up (F1=0x08)
The main station requests frame data units as shown in Table D.37.
Table D.37: Setting the Advanced Function Startup Status after Power On, Main Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| function item | Hex |  | 1 | 00- Hotspot 01- Power bank 02- Mobile hard drive |
| Startup status | Hex |  | 1 | 00- Do not start after booting up 01- Start up after booting up 02 Start up after Bluetooth authentication is passed |
| \*Explanation: The three major functions of the power bank, portable hard drive, and hotspot on the back clip have restrictions on startup and use. If set to 00, F1=37 and 38 function codes are required to set them on and off |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.38.
Table D.38: Setting the Advanced Function Startup Status After Power On: Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Get the advanced function startup status after booting up (F1=0x09)
The main station requests frame data units as shown in Table D.39.
Table D.39: Data Unit of Master Station Request Frame for Obtaining Advanced Function Startup Status after Power On
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| function item | Hex |  | 1 | 00- Hot topics; 01- Power bank; 02- Mobile hard drive |
The normal response frame data unit of the slave station is shown in Table D.40.
Table D.40: Data Unit for Obtaining the Normal Response Frame of the Slave Station for Advanced Function Startup Status after Power On
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| function item | Hex |  | 1 | 00- Hot topics; 01- Power bank; 02- Mobile hard drive |
| state | Hex |  | 1 | 00- Do not start after booting up; 01- Start up and startup; 02 Start up after Bluetooth authentication is passed |
The data unit of the abnormal response frame from the slave station is shown in Table D.41.
Table D.41: Data Unit for Obtaining the Startup Status of Advanced Functions after Power on from Station Abnormal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Bluetooth connection - Obtain Bluetooth pairing PIN code (F1=0x19)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.42.
Table D.42 Bluetooth Connection - Obtaining Bluetooth Pairing PIN Code
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Bluetooth PIN code information | HEX |  | 16 | PIN code information for Bluetooth |
| Fingerprint data (device ID) | HEX |  | 8 | Fingerprint data |
The data unit of the abnormal response frame from the slave station is shown in Table D.43.
Table D.43 Bluetooth Connection - Obtaining Bluetooth Pairing PIN Code Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Key initial installation - SM4 obtains business status and device fingerprint (F1=0x20)
The main station requests frame data units as shown in Table D.44
。
Table D.44 Module Data Forwarding Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Bluetooth Pinfo information to be decrypted | HEX |  | 16 | Bluetooth Pinfo information to be decrypted |
| Note: When forwarding the data that needs to be forwarded to the corresponding module, the back clip needs to ensure that the target Hardware module is powered on. |
The normal response frame data unit of the slave station is shown in Table D.45.
Table D.45 Key Initial Installation - SM4 Obtaining Business Status and Device Fingerprint Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Fingerprint data (device ID) | HEX |  | 8 | Fingerprint data |
| Business status | HEX |  | 1 | 10: Factory testing status refers to the state where only the factory key IK is installed, and key negotiation testing can be conducted using IK. 11: In use status refers to the state where the authentication key SIK has been installed. If no key negotiation has been conducted at this time, SIK will be used for key negotiation. |
The data unit of the abnormal response frame from the slave station is shown in Table D.46.
Table D.46 Key Initial Installation - SM4 Obtaining Business Status and Device Fingerprint Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.7 Key Agreement Error Encoding |
| Note: Other errors: refer to D.3.6 Back clip error coding |
Authentication and key negotiation - SM4 negotiation begins (F1=0x21)
Main station request frame: See Table D.47 for data units.
Table D.47 Authentication and Key Negotiation - SM4 Negotiation Start Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| The ciphertext of R1 | HEX |  | 32 | The ciphertext of R1 |
The normal response frame data unit of the slave station is shown in Table D.48.
Table D.48 Authentication and Key Negotiation - SM4 Negotiation Start Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| The ciphertext of R2 | HEX |  | 48 | The ciphertext of R2 |
The data unit of the abnormal response frame from the slave station is shown in Table D.49.
Table D.49 Authentication and Key Negotiation - SM4 Negotiation Starting from Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.7 Key Agreement Error Encoding |
| Note: Other errors: refer to 3.6 Back clip error coding |
Authentication and Key Negotiation - SM4 Negotiation Completed (F1=0x22)
The main station requests frame data units as shown in Table D.50.
Table D.50 Authentication and Key Negotiation - SM4 Negotiation End Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Ciphertext data | HEX |  | 16 | The encrypted data sent from the mobile end |
The normal response frame data unit of the slave station is shown in Table D.51.
Table D.51 Authentication and Key Negotiation - SM4 Negotiation End Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Certification success symbol | HEX |  | 1 | Certification success symbol |
The data unit of the abnormal response frame from the slave station is shown in Table D.52.
Table D.52 Authentication and Key Negotiation - SM4 Negotiation End Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.7 Key Agreement Error Encoding |
| Note: Other errors: refer to 3.6 Back clip error coding |
Authentication and Key Agreement - SM4 Key Issuance (F1=0x23)
The main station requests frame data units as shown in Table D.53.
Table D.53 Authentication and Key Agreement - SM4 Key Issuance
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Key distribution data | HEX |  | N | Key data |
The normal response frame data unit of the slave station is shown in Table D.54.
Table D.54 Authentication and Key Agreement - SM4 Key Issuance Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Key issuance successful identifier | HEX |  | 1 | Key issuance successful identifier |
The data unit of the abnormal response frame from the slave station is shown in Table D.55.
Table D.55 Authentication and Key Agreement - SM4 Key Issuance Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.7 Key Agreement Error Encoding |
| Note: Other errors: refer to D.3.6 Back clip error coding |
SIM card communication parameter settings (F1=0x30)
The main station requests frame data units as shown in Table D.56.
Table D.56 SIM Card Parameter Settings Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| APN Name | ASCII |  | 16 | Low byte in front, high byte in back, insufficient to fill 0 (Hex) |
| Private network username | ASCII |  | 16 | Low byte before high byte, 16 bytes, less than 0 (Hex) |
| Private network user password | ASCII |  | 16 | Low byte before high byte, 16 bytes, less than 0 (Hex) |
| Proxy IP address | BIN |  | 4 |  |
| Proxy port number | BIN |  | 2 |  |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.57.
Table D.57 SIM Card Parameter Settings Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error Code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
SIM card communication parameter reading (F1=0x31)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.58.
Table D.58 SIM Card Communication Parameter Reading Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| APN Name | ASCII |  | 16 | Low byte in front, high byte in back, insufficient to fill 0 (Hex) |
| Private network username | ASCII |  | 16 | Low byte before high byte, 16 bytes, less than 0 (Hex) |
| Private network user password | ASCII |  | 16 | Low byte before high byte, 16 bytes, less than 0 (Hex) |
| Proxy IP address | BIN |  | 4 |  |
| Proxy port number | BIN |  | 2 |  |
The data unit of the abnormal response frame from the slave station is shown in Table D.59.
Table D.59 SIM Card Communication Parameter Reading Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Query SIM card connection status (F1=0x32)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.60.
Table D.60 Query SIM Card Connection Status Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| SIM card logo | BIN |  | 1 | 00H: Normal 01H: Unable to recognize SIM card 02H: Arrears or downtime |
| Connect operator logo | BIN |  | 1 | 00H: Normal 01H: Abnormal |
| Network registration logo | BIN |  | 1 | 00H: Normal 01H: Abnormal |
| APN parameter setting flag | BIN |  | 1 | 00H: Normal 01H: Abnormal |
| Connect to the main station's dedicated network logo | BIN |  | 1 | 00H: Normal 01H: Abnormal |
| Login to the main site private network logo | BIN |  | 1 | 00H: Normal; 01H: Abnormal |
| Reserved error flag 1 | BIN |  | 1 | 00H: Normal 01H: Abnormal |
| CCID | ASCII |  | 22 | Insufficient high-order bits are filled with 0x00, with low bytes before and high bytes after |
| IMEI | ASCII |  | 15 | Communication IMEI number, if it is insufficient, add 0x00 to the high bit, with the low byte before the high byte |
| Obtained IP address | BIN |  | 4 | IP address assigned to SIM card |
| signal strength | BCD |  | 1 | 99 unknown 0-31 signal strength |
| Note: The F1=30 frame command needs to be sent first, otherwise the connection status cannot be established. |
The data unit of the abnormal response frame from the slave station is shown in Table D.61.
Table D.61 Obtaining SIM Card Detection Information from Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Configure hotspot parameters (F1=0x33)
The main station requests frame data units as shown in Table D.62.
Table D.62: Configuring Hotspot Parameters - Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hotspot Name | ASCII |  | 20 | Insufficient high-order bits are filled with 0x00, with low bytes before and high bytes after |
| Hot frequency band | Hex |  | 1 | 00- Configure 2.4G01- Configure 5G |
| Hotspot security | Hex |  | 1 | 00 Authentication Type: Open, Encryption Mode: None 01 Authentication Type: WPA2, Encryption Mode: PSK When this field is 00, the subsequent hotspot password data is meaningless |
| Hotspot Password | ASCII |  | 16 | Insufficient high-order bits are filled with 0x00, with low bytes before and high bytes after |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.63.
Table D.63: Configuring Hotspot Parameters - Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Get hotspot parameters (F1=0x34)
Master station request frame data unit: none. The normal response frame data unit of the slave station is shown in Table D.64.
Table D.64 Obtaining Hotspot Parameters from Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hotspot Name | ASCII |  | 20 | Insufficient high-order bits are filled with 0x00, with low bytes before and high bytes after |
| Hot frequency band | Hex |  | 1 | 00- Supports only 2.4G01- Supports only 5G02- Supports both 2.4G and 5G dual band WIFI |
| Hotspot security | Hex |  | 1 | 00 Authentication Type: Open, Encryption Mode: None 01 Authentication Type: WPA2, Encryption Mode: PSK When this field is 00, the subsequent hotspot password data is meaningless |
| Hotspot Password | ASCII |  | 16 | Insufficient high-order bits are filled with 0x00, with low bytes before and high bytes after |
The data unit of the abnormal response frame from the slave station is shown in Table D.65.
Table D.65: Obtaining Hotspot Parameters from Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Set hotspot startup/shutdown (F1=0x35)
The main station requests frame data units as shown in Table D.66.
Table D.66 Setting Hotspot Startup/Shutdown Main Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| control command | HEX |  | 1 | 0x00: Close, 0x01: Open |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.67.
Table D.67 Module Power On/Off Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Get hotspot status (F1=0x36)
The main station request frame has no data unit. The normal response frame data unit of the slave station is shown in Table D.68
Table D.68: Obtaining Hotspot Status from Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hot status | HEX |  | 1 | 0x00: Close, 0x01: Open |
The normal response frame data unit of the slave station is shown in Table D.69
Table D.69 Data Unit for Obtaining Hotspot Status from Station Abnormal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Hot status | HEX |  | 1 | Refer to D.3.6 Back clip error coding |
Set the power bank function to enable or disable (F1=0x37)
The main station requests frame data units as shown in Table D.70.
Table D.70: Setting the Power Bank Function to Enable and Disable the Main Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| control command | HEX |  | 1 | 0x00: Close, 0x01: Open |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.71.
Table D.71 Setting the Power Bank Function to Enable or Disable the Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Set the mobile hard drive function to start and turn off (F1=0x38)
The main station requests frame data units as shown in Table D.72.
Table D.72 Setting the Function of Mobile Hard Disk to Enable and Disable the Main Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| control command | HEX |  | 1 | 0x00: Close, 0x01: Open |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.73.
Table D.73 Setting Mobile Hard Disk Function on/off Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Ultra high frequency (F0=0x20)
RFID parameter query command (F1=0x01)
Main station request frame: No data unit. The normal response frame data unit of the slave station is shown in Table D.74.
Table D.74 RFID Parameter Query Command Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Current transmission power | BIN | dBm | 1 | Step by 1dB, legal range is 0-30dBm |
| frequency band | BIN |  | 1 | 0x00:840-845MHz frequency band 0x01:920-925MHz frequency band 0x02: 840-845MHz and 920-925MHz frequency bands |
| Frequency hopping mode | BIN |  | 1 | 0x00: Fixed frequency; 0x01: Allow frequency hopping |
| Frequency point | BIN | kHz | 4 | Used to specify the frequency of a fixed frequency point. If the frequency hopping mode is 1, this item is meaningless |
| RFID communication speed | BIN |  | 1 | 0x00: Low speed mode; 0x01: Medium speed mode; 0x02: High speed mode; 0x03: Automatically use default values |
| Anti collision scenario | BIN |  | 1 | 0x00: Single label situation; 0x01: Multi label situation 0x02: Adaptive |
| Duplicate label filtering time | BIN | ms | 4 | An unsigned number, indicating that the same tag content is only uploaded once within a specified repeated filtering time during the execution cycle of a card reading instruction; A value of 0 indicates that label parameter filtering is not enabled |
The data unit of the abnormal response frame from the slave station is shown in Table D.75.
Table D.75 RFID Parameter Query Command Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
RFID parameter setting command (F1=0x02)
The main station requests frame data units as shown in Table D.76.
Table D.76 RFID Parameter Setting Command Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Current transmission power | BIN | dBm | 1 | Step by 1dB, legal range is 0-30dBm |
| frequency band | BIN |  | 1 | 0x00:840-845MHz frequency band 0x01:920-925MHz frequency band 0x02:840-845MHz and 920-925MHz frequency bands |
| Frequency hopping mode | BIN |  | 1 | 0x00: Fixed frequency 0x01: Allow frequency hopping |
| Frequency point | BIN | kHz | 4 | Used to specify the frequency of a fixed frequency point. If the frequency hopping mode is 1, this item is meaningless |
| RFID communication speed | BIN |  | 1 | 0x00: Low speed mode 0x01: Medium speed mode 0x02: High speed mode 0x03: Automatic use of default values |
| Anti collision scenario | BIN |  | 1 | 0x00: Single label situation 0x01: Multi label situation 0x02: Adaptive |
Table D.76 (Continued)
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Duplicate label filtering time | BIN | ms | 4 | An unsigned number, indicating that the same tag content is only uploaded once within a specified repeated filtering time during the execution cycle of a card reading instruction; A value of 0 indicates that label parameter filtering is not enabled |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.77.
Table D.77 RFID Parameter Setting Command Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
Stop RFID operation (F1=0x03)
Main station request frame: No data unit. Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.78.
Table D.78 Stop RFID Operation Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
| Note: This instruction can stop all RFID operations, such as stopping inventory operations that are currently being executed. |
Request support for the measurement communication authentication module (F1=0x04)
The request frame data unit from the station is shown in Table D.79.
Table D.79: Request for Measurement Communication Authentication Module Supports Slave Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Request measurement of communication authentication module data length | BIN |  | 2 | Indicate the data length of the request for measurement communication authentication module |
| Measurement communication authentication module requests data | BIN |  | N (variable length) | The data content is instructions transmitted transparently to the metrological communication authentication module, and the main station directly transmits them transparently to the metrological communication authentication module after receiving them |
The normal response frame data unit of the main station is shown in Table D.80.
Table D.80: Request for Measurement Communication Authentication Module to Support Main Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Measurement communication authentication module returns data length | BIN |  | 2 | The length of data returned by the metrological communication authentication module |
| Response data of metrological communication authentication module | BIN |  | N (variable length) | The data content is the encrypted and decrypted data returned by the metrological communication authentication module |
The data unit of the main station abnormal response frame is shown in Table D.81.
Table D.81: Request for Measurement Communication Authentication Module to Support Main Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC inventory (F1=0x05)
The main station requests frame data units as shown in Table D.82.
Table D.82 EPC Inventory Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Label area | BIN |  | 1 | 0x00： EPC0x01： EPC+TID |
| Selection mark | BIN |  | 1 | 0x00: Mismatch selection parameter 0x01: Match selection parameter |
| Inventory mode | BIN |  | 1 | 0x00: Read by frequency 0x01: Read by time |
| Inventory cycle | BIN | Ms/frequency | 4 | Unsigned number, when the inventory mode is 0x00, this value represents the number of reads; When the read mode is 0x01, this value represents the read time; When the value is 0, it means that inventory will be kept until a stop instruction is received. |
| TID reading length | BIN | character | 1 | 0x00: represents default length (6 words) Other values: specifies the length of TID to be read, in words; When the label area is 0x00, there is no such field. |
The normal response frame data unit of the slave station is shown in Table D.83.
Table D.83 EPC Inventory Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Inventory completion label | BIN |  | 1 | 0: Inventory has not been completed yet. 1: Inventory has been completed with no further fields. |
| Label EPC data length | BIN | character | 1 | Label EPC data length |
| Tag EPC data | BIN |  | N (variable length) | Read tag EPC data |
| Tag TID data length | BIN | character | 1 | Tag TID data length (this field is not present when the tag area of the downstream inventory command is 0x00) |
| Tag TID data | BIN |  | N (variable length) | Read tag TID data (this field is not present when the tag area of the downstream inventory command is 0x00) |
The data unit of the abnormal response frame from the slave station is shown in Table D.84.
Table D.84 EPC Inventory Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC selection tag (F1=0x06)
The main station requests frame data units as shown in Table D.85.
Table D.85 EPC Selection Tag Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| type | BIN |  | 1 | Match data area 0: EPC1: TID2: User area |
| Match offset | BIN |  | 2 | Match the starting address within the area |
| Match length | BIN |  | 1 | The length of the data bits that need to be matched |
| match data | BIN |  | N (variable length) | Match data, the length of the area is rounded to the nearest integer ((match length+7)/8) |
| Note: The matching label adopts a bitwise matching method. For example, if the target EPC is 12345678 and we want to match an EPC with the rule of \* \* \* 456 \* \* \*, the matching offset is 12, the matching length is 12, and the matching data is 0x45 0x60. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.86.
Table D.86 EPC Select Tag Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC Clearing Selection Parameter (F1=0x07)
Main station request frame: No data unit. Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.87.
Table D.87 EPC Clearing Selection Parameter Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
EPC reads tag data (F1=0x08)
The main station requests frame data units as shown in Table D.88.
Table D.88 EPC tag reading data master station request frame data unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| data area | BIN |  | 1 | 0x00=Reserved Area 0x01=EPC Storage Area 0x02=TID Storage Area 0x03=User Storage Area If other values appear in the command, a message indicating parameter error will be returned. |
| offset | BIN |  | 2 | Read the starting address of the data area |
| length | BIN |  | 1 | Read data area data length (in words) |
| Tag access password | BIN |  | 4 | The access password used for tag verification, with all 0s indicating an empty password |
The normal response frame data unit of the slave station is shown in Table D.89.
Table D.89 EPC Tag Reading Data Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| data length | BIN |  | 1 | Read data area length (in words) |
| data | BIN |  | N (variable length) | When the data length is 0, there is no such item |
The data unit of the abnormal response frame from the slave station is shown in Table D.90.
Table D.90 EPC Tag Reading Data Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC tag data writing (F1=0x09)
The main station requests frame data units as shown in Table D.91.
Table D.91 EPC Label Writing Data Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| data area | BIN |  | 1 | 0x00=Reserved Area 0x01=EPC Storage Area 0x02=TID Storage Area 0x03=User Storage Area If other values appear in the command, a message indicating parameter error will be returned. |
| offset | BIN |  | 2 | Write the starting address of the data area |
| Tag access password | BIN |  | 4 | The access password used for tag verification, with all 0s indicating an empty password |
| Write data length | BIN |  | 1 | Write data area data length (in words) |
| data | BIN |  | N (variable length) | write data |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.92.
Table D.92 EPC Label Writing Data Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC lock label (F1=0x0A)
The main station requests frame data units as shown in Table D.93.
Table D.93 EPC Lock Tag Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| data area | BIN |  | 1 | Data Area Type 0: EPC1: TID2: User Area 3: Access Password Area 4: Inactive Password Area |
| Operation Type | BIN |  | 1 | 0: Unlock 1: Lock 2: Permanent Unlock 3: Permanent Lock |
| Tag access password | BIN |  | 4 | The access password used for tag verification, with all 0s indicating an empty password |
The normal response frame data unit of the slave station is shown in Table D.94.
Table D.94 EPC Lock Tag Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Processing result | BIN |  | 1 | 0: Lock successful 1: Lock failed |
The data unit of the abnormal response frame from the slave station is shown in Table D.95.
Table D.95 EPC Lock Tag Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
EPC inactivation label (F1=0x0B)
The main station requests frame data units as shown in Table D.96.
Table D.96 EPC Inactivation Label Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| Tag deactivation password | BIN |  | 4 | Inactivation password used for label verification. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.97.
Table D.97 EPC Inactivation Tag Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB inventory (F1=0x0C)
The main station requests frame data units as shown in Table D.98.
Table D.98 GB Inventory Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Label area | BIN |  | 1 | 0: Encoding Area 1: Encoding Area+Label Information Area |
| Selection mark | BIN |  | 1 | 0x00: Mismatch selection parameter 0x01: Match selection parameter |
| Inventory mode | BIN |  | 1 | 0x00: Read by frequency 0x01: Read by time |
| Inventory cycle | BIN | Ms/frequency | 4 | Unsigned number, when the inventory mode is 0x00, this value represents the number of reads; When the read mode is 0x01, this value represents the read time; When the value is 0, it means that inventory will be kept until a stop instruction is received. |
| Tag information reading length | BIN |  | 1 | 0x00: represents default length (6 words) Other values: specifies the length of the tag information to be read, in words; When the label area is 0x00, there is no such field. |
The normal response frame data unit of the slave station is shown in Table D.99.
Table D.99 GB Inventory Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Inventory completion label | BIN |  | 1 | 0: The inventory is not yet completed. 1: Inventory has been completed with no further fields. |
| Label security mode | BIN |  | 1 | Read label security mode |
| Length of label coding area | BIN | character | 1 | Read the length of the label encoding area |
| Label coding area data | BIN |  | N (variable length) | Read label encoding area data |
| Length of tag information area | BIN | character | 1 | Length of tag information area read |
| Label information area data | BIN |  | N (variable length) | Read label information area data |
The data unit of the abnormal response frame from the slave station is shown in Table D.100.
Table D.100 GB Inventory Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB Select Label (F1=0x0D)
The main station requests frame data units as shown in Table D.101.
Table D.101 GB Select Label Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| type | BIN |  | 1 | Select the storage area to match. 0x00=Label Information Area 0x10=Encoding Area 0x20=Secure Storage Area 0x30=User Storage Area (Subregion 1) 0x3X=User Storage Area (Subregion X+1) |
| Match offset | BIN |  | 2 | Match the starting address within the area |
| Match length | BIN |  | 1 | The length of the data bits that need to be matched |
| match data | BIN |  | N (variable length) | Match data, the length of the area is rounded to the nearest integer ((match length+7)/8) |
The matching label adopts a bitwise matching method, for example, if the target EPC is 12345678 and we want to match an EPC with the rule of \* \* \* 456 \* \* \*, then the matching offset is 12, the matching length is 12, and the matching data is 0x45 0x60.
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.102.
Table D.102 GB Select Label Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB Clear Selection Parameter (F1=0x0E)
Main station request frame: No data unit. Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.103.
Table D.103 GB Clearing Selection Parameters Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
GB Read Label Data (F1=0x0F)
The main station requests frame data units as shown in Table D.104.
Table D.104 GB Read Label Data Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with secure algorithm 2: Read only operation |
| data area | BIN |  | 1 | 0x00=Label Information Area 0x10=Encoding Area 0x20=Secure Storage Area 0x30=User Storage Area (Subregion 1) 0x3X=User Storage Area (Subregion X+1) If other values appear in the command, a parameter error message will be returned. |
| offset | BIN |  | 2 | Read the starting address of the data area |
| length | BIN | character | 1 | Read data area data length |
| Tag reading password | BIN |  | 4 | Read password for tag verification, all 0s indicate empty password |
The normal response frame data unit of the slave station is shown in Table D.105.
Table D.105 GB Read Label Data Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| data length | BIN | character | 1 | Length of the read data area |
| data | BIN |  | N (variable length) | When the data length is 0, there is no such item |
The data unit of the abnormal response frame from the slave station is shown in Table D.106.
Table D.106 GB Tag Reading Data Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB write label data (F1=0x10)
The main station requests frame data units as shown in Table D.107.
Table D.107 GB Label Writing Data Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| data area | BIN |  | 1 | 0x00=Label Information Area 0x10=Encoding Area 0x20=Secure Storage Area 0x30=User Storage Area (Subregion 1) 0x3X=User Storage Area (Subregion X+1) If other values appear in the command, a parameter error message will be returned. |
| offset | BIN |  | 2 | Write the starting address of the data area |
| Tag writing password | BIN |  | 4 | Write password for tag verification, all 0s indicate empty password |
| Write data length | BIN | character | 1 | Write data area data length |
| data | BIN |  | N (variable length) | write data |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.108.
Table D.108 GB Label Writing Data Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB lock label (F1=0x11)
The main station requests frame data units as shown in Table D.109.
Table D.109 GB Lock Label Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| data area | BIN |  | 1 | Select the storage area to lock. 0x00=Label Information Area 0x10=Encoding Area 0x20=Secure Storage Area 0x30=User Storage Area (Subregion 1) 0x3X=User Storage Area (Subregion X+1) |
| Operation Type | BIN |  | 1 | 0x00 can be read and written 0x01 can be read but not written 0x02 cannot be read but written 0x03 cannot be read or written |
| Tag lock password | BIN |  | 4 | The lock password used for tag verification, where all 0s indicate an empty password |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.110.
Table D.110 GB Lock Label Slave Abnormal Response Frame
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
GB inactivation label (F1=0x12)
The main station requests frame data units as shown in Table D.111.
Table D.111 GB Inactivation Label Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| safety sign | BIN |  | 1 | 0: Normal operation 1: Operation with security algorithm |
| Tag deactivation password | BIN |  | 4 | Inactivation password used for label verification. |
Normal response frame from the slave station: No data unit. The data unit of the abnormal response frame from the slave station is shown in Table D.112.
Table D.112 GB Inactivation Label Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| error code | BIN |  | 4 | Refer to D.3.6 Back clip error coding |
Positioning module (F0=0xC0)
Command to query NTRIP configuration information (F1=0x01)
Main station request frame: No data unit.
The normal response frame data unit of the slave station is shown in Table D.112.
Table D.112: Querying NTRIP Configuration Information - Slave Station Normal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| NTRIP IP | BIN |  | 4 |  |
| port number | BIN |  | 2 |  |
| mount point | ASCII |  | 80 |  |
| Username | ASCII |  | 30 |  |
| password | ASCII |  | 30 |  |
The data unit of the abnormal response frame from the slave station is shown in Table D.113.
Table D.113 Query NTRIP Configuration Information Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Configure NTRIP information command (F1=0x02)
The main station requests frame data units as shown in Table D.114.
Table D.114 Configuration NTRIP Information Master Station Request Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| NTRIP IP | BIN |  | 4 |  |
| port number | BIN |  | 2 |  |
| mount point | ASCII |  | 80 |  |
| Username | ASCII |  | 30 |  |
| password | ASCII |  | 30 |  |
Normal response frame from the slave station: No data unit.
The data unit of the abnormal response frame from the slave station is shown in Table D.115.
Table D.115 Configure NTRIP Information Slave Station Abnormal Response Frame Data Unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Obtain location information (F1=0x03)
Main station request frame: No data unit.
The normal response frame data unit of the slave station is shown in Table D.116.
Table D.116 Normal Response Frame Data Unit for Obtaining Positioning Information
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| UTC time | hhmmss.sss |  | 5 | Hour minute second format |
| Latitude (degree format) | HEX |  | 4 | Latitude, expanded 100000 times, unit degree ddd |
| Latitude direction | ASCII |  | 1 | N North Latitude, S South Latitude |
| Longitude (degree format) | HEX |  | 4 | Longitude, expanded 100000 times, unit degree ddd |
| Longitude direction | ASCII |  | 1 | E East longitude, W West longitude |
| GPS status | HEX |  | 1 | 00H: Unavailable 01H: Single point positioning 02H: Differential positioning 03H: Invalid PPS04H:Real-timeDifferential positioning 05H: RTK FLOAT06H: Estimating |
| number of satellites | HEX |  | 1 | Number of satellites in use (0-12) |
| HDOP horizontal accuracy factor | HEX |  | 2 | Position accuracy factor, expanded by 100 times |
| Altitude | HEX |  | 4 | Unit: meter, expanded 1000 times |
| Height difference of geoid | HEX |  | 4 | Unit: meter, expanded 1000 times |
| Differential time | HEX |  | 1 | Differential GPS data deadline, maximum 99S |
| Differential base station label | HEX |  | 2 | GPS status is meaningless when it is not differential |
The data unit of the abnormal response frame from the slave station is shown in Table D.117.
Table D.117 Obtaining latitude and longitude information from station abnormal response frame data unit
| parameter name | data format | unit | byte count | Parameter Description |
| --- | --- | --- | --- | --- |
| Error code ERR | BIN |  | 1 | Refer to D.3.6 Back clip error coding |
Verification code CS
The modulo 256 sum of all bytes from the start of the first frame to the checksum, i.e. the binary arithmetic sum of each byte, excluding overflow values exceeding 256.
Ending symbol E9H
Identify the end of a frame of information, with a value of E9H=1111001B.
Standard code
Request to upgrade incorrect code
The error codes for upgrading requests are shown in Table D.118.
Table D.118 Error message for request upgrade
|  | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ERR0 | 0 | retain | Upgrade password error | Device ID error | Equipment model error | retain | Software version error | Hardware version error |
File transfer error encoding
The file transfer error codes are shown in Table D.119.
Table D.119 File Transfer Error Message Words
|  | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ERR0 | 0 | retain | retain | Package number incorrect | Clearing cache area error | Wrote file incorrectly | Wrong length | CRC check error |
Start upgrading error codes
Start upgrading error codes as shown in Table D.120.
Table D.120 Start Upgrading Error Message Words
|  | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ERR0 | 0 | retain | retain | retain | The total number of file packages is incorrect | Upgrade error | Password incorrect | Total file verification error |
Back clip Hardware module type code
The type code of the back clip Hardware module is shown in Table D.121.
Table D.121 Back clip Hardware module type code
| encoding | Hardware module |
| --- | --- |
| 01H-08H | retain |
| 09H | RS485 |
| 0A-16H | retain |
| 17H | High frequency RFID |
| 18H | Laser infrared |
| 19H | Ordinary infrared |
| 20H | Measurement communication authentication module |
| 21H | Ultra high frequency RFID |
| 22H | scan |
| 23H | positioning module |
| FFH | Invalid |
command type
The command types are shown in Table D.122.
Table D.122 Command Types
| encoding | message type |
| --- | --- |
| 01H | Non message format data |
| 02H | Measurement communication authentication module message |
| 03H | 645 message |
| 04H | 698 message (object-oriented message) |
| 05H | 1376.1 message |
| 06H | Electronic seal data |
| 11H-FF | retain |
Back clip incorrect coding
The back clip error code is shown in Table D.123.
Table D.123 Back clip error coding
| encoding | Reason for error |
| --- | --- |
| 01H | set parameters failed |
| 02H | Module activation failed |
| 03H | Module shutdown failed |
| 04H | Module write failed |
| 05H | Module read failed |
| 06H | Hardware module does not match data type |
| 07H | receive timeout during data wrap |
| 08H | APN card parameters not set |
| 09H | Not connected to the main station |
| 0AH | Network registration failed |
| 0BH | Hotspot password length less than 8 digits |
| 0B-F0H | spare |
| F1H | failure |
| F2-F9H | spare |
| FAH | The parameter is invalid |
| FBH | Communication timeout |
| FCH | The data format is incorrect |
| FDH | This feature is not available. |
| FEH | spare |
Key negotiation error code
The key negotiation error codes are shown in Table D.124.
Table D.124 Key Agreement Error Encoding
| encoding | Reason for error |
| --- | --- |
| 01H | Failed to generate signature data |
| 02H | Signature verification failed |
| 03H | SM2 algorithm decryption failed |
| 04H | SM4 algorithm decryption failed |
| 05H | SM2 algorithm encryption failed |
| 06H | SM4 algorithm encryption failed |
| 0FH | Device fingerprint writing failed |
| 10H | Factory key installation and writing failed |
| 11H | Factory key installation decryption authentication error |
| 12H | SM4 failed to set status |
| 13H | Authentication and key negotiation SM4 key negotiation failed to start |
| 14H | Authentication and Key Negotiation SM4 Key Negotiation End Write Failure |
| 15H | Authentication and Key Agreement SM4 Key Agreement End Decryption Authentication Error |
| 16H | Authentication and key negotiation SM4 key issuance failed |
| 17H | Insufficient length of SM4 encryption authentication output buffer for key operation |
| 18H | Key operation SM4 encryption authentication input data is too long |
| 19H | Key operation SM4 authentication decryption - authentication failed |
| 1AH | Key operation SM4 authentication decryption - Decryption error, invalid input data length, or insufficient output buffer. |
| 1BH | Key operation SM4 authentication decryption - internal error |
| 1CH | The initial installation of SM4 key failed to obtain the business status and device fingerprint |
upgrade
Upgrade file format
The upgrade file needs to provide the Hardware version, Hardware version date, new software version, new software version date, and upgrade password data required in the upgrade request command.
The upgrade file format is shown in Table D.125.
Table D.125 Upgrade File Format
| file header | file checksum | Hardware version | Hardware Version Date | New software version | New software version date | Upgrade password | Upgrade package body content byte length | Main content of upgrade package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 97979797（BCD） | 2 bytes (see CRC16 checksum algorithm, HEX low byte first, high byte second) | 2 bytes (BCD) | 3 bytes (BCD) | 4 bytes (BCD) | 3 bytes (BCD) | 4 bytes (BCD) | 4 bytes (HEX low byte first, high byte last) | N bytes (HEX) |
File header: fixed at 97979797, used as the identifier for the back clip upgrade package file;
File checksum: based on the version number Hardware, version date Hardware, new software version, new software version date, upgrade password, byte length of upgrade package main content, and upgrade package main content[CRC16 verification algorithm](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)Calculated.
16 Verification Algorithm
publicclassCrc16
{
publicstaticint calcCrc16(byte[] data)
{
return calcCrc16(data, 0, data.Length);
}
publicstaticint calcCrc16(byte[] data, int offset, intlen)
{
return calCRC16(data, offset, len, 0xffff);
}
privatestaticint calCRC16(byte[] data, int offset, intlen, intpreval)
{
intunCRCHi = (preval& 0xff00) >> 8;
intucCRCLo = preval& 0x00ff;
intiIndex;
for (inti = 0; i<len; i++)
{
iIndex = (ucCRCLo ^ data[offset + i]) & 0x00ff;
ucCRCLo = unCRCHi ^ crc16\_tab\_h[iIndex];
unCRCHi = crc16\_tab\_l[iIndex];
}
return ((unCRCHi& 0x00ff) << 8) | (ucCRCLo& 0x00ff) & 0xffff;
}
staticbyte[] crc16\_tab\_h = {
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40, (byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41,
(byte) 0x01, (byte) 0xC0, (byte) 0x80, (byte) 0x41, (byte) 0x00, (byte) 0xC1, (byte) 0x81, (byte) 0x40 };
staticbyte[] crc16\_tab\_l = {
(byte) 0x00, (byte) 0xC0, (byte) 0xC1, (byte) 0x01, (byte) 0xC3, (byte) 0x03, (byte) 0x02, (byte) 0xC2, (byte) 0xC6, (byte) 0x06, (byte) 0x07, (byte) 0xC7,
(byte) 0x05, (byte) 0xC5, (byte) 0xC4, (byte) 0x04, (byte) 0xCC, (byte) 0x0C, (byte) 0x0D, (byte) 0xCD, (byte) 0x0F, (byte) 0xCF, (byte) 0xCE, (byte) 0x0E,
(byte) 0x0A, (byte) 0xCA, (byte) 0xCB, (byte) 0x0B, (byte) 0xC9, (byte) 0x09, (byte) 0x08, (byte) 0xC8, (byte) 0xD8, (byte) 0x18, (byte) 0x19, (byte) 0xD9,
(byte) 0x1B, (byte) 0xDB, (byte) 0xDA, (byte) 0x1A, (byte) 0x1E, (byte) 0xDE, (byte) 0xDF, (byte) 0x1F, (byte) 0xDD, (byte) 0x1D, (byte) 0x1C, (byte) 0xDC,
(byte) 0x14, (byte) 0xD4, (byte) 0xD5, (byte) 0x15, (byte) 0xD7, (byte) 0x17, (byte) 0x16, (byte) 0xD6, (byte) 0xD2, (byte) 0x12, (byte) 0x13, (byte) 0xD3,
(byte) 0x11, (byte) 0xD1, (byte) 0xD0, (byte) 0x10, (byte) 0xF0, (byte) 0x30, (byte) 0x31, (byte) 0xF1, (byte) 0x33, (byte) 0xF3, (byte) 0xF2, (byte) 0x32,
(byte) 0x36, (byte) 0xF6, (byte) 0xF7, (byte) 0x37, (byte) 0xF5, (byte) 0x35, (byte) 0x34, (byte) 0xF4, (byte) 0x3C, (byte) 0xFC, (byte) 0xFD, (byte) 0x3D,
(byte) 0xFF, (byte) 0x3F, (byte) 0x3E, (byte) 0xFE, (byte) 0xFA, (byte) 0x3A, (byte) 0x3B, (byte) 0xFB, (byte) 0x39, (byte) 0xF9, (byte) 0xF8, (byte) 0x38,
(byte) 0x28, (byte) 0xE8, (byte) 0xE9, (byte) 0x29, (byte) 0xEB, (byte) 0x2B, (byte) 0x2A, (byte) 0xEA, (byte) 0xEE, (byte) 0x2E, (byte) 0x2F, (byte) 0xEF,
(byte) 0x2D, (byte) 0xED, (byte) 0xEC, (byte) 0x2C, (byte) 0xE4, (byte) 0x24, (byte) 0x25, (byte) 0xE5, (byte) 0x27, (byte) 0xE7, (byte) 0xE6, (byte) 0x26,
(byte) 0x22, (byte) 0xE2, (byte) 0xE3, (byte) 0x23, (byte) 0xE1, (byte) 0x21, (byte) 0x20, (byte) 0xE0, (byte) 0xA0, (byte) 0x60, (byte) 0x61, (byte) 0xA1,
(byte) 0x63, (byte) 0xA3, (byte) 0xA2, (byte) 0x62, (byte) 0x66, (byte) 0xA6, (byte) 0xA7, (byte) 0x67, (byte) 0xA5, (byte) 0x65, (byte) 0x64, (byte) 0xA4,
(byte) 0x6C, (byte) 0xAC, (byte) 0xAD, (byte) 0x6D, (byte) 0xAF, (byte) 0x6F, (byte) 0x6E, (byte) 0xAE, (byte) 0xAA, (byte) 0x6A, (byte) 0x6B, (byte) 0xAB,
(byte) 0x69, (byte) 0xA9, (byte) 0xA8, (byte) 0x68, (byte) 0x78, (byte) 0xB8, (byte) 0xB9, (byte) 0x79, (byte) 0xBB, (byte) 0x7B, (byte) 0x7A, (byte) 0xBA,
(byte) 0xBE, (byte) 0x7E, (byte) 0x7F, (byte) 0xBF, (byte) 0x7D, (byte) 0xBD, (byte) 0xBC, (byte) 0x7C, (byte) 0xB4, (byte) 0x74, (byte) 0x75, (byte) 0xB5,
(byte) 0x77, (byte) 0xB7, (byte) 0xB6, (byte) 0x76, (byte) 0x72, (byte) 0xB2, (byte) 0xB3, (byte) 0x73, (byte) 0xB1, (byte) 0x71, (byte) 0x70, (byte) 0xB0,
(byte) 0x50, (byte) 0x90, (byte) 0x91, (byte) 0x51, (byte) 0x93, (byte) 0x53, (byte) 0x52, (byte) 0x92, (byte) 0x96, (byte) 0x56, (byte) 0x57, (byte) 0x97,
(byte) 0x55, (byte) 0x95, (byte) 0x94, (byte) 0x54, (byte) 0x9C, (byte) 0x5C, (byte) 0x5D, (byte) 0x9D, (byte) 0x5F, (byte) 0x9F, (byte) 0x9E, (byte) 0x5E,
(byte) 0x5A, (byte) 0x9A, (byte) 0x9B, (byte) 0x5B, (byte) 0x99, (byte) 0x59, (byte) 0x58, (byte) 0x98, (byte) 0x88, (byte) 0x48, (byte) 0x49, (byte) 0x89,
(byte) 0x4B, (byte) 0x8B, (byte) 0x8A, (byte) 0x4A, (byte) 0x4E, (byte) 0x8E, (byte) 0x8F, (byte) 0x4F, (byte) 0x8D, (byte) 0x4D, (byte) 0x4C, (byte) 0x8C,
(byte) 0x44, (byte) 0x84, (byte) 0x85, (byte) 0x45, (byte) 0x87, (byte) 0x47, (byte) 0x46, (byte) 0x86, (byte) 0x82, (byte) 0x42, (byte) 0x43, (byte) 0x83,
(byte) 0x41, (byte) 0x81, (byte) 0x80, (byte) 0x40 };
}
---
Technical specifications for measuring on-site operation terminals
Part 2: Data Acquisition IoT Mobile Phone Back Clip
Compilation instructions
Table of Contents
[1. Background of Compilation 5](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1
[2 Main Principles of Compilation 5](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1
[3 Relationship with other standard documents 5](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1
[4 Main work processes 5](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1
[5 Standard Structure and Content 5](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)1
[Explanation of Article 6](https://zhuanlan.zhihu.com/p/1932076700516190020/%5Cl)52
1. Background of Preparation
This document is prepared in accordance with the requirements of the "Notice on Issuing the Plan for Formulating (Revising) the 2022 Technical Standards for Data Acquisition IoT" (Document No.IoT[2022] 70).
With the gradual promotion of the construction of a new generation of electricity information collection system, in order to better support the integration of marketing business and the construction of digital power supply stations, the application of data acquisition IoT mobile phone back clips will play an important role in improving on-site service levels and reducing the workload of on-site operators.
The main purpose of this document is to standardize the design, production, manufacturing, testing and other processes of data acquisition IoT mobile phone back clips, and to guide back clip manufacturers in the research and development, production, and manufacturing of back clips.
2. Main principles of preparation
The preparation of this document is mainly based on the following principles:
a) Adhere to the principle of combining progressiveness with practicality, unity with flexibility, reliability with economy, and serve the scientific development of the company under the guidance of standardization;
b) In the form of decentralization and centralization, analyze the construction objectives of provincial (municipal) companies and power consumption information acquisition system, as well as the overall requirements of smart grid construction work on the electricity meter software, fully reflecting the practicality and progressiveness of the research results;
c) Carefully study the current effective IEC standards, data acquisition IoT standards, and industry standards, reflecting the latest developments in software filing encryption protection technology;
d) Adhere to the talent resource advantages of the centralized data acquisition IoT technology system, integrate and absorb advanced management experience from various units of the data acquisition IoT technology system, and reflect the company's concept of group operation, intensive development, lean management, and standardized construction.
3. Relationship with other standards
This document is consistent with the current laws, regulations, and policies related to data acquisition and IoT in the relevant technical fields.
This document does not involve intellectual property issues such as patents, software copyrights, etc.
4 main work processes
5 Standard Structure and Content
Q/GDW XXXXX-2022 "Technical Specification for Measurement Field Operation Terminal" is divided into the following two parts:
——Part 1: Mobile homework terminal;
——Part 2: Data acquisition IoT mobile phone back clip.
Q/GDW XXXXX-2022 Part 1 specifies the requirements for the technology, functionality, safety, testing methods, inspection rules, and other aspects of the data acquisition IoT technology marketing metrology professional mobile operation terminal; Part 2 specifies the requirements for the technology, functionality, safety, testing methods, inspection rules, and other aspects of the data acquisition IoT mobile phone back clip in the field of technology marketing metrology.
This document is Part 2 of Q/GDW XXXXX "Technical Specification for Measurement Field Operation Terminal".
This document replaces Q/GDW 11117-2017. Compared with Q/GDW 11117-2017, the main changes are as follows:
——Split the original standard and add a second part that includes the content of the IoT mobile phone back clip.
This document is divided into 9 main chapters, consisting of scope, normative references, terminology definitions, technical requirements, functional requirements, safety requirements, test methods, inspection rules, as well as labeling, packaging, transportation, and storage.
Explanation of Article 6
None.
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_