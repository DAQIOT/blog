<https://zhuanlan.zhihu.com/p/2118671079132743186>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ec535105e1a217f6.jpg)
**[DO](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=DO&zhida_source=entity)CUMENT INFORMATION**
This manual describes the hardware interfaces and the Ubuntu-based software development environment of the DAQ-GP-[IOT](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=IOT&zhida_source=entity)Gateway industrial edge gateway. It is written for system integrators, automation engineers, embedded developers and OEM design teams who integrate the gateway into data-acquisition, edge-computing or device-control projects.
| Item | Description |
| --- | --- |
| Product model | DAQ-GP-IOTGateway |
| Product type | [DI](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=DI&zhida_source=entity)N-rail industrial edge gateway / edge controller with onboard I/O |
| Document title | Hardware Interface & Software Development Manual |
| Document version | V1.0 (EN) |
| Release date | December 2026 |
| Operating system | [Ubuntu 20.04 LTS](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=Ubuntu+20.04+LTS&zhida_source=entity) (64-bit ARM), pre-installed |
| Onboard I/O | 2 x RS485 (one shared with RS232), 1 x [CAN FD](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=CAN+FD&zhida_source=entity), 6 x DI, 4 x DO, 2 x AI, 1 x PWM, 1 x [OneWire](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=OneWire&zhida_source=entity) |
| Optional functions | 4G LTE cellular data, [GPS positioning](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=GPS+positioning&zhida_source=entity) |
| Publisher | Shanghai DAQ-IOT IoT Technology Co., Ltd. |
**A Revision History**
| Version | Date | Description | Author |
| --- | --- | --- | --- |
| V1.0 | 2026-12-22 | First English release, based on the V1.0 Chinese manual | DAQ-IOT Documentation Team |
**B Scope and Conventions**
Commands shown in grey boxes are executed in a Linux shell on the gateway, either through an SSH session over the LAN port or through the debug serial console. Command prompts are omitted; the default user is ubuntu (member of the sudo) group. Node paths such as /run/rk\_dio/do1 are file-system control nodes provided by the DAQ-IOT I/O service; they are read and written with ordinary shell or language-level file APIs.
| Tip All I/O functions can be driven with plain file read/write operations. No proprietary SDK, no kernel module compilation and no vendor runtime are required, so the gateway stays programmable with Python, C/C++, Go, Node.js, Rust or any scripting language available for Ubuntu. |
| --- |
**C Safety and Handling**
**• Power** — use a regulated DC supply of the rating stated on the product label and connect it to the DCIN terminal block with the correct polarity. Do not hot-plug the terminal block.
**• Wiring** — de-energise the cabinet before connecting RS485, CAN, DI, DO or AI wiring. Observe the common-ground (COM/GND) terminals to avoid potential differences between devices.
**• Environment** — install the unit vertically on a standard 35 mm DIN rail with sufficient clearance for heat dissipation; avoid condensing humidity and corrosive atmospheres.
**• ESD** — the board is sensitive to electrostatic discharge. Touch the housing ground before handling, and keep the SIM/TF slots closed when not in use.
**• Antenna** — never connect or disconnect the 4G/GPS antenna while the unit is powered if the modem is active; use only the supplied or approved antennas.
**D Copyright and Disclaimer**
Copyright © 2026 Shanghai DAQ-IoT IoT Technology Co., Ltd All rights reserved. No part of this document may be reproduced, stored in a retrieval system, or transmitted in any form or by any means without prior written permission of Shanghai DAQ-IoT IoT Technology Co., Ltd.
DAQ-IOT and DAQ-GP-IOTGateway are [trademarks](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=trademarks&zhida_source=entity) of Shanghai DAQ-IOT IoT Technology Co., Ltd. Ubuntu is a registered trademark of Canonical Ltd. Other product names used in this document are for identification purposes only and may be trademarks of their respective owners. Specifications are subject to change without notice; the parameters in the product datasheet prevail.
**1 PRODUCT OVERVIEW**
**1.1 What DAQ-GP-IOTGateway Is**
DAQ-GP-IOTGateway is a DIN-rail industrial edge gateway that combines a fieldbus gateway, a serial device server, an industrial I/O module and a Linux edge computer in one compact metal housing. The unit ships with Ubuntu 20.04 LTS already installed and boots straight into a fully usable Linux environment, so a project can start writing application code on day one instead of spending weeks on board bring-up, kernel configuration and driver development.
Every field interface a typical data-[acquisition](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=2&q=acquisition&zhida_source=entity) cabinet needs is already on board: two RS485 channels (one of them switchable to RS232), one CAN FD channel that also accepts classic CAN 2.0 devices, six digital inputs with hardware counting, four digital outputs, two analog inputs that measure either 0–10 V or 4–20 mA, one PWM output and one OneWire channel for DH11 temperature/humidity sensors. Optional 4G LTE and GPS extend the same unit to unattended remote sites.
The gateway is controlled through a simple node-file interface. Reading or writing a file such as /run/rk\_dio/di3 or /run/rk\_dio/do2 is all that is needed to acquire an input or drive an output, which keeps the software stack thin, portable and easy to hand over to a customer's own development team.
**1.2 Key Features and Customer Benefits**
| Feature | Benefit for your project |
| --- | --- |
| Ubuntu 20.04 LTS pre-installed | No OS porting, no BSP work; SSH in and develop immediately with Python, C/C++, Go or Node.js. |
| All-in-one I/O architecture | Gateway + serial server + CAN bridge + I/O module + edge computer in one 35 mm DIN-rail unit; fewer components, fewer terminals, fewer failure points. |
| 2 x RS485, 1 x RS232 (shared) | Direct connection of meters, inverters, PLCs, sensors and legacy serial equipment; switchable 120 Ω termination per channel. |
| CAN FD with CAN 2.0 compatibility | One bus for vehicle, battery, charger and motion devices, with classic CAN devices supported on the same port. |
| 6 x DI with hardware counting | Dry-contact and level monitoring plus pulse counting (rising, falling or both edges); DI5/DI6 use interrupts for high-speed counting of encoders and flow meters. |
| 4 x DO relay outputs | Local interlocking, alarm lamps, valves and contactors can be switched by the gateway itself, without a separate PLC. |
| 2 x AI, voltage or current selectable | 0–10 V and 4–20 mA sensors on the same channel, selected by DIP switch — no extra signal conditioner. |
| PWM and OneWire on board | Direct dimming/speed control and a DH11 temperature/humidity channel for cabinet and ambient monitoring. |
| Multi-link networking with priority | 4G, WiFi and wired Ethernet coexist; route metrics order the links (4G > WiFi > Ethernet) so the gateway automatically falls back to the available link. |
| Node-file control model | No SDK, no driver compilation; any language, any container, any script can own the I/O — lowest integration risk and easiest maintenance. |
| Compact industrial metal housing | DIN-rail mounting, front-accessible SIM/TF slots and antenna connectors, suited to cabinet and field enclosure installation. |
**1.3 Engineering Advantages in Practice**
**01 Fewer modules, fewer failure points.** A conventional cabinet needs a PLC or controller, a serial server, a CAN bridge, an I/O module and a 4G router, each with its own power, wiring and firmware. DAQ-GP-IOTGateway integrates all of them: one power feed, one enclosure opening, one device to maintain.
**02 Development starts on delivery.** Ubuntu 20.04 LTS is already burned in and configured, including the default network, the 4G dial-up service and the I/O node service. Application code can be written, tested and updated in the field through SSH, which shortens the typical integration cycle from weeks to days.
**03 Language-agnostic programming.** Because I/O is exposed as plain files, the same gateway can run a Python collector, a C++ real-time loop, a Node-RED flow or a containerised service. There is no vendor lock-in and no need to keep a proprietary runtime on the device.
**04 Deterministic multi-link connectivity.** Route metrics give 4G the highest and wired Ethernet the lowest priority by default; when a link disappears the next link takes over according to the configured metric, which keeps remote sites reachable without manual [reconfiguration](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=reconfiguration&zhida_source=entity).
**05 Fieldbus reach without extra converters.** Two RS485 channels, the shared RS232 channel and the CAN FD port cover meters, inverters, battery management systems, chargers, PLCs and vehicle devices on the same gateway.
**06 Counting and analog acquisition built in.** Edge counting and interrupt-driven high-speed counting on DI5/DI6, plus DIP-selectable voltage or current analog inputs, remove the need for external counter and signal-conditioning modules.
**1.4 Typical Applications**
**•** Industrial data acquisition and device retrofit for legacy machines
**•** Smart water, wastewater and pump-station monitoring
**•** Energy storage, PV and charging-pile sites with CAN and RS485 devices
**•** Environmental and agricultural IoT (temperature, humidity, level, flow)
**•** Remote unattended sites using 4G and GPS positioning
**•** Non-standard machine control and local interlocking with DI/DO
**•** Edge pre-processing, protocol conversion and cloud upload
**•** Laboratory, test-bench and OEM equipment integration
**1.5 Architecture Comparison**
| Function in a typical cabinet | Conventional approach | With DAQ-GP-IOTGateway |
| --- | --- | --- |
| Edge computing / application host | Industrial PC or ARM controller | Integrated (Ubuntu 20.04 LTS) |
| Serial device access | Serial server or converter | 2 x RS485 + 1 x RS232 on board |
| CAN device access | CAN-to-Ethernet gateway | CAN FD port on board |
| Digital inputs | I/O module or PLC | 6 x DI with counting on board |
| Digital outputs | I/O module or PLC | 4 x DO on board |
| Analog inputs | Analog module + conditioner | 2 x AI, V/mA selectable on board |
| Temperature / humidity | Separate sensor node | OneWire (DH11) on board |
| Remote connectivity | 4G router | Optional 4G + GPS inside the same unit |
| Mounting and wiring | Multiple DIN-rail devices | One DIN-rail device, one power feed |
**2 HARDWARE INTERFACES**
**2.1 Interface Summary**
| Interface | Qty | Connector | Description |
| --- | --- | --- | --- |
| LAN | 1 | RJ45 | 10/100 Ethernet, default static IP 192.168.1.100 |
| 4G / WiFi antenna | 1 | SMA | Antenna port for the optional cellular modem / WiFi |
| GPS antenna | 1 | SMA | Antenna port for the optional GPS receiver |
| SIM | 1 | Card slot | Nano/micro SIM slot for the optional 4G modem |
| TF | 1 | Card slot | microSD slot for storage expansion |
| DCIN | 1 | 3-pin terminal | DC [power input](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=power+input&zhida_source=entity) |
| RS485-1 | 1 | A/B terminal | RS485 channel 1, /dev/ttyS1, 120 Ω DIP |
| RS485-2 / RS232 | 1 | A/B + G/T/R terminal | RS485 channel 2 shared with RS232, /dev/ttyS3 |
| CAN FD | 1 | H/L terminal | CAN FD, CAN 2.0 compatible, can0 |
| DI1–DI6 | 6 | [Terminal](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=1&q=Terminal&zhida_source=entity) block | Digital inputs, COM3 common, counting support |
| DO1–DO4 | 4 | Terminal block | Digital (relay) outputs, COM1/COM2 common |
| AI1–AI2 | 2 | Terminal block | Analog inputs, 0–10 V or 4–20 mA by DIP |
| OneWire / PWM | 2 | Terminal block | DH11 sensor bus and PWM output |
| Key, LEDs | 1 / 3 | Front panel | User key; PWR, LED1, LED3 indicators |
**2.2 Terminal Assignments**
| Terminal | Marking | Signal / function |
| --- | --- | --- |
| DCIN | DC+, DC- | DC power input, observe polarity |
| RS485-1 | A, B | Differential pair of channel 1 (/dev/ttyS1) |
| RS485-2 | A, B | Differential pair of channel 2 (/dev/ttyS3) |
| RS232 (shared) | G, T, R | Reference ground, transmit and receive; shares channel 2 |
| CAN | H, L | CAN FD high / low, 120 Ω termination selectable |
| DI1–DI6 | DI1…DI6, COM3 | Digital inputs referred to COM3; dry contact or level input |
| DO1–DO4 | DO1…DO4, COM1, COM2 | Outputs with common terminals COM1 / COM2 |
| AI1–AI2 | AI1, AI2, AG | Analog inputs referred to AG; V or mA by DIP switch |
| OneWire | V, G, D | Supply, ground and data for DH11 sensors |
| PWM | PWM | Pulse-width modulated output, frequency up to 10 kHz |
**2.3 Interface Layout**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/27/27a51952a33e0a44.jpg)
*Figure 1 — Rear view: LAN, GPS antenna, TF card, SIM card and DCIN power input*
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/25/255bd59962237947.jpg)
*Figure 2 — I/O view: 4G/WiFi antenna, DI1–DI6, DO1–DO4, AI1–AI2 and 4G/COM indicators*
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/22/220901bcb0f277e1.jpg)
*Figure 3 — Bottom view: OneWire/PWM [terminal](https://zhida.zhihu.com/search?content_id=289977586&content_type=Article&match_order=10&q=terminal&zhida_source=entity), RS485/RS232/CAN terminal, termination DIP switches and user key*
**2.4 DIP Switches and Indicators**
Two 120 Ω termination DIP switches are provided, one per RS485 channel; enable termination only at the physical ends of the bus. The AI channels share a mode DIP switch: with the switch in the OFF position the channel measures voltage, in the ON position it measures current (4–20 mA).
| Item | Description |
| --- | --- |
| PWR LED (LED2) | Power indicator, on continuously while the unit is powered |
| LED1 (green, gpio193) | User-programmable status LED, driven through sysfs GPIO |
| LED3 (red, gpio228) | User-programmable alarm/status LED, driven through sysfs GPIO |
| 1 / 2 / 4G indicators | Channel and network activity indicators on the I/O side |
| Termination DIP 1 / 2 | 120 Ω termination for RS485-1 and RS485-2 respectively |
| AI mode DIP | OFF = voltage input, ON = current input (per channel group) |
| User key | Momentary key reported as /dev/input/event1 |
**2.5 Installation**
**01 Mount** attach the unit to a 35 mm DIN rail with the supplied clip, leaving at least 20 mm above and below for airflow; keep signal wiring separated from mains cabling.
**02 Antenna** connect the 4G/WiFi and GPS antennas before applying power; tighten the SMA connectors firmly but do not over-torque.
**03 Cards** insert the SIM and TF cards into the front slots until they latch; both slots are accessible without opening the housing.
**04 Power** wire DC+ and DC- to the DCIN terminal block, then energise the cabinet. The PWR LED lights immediately and the system boots to Ubuntu.
**05 Network** connect the LAN port to the engineering network; the gateway comes up at the static address 192.168.1.100 and is ready for SSH access.
**3 GETTING STARTED**
**3.1 Default Settings**
| Item | Default value | How to change |
| --- | --- | --- |
| Ubuntu account | ubuntu | passwd (change the password after first login) |
| Password | ubuntu | passwd / adduser for additional accounts |
| LAN address | 192.168.1.100 (static) | /etc/netplan/00-installer-config.yaml |
| LAN interface | eth0 | ifconfig -a to list actual interface names |
| 4G interface | eth1 (after dial-up) | automatic on boot, quectel-go service |
| GPS output | /dev/ttyUSB3 (NMEA) | available after the 4G module is started |
| I/O nodes | /run/rk\_dio/\* | created by the DAQ-IOT I/O service at boot |
| GPIO sysfs root | /sys/class/gpio | standard Linux sysfs interface |
**3.2 First Login**
Connect the LAN port to a PC in the same subnet, then open a terminal on the PC:
| ssh ubuntu@192.168.1.100# password: ubuntu |
| --- |
A debug serial console is also available for recovery: use a USB-to-serial adapter at 115200 8N1 and open the port with minicom.
| sudo minicom -D /dev/ttyUSB0 -b 115200 |
| --- |
| Security advice Change the default password immediately and, for field installations, disable password login in favour of SSH keys. The gateway is a Linux computer with root access — treat remote access rights accordingly. |
| --- |
**3.3 Network Configuration**
Networking is managed by netplan through /etc/netplan/00-installer-config.yaml. The file defines up to four network objects: eth0 (wired LAN), eth1 (4G), wlan0 (WiFi) and their routes. The metric value of each route sets the link priority — the smaller the number, the higher the priority. The factory configuration therefore prefers 4G (10) over WiFi (50) over wired Ethernet (100).
| network: version: 2 renderer: networkd ethernets: eth0: addresses: - 192.168.1.100/24 routes: - to: 0.0.0.0/0 via: 192.168.1.1 metric: 100 eth1: dhcp4: yes dhcp4-overrides: route-metric: 10 |
| --- |
A dynamic address on the wired port, a wireless client link and a different priority order are configured as follows (remove the leading # characters of the WiFi block and enter your own AP name and password):
| ethernets: eth0: dhcp4: yes dhcp4-overrides: route-metric: 100 wlan0: dhcp4: yes dhcp4-overrides: route-metric: 50 access-points: "your\_ap\_name": password: "your\_password" |
| --- |
Apply the configuration and verify the result:
| sudo netplan applyip routeifconfig -a |
| --- |
| Interface names Always confirm the real interface names with ifconfig -a before editing netplan; the names eth0, eth1 and wlan0 above are the factory defaults of this product. |
| --- |
**4 SOFTWARE DEVELOPMENT**
Two control planes are exposed to the application: the standard Linux sysfs GPIO interface for LEDs, and the DAQ-IOT node files under /run/rk\_dio for the industrial I/O. Both are operated with ordinary file access, so no library is needed.
| Control plane | Base path | Used for |
| --- | --- | --- |
| sysfs GPIO | /sys/class/gpio | LED1 (gpio193), LED3 (gpio228) |
| DAQ-IOT node files | /run/rk\_dio | DO, DI, counting, PWM, AI, OneWire |
| Linux device nodes | /dev/ttyS1, /dev/ttyS3, can0 | RS485 / RS232, CAN FD |
| Input event | /dev/input/event1 | User key |
**4.1 LED Control**
The two user LEDs are GPIO-driven and are operated exactly like any sysfs GPIO: export the pin first, then set the direction and the value.
| No. | LED | GPIO name | GPIO number |
| --- | --- | --- | --- |
| 1 | LED1 (green) | PG1 | gpio193 |
| 2 | LED2 (green) | — | Power indicator, always on |
| 3 | LED3 (red) | PH4 | gpio228 |
| echo 193 > /sys/class/gpio/export # request gpio193ls /sys/class/gpio/ # a gpio193 folder appearsecho out > /sys/class/gpio/gpio193/directionecho 1 > /sys/class/gpio/gpio193/value # LED onecho 0 > /sys/class/gpio/gpio193/value # LED offecho 193 > /sys/class/gpio/unexport # release when finished |
| --- |
**4.2 User Key**
The front-panel key is reported through the Linux input subsystem as /dev/input/event1. Read the event structure with a small program, or with evtest during commissioning:
| sudo evtest /dev/input/event1 |
| --- |
**4.3 RS485 and RS232**
Two serial channels are available. Channel 1 is RS485 only; channel 2 is shared between RS485 and RS232, so the two modes cannot be used at the same time. Each RS485 channel has its own 120 Ω termination DIP switch.
| Channel | Mode | Device node | Termination |
| --- | --- | --- | --- |
| RS485-1 | RS485 | /dev/ttyS1 | DIP 1 |
| RS485-2 | RS485 | /dev/ttyS3 | DIP 2 |
| RS232 | RS232 (shared with RS485-2) | /dev/ttyS3 | — |
| sudo minicom -D /dev/ttyS1 -b 9600 # interactive commissioningstty -F /dev/ttyS1 9600 cs8 -cstopb -parenbcat /dev/ttyS1 # read incoming framesecho -e 'frame' > /dev/ttyS1 # send a frame |
| --- |
| Bus discipline Enable 120 Ω termination only on the two physical ends of an RS485 bus. Do not connect the RS232 transmit line while channel 2 is used in RS485 mode. |
| --- |
**4.4 CAN FD**
One CAN FD channel is provided, compatible with classic CAN 2.0 devices. The controller appears as can0 in the SocketCAN framework and is brought up with ip / ifconfig; candump and cansend are used for diagnostics.
| ifconfig -a # can0 must be listedsudo ip link set can0 type can bitrate 125000sudo ifconfig can0 up # enable the controllersudo ifconfig can0 down # disable the controller |
| --- |
Frame reception and transmission:
| candump can0cansend can0 123#1122334455667788 # standard frame, ID 123cansend can0 12345678#aabbccdd # extended frame, ID 12345678 |
| --- |
For CAN FD frames, configure the data-phase bit rate in addition to the arbitration bit rate, for example 125 kbit/s arbitration with 1 Mbit/s data phase:
| sudo ip link set can0 type can bitrate 125000 dbitrate 1000000 fd on |
| --- |
**4.5 4G Cellular Data (optional)**
When the 4G option is fitted, the firmware dials automatically at boot and the cellular link appears as eth1. Dial-up is started by a systemd service:
| systemctl status quectel-go.servicecat /etc/systemd/system/multi-user.target.wants/quectel-go.servicecat /etc/init.d/quectel\_go.sh |
| --- |
The dial script starts quectel-CM, which accepts the APN parameters below:
| Parameter | Optional | Description |
| --- | --- | --- |
| -s apn[,user,password[,auth]] | Optional | APN, user, password and authentication type of the operator profile; auth: 0 = none, 1 = PAP, 2 = CHAP |
| sudo /usr/local/bin/quectel-CM -s cmnetifconfig eth1 # confirm the cellular address |
| --- |
**4.6 GPS Positioning (optional)**
After quectel-CM has started, the GPS receiver output is enabled and NMEA sentences are streamed on /dev/ttyUSB3. Parse them with gpsd, pynmea2 or a simple serial reader.
| cat /dev/ttyUSB3 # raw NMEA outputsudo apt install gpsd gpsd-clients # optional: standard toolchaincgps -s |
| --- |
**4.7 Digital Outputs (DO)**
Four digital outputs are controlled through node files; writing 1 closes the output, writing 0 opens it, and reading the node returns the current state.
| Port | Node file |
| --- | --- |
| DO1 | /run/rk\_dio/do1 |
| DO2 | /run/rk\_dio/do2 |
| DO3 | /run/rk\_dio/do3 |
| DO4 | /run/rk\_dio/do4 |
| echo 1 > /run/rk\_dio/do1 # switch DO1 onecho 0 > /run/rk\_dio/do1 # switch DO1 offcat /run/rk\_dio/do1 # read back the state |
| --- |
**4.8 Digital Inputs (DI)**
Six digital inputs are available; the state of each channel is read from its node file.
| Port | Node file | Port | Node file |
| --- | --- | --- | --- |
| DI1 | /run/rk\_dio/di1 | DI4 | /run/rk\_dio/di4 |
| DI2 | /run/rk\_dio/di2 | DI5 | /run/rk\_dio/di5 |
| DI3 | /run/rk\_dio/di3 | DI6 | /run/rk\_dio/di6 |
| cat /run/rk\_dio/di1 # 0 = inactive, 1 = active |
| --- |
**4.9 DI Pulse Counting**
All six inputs support pulse counting. The mode is selected per channel, and the accumulated value is read from the corresponding count node. DI5 and DI6 use interrupt-driven counting and are intended for high-speed signals such as flow meters and encoders.
| Port | Count node | Mode node |
| --- | --- | --- |
| DI1 | /run/rk\_dio/di1\_count | /run/rk\_dio/di1\_count\_en |
| DI2 | /run/rk\_dio/di2\_count | /run/rk\_dio/di2\_count\_en |
| DI3 | /run/rk\_dio/di3\_count | /run/rk\_dio/di3\_count\_en |
| DI4 | /run/rk\_dio/di4\_count | /run/rk\_dio/di4\_count\_en |
| DI5 | /run/rk\_dio/di5\_count | /run/rk\_dio/di5\_count\_en |
| DI6 | /run/rk\_dio/di6\_count | /run/rk\_dio/di6\_count\_en |
| echo 0 > /run/rk\_dio/di1\_count\_en # counting disabledecho 1 > /run/rk\_dio/di1\_count\_en # count rising edgesecho 2 > /run/rk\_dio/di1\_count\_en # count falling edgesecho 3 > /run/rk\_dio/di1\_count\_en # count both edgesecho 0 > /run/rk\_dio/di1\_count # clear the countercat /run/rk\_dio/di1\_count # read the counter |
| --- |
**4.10 PWM Output**
One PWM channel is provided with a maximum frequency of 10 kHz and a duty cycle of 0–100 %. Frequency and duty cycle are written to two independent nodes.
| Function | Node file |
| --- | --- |
| Frequency | /run/rk\_dio/pwmfreq |
| Duty cycle | /run/rk\_dio/pwmduty |
| echo 0 > /run/rk\_dio/pwmfreq # stop the PWM outputecho 5000 > /run/rk\_dio/pwmfreq # 5 kHz (maximum 10 kHz)echo 50 > /run/rk\_dio/pwmduty # 50 % duty cycle |
| --- |
**4.11 Analog Inputs (AI)**
Two analog inputs measure either voltage or current, selected by the AI mode DIP switch. Each channel exposes a voltage node and a current node; the value that is valid depends on the switch position.
| Port | Voltage node | Current node |
| --- | --- | --- |
| AI1 | /run/rk\_dio/ai1\_v | /run/rk\_dio/ai1\_i |
| AI2 | /run/rk\_dio/ai2\_v | /run/rk\_dio/ai2\_i |
| cat /run/rk\_dio/ai1\_v # voltage value, valid with DIP = OFF (V)cat /run/rk\_dio/ai1\_i # current value, valid with DIP = ON (mA) |
| --- |
**4.12 OneWire Sensor (DH11)**
A OneWire channel reads DH11 temperature and humidity sensors. The bus is enabled through the onebus\_en node; raw frame, converted temperature and converted humidity are exposed separately.
| Function | Node file |
| --- | --- |
| Enable | /run/rk\_dio/onebus\_en |
| Raw frame | /run/rk\_dio/onebus |
| DH11 humidity (%) | /run/rk\_dio/dh11\_humi |
| DH11 temperature (°C) | /run/rk\_dio/dh11\_temp |
| echo 0 > /run/rk\_dio/onebus\_en # disable the busecho 1 > /run/rk\_dio/onebus\_en # enable the buscat /run/rk\_dio/onebus # raw framecat /run/rk\_dio/dh11\_temp # temperature in °Ccat /run/rk\_dio/dh11\_humi # humidity in % |
| --- |
**4.13 Reference Implementation (Python)**
The following snippet shows how a plain Python application reads the inputs and drives the outputs through the node files. It can be extended with any protocol library (Modbus, MQTT, OPC UA) installed from the standard Ubuntu repositories.
| #!/usr/bin/env python3import timedef read(path): with open(path) as f: return f.read().strip()def write(path, value): with open(path, 'w') as f: f.write(str(value))write('/run/rk\_dio/di1\_count\_en', 1) # count rising edges on DI1write('/run/rk\_dio/pwmfreq', 5000) # 5 kHzwrite('/run/rk\_dio/pwmduty', 50) # 50 %while True: pulses = read('/run/rk\_dio/di1\_count') volt = read('/run/rk\_dio/ai1\_v') temp = read('/run/rk\_dio/dh11\_temp') write('/run/rk\_dio/do1', 1 if int(volt) > 500 else 0) print(f'pulses={pulses} ai1={volt} temp={temp}') time.sleep(1) |
| --- |
**5 NODE AND COMMAND REFERENCE**
**5.1 Complete Node Map**
| Function | Node path | Access |
| --- | --- | --- |
| DO1–DO4 | /run/rk\_dio/do1 … /run/rk\_dio/do4 | read / write |
| DI1–DI6 | /run/rk\_dio/di1 … /run/rk\_dio/di6 | read |
| DI count enable | /run/rk\_dio/di1\_count\_en … /run/rk\_dio/di6\_count\_en | write |
| DI count value | /run/rk\_dio/di1\_count … /run/rk\_dio/di6\_count | read / clear |
| PWM frequency | /run/rk\_dio/pwmfreq | read / write |
| PWM duty | /run/rk\_dio/pwmduty | write |
| AI voltage | /run/rk\_dio/ai1\_v, ai2\_v | read |
| AI current | /run/rk\_dio/ai1\_i, ai2\_i | read |
| OneWire enable | /run/rk\_dio/onebus\_en | write |
| OneWire raw frame | /run/rk\_dio/onebus | read |
| DH11 temperature | /run/rk\_dio/dh11\_temp | read |
| DH11 humidity | /run/rk\_dio/dh11\_humi | read |
| LED1 / LED3 | /sys/class/gpio/gpio193, gpio228 | write |
| User key | /dev/input/event1 | read |
| RS485-1 | /dev/ttyS1 | read / write |
| RS485-2 / RS232 | /dev/ttyS3 | read / write |
| CAN FD | can0 (SocketCAN) | read / write |
| GPS | /dev/ttyUSB3 | read |
| Wired LAN | eth0 | — |
| 4G data | eth1 | — |
**5.2 Quick Command Sheet**
| Task | Command |
| --- | --- |
| Change password | passwd |
| List interfaces | ifconfig -a |
| Apply network configuration | sudo netplan apply |
| Show routing / priority | ip route |
| Generate an SSH key pair | ssh-keygen -t ed25519 |
| Open RS485-1 at 9600 8N1 | sudo minicom -D /dev/ttyS1 -b 9600 |
| Bring CAN up at 125 kbit/s | sudo ip link set can0 type can bitrate 125000 && sudo ifconfig can0 up |
| Monitor CAN traffic | candump can0 |
| Send a CAN frame | cansend can0 123#1122334455667788 |
| Switch DO2 on | echo 1 > /run/rk\_dio/do2 |
| Read DI6 | cat /run/rk\_dio/di6 |
| Start DI5 counting | echo 1 > /run/rk\_dio/di5\_count\_en |
| Set PWM to 10 kHz / 30 % | echo 10000 > /run/rk\_dio/pwmfreq; echo 30 > /run/rk\_dio/pwmduty |
| Read AI1 current | cat /run/rk\_dio/ai1\_i |
| Read DH11 temperature | cat /run/rk\_dio/dh11\_temp |
| Check 4G service | systemctl status quectel-go.service |
**6 TROUBLESHOOTING**
| Symptom | Probable cause | Action |
| --- | --- | --- |
| No PWR LED | Power not connected or reversed | Check DCIN polarity and supply rating |
| Cannot reach 192.168.1.100 | LAN cable, subnet mismatch or netplan file edited | Verify the link LED, use ifconfig -a and sudo netplan apply |
| RS485 device does not answer | Wrong baud rate, A/B swapped, termination missing | Check the device parameters, swap A/B, enable 120 Ω at both bus ends |
| RS232 device not reachable | Channel 2 is busy in RS485 mode | Use channel 2 in one mode only; move the RS232 device to another channel |
| can0 does not appear | CAN driver not loaded or interface renamed | Run ifconfig -a, check the device tree, reload the CAN service |
| No CAN frames received | Bit rate mismatch or missing termination | Match the bit rate of all nodes, add 120 Ω terminators |
| DO does not switch | Wrong node index or no load supply | Verify do1…do4, measure the output with a multimeter |
| AI reading is wrong | DIP mode does not match the sensor type | Set DIP OFF for voltage, ON for current, read the matching node |
| Counting does not increase | Count mode not enabled | Write 1/2/3 to the corresponding diX\_count\_en node |
| No 4G connection | SIM not detected, APN wrong, antenna missing | Check the SIM slot, verify the APN with quectel-CM, check the antenna |
| No GPS data | GPS option not fitted or modem not started | Confirm the option, start quectel-go, read /dev/ttyUSB3 |
**7 ORDERING INFORMATION AND SUPPORT**
| Item | Description |
| --- | --- |
| DAQ-GP-IOTGateway | Standard unit: Ubuntu 20.04 LTS, 2 x RS485 (1 shared RS232), CAN FD, 6 DI, 4 DO, 2 AI, PWM, OneWire, LAN, DIN rail housing |
| Option 4G | 4G LTE cellular modem with SIM slot |
| Option GPS | GPS positioning receiver with separate antenna port |
| Option antenna kit | 4G/WiFi and GPS antennas matched to the installed bands |
| Documentation | This manual, product datasheet, node reference card |
Custom configurations, protocol adaptation (Modbus RTU/TCP, IEC 62056/DLMS, MQTT, OPC UA) and OEM software development are available on request. Please contact your DAQ-IOT sales engineer with the target protocol list, I/O count and environmental conditions so that the correct option set can be quoted.
**Shanghai DAQ-IoT IoT Technology Co., Ltd**
Industrial IoT · Data Acquisition · Edge Computing Solutions
Technical support: contact your DAQ-IOT account manager or the distributor who supplied the unit, quoting the model and the firmware version reported by uname -a.
| DAQ-GP-IOTGatewayOne gateway. Every field interface. Ubuntu inside.Shanghai DAQ-IoT IoT Technology Co., Ltd. · Shanghai DAQ-IoT Industrial IoT | Data Acquisition | Edge Computing Co., Ltd © 2026 Shanghai DAQ-IoT IoT Technology Co., Ltd. All rights reserved. |
| --- |