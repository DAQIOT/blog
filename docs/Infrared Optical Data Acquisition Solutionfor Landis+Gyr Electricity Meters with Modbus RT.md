<https://zhuanlan.zhihu.com/p/2113955277670180425>
**Infrared Optical Data Acquisition Solution for Landis+Gyr Electricity Meters with [Modbus RTU](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity) Output**
TECHNICAL PROPOSAL
Prepared for: Utility and industrial energy management customers  
Prepared by: Shanghai DAQ-IOT Technology Co., Ltd. 【[http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com)】
---
**Contents**
1 Introduction3
1.1 Background3
1.2 Solution summary3
1.3 Objectives3
1.4 Scope of supply4
2 Applicable Standards and References4
3 System Architecture5
3.1 Data path5
3.2 Reference photographs5
3.3 Typical topologies7
4 [Landis+Gyr E650](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=Landis%2BGyr+E650&zhida_source=entity) Meter Interface Analysis7
4.1 Observed nameplate data7
4.2 Optical port characteristics8
4.3 Data model and reading strategy8
5 Optical Read Head9
6 Data Acquisition Terminal10
6.1 Functions10
6.2 Channel allocation10
7 Modbus RTU Output Design10
7.1 Physical layer and serial settings10
7.2 Function codes11
7.3 Register map, energy block11
7.4 Register map, instantaneous and status block11
7.5 Configuration registers12
7.6 Data format conventions12
8 Optional Uplink to the Monitoring Platform13
9 Installation and Wiring13
9.1 Installation procedure13
9.2 Precautions14
10 Commissioning and Acceptance Test14
10.1 Test procedure14
10.2 Acceptance criteria15
10.3 Troubleshooting15
11 Reliability, Safety and Compliance16
12 Deliverables and Schedule16
13 Service and Support17
14 Company Profile17
Appendix A OBIS Object Reference Used in the Register Map18
Appendix B Commissioning Record Template19
## 1 Introduction
1. **Background**
【Prepared by: Shanghai DAQ-IOT Technology Co., Ltd [http://www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com)】
Landis+Gyr E650 series meters are widely deployed in Chinese utility metering points and in industrial [substation](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=substation&zhida_source=entity)s. The E650 family (for example the ZMD402CT and ZMD405CT three-phase four-wire variants shown in Figure 1 and Figure 2) is a certified static meter whose local communication capability is delivered through an optical interface on the front panel, implementing [IEC 62056-21](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=IEC+62056-21&zhida_source=entity) with a [DLMS/COSEM](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=DLMS%2FCOSEM&zhida_source=entity) data model. The meter deliberately provides no native RS485 or Modbus port: this separation keeps the legal metering function isolated from customer wiring and protects the sealed metering core.
The consequence is a data-gap in practice. Energy management systems, PLC-based plant monitoring, building automation and utility data concentrators that speak Modbus RTU cannot read the meter directly. They either take values from an upstream billing export, or rely on manual reading, neither of which supports minute-level load monitoring, power-quality trending, demand control or automated reporting. Replacing the meters to obtain a Modbus interface is expensive, requires utility approval and interrupts billing.
### 1.2 Solution summary
This proposal describes a read-only acquisition chain that leaves the meter untouched. A passive optical head is placed on the meter IR window and converts the IEC 62056-21 optical signal to electrical RS485. An industrial data acquisition terminal then polls the meter as a DLMS/COSEM client, decodes the requested COSEM objects and republishes them as a stable Modbus RTU holding-register map. Any Modbus master, including the customer’s existing SCADA, PLC or energy platform, reads the meter as if it were an ordinary Modbus slave. Where remote access is required, the [terminal](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=2&q=terminal&zhida_source=entity) adds a 4G or Ethernet uplink and the same register map is exposed over Modbus TCP, MQTT or an HTTP/JSON [interface](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=3&q=interface&zhida_source=entity).
### 1.3 Objectives
• Protocol transparency: the E650 meter becomes a standard Modbus RTU slave without changing meter hardware, [firmware](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=firmware&zhida_source=entity), seals or billing [configuration](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=configuration&zhida_source=entity).
• Register-level compatibility: a published, fixed register map so that existing SCADA tags and third-party platforms can be configured once and reused across sites.
• Non-invasive installation: optical coupling only, no opening of the meter cover, no breaking of seals, no contact with voltage or current circuits.
• Unattended reliability: scheduled polling, local caching during outages, automatic recovery and diagnostic counters that make silent data loss visible.
• Scalability: one terminal per metering point, or a communication manager aggregating several terminals into one uplink for substations and plant rooms.
### 1.4 Scope of supply
| Item | Description | Quantity | Remarks |
| --- | --- | --- | --- |
| 1 | Optical read head (IR to RS485), IEC 62056-21 compliant, magnetic fixture, 1.5 m cable | 1 per meter | Marked “Meter IR TO RS485”, see Figure 1 |
| 2 | Wireless sensor data acquisition terminal, DLMS client and Modbus RTU slave | 1 per metering point | Bench-verified against E650, see Figure 2 |
| 3 | Industrial communication manager (optional aggregation and Ethernet/4G backhaul) | 1 per substation or plant room | See Figure 3 |
| 4 | Configuration file, register map and point list in electronic form | 1 set | Editable |
| 5 | Commissioning, acceptance test record and as-built documentation | 1 set | Per site |
## 2 Applicable Standards and References
The design follows the standards below. Where a national standard and an international standard address the same subject, the international standard is cited for the communication layers and the national standard for metering performance, because the installed meters are type-approved to the national specification.
| Reference | Title / subject | Application in this solution |
| --- | --- | --- |
| IEC 62056-21 | Electricity metering data exchange – Direct local data exchange | Optical interface, character framing and mode E handshake |
| IEC 62056-46 | Data link layer using HDLC protocol | Frame structure between terminal and meter |
| IEC 62056-53 | COSEM application layer | Association, GET/SET services, error handling |
| IEC 62056-6-2 | COSEM interface classes and [OBIS object identification system](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=OBIS+object+identification+system&zhida_source=entity) | Object model and OBIS codes used in the register map |
| IEC 62056-6-1 | Object identification system (OBIS) | Naming of measured quantities |
| Modbus over Serial Line Specification V1.02 | Modbus RTU physical and data link layer | RS485 wiring, framing, CRC, addressing |
| Modbus Application Protocol V1.1b3 | Function codes and exception responses | Function 03/04/06/16 behaviour |
| GB/T 17215.211 | Static meters for AC active energy – general requirements | Meter type-approval basis referenced by the utility |
| GB/T 17215.321 | Static meters for active energy (classes 0.2S and 0.5S) | Accuracy class of the E650 variants in scope |
| DL/T 645-2007 (optional) | Multi-function watt-hour meter communication protocol | Legacy masters that cannot read Modbus can be served by an optional protocol image |
## 3 System Architecture
### 3.1 Data path
The chain has four stages and no intermediate software: meter, optical head, acquisition terminal, Modbus master. Each stage is transparent to the next, so a fault can be isolated by inspection of a single interface.
| Stage | Interface in | Interface out | Function |
| --- | --- | --- | --- |
| Meter | IR optical window (IEC 62056-21) | Optical, 9600 bit/s, half duplex | Serves COSEM objects on request; no configuration change |
| 2. Optical head | Optical | RS485, 2-wire | Bidirectional optical-to-electrical conversion, powered from the terminal |
| 3. Acquisition terminal | RS485 (DLMS client) | RS485 (Modbus RTU slave) | Polls objects on schedule, converts to registers, caches and diagnoses |
| 4. Master / [uplink](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=3&q=uplink&zhida_source=entity) | Modbus RTU or Modbus TCP / MQTT | Platform | Reads registers, stores history, generates reports and alarms |
### 3.2 Reference photographs
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e8/e8361442c0924e76.jpg)
Figure 1 Optical read head fitted to the IR window of a Landis+Gyr E650 meter
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3d/3d4292370b922c54.jpg)
Figure 2 Bench verification: E650 meter, optical head and data acquisition terminal
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)
Figure 3 Industrial communication manager used for multi-point aggregation and backhaul
Figure 1 shows the optical head in its working position. The head is held against the meter front window by its permanent magnet and is aligned with the optical port below the display; the cable is mechanically supported so that no force is transmitted to the meter window. Figure 2 shows the same meter on the bench, connected to the acquisition terminal through the head cable, with the antenna fitted for wireless backhaul. Figure 3 shows the front panel of the communication manager: two isolated RS485 channels on COM1 and COM2 (terminals A1/B1 and A2/B2), two configurable RS485/RS232 channels on COM3 and COM4, two Ethernet ports, a USB host port, a console port, a wide-range power input of DC 9–48 V or AC 12–30 V, and a SIM card slot with antenna connector.
### 3.3 Typical topologies
Topology A – single metering point. One meter, one optical head and one terminal. The terminal carries the Modbus RTU slave port for the local master and, where fitted, a 4G uplink to the platform. This is the standard configuration for a factory incomer, a transformer room or a standalone charging station.
Topology B – multi-meter room. Up to four meters are connected, one per channel: COM1 and COM2 on the terminal, or COM3 and COM4 when the configurable channels are set to RS485. Each meter keeps its own DLMS address and its own register block offset, so the master sees four consecutive register windows on one bus and still addresses meters individually.
Topology C – substation aggregation. Several terminals are polled by one communication manager, which presents a single Modbus TCP server on Ethernet port 1 (port 502) or publishes the merged point list over MQTT. This removes the need for one SIM card and one platform connection per meter and keeps the number of uplink sessions under control.
## 4 Landis+Gyr E650 Meter Interface Analysis
### 4.1 Observed nameplate data
The following data were read from the nameplates of the meters used for verification. They define the object set that the acquisition configuration must support. Values are reproduced as printed; the third-party asset number is masked.
| Parameter | Observed value | Comment |
| --- | --- | --- |
| Manufacturer / family | Landis+Gyr, type E650 | Static three-phase meter |
| Type designation | ZMD402CT44.0457; ZMD405CT44.0457 | Both variants in the same solution |
| Configuration | 3 phase 4 wire | Three voltages and three currents measured |
| Voltage | 3×57.7/100 V | Transformer-operated voltage input |
| Current | 3×1(2) A; 3×1.5(6) A | Transformer-operated current input |
| Frequency | 50 Hz | Nominal |
| Accuracy class | 0.2S / 0.5S | Billing-grade metering |
| Demand period | tm = 15 min | Matches the default demand register |
| Tariffs | T1–T4 | Four-tariff energy registers available |
| Local interface | Optical, IEC 62056-21 | Front window, DLMS/COSEM data model |
| Protocol identification | DLMS, protocol class II | Get-request/response, HDLC framing |
| Asset identification | Barcode and 18-digit asset number | Used as the register tag in the platform |
### 4.2 Optical port characteristics
The optical port is a bidirectional, half-duplex interface intended for local reading and configuration. The physical layer follows IEC 62056-21: an optical head transmits a modulated near-infrared carrier to the meter receiver and receives the meter transmitter through the same head. The default data rate is 9600 bit/s with 7 data bits, even parity and one stop bit, the character set and the echo behaviour being those defined for mode E operation. Because the port is optical, the meter remains galvanically isolated from the acquisition wiring, which is the reason this method is preferred over any attempt to bring a wired interface into the metering enclosure.
Two properties of the port matter for design. First, it is half duplex with an echo: each character sent by the master is looped back by the meter, so the terminal driver must either tolerate the echo or suppress it during transmission, otherwise the HDLC frame delimiter is corrupted. Second, the port is a shared resource: a second reader that interrogates the meter while the terminal is polling causes frame collisions. In practice one optical head per meter is installed permanently, and portable reading is performed through the terminal, not through a second head.
### 4.3 Data model and reading strategy
The meter exposes a COSEM object model. Every quantity is addressed by a six-tuple OBIS code together with a class identifier and an attribute index. The terminal opens a public client association, selects the objects listed in the point list and issues GET requests. Only attributes that are readable by the public client are used, so no password is stored in the terminal and no write access is possible by design.
Polling is split by data class rather than performed as one block read:
| Data class | Objects | Default interval | Purpose |
| --- | --- | --- | --- |
| Cumulative energy | 1.8.0, 2.8.0, 3.8.0, 4.8.0 and tariffs 1.8.1–1.8.4 | 15 min | Billing check, daily and monthly totals |
| Instantaneous values | 1.7.0, 1.9.0, 3.7.0, phase voltages and currents, 1.0.14.7.0.255 | 1 min | Load monitoring, demand control, power quality |
| Status and events | Internal status word, relay state, error register | 1 min | Alarm generation, tamper indication |
| Profile (optional) | Load profile generic, 1.0.99.1.0.255 | On demand | Historical 15-minute curves when the platform requires backfill |
| Identification | Serial number, meter type, clock | Once per session | Asset binding and time stamping of every record |
## 5 Optical Read Head
The read head is the only component that touches the meter. It is a passive optical-to-RS485 transducer: an optical transmitter and receiver pair in a housing that is positioned over the IR window, and a differential RS485 driver on the other side. It contains no processor, no firmware and no storage, so it cannot alter the metering function and cannot become a source of stale data.
| Parameter | Value / specification |
| --- | --- |
| Optical standard | IEC 62056-21, mode C/D/E compatible signalling |
| Data rate | 9600 bit/s default, 1200–19200 bit/s configurable |
| Character format | 7E1 in mode E, 8N1 in transparent mode |
| Wavelength | Near-infrared carrier, matched to the meter receiver |
| Mounting | Permanent magnet, aligned to the optical port below the display |
| Output | RS485, 2-wire, half duplex, differential, isolated from the optical stage |
| Cable | 1.5 m shielded twisted pair, fixed strain relief at the head |
| Power | Supplied by the acquisition terminal, no local supply required |
| Housing | ABS, sealed against dust; operating range −20 °C to +60 °C |
| Indication | Transmit and receive activity visible at the head |
The magnet is strong enough to hold the head in place without an external bracket but is shielded so that it does not disturb the meter. A label on the housing carries the transmission parameters and the wiring convention, so that a replacement head can be fitted without consulting the project file.
## 6 Data Acquisition Terminal
### 6.1 Functions
• DLMS client: association management, GET requests, retry and timeout handling, selective access by object list.
• Protocol conversion: COSEM objects decoded into engineering values with scaling, then written into a register image with a fixed layout.
• Modbus RTU slave: responds on RS485 at the configured address, serves function 03 and 04 for reading and 06 and 16 for the configuration registers.
• Local cache: keeps the last valid value of every register with a time stamp, so a master that reads during a communication outage still receives the last good value together with the quality flag.
• Diagnostics: counters for poll attempts, successes, failures and timeouts, plus a last-error code, all readable as Modbus registers.
• Backhaul (optional): 4G, Ethernet or both; Modbus TCP server, MQTT publisher or HTTP/JSON client.
### 6.2 Channel allocation
| Channel | Default use | Electrical characteristics |
| --- | --- | --- |
| COM1 (A1/B1) | Optical head of meter 1, DLMS client | RS485, isolated, 9600 7E1 |
| COM2 (A2/B2) | Optical head of meter 2, DLMS client | RS485, isolated, 9600 7E1 |
| COM3 (A/B/GND/TX/RX) | Modbus RTU slave to the local master | RS485 or RS232, selectable |
| COM4 (A/B/GND/TX/RX) | Meter 3 or 4, or service port | RS485 or RS232, selectable |
| Ethernet 1 / 2 | Platform uplink, Modbus TCP server | 10/100 Mbit/s |
| USB host / console | Local configuration and firmware update | Service only |
The separation between the metering channels and the master channel is deliberate: the optical polling traffic never appears on the bus that the customer’s PLC is scanning, so long DLMS transactions cannot delay Modbus responses and the master’s scan cycle stays [deterministic](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=deterministic&zhida_source=entity).
## 7 Modbus RTU Output Design
### 7.1 Physical layer and serial settings
| Item | Specification |
| --- | --- |
| Electrical interface | RS485, 2-wire, half duplex, differential, isolated to 2 kV |
| Default serial format | 9600 bit/s, 8 data bits, no parity, 1 stop bit |
| Supported rates | 9600, 19200, 38400, 57600, 115200 bit/s |
| Slave address | 1–247, factory default 1 |
| Bus length | 1200 m maximum at 9600–19200 bit/s with twisted pair |
| Nodes per bus | 32 unit loads; terminate with 120 Ω at both ends |
| Biasing | Fail-safe bias resistors fitted at the master end |
| Frame interval | Silent interval of 3.5 characters between frames |
| Isolation | Signal and power isolated; surge protection on A/B |
### 7.2 Function codes
| Code | Name | Use in this solution |
| --- | --- | --- |
| 03 | Read holding registers | Primary read of the whole map, 1–125 registers per request |
| 04 | Read input registers | Optional mirror of the measurement block, read-only |
| 06 | Write single register | Write configuration registers (address, interval, flags) |
| 16 | Write multiple registers | Write register pairs such as the word-order and time-sync command |
| 08 | Diagnostics (optional) | Echo and counter test during commissioning |
Exception responses follow the Modbus specification: 01 for an unsupported function, 02 for an address outside the published map, 03 for an out-of-range quantity, 04 for a device failure such as an unavailable meter. A read of a register whose source object has never been successfully polled returns the value 2 147 483 647 in 32-bit fields, or 65 535 in 16-bit fields, which the master must treat as invalid rather than as a measurement.
### 7.3 Register map, energy block
Addresses are given both as zero-based offsets, used by most configuration tools, and as the classic 4xxxx references, used by PLC vendors. Energy values are 32-bit unsigned integers; the high word occupies the lower address. All values are read-only.
| Offset | 4xxxx | Parameter | OBIS | Type | Scale / unit | FC |
| --- | --- | --- | --- | --- | --- | --- |
| 0–1 | 40001 | Total active energy, import | 1.8.0 | UINT32 | 0.01 kWh | 03 |
| 2–3 | 40003 | Total active energy, export | 2.8.0 | UINT32 | 0.01 kWh | 03 |
| 4–5 | 40005 | Total reactive energy, import | 3.8.0 | UINT32 | 0.01 kvarh | 03 |
| 6–7 | 40007 | Total reactive energy, export | 4.8.0 | UINT32 | 0.01 kvarh | 03 |
| 8–9 | 40009 | Active energy, tariff 1 | 1.8.1 | UINT32 | 0.01 kWh | 03 |
| 10–11 | 40011 | Active energy, tariff 2 | 1.8.2 | UINT32 | 0.01 kWh | 03 |
| 12–13 | 40013 | Active energy, tariff 3 | 1.8.3 | UINT32 | 0.01 kWh | 03 |
| 14–15 | 40015 | Active energy, tariff 4 | 1.8.4 | UINT32 | 0.01 kWh | 03 |
| 16–17 | 40017 | Active energy, latest billing period | 1.8.0 / billing | UINT32 | 0.01 kWh | 03 |
### 7.4 Register map, instantaneous and status block
| Offset | 4xxxx | Parameter | OBIS | Type | Scale / unit | FC |
| --- | --- | --- | --- | --- | --- | --- |
| 18–19 | 40019 | Total active power | 1.7.0 | INT32 | 0.01 kW | 03 |
| 20–21 | 40021 | Active power, phase L1 | 1.7.21 | INT32 | 0.01 kW | 03 |
| 22–23 | 40023 | Active power, phase L2 | 1.7.42 | INT32 | 0.01 kW | 03 |
| 24–25 | 40025 | Active power, phase L3 | 1.7.62 | INT32 | 0.01 kW | 03 |
| 26–27 | 40027 | Total apparent power | 1.9.0 | INT32 | 0.01 kVA | 03 |
| 28–29 | 40029 | Total reactive power | 3.7.0 | INT32 | 0.01 kvar | 03 |
| 30 | 40031 | Voltage, phase L1 | 1.0.32.7.0.255 | UINT16 | 0.1 V | 03 |
| 31 | 40032 | Voltage, phase L2 | 1.0.52.7.0.255 | UINT16 | 0.1 V | 03 |
| 32 | 40033 | Voltage, phase L3 | 1.0.72.7.0.255 | UINT16 | 0.1 V | 03 |
| 33 | 40034 | Current, phase L1 | 1.0.31.7.0.255 | UINT16 | 0.01 A | 03 |
| 34 | 40035 | Current, phase L2 | 1.0.51.7.0.255 | UINT16 | 0.01 A | 03 |
| 35 | 40036 | Current, phase L3 | 1.0.71.7.0.255 | UINT16 | 0.01 A | 03 |
| 36 | 40037 | Total power factor | 1.0.33.7.0.255 | INT16 | 0.001 | 03 |
| 37 | 40038 | Frequency | 1.0.14.7.0.255 | UINT16 | 0.01 Hz | 03 |
| 38 | 40039 | Meter status word | internal | UINT16 | bit field | 03 |
| 39 | 40040 | Relay / terminal status | internal | UINT16 | bit field | 03 |
| 40 | 40041 | Meter clock, year | 0.0.1.0.0.255 | UINT16 | year | 03 |
| 41 | 40042 | Meter clock, month and day | 0.0.1.0.0.255 | UINT16 | MM\*100+DD | 03 |
| 42 | 40043 | Meter clock, hour and minute | 0.0.1.0.0.255 | UINT16 | HH\*100+MM | 03 |
| 43 | 40044 | Last poll result | diagnostic | UINT16 | 0 ok, see Table 10 | 03 |
| 44 | 40045 | Successful poll counter | diagnostic | UINT16 | count | 03 |
| 45 | 40046 | Failed poll counter | diagnostic | UINT16 | count | 03 |
| 46 | 40047 | Sample sequence / heartbeat | diagnostic | UINT16 | count | 03 |
| 47–52 | 40048 | Meter serial number, ASCII | 0.0.96.1.0.255 | 6 × UINT16 | ASCII, high byte first | 03 |
### 7.5 Configuration registers
| Offset | 4xxxx | Parameter | Type | Default | Access | FC |
| --- | --- | --- | --- | --- | --- | --- |
| 60 | 40061 | Modbus slave address | UINT16 | 1 | R/W | 03 / 06 |
| 61 | 40062 | Serial rate code (0–4) | UINT16 | 0 (9600) | R/W | 03 / 06 |
| 62 | 40063 | Instantaneous poll interval, s | UINT16 | 60 | R/W | 03 / 06 |
| 63 | 40064 | Command: synchronise meter clock | UINT16 | 0 | W | 06 |
| 64 | 40065 | Command: clear diagnostic counters | UINT16 | 0 | W | 06 |
| 65 | 40066 | 32-bit word order (0 high-first) | UINT16 | 0 | R/W | 03 / 06 |
| 66 | 40067 | Data quality of the last cycle | UINT16 | 0 | R | 03 |
A write to the address register takes effect after the terminal restarts communication, which the terminal performs automatically within two seconds. To avoid a bus address clash during commissioning, the new address should be written while the master is disconnected, or by using the broadcast-free procedure described in Section 10.
### 7.6 Data format conventions
• 32-bit integers are transmitted high word first, matching the default configuration of most PLC and SCADA drivers. Register 65 switches the order for platforms that expect low word first.
• Signed values use two’s complement. Power direction follows the meter sign convention: negative means export for active power, inductive for reactive power.
• Invalid or stale values are flagged by register 66 rather than by altering the measurement itself, so a platform can distinguish a genuine zero from missing data.
• Timestamps are delivered as split date and time registers because many masters cannot interpret 64-bit counters; a strict ordering of the two reads is not required, since clock registers change no faster than once per minute.
## 8 Optional Uplink to the Monitoring Platform
Where the meter is not reachable by the customer’s local network, the terminal or the communication manager provides the uplink. Three presentations are available from the same register image, so a platform can adopt any of them without a change of the field configuration.
| Presentation | Transport | Typical use |
| --- | --- | --- |
| Modbus TCP server | Ethernet 1, port 502, up to four concurrent connections | SCADA or PLC in the same plant network |
| MQTT publisher | 4G or Ethernet, JSON payload, 60 s default period, quality of service 1 | Cloud platform, dashboards, mobile access |
| HTTP / JSON client | 4G or Ethernet, POST with the same field names | Third-party energy management portals |
The uplink buffers records during a network outage and replays them in order when the connection returns, with the original timestamps preserved. Buffer depth is at least 30 days at a 15-minute energy interval and 1-minute instantaneous values, which covers typical maintenance windows and SIM credit interruptions.
## 9 Installation and Wiring
### 9.1 Installation procedure
1. Isolate and lock out the metering panel according to the site permit. The optical method requires no access to voltage or current circuits, so the meter itself remains energised; the work is limited to the low-voltage compartment and the panel front.
2. Clean the meter front window with a dry lint-free cloth. Grease, dust or condensation attenuates the optical link and is the most common cause of intermittent reading on outdoor installations.
3. Place the optical head over the IR window and let the magnet settle. Confirm alignment by observing the transmit and receive indicators when the terminal is started; a head positioned a few millimetres off centre still communicates, but the margin for vibration is reduced.
4. Route the head cable to the terminal through the low-voltage compartment, keeping it clear of busbars and of the meter terminal block. Support the cable so that its weight does not pull on the head, and leave a service loop of about 150 mm.
5. Connect the head to COM1 (A to A1, B to B1) using the shielded twisted pair supplied. Earth the shield at the terminal end only.
6. Connect the Modbus master to COM3, observing the A/B convention of the master. Fit 120 Ω termination at both ends of the bus and confirm that bias resistors exist at one end.
7. Connect power within the marked range, DC 9–48 V or AC 12–30 V, and earth the enclosure. Verify the power and system indicators.
8. Set the Modbus slave address and serial rate, either with the configuration tool through the console port or by writing register 60 and 61 from a temporary master.
9. Insert the SIM card and antenna if a wireless uplink is used, then confirm the network registration and the platform session in the diagnostic view.
### 9.2 Precautions
• Never open the meter cover, never remove or disturb a seal, and never connect a wire to a terminal inside the metering enclosure. Any of these actions invalidates the calibration certificate and may be treated as tampering.
• Do not place the head where direct sunlight falls on the window for long periods; infrared background raises the error rate.
• Do not install a second portable reader while the terminal is polling the same meter. If portable reading is required, disconnect the head or use the terminal’s pass-through mode.
• Keep the RS485 cable inside the low-voltage compartment. If a cable must cross a high-voltage area, use double-insulated cable and maintain the clearance required by the site’s electrical safety rules.
## 10 Commissioning and Acceptance Test
### 10.1 Test procedure
Commissioning is performed with a laptop running a Modbus master utility on the bus, before the customer’s PLC is connected. The sequence below is repeated for every metering point.
1. Read registers 0–1 and compare with the active energy import value shown on the meter display. Repeat at 15-minute intervals; the increment must match the displayed increment after scaling.
2. Read registers 30–35 and compare voltages and currents with the meter display pages. Verify phase sequence by checking that the three voltage values are consistent with the supply.
3. Read registers 18–19 and compare with the total active power page. Confirm the sign for export conditions if the site has generation.
4. Read register 47–52 and confirm that the ASCII serial number matches the nameplate and the asset record.
5. Read registers 43–46 after 10 minutes of operation. The failed poll counter must remain zero and the heartbeat must advance once per poll interval.
6. Disconnect the optical head for two minutes, then read the energy registers again: the last value must still be served, with register 66 indicating stale data. Reconnect and confirm automatic recovery.
7. If an uplink is fitted, verify that the platform receives the same values within one reporting period and that a buffered record is replayed after a network interruption.
### 10.2 Acceptance criteria
| Check | Criterion | Method |
| --- | --- | --- |
| Energy consistency | Increment agrees with the meter display within ±0.5 % over a 24 h test | Comparison of totals at start and end of the period |
| Voltage | Deviation from the meter display not greater than 1 V or ±0.5 % | Direct comparison of register and display |
| Current | Deviation not greater than 1 % of reading above 10 % of rated current | Direct comparison at the prevailing load |
| Power | Deviation not greater than 1 % of reading | Comparison with the total active power page |
| Data continuity | No missing record over 24 h at the configured interval | Platform history and heartbeat registers |
| Recovery | Reading resumes within 60 s after the head is reconnected | Disconnect and reconnect test |
| Diagnostics | Failed poll counter zero, last poll result 0 | Register read |
### 10.3 Troubleshooting
| Symptom | Most probable cause | Corrective action |
| --- | --- | --- |
| No response to any DLMS request | Head not aligned, cable open, terminal channel disabled | Re-position the head, check continuity, confirm the channel is set to DLMS client |
| Intermittent frames, high failure counter | Optical attenuation, ambient light, vibration | Clean the window, shade the head, rigidly support the cable |
| Frames corrupted at high rate | Echo not suppressed, rate mismatch | Enable echo suppression, confirm 9600 7E1 and mode E |
| Energy registers return invalid value | Object not readable by public client | Check the association and the OBIS object list with the meter manual |
| Modbus master times out | Address or rate mismatch, missing termination | Verify address, rate and 120 Ω termination; measure A/B differential level |
| Values frozen but polls succeed | Cache serving stale data, meter clock stopped | Read register 66 and the meter clock registers; reset the meter clock only with utility approval |
| Uplink offline | SIM credit, APN, antenna placement | Check registration status, APN profile and signal level |
## 11 Reliability, Safety and Compliance
Electrical safety is inherent in the method. The acquisition side is separated from the metering circuits by the optical link, which provides galvanic isolation far beyond the 2 kV isolation of the RS485 stage. No conductor is introduced into the metering enclosure, and no seal is touched, so the calibration certificate and the utility’s acceptance of the installation remain valid.
Electromagnetic compatibility follows the usual industrial practice: the terminal and the communication manager are type-tested against the immunity requirements of IEC 61000-4-2 to -4-6, the RS485 ports carry surge protection, and shielded cable is used on all runs longer than a few metres. The optical head is passive and therefore contributes no emission.
Data integrity is addressed at three levels: HDLC frame checking and COSEM error codes on the DLMS side; CRC-16 on every Modbus frame; and a quality flag plus a poll counter pair on the register side, so that a platform can always distinguish a measurement from a placeholder. The system performs read-only access to the meter; no write service is issued to metering objects, which also satisfies the common utility requirement that third-party equipment shall not modify billing data.
## 12 Deliverables and Schedule
| No. | Deliverable | Format | Stage |
| --- | --- | --- | --- |
| D1 | System design document and register map | DOCX and PDF | Contract award |
| D2 | Configuration file and point list per site | Editable file | Before installation |
| D3 | Installed hardware with site labels | Physical | Installation |
| D4 | Commissioning record and acceptance report | DOCX, signed | After test |
| D5 | As-built drawing and wiring schedule | PDF | Handover |
| D6 | Operation and maintenance manual | DOCX and PDF | Handover |
| Week | Activity | Output |
| --- | --- | --- |
| 1 | Kick-off, meter survey, point list confirmation | Approved point list |
| 2 | Configuration of terminals against a laboratory meter | Verified configuration |
| 3 | Site installation and wiring | Installed hardware |
| 4 | Commissioning and acceptance test | Signed acceptance report |
| 5 | Documentation, training and handover | D5 and D6 |
## 13 Service and Support
The hardware carries a 24-month warranty. Remote support covers configuration review, register-map changes and diagnosis of communication faults through the diagnostic registers; on-site response is provided within the agreed service window for sites covered by a maintenance agreement. Spare optical heads and pre-configured terminals are kept available so that a failed unit can be replaced without re-engineering the point list, because the configuration is stored in a file and restored through the console port.
## 14 Company Profile
Shanghai Shucai IoT Technology Co., Ltd. develops and manufactures industrial data acquisition equipment for energy and utility applications. The product range includes wireless sensor data acquisition terminals, industrial communication managers, 4G data terminals and protocol gateways, together with the configuration tools and platform interfaces required to integrate them. Supported protocols include Modbus RTU and Modbus TCP, DLMS/COSEM over IEC 62056-21 and IEC 62056-46, IEC 60870-5-104, DL/T 645 and MQTT, which allows the same hardware family to serve metering, [photovoltaic](https://zhida.zhihu.com/search?content_id=289149305&content_type=Article&match_order=1&q=photovoltaic&zhida_source=entity), water and gas, and general plant monitoring projects.
Reference deployments include photovoltaic inverter monitoring with 4G backhaul, electricity-meter data acquisition in utility and industrial substations, and remote monitoring of pumps, flow meters and gas detection controllers in China, Southeast Asia, Africa and the Middle East. The engineering team provides protocol analysis, point-list definition and commissioning support for each project, and maintains the register maps as controlled documents so that a customer’s SCADA configuration stays valid across replacements and site expansions.
---
## Appendix A OBIS Object Reference Used in the Register Map
| OBIS code | Quantity | Unit | Class |
| --- | --- | --- | --- |
| 1.8.0 | Total active energy, import | kWh | Register |
| 2.8.0 | Total active energy, export | kWh | Register |
| 3.8.0 | Total reactive energy, import | kvarh | Register |
| 4.8.0 | Total reactive energy, export | kvarh | Register |
| 1.8.1 – 1.8.4 | Active energy, tariffs 1–4 | kWh | Register |
| 1.7.0 | Total active power | kW | Extended register |
| 1.7.21 / 42 / 62 | Active power per phase | kW | Extended register |
| 1.9.0 | Total apparent power | kVA | Extended register |
| 3.7.0 | Total reactive power | kvar | Extended register |
| 1.0.32.7.0.255 / 52 / 72 | Phase voltage L1 / L2 / L3 | V | Register |
| 1.0.31.7.0.255 / 51 / 71 | Phase current L1 / L2 / L3 | A | Register |
| 1.0.33.7.0.255 | Total power factor | – | Register |
| 1.0.14.7.0.255 | Frequency | Hz | Register |
| 0.0.1.0.0.255 | Meter clock | date and time | Clock |
| 0.0.96.1.0.0.255 | Meter serial number | ASCII | Data |
| 1.0.99.1.0.255 | Load profile, 15-minute curves | varies | Profile generic |
Object availability depends on the meter variant and on the utility’s configuration profile. Objects that are not present in a given meter are reported by the terminal as unavailable and are flagged by register 66 rather than silently returning zero.
---
## Appendix B Commissioning Record Template
The record below is completed for every metering point and attached to the acceptance report.
| Field | Entry |
| --- | --- |
| Site and panel reference |  |
| Meter manufacturer and type | Landis+Gyr E650 |
| Meter serial number |  |
| Asset number |  |
| Optical head serial number |  |
| Terminal serial number |  |
| Terminal channel used | COM1 / COM2 / COM3 / COM4 |
| Modbus address and serial format |  |
| Active energy display at start / end |  |
| Register 0–1 at start / end |  |
| Voltage L1 / L2 / L3, display and register |  |
| Current L1 / L2 / L3, display and register |  |
| Failed poll counter after test |  |
| Uplink verified (yes / no) |  |
| Installer and date |  |
| Customer witness and date |  |