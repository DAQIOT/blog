<https://zhuanlan.zhihu.com/p/2097004755885225870>
**OMRON**  **[CJ1W-EIP21](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=CJ1W-EIP21&zhida_source=entity)** [www.daq-iot.com](https://link.zhihu.com/?target=http%3A//www.daq-iot.com) Shanghai Data Acquisition IoT Technology Co., Ltd
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2d/2d5d2c4248aa67d7.jpg)
CJ-series [EtherNet/IP](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=EtherNet%2FIP&zhida_source=entity) Unit
| Model number | CJ1W-EIP21 |
| --- | --- |
| Product | CJ-series EtherNet/IP Unit (100Base-TX) |
1. **Overview**  
   The CJ1W-EIP21 is an OMRON CJ-series CPU Bus Unit that connects a programmable controller to an EtherNet/IP network. EtherNet/IP is an industrial, multivendor Ethernet protocol managed by [ODVA](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=ODVA&zhida_source=entity) (Open DeviceNet Vendors Association) on the common industrial application layer [CIP](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=CIP&zhida_source=entity) (Common Industrial Protocol). It is used with a wide range of industrial devices from multiple manufacturers.  
   The Unit provides two CIP communication services: cyclic tag data links that continuously share data between network nodes, and [explicit](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=explicit&zhida_source=entity) messaging that sends and receives data on demand. It also supports the [FINS/UDP](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=FINS%2FUDP&zhida_source=entity) and [FINS/TCP](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=FINS%2FTCP&zhida_source=entity) communications services equivalent to a standard Ethernet Unit, so host applications can communicate with the CPU over the same LAN.
2. **Key Features**  
   Large-capacity tag data links are enabled simply by setting connections; no ladder programming is required.  
   Exchange data with up to 256 nodes over up to 256 connections; up to 256 connections can be set per Unit.  
   Up to 722 words of data per connection, for a total of up to 184,832 words of link data per node; network-wide link capacity is unlimited.  
   Data concurrency (synchronicity) is maintained within each connection.  
   Tag data link parameters can be changed for individual Units even while tag data links are running on the network.  
   Errors are diagnosed with the Network Configurator, and system status can be monitored through a full set of status flags.  
   Built-in IGMP client filters unnecessary multicast packets when used with an [IGMP-snooping](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=IGMP-snooping&zhida_source=entity) switching hub.  
   Supports CIP routing, Class 3 connected explicit messaging, and UCMM (unconnected) messaging.  
   Conforms to the EtherNet/IP conformance test CT11.
