<https://zhuanlan.zhihu.com/p/2055697155873154157>
**Project Overview**
**1.1 Project Background**
This project is the construction of a predictive maintenance wireless monitoring system for motor pump groups in chemical enterprises. In chemical production facilities, various motor-driven pumps (centrifugal pumps, shielded pumps, conveying pumps, etc.) are the core power equipment. Once an abnormal shutdown occurs, it will lead to production interruption and safety accidents, resulting in huge losses.
By installing key measuring points on the motor and pump body[Wireless Warm Vibration Sensor](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E6%97%A0%E7%BA%BF%E6%B8%A9%E6%8C%AF%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Collect vibration acceleration and temperature data, connect to the industrial equipment fault predictive maintenance platform, and achieve Real-time monitoring and fault warning of equipment operation status“[Planned maintenance](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E8%AE%A1%E5%88%92%E6%80%A7%E7%BB%B4%E4%BF%AE&zhida_source=entity)Transforming into[Predictive maintenance](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%A2%84%E6%B5%8B%E6%80%A7%E7%BB%B4%E4%BF%AE&zhida_source=entity)"。
**1.2 Overview of on-site equipment**
According to the on-site equipment collection list, this monitoring covers the following equipment types:
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| position number | Description | Pump Model | Motor power | Rotational speed | Control method |
| P-301B | [butyl acrylate](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E4%B8%99%E7%83%AF%E9%85%B8%E4%B8%81%E9%85%AF&zhida_source=entity)delivery pump | XQ-8/25-200\*2 | 11 kW | 2940 rpm | variable frequency |
| P-301C | Butyl acrylate unloading/conveying pump | IMZ80-50-160 | 11 kW | 2940 rpm | variable frequency |
| P-303B | Styrene conveying pump | IMZ65-40-315L | 37 kW | 2950 rpm | variable frequency |
| P-303C | Styrene conveying pump | IMZ65-40-315L | 37 kW | 2950 rpm | variable frequency |
| P-2104A | Butadiene shielded pump | PN50-300/A33B | 18.5 kW | 2900 rpm | variable frequency |
| P-2104B | Butadiene shielded pump | PN50-300/A33B | 18.5 kW | 2900 rpm | variable frequency |
| P-201A | Butadiene unloading pump | R0508V-516 | 18.5 kW | — | fixed frequency |
| P-201B | Butadiene unloading pump | N72-412JBM | 18.5 kW | — | fixed frequency |
| C-202 | Butadiene compressor | ZW-1.5/10-16 | 22 kW | 730 rpm | fixed frequency |
| P-108B | circulating water pump | 12SH-9 | 110 kW | 1490 rpm | variable frequency |
| C-206 | Incinerator[combustion air fan](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E5%8A%A9%E7%87%83%E9%A3%8E%E6%9C%BA&zhida_source=entity) | YB3-132S2-2 | 7.5 kW | 2910 rpm | fixed frequency |
| P-304 | Acrylic acid delivery pump | YBX3-132S2-2W | 7.5 kW | 2900 rpm | fixed frequency |
| P-303A | Styrene unloading pump | YBX3-160M1-2W | 11 kW | 2940 rpm | fixed frequency |
Note: The above equipment is distributed in the latex pump shed area, latex device area, butadiene pump shed area, circulating water pump room, incinerator and other areas, all of which are located in explosion-proof hazardous areas (Zone 1/Zone 2). Sensor and Gateway equipment must have corresponding explosion-proof qualifications.
**1.3 Design Objectives**
● Implement full monitoring of pump body motor vibration (three-axis acceleration) and temperature Real-time collection, with a collection period of ≤ 5 minutes
Wireless transmission covers all pump areas, with stable data transmission fromGatewayto the platform and a packet loss rate of<1%
● Sensor Installation specifications meet explosion-proof requirements and do not affect the normal operation of the original equipment
● Connect after the system goes online [Predictive maintenance platform](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%A2%84%E6%B5%8B%E6%80%A7%E7%BB%B4%E6%8A%A4+%E5%B9%B3%E5%8F%B0&zhida_source=entity)Implement fault warning push and historical trend analysis
The construction process complies with the work permit requirements of chemical enterprises, with zero safety accidents**Construction Design**
**2.1 Overall Architecture**
This system adopts the "Sensor → [Explosion proof wireless Gateway](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%97%A0%E7%BA%BF%E7%BD%91%E5%85%B3&zhida_source=entity) The four layer wireless transmission architecture of 5G router platform server eliminates the need for signal cables throughout the entire process, minimizing construction difficulty and impact on production.
|  |  |  |  |
| --- | --- | --- | --- |
| level | core equipment | deployment location | Main functions |
| perception layer | Intrinsic safety wireless thermal oscillator Sensor | Installed on the motor bearing seat/pump body | Vibration+temperature acquisition |
| aggregation layer | Explosion proof wireless Gateway (Exd IIC T4 Gb) | Installed on the nearest wall in each pump area | Wireless data aggregation/forwarding |
| Transport Layer | 5GLTE [industrial router](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E8%B7%AF%E7%94%B1%E5%99%A8&zhida_source=entity)(Optional wired Ethernet) | Installed near the distribution room/control room | Remote data transmission |
| Platform layer | Predictive Maintenance Industrial Equipment Health Management Platform | Deploy on the enterprise intranet or cloud | Data Analytics/Warning Display |
**2.2 Wireless Communication Solution**
Sensor and[explosion-proof net](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E7%BD%91&zhida_source=entity)Adopt between customs [Sub-1GHz Industrial Wireless Protocol](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=Sub-1GHz+%E5%B7%A5%E4%B8%9A%E6%97%A0%E7%BA%BF%E5%8D%8F%E8%AE%AE&zhida_source=entity)(Frequency range 470-510 MHz), with strong penetration and good anti-interference ability, suitable for dense metal pipeline environments in chemical plants.
A single Gateway can access up to 37 Sensor nodes (this project is configured to access 8-16 Sensor per Gateway), with a coverage radius of approximately 100-300 m (depending on occlusion conditions). The number and location of Gateway can be adjusted according to actual survey results.
|  |
| --- |
| ℹ According to the on-site topology diagram, three sets of pump areas are equipped with three explosion-proof Gateway (covering 13, 16, and 8 Sensor respectively), and all Gateway are uploaded to the platform server through one 5G router. |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f6/f69bd1d844696a46.jpg)
**2.3 [Explosion proof zone](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E5%88%86%E5%8C%BA&zhida_source=entity)Selection Instructions**
The chemical plant area where this project is located belongs to an explosive gas environment, with a hazardous area level of Zone 1/Zone 2. The gas grouping is mainly based on IIC level (butadiene, styrene, acrylic acid, etc.).
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Device Name | model | Explosion-proof marking | Certificate Number | Explosion proof method |
| Wen Zhen Sensor |  | Ex ia IIC Ga / Ex ia IIC T₄ₘ₁ Db | / | Intrinsic safety type IB/IA |
| Explosion proof Gateway box | [explosion-proof junction box](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E6%8E%A5%E7%BA%BF%E7%AE%B1&zhida_source=entity) BJX | Ex db IIB T6 Gb / Ex db IIC T6 Gb | SYEx24.0303 | Explosion proof type D |
|  |
| --- |
| ⚠ All electrical operations on the construction site must obtain a "hot work/temporary electricity" work permit,[explosion-proof box](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E7%AE%B1&zhida_source=entity)It is strictly prohibited to open the lid with electricity on the body (the box is marked with a warning "No opening with electricity on"). |
**3 Equipment and Material List**
**3.1 List of Main Equipment**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Serial number | Equipment/Material Name | Brand/Specifications | unit | quantity | Remark |
| 1 | Wireless Warm Vibration Sensor | Data collection IoT | Tai | 13+16+8=37 | Including installation of magnetic seat/screw base |
| 2 | Explosion proof wireless Gateway (including casing) | matching products | Tai | 3 | Including explosion-proof junction box BJX, Exd IIC |
| 3 | [5G industrial router](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=5G%E5%B7%A5%E4%B8%9A%E8%B7%AF%E7%94%B1%E5%99%A8&zhida_source=entity) | matching products | Tai | 1 | Including antenna and SIM card |
| 4 | Power cable (shielded) | — | m | According to actual measurements | ZR-KVVP 2 × 1.5mm ², flame retardant shielding |
| 5 | Expansion bolt M10 | — | cover | on demand | Used for Gateway box wall mounting fixation |
| 6 | Stainless steel pipe clamp/tie | — | cover | on demand | Cable fixation |
| 7 | Grounding copper conductor | — | m | on demand | 4mm ² yellow green dual color insulated wire |
| 8 | [Cable protection conduit](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E7%94%B5%E7%BC%86%E4%BF%9D%E6%8A%A4%E7%AE%A1&zhida_source=entity)(KBG/Galvanized) | — | m | According to actual measurements | DN20， Used for power line protection |
| 9 | Stainless steel identification plate | — | block | 37 | Sensor tag identification |
**3.2 Sensor Technical Parameters**
|  |  |
| --- | --- |
| parameter item | specification value |
| Explosion-proof marking | Ex ia IIC Ga / Ex ia IIC T₄ₘ₁ Db |
| Certificate of Authentication | / |
| Vibration measurement range | 0~200 m/s ² (acceleration), 0~10 mm/s (effective velocity) |
| Frequency response | 10~5000 Hz（-3dB） |
| Temperature measurement range | -40~+125 ℃ |
| temperature accuracy | ±1 ℃ |
| wireless communication | Sub-1GHz，470~510 MHz |
| power supply method | Built in lithium-ion battery (lifespan>3 years, can be connected to an external 3.6V power supply) |
| Degree of protection | IP68 |
| Installation method | Magnetic attraction/M8 [Installation of bolts](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E8%9E%BA%E6%9F%B1%E5%AE%89%E8%A3%85&zhida_source=entity) |
| Overall dimensions | Approximately 36 × 78 mm |
| working temperature | -40~+85 ℃ (ambient temperature) |
**3.3 Explosion proof Gateway Box Technical Parameters**
|  |  |
| --- | --- |
| parameter item | specification value |
| Explosion proof form | Exd Explosion proof Type (BJX) |
| Explosion-proof marking | Ex db IIB T6 Gb / Ex db IIC T6 Gb / Ex tb IIIC T80℃ Db |
| Rated voltage/current | AC380V/220V，200A |
| Overall dimensions | 200 × 318.95 × 57.2 mm (width × height × depth) |
| Installation hole spacing (width) | 155.6 mm， Installation aperture of 4 mm |
| Degree of protection | IP66 |
| Antenna interface | 3-channel SMA external antenna (LoRa/Wi Fi/5G optional) |
| power supply | AC 220V， Draw from the nearest existing power supply point |
| certification standard | GB/T 3836.1-2021 / GB/T 3836.2-2021 / GB/T 3836.31-2021 |
**Installation and Construction Plan forSensor**
**4.1 Principles for selecting installation locations**
The selection of measuring points follows the principle of "close to the bearing, short force transmission path, and strong vibration signal" to ensure that the collected signals truly reflect the operating status of the bearing and rotor.
Horizontal/Radial (H): Installed on the side of the bearing seat at the motor drive end/non drive end, with a horizontal direction and either clockwise or counterclockwise 90 ° position
Vertical/Axial (V/A): When conditions permit, add axial measuring points to detect axial movement and alignment issues
Pump end measuring point: installed near the bearing of the pump body, or on the bearing seat of the pump end opposite to the motor coupling
Shielded pump: installed on the outer wall of the pump casing near the bearing end cover (when unable to contact the bearing seat), firmly attached using a magnetic suction base
● Avoid high temperature areas (>85 ℃), grease coated surfaces, and areas with excessive paint thickness (>3mm), and polish to the natural metal color before installation
|  |
| --- |
| ⚠ It is strictly prohibited to install Sensor on rotating parts (couplings, pulleys, etc.). The installation area must be polished to remove rust and paint, ensuring good contact with the metal surface. Contact thermal resistance affects temperature measurement accuracy. |
**4.2 Installation method**
**▶ 4.2.1 [Magnetic seat adsorption installation](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E7%A3%81%E5%BA%A7%E5%90%B8%E9%99%84%E5%AE%89%E8%A3%85&zhida_source=entity)(Priority method)**
For motor housings made of ferromagnetic materials (cast iron, carbon steel), Sensor with its own strong magnetic seat is preferred for direct adsorption, which is easy to operate, does not require drilling, and does not damage the equipment body.
Installation requirements:
○ 1. Clean the installation area and use an angle grinder or sandpaper to polish it to a shiny metal surface (Ra ≤ 3.2 μ m)
○ 2. Combine the magnetic seat with Sensor and press it vertically to the measuring point to confirm that it is firmly attached and does not loosen when gently pulled
○ 3. Tie and fix the Sensor lead wire with zip ties or steel wires to prevent cable fatigue and fracture caused by vibration
○ 4. Paste the tag number identification plate, record the installation location photo and archive it
**▶ 4.2.2 Stud installation (higher stability)**
For stainless steel equipment (such as shielded pump casings) or situations where the magnetic seat suction is insufficient, M8 stud welding or tapping installation methods should be used.
○ 1. Confirm installation position, mark M8 center hole position, polish and clean
○ 2. If welding is allowed: pre weld M8 bolts (welding must have a chemical enterprise welding permit)
○ 3. If welding is not allowed: Drill M8 threaded holes on the bearing seat or auxiliary bracket, with a depth of ≥ 12 mm
○ 4. Install the Sensor base and tighten it with a torque wrench to 8-12 N · m
○ 5. Apply a small amount[Threadlocking adhesive](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E8%9E%BA%E7%BA%B9%E9%94%81%E5%9B%BA%E5%89%82&zhida_source=entity)（Loctite 243）， Prevent vibration loosening
**4.3 Key points for installation of various pump types**
|  |  |
| --- | --- |
| Device type | Installation key points |
| Centrifugal pump (P-301/303/108/304/303A) | Single side installation: motor drive end bearing seat Horizontal direction; Add non driving end measuring points when conditions permit. The pump end is installed on the bearing side of the pump body. |
| Shielded pump (P-2104A/B) | Due to its closed structure, it is installed near the outer walls of the front and rear bearing end caps using magnetic seats or M8 bolts. The vibration of the shielded pump is relatively small, and the sensitivity setting of Sensor is increased. |
| Unloading pump (P-201A/B) | According to the on-site photos, Sensor is installed on the side of the pump body near the outlet end, with a magnetic seat for adsorption. Note that when the pump body is made of stainless steel, it must be installed with bolts instead. |
| Compressor (C-202) | Installed on the bearing seats at both ends of the crankcase, at a low speed of 730 rpm, with priority given to collecting low-frequency vibrations (10-1000Hz). |
| Fan (C-206) | Installed on the bearing seats at both ends of the motor, record the operating conditions (opening/closing time). |
**4.4 Installation quantity planning**
Based on the on-site equipment collection list (a total of 13 devices) and combined with actual monitoring needs, it is recommended to install the following locations:
|  |  |  |  |
| --- | --- | --- | --- |
| Device type | Installation point instructions | Number of points | the area where it is located |
| Centrifugal pumps (5 units) | 2 points per unit (motor drive end+pump end) | 10 | Latex pump shed area/circulating water pump room |
| Shielded pumps (4 units) | 2 points per unit (front/rear bearing end caps) | 8 | Latex plant area/butadiene pump shed area |
| Unloading pumps (2 units) | 2 points per unit (motor+pump body) | 4 | Butadiene pump shed area |
| Compressor (1 unit) | 2 points per unit (at both ends of the crankcase) | 2 | Butadiene area |
| Fan (1 unit) | 2 points per unit (at both ends of the motor) | 2 | Incinerator area |
| Total | — | 26 | Compared with the actual 37 point plan, additional points can be added as needed |
**5 Explosion proof Gateway Installation and Construction Plan**
**5.1 Gateway Site Selection Principles**
Installed on an unobstructed wall near the pump area, with a wireless distance of ≤ 100 m (open area) and ≤ 50 m (pipeline dense area) from the Sensor group
Install at a height of 1.5-2.0 meters, with the antenna facing upwards and avoiding direct contact with large metal components to ensure signal coverage
● Introduce AC 220V power supply nearby, from existing sources[power distribution box](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E5%8A%A8%E5%8A%9B%E9%85%8D%E7%94%B5%E7%AE%B1&zhida_source=entity)Internal spare circuit breaker for power supply, cable length ≤ 20 m
● Keep away from high temperature heat sources (steam pipelines, heating equipment) and strong electromagnetic interference sources (frequency converters, etc.)
The installation location must meet the requirements of normal inspection and maintenance channels, and the operating surface must be unobstructed
**5.2 Mechanical installation steps**
The external dimensions of the explosion-proof Gateway box are 200 mm (width) x 318.95 mm (height) x 57.2 mm (depth), with wall mounting holes spaced 155.6 mm apart and a diameter of 4 mm.
● 1. Conduct on-site investigation, determine the installation location, measure the installation hole position with a tape measure, and mark the wall with a line
● 2. Drill holes with an electric hammer, with a diameter of 10 mm and a depth of 80 mm, remove dust and insert expansion bolts (M8 × 80)
● 3. Align the Gateway box guide rail with the fixing hole and tighten it with an M8 nut with a torque of ≥ 15 N · m
● 4. Install a level to check and ensure that the box is vertical with an inclination of ≤ 1 °
● 5. Three way antennas protrude from the top, tighten the SMA connector, and install the antennas vertically upwards or at a 45 ° angle
● 6. Take photos of the installation location, record the latitude and longitude coordinates (or relative position), and archive them for future reference
**5.3 Electrical wiring requirements**
|  |
| --- |
| ⚠ The power supply wiring of the Gateway box must be operated in a power-off state, and a "Do Not Close" warning sign must be hung, with a dedicated person monitoring. Live working is strictly prohibited. |
● 1. Introduce a dedicated circuit from the nearest distribution box, install a 6A miniature circuit breaker for protection, and label the switch as "Wireless Gateway Dedicated"
● 2. The power cord should be ZR-YJV 2 × 2.5mm ² (flame retardant) or ZR-KVVP 2 × 2.5mm ² (shielded), and protected by a DN20 galvanized pipe to the bottom inlet of the Gateway box
● 3. Explosion proof inlet is used[stuffing box](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E5%A1%AB%E6%96%99%E5%87%BD&zhida_source=entity)(Pg16) Sealing, the outer sheath of the cable enters the stuffing box with a length of ≥ 50 mm
● 4. The wiring terminal L/N/PE, the PE grounding wire must be reliably connected to the explosion-proof box, and the grounding resistance should be ≤ 4 Ω
● 5. After the cables enter theGatewaybox, any excess cables should be neatly coiled and secured with nylon ties, without any exposed core wires
● 6. Closing verification: Measure the power supply voltage AC 220V ± 10% inside the measurement box and record the measured value
**5.4 Grounding Protection**
The grounding of explosion-proof equipment is an important guarantee for explosion-proof safety and must be strictly implemented:
● Gateway The cross-sectional area of the grounding wire of the box shell is ≥ 4 mm ² (yellow green dual color insulated copper core wire)
Connect the grounding wire to the nearest equipotential grounding busbar, with a grounding resistance of ≤ 4 Ω (measured with a grounding resistance tester during acceptance)
The PE wire in the power cord is reliably connected to the grounding bolt of the Gateway box at the same time
●Sensor[Intrinsic safety circuit](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E6%9C%AC%E5%AE%89%E7%94%B5%E8%B7%AF&zhida_source=entity)The intrinsic safety grounding must be independent and not mixed with the power grounding
**6 [Construction Organization Plan](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E6%96%BD%E5%B7%A5%E7%BB%84%E7%BB%87%E6%96%B9%E6%A1%88&zhida_source=entity)**
**6.1 Construction Preparation**
**▶ 6.1.1 Entry conditions**
● Complete the contract signing and construction disclosure with the owner, and obtain the project entry permit
Construction personnel have completed safety education and training for chemical enterprises (Level 3 safety education) and are certified to work
● Obtain a "Special Work Permit" (for temporary electricity use, high-altitude operations, etc., depending on site conditions)
Develop a special construction safety plan and obtain approval from the owner's safety supervisor
Equipment, tools, and materials are inspected on site, and explosion-proof certification documents are complete
**▶ 6.1.2 List of Construction Tools**
|  |  |  |
| --- | --- | --- |
| Tool Name | quantity | Purpose |
| Electric hammer (with vacuum cleaner) | 1 piece | Wall drilling |
| Angle grinder (with grinding wheel) | 1 piece | Polish the installation surface |
| Torque wrench (5-50 N · m) | 1 set | bolt tightening |
| Digital Multimeter | 1 unit | Electrical measurement |
| Grounding resistance tester | 1 unit | Grounding verification |
| Wireless signal tester/notebook | 1 unit | Gateway - Sensor Communication Test |
| Level gauge (magnetic) | 1 piece | Installation verticality inspection |
| Heat shrink tubing/explosion-proof electrical tape | several | Wiring insulation protection |
| Rope/safety belt | 1 set | High altitude operation protection |
| Warning sign "No Closing" | 2 pieces | Power outage listing |
**6.2 Construction Process**
This construction will be carried out in three stages, and it is recommended to use the equipment's temporary shutdown window (during the planned maintenance period). If conditions permit, the Sensor magnetic seat can also be installed without shutting down (the part that does not involve power outage operations).
|  |  |  |  |
| --- | --- | --- | --- |
| stage | construction period | Main job responsibilities | responsible person |
| Phase One | Construction preparation (1 day) | Entrance education, tool and material acceptance, Gateway site selection survey, measurement point marking | Project Manager+Safety Officer |
| Phase Two | Equipment installation (2-3 days) | Gateway Box mechanical fixation, Sensor installation and polishing, power wiring (power-off operation) | 2 installers+electrician |
| Phase 3 | Debugging and acceptance (1 day) | Sensor Pairing network access, data cloud verification, grounding testing, and data transfer | Project Manager+Debugging Engineer |
**6.3 Personnel Configuration**
|  |  |  |
| --- | --- | --- |
| position | Number of people | Responsibility |
| Project Manager | 1 | Overall coordination, safety management, and communication with property owners |
| safety officer | 1 | On site safety supervision, possessing the qualification of chemical enterprise safety officer |
| installer | 2 | Mechanical installation of Sensor and Gateway requires completion of safety education and training |
| electrician | 1 | Power wiring (with electrician operation certificate), responsible for temporary power management |
| Commissioning Engineer | 1 | Equipment configuration, system integration, platform access |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/84/84d5746ca0f329f3.jpg)
**7 Safety and HSE requirements**
**7.1 Explosion proof safety requirements**
Construction personnel entering hazardous areas must wear[Antistatic clothing](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E9%9D%99%E7%94%B5%E5%B7%A5%E4%BD%9C%E6%9C%8D&zhida_source=entity)Anti static shoes, wearing synthetic clothing is strictly prohibited
Prohibit the use of non hazardous materials in hazardous areas[Explosion-proof electrical equipment](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E9%98%B2%E7%88%86%E7%94%B5%E5%99%A8&zhida_source=entity)(Mobile phones, ordinary power tools, etc.) require the use of explosion-proof certification tools
Grinding with an angle grinder is a hot work operation that requires obtaining a "hot work permit". Gas concentration should be tested before operation, and at least 2 dry powder fire extinguishers should be equipped
The operation of the explosion-proof box wiring terminal must be carried out after confirming the power failure, and the operation can only be carried out after verifying that there is no power with the electric tester
After the installation of all explosion-proof equipment, the appearance inspection shows no cracks or damage, the sealing ring is intact, and all screws are tightened
**7.2 Temporary Electricity Safety**
The temporary electricity plan must be approved by the owner's electrical supervisor and a "Temporary Electricity Safety Plan" must be prepared
The construction power supply is taken from a dedicated distribution box, and a leakage protection switch (30mA, action time ≤ 0.1s) is installed
All mobile electrical appliances must be inspected and qualified by electricians, with an insulation resistance of ≥ 1M Ω
The principle of "one machine, one switch, one leakage protection" strictly prohibits multiple devices from sharing the same switch
After the completion of construction, immediately remove the temporary power supply and restore the original power distribution status
**7.3 Requirements for high-altitude operations**
If the installation height of Gateway is greater than 2 meters (calculated from the reference plane), the requirements for high-altitude operations must be followed:
● Obtain a "high-altitude work permit" and collaborate with two people (one person for work and one person for supervision)
Use qualified insulated zigzag ladders (with a load-bearing capacity of ≥ 150 kg), or set up scaffolding platforms
Operators wear safety belts, which are hung high and used low, and the hooks are connected to a sturdy structure
Set up a warning area below to prohibit unrelated personnel from entering and prevent falling objects from injuring people
**7.4 Environmental Protection Requirements**
The iron filings and dust generated during polishing should be cleaned up in a timely manner, collected and bagged for disposal, and strictly prohibited from being discarded at will
Timely removal of waste packaging materials to keep the construction area clean and tidy
Construction waste liquid (cleaning solvents, etc.) shall not be directly discharged and shall be handed over to the owner for hazardous waste disposal
After the construction is completed, restore the site to ensure that the equipment and pipelines are not damaged and the ground is clean
**8 Debugging and Acceptance**
**8.1 Sensor Pairing and Networking**
● 1. Use the accompanying debugging tools to check and verify one by one, and enter the device ID and installation tag number
● 2. After powering on, Gateway automatically searches for Sensor and confirms that each Sensor is connected to the network (signal indicator light is always on)
● 3. Check the Gateway management interface and confirm that the quantity of Sensor is consistent with the design, and the signal strength (RSSI) is ≥ -80 dBm
● 4. Modify the Sensor collection parameters (sampling rate, collection interval, threshold alarm) and configure them according to the characteristics of the on-site equipment
● 5. Perform manual trigger acquisition on each Sensor and observe the vibration waveform and temperature values to ensure they are reasonable
**8.2 Cloud Validation of Data**
Gateway transmits data to the predictive maintenance platform via 5G/Ethernet, and verifies the following during debugging:
The platform side can receive all Sensor data, and the device online rate is 100%
The deviation between the data timestamp and the actual time is ≤ 5 seconds (network clock synchronization is normal)
Vibration data unit, range, accuracy, and Sensor specifications
Comparison between temperature data and on-site measured thermometer, deviation ≤ 2 ℃
Historical data can be stored and queried, and trend charts display normally
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ce/ce11d3661d9e9260.jpg)
**8.3 Acceptance testing items**
|  |  |  |  |
| --- | --- | --- | --- |
| acceptance project | Acceptance Criteria | Acceptance method | Result |
| Sensor Installation firmness | Manually operate without looseness | Visual inspection+manual inspection | ☑ Qualified □ Unqualified |
| Magnetic seat/screw contact | Smooth and polished, with no virtual magnetism in surface contact | Visual inspection+magnetometer | ☑ Qualified □ Unqualified |
| Wireless signal strength | RSSI ≥ -80 dBm | Gateway Management interface | ☑ Qualified □ Unqualified |
| Data online rate | 100% (during normal operation) | Platform monitoring page | ☑ Qualified □ Unqualified |
| temperature accuracy | Deviation from reference value ≤ 2 ℃ | Comparison of Infrared Thermometers | ☑ Qualified □ Unqualified |
| Vibration baseline | The value is within the normal range and there are no abnormal peaks | Platform vibration waveform | ☑ Qualified □ Unqualified |
| Grounding resistance | ≤ 4 Ω | Grounding resistance tester | ☑ Qualified □ Unqualified |
| Explosion proof seal | The incoming filling box is securely fastened without any gaps | visual estimation | ☑ Qualified □ Unqualified |
| signboard | The tag identification is clear and consistent with the list | Check against the checklist | ☑ Qualified □ Unqualified |
| System joint debugging alarm | Normal push of over threshold alarm | Test Record | ☑ Qualified □ Unqualified |
**8.4 Handover of completion documents**
● As built drawings (Sensorinstallation location diagram,Gatewaywiring diagram)
● Copies of equipment factory certificate and explosion-proof certification certificate
Construction Record Form (Installation Record for EachSensor, Including Photos)
● Acceptance Test Record Form (signed version)
● System Instructions and O&M Manual
● Sensor Equipment ID and Tag Corresponding List
Grounding Resistance Test Report
**9 O&M Management Suggestions**
**9.1 Daily Inspection**
|  |  |
| --- | --- |
| period | Inspection content |
| every week | Visually inspect the installation status ofSensorand confirm that there has been no collision, displacement, or accidental detachment; Gateway indicator light status is normal |
| monthly | Log in to the predictive maintenance platform to check the device's online rate and verify if there has been a prolonged offline period Sensor; Check if the power cord and wiring terminals are loose |
| quarterly | Check whether the sealing ring of the explosion-proof box is aging and cracking, and replace it if necessary; Check if the grounding resistance is still ≤ 4 Ω |
| every year | Sensor Battery level confirmation (if equipped with a built-in lithium-ion battery, preventive replacement after 2 years of use); System software version upgrade |
**9.2 Common fault handling**
|  |  |  |
| --- | --- | --- |
| Fault symptom | Possible reasons | Handling measures |
| Sensor Offline | Weak or obstructed wireless signal | Adjust installation angle or add[Relay Gateway](https://zhida.zhihu.com/search?content_id=278096116&content_type=Article&match_order=1&q=%E4%B8%AD%E7%BB%A7%E7%BD%91%E5%85%B3&zhida_source=entity)Check the battery level of Sensor |
| Abnormal and excessive vibration values | Sensor is loose or moving in position | Check if the magnetic seat/bolt is securely fastened; Confirm the cleanliness of the installation surface |
| Large temperature reading deviation | Excessive contact thermal resistance or improper probe position | Re polish the installation surface to the natural metal color; Move closer to the bearing position |
| Gateway Frequent disconnection | Weak 4G signal or router malfunction | Check the signal strength of the SIM card; Replace the router or antenna |
| Platform has no data | Network/cloud platform issues | Check the status of the 5G router; Contact the platform to investigate the access configuration |
**9.3 Suggestions for spare parts**
|  |  |  |
| --- | --- | --- |
| Spare Part Name | Suggested inventory | Explanation |
| Wireless Warm Vibration Sensor | Prepare 2 units | The usual supply cycle is 1-2 weeks |
| Explosion proof packing box Pg16 | Prepare 6 | Seals are prone to wear and tear |
| Antenna SMA 2.4G/Sub-GHz | Prepare 3 pieces | Outdoor vulnerability |
| Circuit breaker 6A single pole | Prepare 3 | Gateway Power supply protection |
| Grounding wire 4mm ², yellow green 1m | Prepare 5 pieces | Grounding connection wire |