<https://zhuanlan.zhihu.com/p/373795398>
Technical Specification for Base Station Image Recognition Meter Reading Equipment
## General Provisions
This specification book is[China Tower Corporation Limited](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E4%B8%AD%E5%9B%BD%E9%93%81%E5%A1%94%E8%82%A1%E4%BB%BD%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)Technical Specification for Base Station Image Recognition Meter Reading Equipment.
Suppliers must provide clear responses, explanations, and clarifications for each clause of this document, starting with responses such as "satisfied and superior", "satisfied", "not satisfied", "partially satisfied", etc., and then providing specific and detailed explanations. Do not use words such as' understand 'or' comprehend '. For explanations using methods such as "see for details" or "see for reference", the chapter and page number of the reference document should be indicated. For those who adopt a "partially satisfied" response, a detailed explanation should be provided on which part is satisfied or not satisfied; Provide detailed technical data, indicators, or functions of the response device, otherwise the answer will be deemed invalid. Missing items in point-to-point responses are considered as suppliers' failure to meet the requirements of the technical specifications. If the system meets the terms of this document but the corresponding equipment is not configured in the contract and list, it must be clearly stated in the response, otherwise it will be considered as providing the corresponding software Hardware equipment for free.
Manufacturers should have nationally or internationally recognized relevant and necessary[Quality Management System Certification](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E8%B4%A8%E9%87%8F%E7%AE%A1%E7%90%86%E4%BD%93%E7%B3%BB%E8%AE%A4%E8%AF%81&zhida_source=entity)Certificate, indicating the progressiveness and reliability of its products.
If the equipment provided by the supplier has other functions and accessories not mentioned in this technical requirement, or if the supplier has new and more reasonable suggestions, the supplier should provide them as accessories.
The equipment provided by the supplier should be technologically advanced, mature, and highly reliable products, and should be designed, manufactured, calibrated, and inspected according to national or international standards. The indicator parameters should be based on the higher standard.
The interpretation of this technical specification belongs to China Tower Corporation Limited.
## Technical Requirements
## 2、 1. Environmental requirements
Working temperature range: -10 ℃ to 55 ℃;
Storage and transportation temperature: -25~70 ℃;
Working humidity range: ≤ 98% (40 ℃± 2 ℃);
Working altitude: ≤ 5000 meters.
## 2、 2 ★ Power supply requirements
The meter reading equipment should be powered by an external power source and have a built-in battery. The external power supply voltage is AC 220V (187V~242V), and the battery should be easy to replace. It is recommended to use 18650 standard batteries. After the power is cut off, the battery should be used for at least three years with one photo taken every day.
## 2、 3 Power consumption requirements
The meter reading equipment should maintain low-power operation, with an average current of less than 120mA during normal operation and less than 20 μ A during standby.
## 2、 4 ★ Camera Requirements
The camera pixels used in the meter reading equipment should not be less than 300000, and there should be auxiliary lighting to ensure clear photography under conditions of brightness close to 0 lumens and direct light exposure. The captured photos should meet the recognition requirements, and the image recognition rate should not be less than 99%.
The image format should be. jpg, and the image size should not exceed 50KB.
## 2、 5 Appearance and Structure
Meter reading equipment should have a smooth and aesthetically pleasing surface, free from defects such as nodules, bubbles, pinholes, and dirt inclusions; All signs, tags, and textual symbols should be clear, correct, and neat, with complete product information.
Meter reading equipment should have sufficient mechanical strength and should not be damaged due to normal handling and installation work. The installation point should be firm and reliable.
The shell of the meter reading equipment should have flame retardant, dustproof, waterproof performance, and sufficient strength. It should be made of flame-retardant and environmentally friendly materials that are resistant to deformation, corrosion, and aging. The use of recycled plastic products is strictly prohibited.
The meter reading equipment needs to reserve a visual window with good transparency, which is convenient for inspection personnel to directly view the meter readings after installation. The size of the visual window should not be less than 70 × 40mm.
## 2、 6 Installation methods
The meter reading equipment must be installed on the meter body in a "rear installation" mode, and the meter readings should be photographed regularly according to the electricity consumption collection needs.
## 2、 7 ★ Adapt to meter types
Meter reading equipment should at least support the ability to collect electricity readings for the following types of meters:
a) Mechanical digital single value electricity meter;
b) LCD electronic digital single value electricity meter;
c) LED digital single value electricity meter.
The default image acquisition cycle is 24 hours, and the acquisition cycle should be adjustable within the range of 1 hour to 1000 hours, supporting platform settings.
The default image acquisition time is 0:00 every day, and the acquisition time should be able to be set to any time, supporting platform settings.
## 2、 8 Anti fall measures
The meter reading equipment must be stably attached to the electricity meter to prevent material fatigue caused by long-term attachment or contact caused by daily maintenance from causing the equipment to fall.
## 2、 9 ★ Communication function
The meter reading equipment should have a built-in 4G communication module and the ability to communicate wirelessly through a 4G network. The photo of the electricity meter reading is uploaded to the cloud server through the built-in communication module, and the server completes the recognition of the electricity meter reading in the photo. The recognition result is used as the electricity consumption reading of the electricity meter at the collection time, and uploaded to the China Tower meter reading platform as required. The difference between the previous electricity meter readings is used as the power consumption of the load connected to the electricity meter in the current time period.
Table 1 Standard Requirements
|  |  |
| --- | --- |
| Network 1 | 4G standard (supporting three or more of China Mobile, China Unicom, and China Telecom) |
Table 2 Technical Indicators
|  |  |
| --- | --- |
| indicator name | specific indicators |
| TD-LTE frequency band requirements | Should support at least the following frequency bands: 1880-1900MHz, 2300-2655 MHz |
| TD-LTE throughput requirements | The peak speed of the device should reach at least 90% of the following values: upstream: 27.3Mbps, downstream: 7.6Mbps |
| Minimum operating level value: | -85dBm |
| Communication antenna specifications | Impedance: 50 Ω[standing wave ratio](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E9%A9%BB%E6%B3%A2%E6%AF%94&zhida_source=entity)：≤2 |
| Operating frequency band gain (excluding[feeder loss](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E9%A6%88%E7%BA%BF%E6%8D%9F%E8%80%97&zhida_source=entity)） | ≥3dBi |
| SIM card interface | Equipped with one SIM card interface, the card slot design should be easy to install and replace. Or support ESIM. |
| Lightning protection requirements | The antenna port has a common mode of 3kA and a differential mode of 2kA. |
## 2、 10 ★ Platform Requirements
The meter reading equipment should support the unified management of China Tower meter reading platform, meet the requirements of Annex 1 "Technical Specification for Intelligent Image Recognition Meter Reading Terminal Interface of Tower Remote Meter Reading Platform", and meet the following requirements:
a) The device can complete registration normally and bind with the electricity meter through the web end. The binding information includes the electricity meter number, station address code, etc.
b) The device can upload data normally.
c) The device can respond correctly to instructions issued by the platform.
d) The device can be remotely upgraded.
## 2、 11 Data storage function
Meter reading equipment should have cache and[Retransmission mechanism](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E9%87%8D%E4%BC%A0%E6%9C%BA%E5%88%B6&zhida_source=entity)The storage quantity should not be less than 10 items.
The meter reading platform should have the storage function of historical electricity data (pictures and data) and daily electricity data. The data is saved once a day at 10am by default, with a storage quantity of no less than 1000 entries. The data storage should be stable and reliable.
## 2、 12 Alarm Function
The meter reading equipment should be able to send alarm messages for abnormal situations such as low battery, offline equipment, and manual dismantling.
## 2、 13 Restart function
Meter reading equipment should be designed with operation keys for local restart, initial installation verification, and regular maintenance.
## 2、 14. Flame retardant properties of materials
The casing of meter reading equipment should have appropriate safety to prevent flame spread and should not catch fire due to thermal overload of live parts in contact with it. The experimental temperature is 650 ℃± 15 ℃, and the action time is 30s ± 1s.
## 2、 15 Electromagnetic Tolerance (EMC) Capability
2、 15.1 [Radio frequency electromagnetic field radiation](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E5%B0%84%E9%A2%91%E7%94%B5%E7%A3%81%E5%9C%BA%E8%BE%90%E5%B0%84&zhida_source=entity)Anti interference requirements
Should meet the Level 3 protection (equipment) resistance to digital wireless telephones in GB/T 17626.3-2006[Radio frequency radiation](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E5%B0%84%E9%A2%91%E8%BE%90%E5%B0%84&zhida_source=entity)The requirements.
2、 15.2 Requirements for immunity to conducted disturbances induced by radio frequency fields
It should meet the requirements of the conducted disturbance anti-interference degree for Level 3 RF field induction in GB/T 17626.6-2008.
## 2、 16 Service life
The electronic components of meter reading equipment should have a service life of no less than 10 years.
## Three experimental methods
## 3、 1 ★ Image recognition accuracy
Let the meter reading device take photos of the electricity meter under both 0 lumens and direct light illumination conditions, with 200 photos taken in each mode. The pictures should be clear and the platform should be able to accurately analyze the data with an accuracy rate of not less than 99%.
The types of adapted electric meters should include at least mechanical digital single value meters, LCD electronic digital single value meters, and LED digital single value meters.
## 3、 2 ★ Flame retardant properties of materials
make[glow wire](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=1&q=%E7%81%BC%E7%83%AD%E4%B8%9D&zhida_source=entity)The top of the hot wire should be applied to the surface portion of the test sample that may experience thermal stress during normal use, and the hot wire should be kept as horizontal as possible. When there is no detailed regulation on the area where the equipment is subjected to thermal stress during normal use, the top of the heating wire should be applied to the thinnest part of the test sample, and preferably not less than 15mm from the upper edge of the test sample. The test temperature is 650 ℃± 10 ℃; Action time: 30s ± 1s. During the test, the test sample should be fixed on the test device, but no additional mechanical stress should be transmitted to the test sample.
It can come into contact with the hot wire at any random position, and the equipment should have appropriate safety to prevent flame spread, and should not catch fire due to thermal overload of the live parts in contact with it.
## 3、 3 ★ Meter reading platform access capability
Connect the meter reading to the China Tower meter reading platform, and the equipment should be able to complete registration normally and accurately upload data.
## Four ★ Delivery Date
Within 14 days after receiving the purchase order, the seller shall provide all the equipment required by the order in one go.
## 5. Warranty and after-sales service
The warranty period for the purchased equipment provided by the supplier is 36 months, starting from the date of issuance of the final inspection certificate.
During the warranty period, the seller shall provide free warranty upgrade services to the buyer; If, due to reasons not attributable to the buyer, the malfunction cannot be resolved or the technical specifications in the technical specifications are not met before the end of the warranty period, the warranty period will be extended until the equipment meets the standards.
The seller shall provide a 24-hour hotline service.
The seller shall ensure that the materials, design, and workmanship of the equipment provided are free from any faults or defects. The warranty period for repaired equipment and components is 3 months after repair or the original warranty period, whichever is longer; The seller guarantees that the equipment technology and quality meet the relevant industry standards and technical specifications of the Ministry of Information Industry.
If the equipment provided by the seller cannot meet the requirements[Technical Specification](https://zhida.zhihu.com/search?content_id=171195540&content_type=Article&match_order=5&q=%E6%8A%80%E6%9C%AF%E8%A7%84%E8%8C%83%E4%B9%A6&zhida_source=entity)Requirement and commitment: The seller shall replace or add the equipment and materials required to meet the equipment requirements for the buyer free of charge.
During the warranty period, if there is a quality problem with the equipment and its components, the seller shall repair or replace them free of charge. If they cannot be used normally after two repairs, the seller shall replace them free of charge.
During the warranty period, the cost of repairing, repairing, and replacing faulty equipment components (including transportation insurance, taxes, etc.) shall be borne by the seller.
Suppliers must actively cooperate with the product quality sampling, equipment installation site quality inspection, and technical guidance conducted by the party.
## Six asset codes
The equipment asset code should comply with the requirements of Annex 2 "Barcode Specification for Electric Energy Measuring Instruments of China Tower".
## Seven trainings
Within 7 working days of the arrival of the data acquisition IoT equipment, the supplier shall arrange technical personnel to the local company to organize on-site training for installation and maintenance personnel, including installation and construction training, debugging training, and maintenance training. Subsequently, the supplier shall continue to track and be responsible for solving problems that arise during the installation and debugging process.