3. **System Compatibility and Mounting**
| Item | Specification |
| --- | --- |
| Applicable PLCs | [NJ-series](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=NJ-series&zhida_source=entity); CJ series (CJ1, CJ2); CP1H; and NSJ series PLCs. |
| Unit classification | CJ-series CPU Bus Unit. |
| Mounting location | CPU Rack or Expansion Rack; any free slot. |
| Max Units per system | NJ-series: 4 max. (including Expansion Racks).CJ series and NSJ series: 8 max. (including Expansion Racks).CP1H: 2 max.Note: up to 7 EtherNet/IP Units on a [CJ2H-CPU6[](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=CJ2H-CPU6%5B&zhida_source=entity)]-EIP; up to 2 on a CJ2M CPU Unit. |
| Unit version note | Unit version 2.1 or later is required to connect the CJ1W-EIP21 to an NJ-series CPU Unit (use NJ CPU version 1.01 or later and Sysmac Studio version 1.02 or later). |
Table 3-1. System compatibility and mounting
1. **Unit Specifications**
| Item | Specification |
| --- | --- |
| Model number | CJ1W-EIP21 /ETN21 |
| Type | 100Base-TX. (Use 100Base-TX when tag data links are used; 10Base-T may be used otherwise but is not recommended.) |
| Allocated CIO Area words (CPU Bus Unit words) | 25 words per Unit (one unit number's words). These contain control bits and flags, target-node PLC operating and error information, Unit status, communications status, registered/normal target-node information, and FINS/TCP connection status. |
| Allocated DM Area words (CPU Bus Unit words) | 100 words per Unit (one unit number's words); contain the IP address display/setting area. |
| User-set area | Any usable data area words; target-node operating/error information and registered/normal node information. |
| CPU Bus Unit System Setup | Not used. |
| Non-[volatile](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=volatile&zhida_source=entity) memory | Unit Setup (IP address, DNS server settings, host name, [baud rate](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=baud+rate&zhida_source=entity), FINS/UDP and FINS/TCP settings) and tag data link settings (device parameters) are stored in the Unit's own non-volatile memory; the CPU Bus Unit Setup Area in the CPU is not used. |
| Media access method | CSMA/CD |
| Modulation method | Baseband |
| [Transmission](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=Transmission&zhida_source=entity) path | Star form |
| Baud rate | 100 Mbit/s (100Base-TX) |
| Transmission media | Shielded twisted-pair (STP) cable, 100 ohm Category 5 / 5e or better |
| Transmission distance | 100 m (distance between hub and node) |
| Cascade connections | No limitation when a switching hub is used. |
| Current consumption | 410 mA max. at 5 V DC |
| Weight | 94 g max. |
| [Dimensions](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=Dimensions&zhida_source=entity) | 31 x 90 x 65 mm (W x H x D) |
| General specifications | Other specifications conform to the general specifications of the CJ-series. |
Table 4-1. Unit specifications
1. **Communications Specifications**  
   **5.1 CIP Tag Data Links (Cyclic Communications)**
| Item | Specification |
| --- | --- |
| Number of connections | 256 |
| Packet interval (refresh cycle) | 0.5 to 10,000 ms in 0.5-ms units; set independently per connection. Data is refreshed at the preset interval and does not depend on the number of nodes. |
| Allowed communications bandwidth per Unit | 6,000 to 12,000 packets/s (pps). 6,000 pps max. for unit version 2.1 or earlier; 12,000 pps for version 3.0 or later. |
| Number of tag sets | 256 (1 connection = 1 tag set) |
| Tag types | CIO Area, DM Area, EM Area, Holding Area, Work Area, and network symbols. |
| Tags per connection (= 1 tag set) | 8 (7 when the tag set contains the controller/PLC status). |
| Maximum link data size per node (all tags) | 184,832 words |
| Maximum data size per connection | 504 bytes (252 words) or 1,444 bytes (722 words). The 505-1,444-byte option requires Large Forward Open support; confirm third-party devices also support it. Data synchronicity is maintained within each connection. |
| Maximum size of 1 tag set | 722 words (controller status uses 1 word when the tag set includes PLC status). |
| Tags refreshed per CPU cycle (NJ / CJ2) | Output/Transmission (CPU to EtherNet/IP): 256; Input/Reception (EtherNet/IP to CPU): 256. |
| Tags refreshed per CPU cycle (CJ1) | Output/Transmission: 19; Input/Reception: 20 (19 each under user-defined status layout). |
| Data refreshed per CPU cycle (NJ / CJ2, default layout) | Output/Transmission: 6,432 words; Input/Reception: 6,432 words. |
| Data refreshed per CPU cycle (CJ1, default layout) | Output/Transmission: 7,469 words; Input/Reception: 7,469 words. |
| Changing tag data link parameters during operation | Supported (the Unit restarts when parameters are changed; affected communications time out temporarily and auto-recover). |
| Multicast packet filter | Supported (IGMP client; pair with an IGMP-snooping switching hub). |
Table 5-1. CIP tag data link specifications  
**5.2 Explicit Messaging and CIP Routing**
| Item | Specification |
| --- | --- |
| Class 3 (connected) | 128 connections |
| UCMM (unconnected) | Up to 32 clients and up to 32 servers can communicate at one time. |
| CIP routing | Supported (CJ1W-EIP21, CS1W-EIP21/EIP21S, NJ-501/NJ-301, CJ2H-CPU[]-EIP, CJ2M-CPU3[]). |
Table 5-2. Explicit messaging  
**5.3 FINS, SNMP and Ethernet Interface**
| Service | Specification |
| --- | --- |
| FINS/UDP | Supported on CJ1/CJ2; not supported on NJ. |
| FINS/TCP | Up to 16 connections max. on CJ1/CJ2; not supported on NJ. |
| SNMP agent | SNMPv1, SNMPv2c, SNMP trap |
| MIB | MIB-II |
| Ethernet interface | 10BASE-T or 100BASE-TX; Auto Negotiation or fixed setting. |
| EtherNet/IP conformance | CT11 |
Table 5-3. FINS, SNMP and interface  
**5.4 Service Port Numbers**
| Service | Protocol | Port number | Remarks |
| --- | --- | --- | --- |
| Tag data links | UDP | 2222 | Fixed |
| Class 3 / UCMM | TCP/UDP | 44818 | Fixed |
| DNS | UDP | 53 | Fixed |
| [BOOTP](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=BOOTP&zhida_source=entity) client | UDP | 68 | NJ only |
| FINS/UDP service | UDP | 9600 | CJ1/CJ2; changeable in Unit Setup (CX-Programmer) |
| FINS/TCP service | TCP | 9600 | CJ1/CJ2; changeable in Unit Setup |
| FTP | TCP | 20, 21 | Fixed |
| SNTP | UDP | 123 | Fixed |
| SNMP | UDP | 161 | Fixed |
| SNMP trap | UDP | 162 | Fixed |
Table 5-4. TCP/UDP port numbers used by the Unit
1. **Front Panel, Indicators and Connectors**
### 6.1 LED Indicators
| LED | Meaning |
| --- | --- |
| MS | Module status (Unit operating/error status) |
| NS | Network status (EtherNet/IP node status) |
| COMM | Communications status |
| 100M | Lights at 100 Mbit/s (100Base-TX) |
| 10M | Lights at 10 Mbit/s (10Base-T) |
Table 6-1. Front-panel LED indicators
### 6.2 Setting Switches
UNIT No. rotary switch: sets the Unit number on the CPU with one [hexadecimal](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=hexadecimal&zhida_source=entity) digit.
NODE No. rotary switches (x16, x1): set the EtherNet/IP node address with two hexadecimal digits; this host ID is also used in the default IP address 192.168.250.□.
Default address printed on the Unit: IP address 192.168.250.1, subnet mask 255.255.255.0.
### 6.3 Ethernet Connector (RJ45)
The network connects through a shielded twisted-pair cable to an RJ45 8-pin modular connector conforming to [IEEE 802.3](https://zhida.zhihu.com/search?content_id=286045713&content_type=Article&match_order=1&q=IEEE+802.3&zhida_source=entity) / ISO 8877.
| Connector pin | Signal name | Abbreviation | Direction |
| --- | --- | --- | --- |
| 1 | Transmission data + | TD+ | Output |
| 2 | Transmission data - | TD- | Output |
| 3 | Reception data + | RD+ | Input |
| 4 | Not used | - | - |
| 5 | Not used | - | - |
| 6 | Reception data - | RD- | Input |
| 7 | Not used | - | - |
| 8 | Not used | - | - |
| Hood | Frame ground | FG | - |
Table 6-2. RJ45 connector pin assignment