<https://zhuanlan.zhihu.com/p/1890432128266764505>
As a professional provider of industrial IoT, Data Acquisition, solution, Daq iot, the editor of Shucai IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the data acquisition and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)![图片](https://picx.zhimg.com/v2-8b47c2e1c96e412f084121ce342acdaf_1440w.jpg)
Terminal address **terminal address**
The address code of terminal devices in the system, abbreviated as terminal address.
3.1.2
System broadcast address **system broadcast address**
The address code that all terminals in the system should respond to.
3.1.3
[Terminal group address](https://zhida.zhihu.com/search?content_id=255860617&content_type=Article&match_order=1&q=%E7%BB%88%E7%AB%AF%E7%BB%84%E5%9C%B0%E5%9D%80&zhida_source=entity)　**terminal group address**
The encoding of terminal groups with the same attribute, such as belonging to the same industry, substation, or line, responds to the same command.
3.1.4
[Main station address](https://zhida.zhihu.com/search?content_id=255860617&content_type=Article&match_order=1&q=%E4%B8%BB%E7%AB%99%E5%9C%B0%E5%9D%80&zhida_source=entity) **master station address**
Encoding of objects with communication requirements in the main station, such as workstations, application function modules, etc.
3.1.5
Electric energy indication value **indicated energy value**
The abbreviation for the reading of electrical energy on an energy meter.
3.1.6
measurement point **measured point**
The sequential electrical connection point between a measuring device and a terminal that can measure a unique set of electrical values. When a physically identical electrical connection point is measured by multiple devices, or measured by one device but transmitted to the terminal through multiple means, it is measured according to multiple measuring points, and each measuring point has a unique logical positioning code, which is the unique object identifier of the device in the parameter configuration and data application of the terminal.
3.1.7
Aggregate group **group total**
Refers to the numerical value calculated based on the set addition or subtraction relationship of a certain type of electrical quantity at each measurement point.
3.1.8
Data Unit Identification **Data unit identify**
An identifier used to represent a type or group of information points.
3.1.9
Information Point **information point**
Object information that represents parameters or data, such as measurement points, total sum groups, control epochs, DC analog signal splitters, etc.
3.1.10
Information related **information type**
Representing the classification information of parameters or data, an information class can be a type of parameter or data, or a collection of parameters or data.
3.1.11
Task **task**
Specify the required sequence of operations to be performed by the terminal at a specified time or under specified conditions.
3.1.12
Communication traffic **communication flow**
Refers to the cumulative number of bytes received and sent between the terminal and the main station based on the complete message frame of this data transmission Protocol.
This section adopts the FT1.2 asynchronous transmission frame format in clause 6.2.4 of GB/T 18657.1-2002, as defined in Figure 1:
|  |  |  |  |
| --- | --- | --- | --- |
| Starting character (68H) |  | ↑ |  |
| Length L |  | fixed length |  |
| Length L |  | The header of the message |  |
| Starting character (68H) |  | ↓ |  |
| Control Domain C |  | Control domain | user data area |
| Address Domain A |  | Address Domain |
| Link user data |  | Link user data (Application layer) |
| Verification and CS |  | Frame checksum |  |
| End character (16H) |  |  |  |
Figure 1 Frame Format
4.3.2 Transmission Rules
a) The idle state of the line is binary 1.
b) There is no line idle interval between characters in the frame; The minimum line idle interval between two frames is 33 bits.
c) If an error is detected according to e), the minimum line idle interval between two frames needs to be 33 bits.
d) Frame checksum (CS) is the arithmetic sum of the octets in the user data area, without considering carry bits.
e) Receiver verification:
1) For each character: check the start bit, stop bit, and even check bit.
2) For each frame:
(1) The characters specified for the beginning and end of the fixed message header of the verification frame, as well as the Protocol. identifier bit;
(2) Identify two lengths L;
(3) The number of characters received per frame is L1+8 of the user data length;
(4) Frame checksum;
(5) End character;
(6) When an error is detected, check the idle interval of the line according to c);
3) If any of these verifications fail, discard this frame; If there are no errors, then this frame of data is valid.
4.3.3 Link Layer
4.3.3.1 Length**L**
The length L includes the Protocol identifier and user data length, consisting of 2 bytes, as shown in Figure 2:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| D15 | D14 | D13 | D12 | D11 | D10 | D9 | D8 |
Figure 2 Definition of Length
The Protocol identifier is represented by the two digit codes D0 to D1 in Figure 2, defined as follows:
a) D0=0, D1=0: disabled;
b) D0=1, D1=0: Used for the Data Transmission Protocol of Q/GDW 130-2005 Power Load Management System;
c) D0=0, D1=1: Used for this Protocol;
d） D0=1、D1=1， To preserve.
User data length L1: composed of D2 to D15, using BIN encoding, is the total number of bytes of control domain, address domain, and link user data (application layer).
a) Using a dedicated wireless data transmission channel, with a length L1 not exceeding 255;
b) Using network transmission, the length L1 is not greater than 16383.
4.3.3.2 Control Domain**C**
Control domain C represents information about the direction of message transmission and the type of transmission service provided, as defined in Figure 3:
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | D7 | D6 | D5 | D4 | D3～D0 |
| Downward direction | Transmission direction position DIR | Start flag position PRM | Frame Count Digital FCB | Frame count effective bit FCV | function code |  |
| Upward direction | Request access to ACD location | retain |  |
Figure 3 Definition of Control Words
4.3.3.2.1 Transmission direction position**DIR**
DIR=0， Indicates that this frame message is a downlink message sent by the main station; DIR=1， Indicates that this frame message is an uplink message sent by the terminal.
4.3.3.2.2 Start flag position**PRM**
PRM=1， Indicates that this frame message comes from the starting station; PRM=0， This frame message is from the slave station.
4.3.3.2.3 Frame counting digits**FCB**
When the frame count effective bit FCV=1, FCB represents the change bit of each station's continuous transmission/confirmation or request/response service. The FCB bit is used to prevent loss and duplication of information transmission.
When the starting station transmits a new send/confirm or request/response transmission service to the same slave station, take the opposite value of FCB. The starting station saves the FCB value of each slave station. If no message is received from the slave station after timeout or if there is an error in reception, the starting station does not change the status of the FCB and repeats the original sending/confirming or requesting/responding service.
FCB=0 in the reset command, set FCB to "0" after receiving the reset command from the station.
4.3.3.2.4 Request Access Bit**ACD**
The ACD bit is used in the uplink response message. ACD=1 indicates that the terminal has important events waiting to be accessed, and the additional information field contains[Event counter](https://zhida.zhihu.com/search?content_id=255860617&content_type=Article&match_order=1&q=%E4%BA%8B%E4%BB%B6%E8%AE%A1%E6%95%B0%E5%99%A8&zhida_source=entity)EC (see 4.3.4.6.3 in this section for EC); ACD=0 indicates that the terminal has no event data waiting to be accessed.
Rules for setting "1" and "0" in ACD:
a) A new important event has occurred since the last message was received, with ACD position "1";
b) After receiving the main station request event message and executing it, the ACD position is "0".
4.3.3.2.5 Valid bits for frame counting**FCV**
FCV=1， Indicates that the FCB position is valid; FCV=0， Indicates that the FCB bit is invalid.
4.3.3.2.6 Function code
When the start flag PRM=1, the function code definition is shown in Table 2:
Table 2 Function Code Definition**（PRM=1）**
|  |  |  |
| --- | --- | --- |
| Function code | Frame type | Service Function |
| 0 | —— | spare |
| 1 | Send/Confirm | Reset command |
Table 2 (Continued)
|  |  |  |
| --- | --- | --- |
| Function code | Frame type | Service Function |
| 2～3 | —— | spare |
| 4 | Send/No response | User Data |
| 5～8 | —— | spare |
| 9 | Request/Response Frame | Link testing |
| 10 | Request/Response Frame | Request Level 1 Data |
| 11 | Request/Response Frame | Request Level 2 Data |
| 12～15 | —— | spare |
When the start flag PRM=0, the function code definition is shown in Table 3:
Table 3 Function Code Definition**（PRM=0）**
|  |  |  |
| --- | --- | --- |
| Function code | Frame type | Service Function |
| 0 | Confirm | recognize |
| 1～7 | — | spare |
| 8 | Response frame | User Data |
| 9 | Response frame | Denial: No summoned data |
| 10 | — | spare |
| 11 | Response frame | Link State |
| 12～15 | — | spare |
This section stipulates:
a) The startup station function code 10 (requesting level 1 data) is used for link transmission of application layer request confirmation (CON=1). The application layer request confirmation flag is shown in 4.3.4.3.4 of this section.
b) Startup station function code 11 (request level 2 data) is used for link transmission of application layer request data.
4.3.3.3 Address Domain**A**
4.3.3.3.1 Address Field Format
The address field consists of administrative division code A1, terminal address A2, main station address, and group address flag A3, with the format shown in Table 4:
Table 4 Address Field Format
|  |  |  |
| --- | --- | --- |
| Address Domain | data format | Byte count |
| Administrative division code A1 | BCD | 2 |
| Terminal Address A2 | BIN | 2 |
| Main station address and group address flag A3 | BIN | 1 |
4.3.3.3.2 Administrative division code**A1**
The administrative division code shall be implemented in accordance with the provisions of GB 2260-2007.
4.3.3.3.3 Terminal Address**A2**
The site selection range for terminal address A2 is 1-65535. A2=0000H is an invalid address, and when A2=FFFFH and the D0 bit of A3 is "1", it indicates a system broadcast address.
4.3.3.3.4 Main station address and group address flag**A3**
The D0 bit of A3 is the terminal group address flag, where D0=0 indicates that the terminal address A2 is a single address; D0=1 indicates that terminal address A2 is a group address; The D1 to D7 of A3 form 0 to 127 master station addresses MSA.
a) The MSA of the frame initiated by the main station should be non-zero, and the MSA of the terminal response frame should be the same as that of the frame sent by the main station.
b) The MSA of the terminal initiating the transmission frame should be zero, and the MSA of its main station response frame should also be zero.
4.3.3.4 Frame checksum
Frame checksum is the arithmetic sum of all octets in the user data area, without considering overflow bits. The user data area includes three parts: control domain, address domain, and link user data (application layer).
4.3.4 Application Layer
4.3.4.1 Application Layer Format
The format definition of the application layer (link user data) is shown in Figure 4:
|  |
| --- |
| Application layer function code AFN |
| Frame sequence domain SEQ |
| Data Unit Identification 1 |
| Data Unit 1 |
| …… |
| Data unit identification n |
| Data unit n |
| Additional Information Field AUX |
Figure 4 Application Layer Definition
For key data that needs to be encrypted at the application layer, the encrypted data area includes: application layer function code, frame sequence domain, data unit identification, and data unit section.
4.3.4.2 Application layer function code**AFN**
The application layer function code AFN consists of one byte and is represented using binary encoding. The specific definition is shown in Table 5:
Table 5 Definition of Application Layer Function Codes
|  |  |
| --- | --- |
| Application Function Code AFN | Application Function Definition |
| 00H | Confirm/deny |
| 01H | Reset |
| 02H | Link interface detection |
| 03H | Relay station command |
| 04H | Set parameters |
| 05H | control command |
| 06H | Identity authentication and key negotiation |
| 07H | spare |
| 08H | Request to be actively reported by cascaded terminals |
| 09H | Request terminal configuration |
| 0AH | query parameters |
Table 5 (Continued)
|  |  |
| --- | --- |
| Application Function Code AFN | Application Function Definition |
| 0BH | Request task data |
| 0CH | Request type 1 data (Real-time data) |
| 0DH | Request type 2 data (historical data) |
| 0EH | Request 3 types of data (event data) |
| 0FH | File Transfer |
| 10H | data forwarding |
| 11H～FFH | Backup |
4.3.4.3 Frame Sequence Domain**SEQ**
4.3.4.3.1 Frame Sequence Domain**SEQ**Definition
The frame sequence field SEQ is 1 byte and is used to describe the change rules of the transmission sequence between frames. Due to the limitation of message length, data cannot be transmitted within one frame and needs to be divided into multiple frames for transmission (each frame should have a data unit identifier and can be processed as an independent message). The definition of SEQ is shown in Figure 5:
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| D7 | D6 | D5 | D4 | D3-D0 |
| TpV | FIR | FIN | CON | PSEQ∕RSEQ |
Figure 5 **SEQ**Definition
4.3.4.3.2 Valid bits of frame timestamp**TpV**
TpV=0， There is no time label Tp in the additional information field;
TpV=1， Indicate the presence of a time label Tp in the additional information field (Tp is defined in 4.3.4.6.4 of this section).
4.3.4.3.3 First frame flag**FIR**Last frame flag**FIN**
FIR: Set "1" to the first frame of the message.
FIN: Set "1" to the last frame of the message.
The meanings represented by the combination of FIR and FIN states are shown in Table 6:
Table 6 Frame Symbols
|  |  |  |
| --- | --- | --- |
| FIR | FIN | Application Description |
| 0 | 0 | Multiple frames: intermediate frames |
| 0 | 1 | Multi frame: End frame |
| 1 | 0 | Multi frame: The first frame with subsequent frames. |
| 1 | 1 | single frame |
4.3.4.3.4 Request Confirmation Flag**CON**
In the received message, CON position "1" indicates the need to confirm the frame message; Set '0' to indicate that there is no need to confirm the frame message.
4.3.4.3.5 Start Frame Sequence Number**PSEQ/**Response frame number**RSEQ**
a) Start frame number PSEQ
PSEQ is taken from the low 4 bits of the count value 0-15 of the 1-byte startup frame counter PFC.
b) Start frame number counter PFC
There is an independent startup frame number counter PFC between each pair of starting stations and slave stations, consisting of 1 byte and a counting range of 0-255, used to record the current startup frame number. For every frame of message sent by the startup station, the counter increments by 1 and cycles from 0 to 255, increasing by 1; Resend the frame without adding 1.
c) Response frame number RSEQ
The response frame number RSEQ takes the PSEQ in the start message as the first response frame number, and the subsequent response frame numbers are cyclically incremented by 1 on the basis of RSEQ, with a numerical range of 0-15.
d) Frame number change rule
1) After the starting station sends a message, if an expected response is not received within the specified timeout period, and the starting station is allowed to resend it, the starting frame number PSEQ of the resend remains unchanged. The resend frequency can be set, up to a maximum of 3 times; If the number of resending is 0, resending is not allowed.
2) When TpV=0, if the slave station receives two consecutive start messages with the same start frame number PSEQ, it usually means that the response of the message has not been received by the other station. In this case, resend the response (there is no need to reprocess the message).
3) When TpV=0, if the starting station receives two consecutive response frames with the same response frame number RSEQ, the second response will not be processed.
4) The terminal can handle multiple requests simultaneously.
4.3.4.3.6 Frame Sequence Domain Change Rules
The rules for changing the frame sequence domain are detailed in Figures 6 and 7, where S1, S2, and S3 respectively represent the category of link transmission services, as shown in section 4.4.1 of this section.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
Figure 6: Frame Sequence Domain Changes**（**one**）**
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
Figure 7: Frame Sequence Domain Changes**（**two**）**
4.3.4.4 Data Unit Identification
4.3.4.4.1 Definition of Data Unit Identification
The data unit identifier consists of information point identifier DA and information class identifier DT, representing information points and information types. The format is shown in Figure 8:
|  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Information Point DA | DA1 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| DA2 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| Information DT | DT1 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| DT2 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
Figure 8 Definition of Data Unit Identification
4.3.4.4.2 Information Points**DA**
Information point DA consists of two bytes: information point element DA1 and information point group DA2.
DA2 uses binary encoding to represent information point groups, while DA1 bits represent 1-8 information points of a certain information point group, which together form the information point identifier pn (n=1-2040). The format is shown in Figure 9:
|  |  |
| --- | --- |
| Information Point Group DA2 | Information Point Element DA1 |
| D7～D0 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| 1 | p8 | p7 | p6 | p5 | p4 | p3 | p2 | p1 |
| 2 | p16 | p15 | p14 | p13 | p12 | p11 | p10 | p9 |
| 3 | p24 | p23 | p22 | p21 | p20 | p19 | p18 | p17 |
| …… | …… | …… | …… | …… | …… | …… | …… | …… |
| 255 | P2040 | P2039 | P2038 | P2037 | P2036 | P2035 | P2034 | P2033 |
Figure 9 Information Point Format
When both DA1 and DA2 are "0", it indicates the terminal information point, represented by p0; When DA1=FFH and DA2=00H, it represents all valid measurement points (excluding p0).
The information point identifier pn corresponds to different information class identifiers Fn, which can be measurement point number, total group number, control cycle, DC analog port number, or task number.
4.3.4.4.3 Information related**DT**
The information class DT consists of two bytes: the information class element DT1 and the information class group DT2.
DT2 uses binary encoding to represent information class groups, while DT1 bits represent 1-8 information types of a certain information class group, which together form the information class identifier Fn (n=1-248). The format is shown in Figure 10:
|  |  |
| --- | --- |
| Information Group DT2 | Information Element DT1 |
| D7～D0 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| 0 | F8 | F7 | F6 | F5 | F4 | F3 | F2 | F1 |
| 1 | F16 | F15 | F14 | F13 | F12 | F11 | F10 | F9 |
| 2 | F24 | F23 | F22 | F21 | F20 | F19 | F18 | F17 |
| …… | …… | …… | …… | …… | …… | …… | …… | …… |
| 30 | F248 | F247 | F246 | F245 | F244 | F243 | F242 | F241 |
| …… | Undefined |
| 255 |
Figure 10 Information format
4.3.4.5 Data Unit
Data units refer to data organized by data unit identification, including parameters, commands, etc.
The order rule of data organization: First, in the order of pn from small to large, and then in the order of Fn from small to large, that is, after completing the processing of all information classes Fn of an information point pi, the next pi+1 processing is carried out.
When the terminal responds to the parameter or data request from the main station, if the terminal does not have a required data item, the corresponding flag of DT in the response message will be cleared; If the terminal only lacks some content in a certain data item, each byte of the missing content in that data item should be filled with "EEH".
4.3.4.6 Additional Information Field**AUX**
4.3.4.6.1 Additional Information Field**AUX**Definition
The additional information field can be composed of the message authentication code field PW, event counter EC, and time stamp Tp, with the format shown in Figure 11:
|  |
| --- |
| Message authentication code field PW (downstream)/event counter EC (upstream) |
| Time Label Tp |
Figure 11 Additional Information Domain Definition
a) The message authentication code field is used in important downlink messages.
b) The event counter is used in uplink messages with important event alarm states that need to be reported;
c) Time tags are used in link transmission that allows for the simultaneous establishment of multiple communication services and in transmission with poor channel delay characteristics.
4.3.4.6.2 Message Authentication Code Field**PW**
The message authentication code field PW is used for important downlink messages, consisting of 16 bytes. PW is generated by the main station according to the authentication algorithm agreed upon by the system and sent to the terminal in the message sent by the main station for verification and authentication. If it passes, it responds to the main station command, otherwise it denies it.
The terminal must authenticate itself before responding to commands when receiving messages with PW.
4.3.4.6.3 Event Counter**EC**
The event counter EC is used in the upstream response message of ACD position "1". EC consists of 2 bytes, which are the important event counter EC1 and the general event counter EC2. The counting range is 0-255, with a cyclic increment of 1. The format is shown in Table 7:
Table 7 Format of Event Counter
|  |  |  |
| --- | --- | --- |
| Event Counter EC | data format | Byte count |
| Important Event Counter EC1 | BIN | 1 |
| General Event Counter EC2 | BIN | 1 |
Every time an event occurs, the corresponding counter automatically increments by 1.
4.3.4.6.4 Time tags**Tp**
Time tags are used in exchanging network channels to assist in determining the timing and timeliness of receiving messages for transmission services that establish multiple communication services simultaneously.
The timestamp Tp consists of 6 bytes, and the format is shown in Table 8:
Table 8 Time Tag Format
|  |  |  |  |
| --- | --- | --- | --- |
| data name | data format | unit | Byte count |
| Start frame number counter PFC | BIN |  | 1 |
| Start frame sending time stamp | See Appendix A.16 | Seconds, minutes, and days | 4 |
| Allow transmission delay time for sending | BIN | min | 1 |
The time tag Tp is generated by the starting station and transmitted to the slave station through a message. The slave station determines the timing and timeliness of the received message based on this. If it is deemed valid, the slave station sends a response frame and returns the time tag Tp to the starting station in the response frame.
Start frame number counter PFC: see b) in 4.3.4.3.5 of this section.
Start frame sending time stamp: records the time when the start frame is sent.
Allowable transmission delay time: refers to the transmission delay time allowed by the initiating station between the start frame being sent and the message being received by the slave station.
Judging rules from the timeliness of station movement:
a) If the time difference between the current time of the slave station and the start frame sending time stamp in Tp is greater than the allowed transmission delay time in Tp, the slave station will discard the message;
b) If the time difference is not greater than the allowed transmission delay time in Tp, a response will be made;
c) If the allowed transmission delay time in Tp is "0", the slave station will not make the above two judgments.
4.4 Link Transmission
4.4.1 Types of Transmission Services
The types of transmission services are shown in Table 9:
Table 9 Transmission Service Categories
|  |  |  |
| --- | --- | --- |
| Category | function | Purpose |
| S1 | Send/No response | The starting station sends a transmission, but the slave station does not respond. |
| S2 | Send/Confirm | The startup station sends a reset command and the slave station responds with confirmation. |
| S3 | Request/Response | Initiate the response from the mobile station to request confirmation, denial, or data response from the mobile station. |
4.4.2 Unbalanced transmission process
4.4.2.1 Applicable Channels
Half duplex channels and dedicated wireless channels should adopt unbalanced transmission rules.
4.4.2.2 Sending**/**No answer service
After the transmission process of the previous communication service is completed and at least 33 idle bits are left before starting a new transmission.
4.4.2.3 Sending**/**Confirm service
A new frame transmission can only begin after the previous communication service has ended.
When the slave station correctly receives the startup station message and is able to execute the command of the startup station message, a confirmation frame is sent; Otherwise, send a denial frame
4.4.2.4 Request**/**Response service
A new request frame transmission can only begin after the previous communication service has ended.
If the mobile station correctly receives a level 1 data frame request from the starting station, and all requested data is valid, a response frame will be sent; Otherwise, send a denial frame.
If the mobile station correctly receives a level 2 data frame request from the startup station, and all requested data is valid, a response frame will be sent; If the requested data portion is valid, organize the data unit identifier based on the responsive data content and send a response frame; If all requested data is invalid, send a denial frame.
When FCV is effective, measures can be taken to prevent message loss and duplicate transmission:
a) If no response frame is received or the response frame is interfered with, the original message will be resent without changing the FCB value, and the maximum number of retransmissions can be set;
b) When the slave station receives a request frame from the starting station and sends a response frame to the starting station, the slave station saves this response frame;
c) If the FCB values in the two received request frames are different, the original saved response frame will be cleared and a new response frame will be formed; Otherwise, if the FCB values of the two request frames are the same, the original saved response frame will be resent.
4.4.2.5 Handling of Communication Errors
If the startup station does not receive a response message correctly within the specified time, it will be treated as a timeout and the communication service will be abandoned. The timeout period should consider factors such as channel network delay, relay link delay, and terminal response time. Wait for a timeout period before sending the next frame.
If an error is detected in the frame from the station, no response will be given.
4.4.3 Balanced transmission process
4.4.3.1 Applicable Channels
Full duplex channels and data exchange network channels can adopt balanced transmission rules.
4.4.3.2 Sending**/**No answer service
The startup station allows the establishment of one or more communication services. When multiple communication services are established simultaneously, data flow control is performed by the initiating station.
4.4.3.3 Sending**/**Confirm service
The startup station allows the establishment of one or more communication services. When multiple communication services are established simultaneously, data flow control is performed by the initiating station.
When the slave station correctly receives the startup station message and is able to execute the command of the startup station message, a confirmation frame is sent; Otherwise, send a denial frame.
4.4.3.4 Request**/**Response service
The startup station allows the establishment of one or more communication services. When multiple communication services are established simultaneously, data flow control is performed by the initiating station.
If the mobile station correctly receives a level 1 data frame request from the starting station, and all requested data is valid, a response frame will be sent; Otherwise, send a denial frame.
If the mobile station correctly receives a level 2 data frame request from the startup station, and all requested data is valid, a response frame will be sent; If the requested data portion is valid, organize the data unit identifier based on the responsive data content and send a response frame; If all requested data is invalid, send a denial frame.
Before the terminal responds to a new request service as a slave station, it must complete the response to the previous request service.
When FCV is valid, FCB bits can be used to prevent message loss and duplicate transmission:
a) If no response frame is received or the response frame is interfered with, resending the original message will not change the FCB value, and the maximum number of resending times can be set;
b) When the slave station receives a request frame from the starting station and sends a response frame to the starting station, the slave station saves this response frame;
c) If the FCB values in the two received request frames are different, the original saved response frame will be cleared and a new response frame will be formed. Otherwise, if the FCB values of the two request frames are the same, the original saved response frame will be resent.
4.4.3.5 Handling of Communication Errors
When the startup station does not receive a response message correctly within the specified time, it will be treated as a timeout and the communication service will be abandoned. The timeout period should consider factors such as channel network delay, relay link delay, and terminal response time.
If an error is detected in the frame from the station, no response will be given.
4.5 Physical Layer Interface
4.5.1 SMS**（SMS）**transmission interface
When implemented based on SMS, 8-bit encoded PDU communication is used. When the length of the message to be transmitted is greater than the number of bytes allowed for one frame of SMS specified by the data service provider, the message to be transmitted should be split. The content of the PDU user data area is the complete or split message content of this Protocol. The specific regulations for SMS splitting can be found in Appendix E.
4.5.2 **TCP**and**UDP**The transmission interface
The login link and heartbeat detection of this type of interface use link testing services, and the link testing cycle can be set. The detailed definitions of login and heartbeat detection can be found in Appendix E.
4.5.3 Serial Communication Transmission Interface
Byte transmission is carried out asynchronously, which includes 8 data bits, 1 start bit "0", 1 even parity bit P, and 1 stop bit "1", as defined in Figure 12:
|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | P | 1 |
| start position | 8 data bits | even parity bit | stop bit |
Figure 12 Definition of Serial Communication Interface
4.5.4 Infrared Communication Transmission Interface
When using infrared communication to achieve local data transmission, the byte format is the same as the serial communication transmission format. When sending data, 1-4 FEH are added as a preamble before the valid data frame.
5 Message Application and Data Structure
5.1 Confirmation**/**deny**（AFN=00H）**
5.1.1 Downstream message
5.1.1.1 Message format
The confirmation/denial message is a response to the received message that needs to be confirmed (CON=1), as well as a denial response from the terminal that does not meet the response conditions for the requested data. This message is a single frame message, with flag bits FIR=1, FIN=1, and CON=0 in the frame sequence domain. The format is shown in Figure 13:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=00H |
| SEQ |
| Data Unit Identification |
| Data unit |
| EC (see 4.3.4.6.3 in this section) |
| Tp (see 4.3.4.6.4 in this section) |
| CS |
| 16H |
Figure 13 Confirmation**/**Deny message format
5.1.1.2 **Fn**and**pn**Definition
The definitions of Fn and pn are shown in Table 10:
Table 10 Confirmation**/**deny**Fn**Definition
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F1 | Confirm all: Confirm the identification of all data units in the received message | p0 |
| F2 | Deny all: Deny all data unit identifiers in the received message | p0 |
| F3 | Confirm and deny by data unit identification: Confirm/deny all data unit identifications in the received message one by one | p0 |
| F4 | Hardware Security authentication error response | p0 |
| F5～F248 | spare |  |
5.1.1.3 **Fn**The format of the data unit
5.1.1.3.1 **F1：**Confirm all
No data body.
5.1.1.3.2 **F2：**Deny everything
No data body.
5.1.1.3.3 **F3：**Confirm and deny based on data unit identification
The data unit format is shown in Table 11:
Table 11 Confirmation**/**deny**F3**Data Unit Format
|  |  |
| --- | --- |
| Data content | Byte count |
| AFN (AFN of the message to be confirmed) | 1 |
| Data Unit Identification 1 | 4 |
| ERR1 | 1 |
| Data Unit Identification 2 | 4 |
| ERR2 | 1 |
| …… |  |
ERR is represented by 1 byte using binary encoding, as defined in Appendix D.
5.1.1.3.4 **F4：**Hardware Security authentication error response
The data unit format is shown in Table 12:
Table 12 Hardware Security authentication failed**F4**Data Unit Format
|  |  |
| --- | --- |
| Data content | Byte count |
| Error type (1 indicates signature verification error, 2 indicates ciphertext verification error, 3 indicates symmetric MAC verification failure) | 1 |
| Data Body Data | 16 |
a) When the signature verification is incorrect: the data body Data returns full FFH;
b) When ciphertext verification error occurs: the data body Data returns full FFH;
c) When symmetric MAC verification fails: the lower 8 bytes of the data body Data are the current terminal random number, and the higher 8 bytes are the module sequence number.
5.1.2 Upward message
The upstream message of the confirm/deny command is the same as 5.1.1.
5.2 Reset Command**（AFN=01H）**
5.2.1 Downstream message
The downlink message of the reset command should be sent in encrypted form.
5.2.1.1 Message format
The format of the reset command downlink message is shown in Figure 14 and Figure 15:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=01H |
| SEQ |
| Data Unit Identification (DA=0) |
| PW (see 4.3.4.6.2 in this section) |
| Tp (see 4.3.4.6.4 in this section) |
| CS |
| 16H |
Figure 14 Format of downlink message for reset command
|  |  |  |
| --- | --- | --- |
| Message authentication code field PW | data format | Byte count |
| MAC | BIN | 4 |
| retain | BIN | 12 |
Figure 15 Message Authentication Code Field**PW**
5.2.1.2 **Fn**and**pn**Definition
The definitions of Fn and pn are shown in Table 13:
Table 13 Reset**Fn**Definition
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F1 | Hardware Initialization | p0 |
| F2 | Data area initialization | p0 |
| F3 | Initialization of parameters and all data areas (i.e. restoring to factory configuration) | p0 |
| F4 | Parameters (excluding those related to communication with the system master station) and initialization of all data areas | p0 |
| F5～F248 | Backup |  |
5.2.2 Upward Message
The upstream message of the reset command is a confirmation/denial message, as detailed in section 5.1 of this document.
5.3 Link interface detection**（AFN=02H）**
5.3.1 Scope of Application
Suitable for exchanging network transmission channels.
5.3.2 Upward Message
5.3.2.1 Message format
The format of the uplink message for the link interface detection command is shown in Figure 16:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=02H |
| SEQ |
| Data Unit Identification (DA=0) |
| Data unit |
| CS |
| 16H |
Figure 16 Format of Link Interface Detection Message
5.3.2.2 **Fn**and**pn**Definition
The definitions of Fn and pn are shown in Table 14:
Table 14 Detection Messages**Fn**Definition
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F1 | Login | p0 |
| F2 | Log out | p0 |
| F3 | Heartbeat | p0 |
| F4～F248 | Backup |  |
5.3.2.3 **Fn**The format of the data unit
5.3.2.3.1 **F1：**Log in
No data body.
5.3.2.3.2 **F2：**Log out
No data body.
5.3.2.3.3 **F3：**heartbeat
The data unit format is shown in Table 15:
Table 15 Heartbeat Data Format
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Terminal clock | Refer to Appendix A.1 | 6 |
5.3.3 Downstream message
The downlink message of the link interface detection command is confirmed/denied by F3 in the data unit identification, as detailed in section 5.1 of this document.
5.4 Relay Station Command**（AFN=03H）**
5.4.1 Downstream message
5.4.1.1 Message format
The format of the relay station command downlink message is shown in Figure 17:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=03H |
| SEQ |
| Data Unit Identification (DA=0) |
| Data unit |
| CS |
| 16H |
Figure 17 Format of downlink message for relay station command
5.4.1.2 **Fn**and**pn**Definition
The definitions of Fn and pn are shown in Table 16:
Table 16 Relay Station Commands**Fn**Definition
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F1 | Control of working status of relay station | p0 |
| F2 | Querying the working status of relay stations | p0 |
| F3 | Query of switching records of relay station working status | p0 |
| F4 | Query of statistical data on the operation status of relay stations | p0 |
| F5～F248 | Backup |  |
5.4.1.3 **Fn**The format of the data unit
5.4.1.3.1 **F1：**Control of working status of relay station
The data unit format is shown in Table 17:
Table 17 Relay Station Command**F1**data format
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Control of working status of relay station | BS8 | 1 |
a) D0~D1: Switching control between duty machine/backup machine: D0=0, D1=0: indicates no switching; D0=1, D1=1: indicates switching; D0 and D1 are invalid for others.
b) D2-D3: Duty machine relay forwarding permission flag: D2=0, D3=0: indicates not allowed; D2=1, D3=1: indicates permission; D2 and D3 are invalid for others.
c) D4~D7: Backup.
5.4.1.3.2 **F2：**Querying the working status of relay stations
No data unit.
5.4.1.3.3 **F3：**Query of switching records of relay station working status
No data unit.
5.4.1.3.4 **F4：**Query of statistical data on the operation status of relay stations
No data unit.
5.4.2 Upward Message
5.4.2.1 Message format
The format of the relay station command response message is shown in Figure 18:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=03H |
| SEQ |
| Data Unit Identification (DA=0) |
| Data unit |
| CS |
| 16H |
Figure 18 Relay Station Response Message Format
5.4.2.2 **Fn**and**pn**Definition
Same as 5.4.1.2 in this section.
5.4.2.3 **Fn**The format of the data unit
5.4.2.3.1 **F1：**Relay station working status control response
The data unit format is shown in Table 18:
Table 18 Format of Response Data Unit for Relay Station Working Status
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Current working status of relay station | BS8 | 1 |
a) D0~D3: A machine working status:
1) D0-D1: A machine status, encoded as 0-3, 0: non-existent, 1: normal, 2: faulty, 3: standby;
2) D2 set "0": Machine A is the backup machine, set "1": Machine A is the duty machine;
3) D3 set to "0": Machine A prohibits relay forwarding, set to "1": Machine A allows relay forwarding.
b) D4~D7: Working status of B machine:
1) D4~D5: B machine status, encoded as 0~3, 0: non-existent, 1: normal, 2: fault, 3: standby;
2) D6 set "0": Machine B is the backup machine, set "1": Machine B is the duty machine;
3) D7 set to "0": B machine prohibits relay forwarding, set to "1": B machine allows relay forwarding.
5.4.2.3.2 **F2：**Response to the working status of the relay station
Same as section 5.4.2.3.1.
5.4.2.3.3 **F3：**Relay station working status switching record response
The data unit format is shown in Table 19:
Table 19 Format of Relay Station Switching Record Data Unit
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Last ten switching times: Time, Day, Month, Year | Refer to Appendix A.15 | 5 |
| The working status of the relay station before the last ten switches | BS8 | 1 |
| The working status of the relay station after the last ten switches | BS8 | 1 |
| …… | …… | …… |
| Last switching time: Time, Day, Month, Year | Refer to Appendix A.15 | 5 |
| The working status of the relay station before the latest switch | BS8 | 1 |
| The working status of the relay station after the latest switch | BS8 | 1 |
Working status of relay station: as defined in 5.4.2.3.1 of this section, the current working status of the relay station.
5.4.2.3.4 **F4：**Response to statistical data on the operation status of relay stations
The data unit format is shown in Table 20:
Table 20 Format of Relay Station Operation Statistics Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Accumulated switching times | BIN | time | 2 |
| Accumulated duty time of machine A | BIN | min | 2 |
Table 20 (Continued)
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Accumulated time of normal operation of machine A | BIN | min | 2 |
| Accumulated duty time of machine B | BIN | min | 2 |
| Accumulated normal operation time of machine B | BIN | min | 2 |
5.5 Parameter Setting**（AFN=04H）**
5.5.1 Downstream message
The downlink message of the parameter setting command should be sent in encrypted form.
The data format of the authentication code field PW in the downlink message is shown in Figure 15.
5.5.1.1 Message format
The format of the downlink message for setting parameters is shown in Figure 19:
|  |
| --- |
| 68H |
| L |
| L |
| 68H |
| C |
| A |
| AFN=04H |
| SEQ |
| Data Unit Identification 1 |
| Data Unit 1 |
| …… |
| Data unit identification n |
| Data unit n |
| PW (see Figure 15 in section 5.2.1.1) |
| Tp (see 4.3.4.6.4 in this section) |
| CS |
| 16H |
Figure 19: Setting Parameters for Downstream Message Format
5.5.1.2 **Fn**and**pn**Definition
The definitions of Fn and pn are shown in Table 21:
Table 21 Parameter Settings**Fn**Definition
a
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| Group 1 |  |  |
| F1 | Communication parameter settings for terminal uplink communication port | p0 |
| F2 | Wireless relay forwarding settings for terminal uplink communication port | p0 |
Table 21 (Continued)
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F3 | Main station IP address and port | p0 |
| F4 | Main station phone number and SMS center number | p0 |
| F5 | Terminal uplink communication message authentication parameter settings | p0 |
| F6 | Terminal group address setting | p0 |
| F7 | Terminal IP address and port | p0 |
| F8 | Terminal uplink communication working mode (Ethernet private network or virtual private network) | p0 |
| Group 2 |  |  |
| F9 | Terminal event recording configuration settings | p0 |
| F10 | Terminal energy meter/AC sampling device configuration parameters | p0 |
| F11 | Terminal pulse configuration parameters | p0 |
| F12 | Terminal state input parameters | p0 |
| F13 | Terminal voltage/current analog configuration parameters | p0 |
| F14 | Terminal total group configuration parameters | p0 |
| F15 | Parameter setting for differential over limit event of active total electrical energy | p0 |
| F16 | Virtual private network username and password | p0 |
| Group 3 |  |  |
| F17 | Terminal stability value | p0 |
| F18 | Terminal power control period | p0 |
| F19 | Floating coefficient of power control constant value during terminal period | p0 |
| F20 | Terminal monthly electric energy control constant fluctuation coefficient | p0 |
| F21 | Terminal energy rate period and rate number | p0 |
| F22 | Terminal electricity rate | p0 |
| F23 | Terminal fee reminder alarm parameters | p0 |
| F24 | Backup |  |
| Group 4 |  |  |
| F25 | Basic parameters of measurement points | Measurement point number |
| F26 | Measurement point limit parameters | Measurement point number |
| F27 | Measure copper and iron loss parameters at measurement points | Measurement point number |
| F28 | Measurement point power factor segmented limit | Measurement point number |
| F29 | Local energy meter display number at the terminal | Measurement point number |
| F30 | Centralized meter reading stop/start reading setting in the terminal area | Measurement point number |
| F31 | Carrier from node affiliated node address | Measurement point number |
| F31～F32 | Backup |  |
| Group 5 |  |  |
| F33 | Terminal meter reading operation parameter settings | p0 |
Table 21 (Continued)
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F34 | Parameter settings for the downstream communication module of the concentrator | p0 |
| F35 | Key households for centralized meter reading in the terminal area | p0 |
| F36 | Terminal uplink communication traffic threshold setting | p0 |
| F37 | Terminal level communication parameters | p0 |
| F38 | Type 1 data configuration settings (within the supported Type 1 data configurations of the terminal) | p0 |
| F39 | Type 2 data configuration settings (within the supported Type 2 data configurations of the terminal) | p0 |
| F40 | Backup |  |
| Group 6 |  |  |
| F41 | Time period power control set value | Total group number |
| F42 | Factory rest power control parameters | Total group number |
| F43 | Power calculation slip time for power control | Total group number |
| F44 | Business report suspension control parameters | Total group number |
| F45 | Power control cycle setting | Total group number |
| F46 | Monthly electricity control set value | Total group number |
| F47 | Purchase electricity (cost) control parameters | Total group number |
| F48 | Electronic control cycle setting | Total group number |
| Group 7 |  |  |
| F49 | Power control alarm time | Control rounds |
| F50～F56 | Backup |  |
| Group 8 |  |  |
| F57 | Terminal sound alarm allows/prohibits setting | p0 |
| F58 | Terminal automatic power protection parameters | p0 |
| F59 | Setting of abnormal discrimination threshold for electric energy meter | p0 |
| F60 | Harmonic limit | p0 |
| F61 | DC analog input parameters | p0 |
| F62～F64 | Backup |  |
| Group 9 |  |  |
| F65 | Task setting for timed reporting of Class 1 data | Task number |
| F66 | Task settings for timed reporting of two types of data | Task number |
| F67 | Start/stop settings for timed reporting of Class 1 data tasks | Task number |
| F68 | Set up the start/stop of two types of data tasks for scheduled reporting | Task number |
| F69～F72 | Backup |  |
| Group 10 |  |  |
| F73 | Capacitor parameters | Measurement point number |
| F74 | Operating parameters for capacitor switching | Measurement point number |
Table 21 (Continued)
|  |  |  |
| --- | --- | --- |
| Fn | Name and Description | pn |
| F75 | Capacitor protection parameters | Measurement point number |
| F76 | Capacitor switching control method | Measurement point number |
| F77～F80 | Backup |  |
| Group 11 |  |  |
| F81 | DC analog variable ratio | DC analog port number |
| F82 | DC analog limit value | DC analog port number |
| F83 | DC analog freezing parameter | DC analog port number |
| F84～F88 | Backup |  |
| F89 | Terminal logical address | p0 |
| F90 | Set wireless communication parameters | p0 |
| F91 | Terminal geographic location information | p0 |
| F92～F149 | Backup |  |
| F150 | Measurement point status |  |
| F151～F248 | Backup |  |
5.5.1.3 **Fn**The format of the data unit
5.5.1.3.1 **F1：**Communication parameter settings for terminal uplink communication port
The data unit format is shown in Table 22:
Table 22 Format of communication parameter settings data unit for uplink communication port
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Terminal data transmission delay time RTS | BIN | 20ms | 1 |
| The terminal, as the starting station, is allowed to send transmission delay time | BIN | min | 1 |
| The timeout and retransmission times for terminal waiting for slave station response | BIN | Second, second | 2 |
| Flag for communication service (CON=1) that requires confirmation from the main station | BS8 |  | 1 |
| cardiac cycle | BIN | min | 1 |
The terminal, as the starting station, is allowed to send transmission delay time: specific instructions are the same as "Allow transmission delay time" in 4.3.4.6.4 of this section.
The timeout and retransmission times for terminal waiting for slave station response are shown in the format of Figure 20:
|  |  |  |
| --- | --- | --- |
| D7～D6 | D5～D4 | D3～D0 |
| Confirm timeout (unit: seconds) |
| spare | retransmission count | Confirm timeout (unit: seconds) |
Figure 20 Format of timeout and resend times
The timeout time for the terminal to wait for the response from the slave station is composed of the first byte D0-D7 and the second byte D0-D3 in the above figure, representing the timeout time range of 0-4095 seconds, for the terminal to determine the timeout of the slave station response frame.
The number of retransmissions is composed of the second byte D4 to D5, with a value range of 0 to 3. A value of 0 indicates that retransmissions are not allowed.
The flag for communication services (CON=1) that require confirmation from the main station: represented by bits, set to "1": the terminal requires confirmation from the main station, set to "0": not required, the corresponding communication services are defined as follows:
a) D0: Automatic reporting of Class 1 data,
b) D1: Automatic reporting of Class 2 data,
c) D2: Automatic reporting of Class 3 data,
d) D3-D7: Backup.
5.5.1.3.2 **F2：**Wireless relay forwarding settings for terminal uplink communication port
The data unit format is shown in Table 23:
Table 23 Format of uplink communication wireless relay forwarding setting data unit
|  |  |
| --- | --- |
| Data content | byte count |
| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| Allow/Prohibit | Number of forwarded terminal addresses n | 1 |
| Forwarded terminal address i (i=1~n) | 2\*n |
a) Allow/Prohibit: D7 in the first byte indicates whether terminal forwarding is allowed or prohibited. Set "0" to prohibit, set "1" to allow.
b) The number of forwarded terminal addresses n: represented by the D0-D6 bits of the first byte, with a numerical range of 0-16.
c) Forwarded terminal address: Each address is 2 bytes and has the same definition as terminal address A2, as described in 4.3.3.4.3 of this section.
5.5.1.3.3 **F3：**main site**IP**Address and Port
The data unit format is shown in Table 24:
Table 24: Main Station**IP**Address and Port Data Unit Format
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| IP address segment 1 | BIN | 1 | primary |
| IP address segment 2 | BIN | 1 |
| IP address segment 3 | BIN | 1 |
| IP address 4 segments | BIN | 1 |
| Port address | BIN | 2 |
| Data content | data format | Byte count | Instructions |
| IP address segment 1 | BIN | 1 | spare |
| IP address segment 2 | BIN | 1 |
| IP address segment 3 | BIN | 1 |
| IP address 4 segments | BIN | 1 |
| Port address | BIN | 2 |
| APN | ASCII | 16 |  |
This section of ASCII characters refers to characters defined by the "US ASCII" (i.e. "ISO646 US") character set. Double byte characters are not currently considered. When sending ASCII characters, they are sent in the literal order of the string, from left to right, with the leftmost character sent first. If the length of the string is less than the required length in the standard, add 0H to the subsequent bytes.
5.5.1.3.4 **F4：**Main station phone number and SMS center number
The data unit format is shown in Table 25:
Table 25 Format of Main Station Telephone and SMS Number Data Units
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | byte count | Explanation |
| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| Z0 | Z1 | BIN | 1 | Main station phone number Or main station mobile phone number |
| Z2 | Z3 | BIN | 1 |
| Z4 | Z5 | BIN | 1 |
| Z6 | Z7 | BIN | 1 |
| Z8 | Z9 | BIN | 1 |
| Z10 | Z11 | BIN | 1 |
| Z12 | Z13 | BIN | 1 |
| Z14 | Z15 | BIN | 1 |
| SM0 | SM1 | BIN | 1 | SMS center number |
| SM2 | SM3 | BIN | 1 |
| SM4 | SM5 | BIN | 1 |
| SM6 | SM7 | BIN | 1 |
| SM8 | SM9 | BIN | 1 |
| SM10 | SM11 | BIN | 1 |
| SM12 | SM13 | BIN | 1 |
| SM14 | SM15 | BIN | 1 |
a) Ordinary telephone channel: The first 8 bytes are valid, representing a 16 bit telephone number, and the last 8 bytes are invalid. The data range for each number is 0 to B: 0 to 9, representing telephone numbers 0 to 9; A is "," representing dialing pause (delay); B is "#".
b) GSM/CDMA channel: The first 8 bytes represent the mobile phone number of the main station, and the last 8 bytes represent the phone number of the short message service center.
c) Z0 to Z15 correspond to the first to last digits of the phone number, and the remaining unfilled part should be filled with FH.
5.5.1.3.5 **F5：**Terminal uplink communication message authentication parameter settings
The data unit format is shown in Table 26:
Table 26 Format of data unit for uplink communication message authentication parameter settings
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Message authentication scheme number | BIN | 1 |
| Message authentication scheme parameters | BIN | 2 |
Message authentication scheme number: used to represent various message authentication schemes agreed upon by the system, with a value range of 0-255, where 0 represents no authentication, 255 represents a dedicated Hardware authentication scheme, and 1-254 represents various software authentication schemes.
5.5.1.3.6 **F6：**Terminal group address setting
The data unit format is shown in Table 27:
Table 27 Data Unit Format for Terminal Group Address Setting
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Terminal group address 1 | BIN | 2 |
| Terminal group address 2 | BIN | 2 |
| …… | …… | …… |
| Terminal group address 8 | BIN | 2 |
The group address consists of 2 bytes, and each terminal can set 8 group addresses. When the group address is 0, it means that no group address is set.
5.5.1.3.7 **F7：**terminal**IP**Address and Port
The data unit format is shown in Table 28:
Table 28 Terminal**IP**And port data unit format
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| Terminal IP address segment 1 | BIN | 1 | IP address |
| Terminal IP address segment 2 | BIN | 1 |
| Terminal IP address segment 3 | BIN | 1 |
| Terminal P address segment 4 | BIN | 1 |
| Subnet mask address segment 1 | BIN | 1 | subnet mask |
| Subnet mask address 2 segments | BIN | 1 |
| Subnet mask address 3 segments | BIN | 1 |
| Subnet mask address 4 segments | BIN | 1 |
| Data content | data format | Byte count | Instructions |
| Gateway Address segment 1 | BIN | 1 | Gateway |
| Gateway Address Segment 2 | BIN | 1 |
| Gateway Address 3 Segment | BIN | 1 |
| Gateway Address Segment 4 | BIN | 1 |
| Proxy type | BIN | 1 | proxy server |
| Proxy server address segment 1 | BIN | 1 |
| Proxy server address segment 2 | BIN | 1 |
| Proxy server address segment 3 | BIN | 1 |
| Proxy server address segment 4 | BIN | 1 |
| Proxy server port | BIN | 2 |
| Proxy server connection method | BIN | 1 |
| Username length m | BIN | 1 |
| Username | ASCII | m |
| Password length n | BIN | 1 |
| password | ASCII | n |
| Terminal listening port | BIN | 2 |  |
a) Proxy type: numerical range 0-3, sequentially representing: no proxy used, httpconnect proxy, SOCKS4 proxy, SOCKS5 proxy.
b) Proxy server connection method: numerical range from 0 to 1, sequentially indicating: no verification required, username/password required.
c) Username length m: The numerical range is 0-20. When it is 0, it means there is no username, and when it is non-zero, it means that the connection method requires username verification.
d) Password length n: The numerical range is 0-20. When it is 0, it indicates no password, and when it is non-zero, it indicates that the connection method requires password verification.
5.5.1.3.8 **F8：**Terminal uplink communication working mode**（**Ethernet private network or virtual private network**）**
The data unit format is shown in Table 29:
Table 29 Data Unit Format for Ethernet and Virtual Network Working Mode Settings
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Data content | data format | unit | Byte count | Instructions |
| Working mode | BS8 |  | 1 |  |
| Permanent online, time slot online mode redialing interval | BIN | second | 2 | In client mode |
| Passive activation mode redial frequency | BIN | time | 1 |
| Passive activation mode with continuous no communication and automatic disconnection time | BIN | min | 1 |
| Time slot online mode allows online time slot flags | BS24 |  | 3 |
a) Working mode:
1) D7: Represent TCP/UDP by bit, set "0" to TCP; Set '1' to UDP.
2) D6: Backup.
3) D5-D4: Encoding represents the three working modes of the terminal, with a value range of 0-2 indicating mixed mode, client mode, and server mode in sequence. The specific explanation is as follows:
(1) Mixed mode: The terminal can receive connection requests initiated by other network nodes without establishing any network connections, and can also trigger connection actions based on specific conditions to actively connect to the main station. Active connection to the main station refers to actively connecting to the server IP and port specified in section 5.5.1.3.3 "F3: Main Station IP Address and Port".
(2) Client mode: Actively connect to the main station under specific conditions.
(3) Server mode: Wait for other network nodes to actively connect to the terminal.
4) D3-D2: Backup.
5) D1~D0: Encode three online modes when the terminal operates in client mode, with values ranging from 1 to 3 representing permanent online mode, passive activation mode, and time slot online mode in sequence.
(1) Permanent online mode: The terminal actively connects to the main station after being powered on.
(2) Passive activation mode: The terminal waits for the activation information from the main station and actively connects to the main station after receiving the activation information.
(3) Time slot online mode: The terminal actively connects to the main station based on the allowed online time slot set by the main station.
b) Permanent online and time slot online mode redialing interval: ranging from 0 to 65535. When the terminal works in permanent online mode and loses connection to the main station due to disconnection, the terminal waits for the time interval set by the "redialing interval" and automatically connects to the main station; If the interval time has not expired, the terminal will not initiate a connection with the main station unless there is external intervention.
a) Passive activation mode redial frequency: ranging from 0 to 255. When the terminal operates in passive activation mode and is activated, it actively connects to the main station. If the connection fails continuously after the set number of "redials", the terminal stops connecting and waits for the next activation.
b) Passive activation mode continuous no communication automatic disconnection time: ranging from 0 to 255. When the terminal operates in passive activation mode and successfully connects to the main station, if the continuous no communication time of the terminal exceeds the set value (passive activation mode continuous no communication automatic disconnection time), the terminal will automatically disconnect and wait for the next activation.
c) The online time slot mode allows online time slot flags: D0-D23 correspond in bit order to 0-23, with "1" indicating the allowed online time slot and "0" indicating the prohibited online time slot. When the set values of adjacent time slots are the same, they are merged into one long time slot.
5.5.1.3.9 **F9：**Terminal event recording configuration settings
The data unit format is shown in Table 30:
Table 30: Data Unit Format for Terminal Event Record Configuration Settings
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Event record valid flag | BS64 | 8 |
| Event Importance Level Indicator | BS64 | 8 |
a) Event record valid flag bits: D0-D63 are aligned in order to represent the events defined by event codes ERC1-ERC64. Setting "1" requires recording the alarm events corresponding to this bit; Set '0': No record required.
b) The event importance level flag bits: D0-D63 are aligned in order to represent the events defined by event codes ERC1-ERC64. Setting "1" indicates that the alarm event corresponding to this bit is an important event. After the event occurs, if the channel has the conditions for active reporting, the event record should be actively reported. If the conditions for active reporting are not met, it should be reported through the ACD bit; Set "0": The alarm event corresponding to this bit is a general event, and after the event occurs, only event recording is required.
5.5.1.3.10 **F10：**Terminal energy meter**/**Configuration parameters of communication sampling device
The data unit format is shown in Table 31:
Table 31 Terminal Energy Meter**/**Format of Configuration Data Unit for Cross Procurement Equipment
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Explanation |
| The number of electric energy meters/AC sampling devices configured this time is n | BIN | 2 |  |
| Electric energy meter/AC sampling device serial number | BIN | 2 | The first energy meter in this configuration/ Communication sampling device |
| Measurement point number | BIN | 2 |
| Communication speed and port number | BIN | 1 |
| Communication Protocol type | BIN | 1 |
| Mailing Address | Refer to Appendix A.12 | 6 |
| Communication password | BIN | 6 |
| Number of electricity rates | BS8 | 1 |
| Number of integer and decimal places of active energy indication | BS8 | 1 |
| Communication address of the collector to which it belongs | Refer to Appendix A.12 | 6 |
| User Category Number and User Subclass Number | BS8 | 1 |
| …… | …… | …… | …… |
| Electric energy meter/AC sampling device serial number | BIN | 2 | The nth energy meter in this configuration/ Communication sampling device |
| Measurement point number | BIN | 2 |
| Communication speed and communication port number | BIN | 1 |
| Communication Protocol type | BIN | 1 |
| Mailing Address | Refer to Appendix A.12 | 6 |
| Communication password | BIN | 6 |
Table 31 (Continued)
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Explanation |
| Number of electricity rates | BS8 | 1 | The nth energy meter in this configuration/ Communication sampling device |
| Number of integer and decimal places of active energy indication | BS8 | 1 |
| Communication address of the collector to which it belongs | Refer to Appendix A.12 | 6 |
| User Category Number and User Subclass Number | BS8 | 1 |
a) The number of electric energy meters/AC sampling devices configured this time is n, with a numerical range of 0 to 2040.
b) Electric energy meter/AC sampling device serial number: numerical range 1-2040.
c) Measurement point number: numerical range 0-2040. If it is "0", it means that the electric energy meter/AC sampling device of this number does not point to any measurement point and is "deleted".
d) Communication speed and communication port number:
1) D7-D5 encoding represents the communication baud rate between the energy meter, AC sampling device, and terminal, with 1-7 representing 600, 1200, 2400, 4800, 7200, 9600, and 19200 in sequence; 0: indicates that there is no need to set or use the default. For example, when the interface and channel type of this communication port number are 2 (i.e. this port is connected to the narrowband low-voltage carrier communication module through a serial interface, see relevant content in 5.9.2.4.2 of this section), this value is meaningless and set to 0. The actual communication rate used is executed according to the setting in 5.5.1.3.32 of this section.
2) The D4-D0 encoding represents the terminal communication port number corresponding to the connection between the electric energy meter, AC sampling device, and terminal. The numerical range is 1-31, and other values are invalid.
e) Communication Protocol type: numerical range 0-255, where 0 indicates that the terminal does not need to read the meter/AC sampling device of this serial number; 1：DL/T 645—1997.； 2: Communication sampling device communication Protocol; 30：DL/T 645—2007； 31: "Serial interface connection narrowband low-voltage carrier communication module" interface Protocol; Other: Backup.
f) Communication address: numerical range 0~99999999999.
g) Communication password: The password used for communication between the terminal and the energy meter.
h) Number of electricity rates
1) D7-D4: Backup.
2) D3-D0: Encode the number of electricity rates at measurement points for communication access, with a numerical range of 1-12.
i) Number of integer and decimal places of active energy indication:
1) D7-D4: Backup
2) D3-D2: The number of integer bits encoding the active energy reading of the communication access energy meter, with a numerical range of 0-3 representing 4-7 integers in sequence.
3) D1~D0: The code represents the number of decimal places in the active energy reading of the communication access energy meter, with a numerical range of 0~3 representing 1~4 decimal places in sequence.
j) Communication address of the collector: numerical range 0~999999999999. If it is "0", it means that this energy meter is not connected to the terminal (or "substation concentrator") through the collector, but directly connected to the terminal (or "substation concentrator").
k) User Category Number and User Subclass Number:
1) D7-D4: The code represents the user category number to which this energy meter belongs, with a numerical range of 0-15, sequentially representing 16 user category numbers.
2) D3-D0: The code represents the user sub category number to which this energy meter belongs, with a numerical range of 0-15, sequentially indicating the configuration of 16 sets of Class 1 and Class 2 data items (which should be within the supported Class 1 and Class 2 data configuration range of the terminal).
5.5.1.3.11 **F11：**Terminal pulse configuration parameters
The data unit format is shown in Table 32:
Table 32 Format of Terminal Pulse Configuration Parameter Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| The number of pulse configurations for this time is n | BIN | 1 |  |
| Pulse input port number | BIN | 1 | The first pulse of this configuration |
| Measurement point number | BIN | 1 |
| Pulse attribute | BS8 | 1 |
| Meter constant k | BIN | 2 |
| …… | …… | …… | …… |
| Pulse input port number | BIN | 1 | The nth pulse in this configuration |
| Measurement point number | BIN | 1 |
| Pulse attribute | BS8 | 1 |
| Meter constant k | BIN | 2 |
a) The number of pulse configurations for this time is n, with a numerical range of 0-64.
b) Pulse input port number: The pulse input port number of the pulse access terminal, with a numerical range of 1 to 64.
c) Measurement point number: numerical range 0-64. If it is "0", it means that the pulse of this port does not point to any measurement point and is "deleted".
d) Pulse attribute: D0-D1 encoding represents pulse attribute, with values 0-3 representing forward active power, forward reactive power, reverse active power, and reverse reactive power in sequence, and D2-D7 as backup.
5.5.1.3.12 **F12：**Terminal state input parameters
The data unit format is shown in Table 33:
Table 33 Format of Input Parameter Data Unit for Terminal State Variables
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Status variable access flag bit (corresponding to 1-8 status variables) | BS8 | 1 |
| State variable attribute flag (corresponding to 1-8 state variables) | BS8 | 1 |
a) Status input flag bits: D0-D7 are aligned in order to indicate the 1st to 8th channels of status input. Setting "1" means connected, and setting "0" means not connected.
b) Status attribute flag bits: D0 to D7 are aligned in order to represent the 1st to 8th channels of status input, with the "1" normally open contact set. Set "0": normally closed contact.
5.5.1.3.13 **F13：**Terminal voltage**/**Current analog configuration parameters
The data unit format is shown in Table 34:
Table 34 Format of Terminal AC Analog Configuration Parameter Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| The number of analog voltage/current configuration paths for this time is n | BIN | 1 | This configuration |
| Voltage/current analog input port number | BIN | 1 | The first configuration of this time Voltage/current analog quantity |
| Measurement point number | BIN | 1 |
| Voltage/current analog attribute | BS8 | 1 |
Table 34 (Continued)
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| …… | …… | …… | …… |
| Voltage/current analog input port number | BIN | 1 | The nth channel of this configuration Voltage/current analog quantity |
| Measurement point number | BIN | 1 |
| Voltage/current analog attribute | BS8 | 1 |
a) The number of channels for voltage/current analog configuration in this case is n, with a numerical range of 0-64.
b) Voltage/current analog input port number: The analog input port number of the voltage/current analog input terminal, with a numerical range of 1-64.
c) Measurement point number: numerical range 0-64. If it is "0", it means that the voltage/current analog quantity of this port does not point to any measurement point and is "deleted".
d) Voltage/current analog attribute: D0-D2 encoding represents the voltage/current analog attribute, with values 0-5 representing A-phase voltage, B-phase voltage, C-phase voltage, A-phase current, B-phase current, C-phase current in sequence. Other values are invalid, and D3-D7 are reserved.
5.5.1.3.14 **F14：**Terminal total group configuration parameters
The data unit format is shown in Table 35:
Table 35 Data Unit Format for Terminal Total Group Configuration Parameters
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| The total configuration quantity for this group is n | BIN | 1 |  |
| Total group number | BIN | 1 | The first total group of this configuration |
| The total number of measurement points in the group m1 | BIN | 1 |
| The first measurement point number and total mark | BS8 | 1 |
| …… | …… | …… |
| Measurement point number m1 and total mark | BS8 | 1 |
| …… | …… | …… | …… |
| Total group number | BIN | 1 | The nth total group in this configuration |
| The total number of measurement points in the group is mn | BIN | 1 |
| The first measurement point number and total mark | BS8 | 1 |
| …… | …… | …… |
| The mnth measurement point number and total marker | BS8 | 1 |
a) The total configuration quantity n for this batch is within the range of 1 to 8.
b) Total group number: numerical range 1 to 8.
c) The number of measurement points m1 in the total sum group is within the range of 0-64. If it is "0", it means that there are no measurement points in this total sum group that need to participate in the total sum, and they have been "deleted".
d) Measurement point number and total mark:
1) D0-D5 encoding represents 0-63, corresponding to the 1st to 64th measurement point numbers in sequence.
2) D6 represents the positive or negative active/reactive power of the measurement point, and the sign of active/reactive energy participating in the total sum. Set "0": positive; Set "1": Reverse.
3) D7 represents the operator flag involved in the total addition operation; Set "0": "Add" operation; Set "1": "Subtract" operation.
5.5.1.3.15 **F15：**Parameter setting for differential over limit event of active total electrical energy
The data unit format is shown in Table 36:
Table 36 Data Unit Format for Parameter Setting of Differential Over limit Events in Active Total Energy
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Data content | data format | unit | Byte count | Instructions |
| The number of active total electric energy differential group configurations for this time is n | BIN |  | 1 |  |
| Differential group number of active total electric energy | BIN |  | 1 | Group 1 |
| Total group number for comparison | BIN |  | 1 |
| Reference Total Group Number | BIN |  | 1 |
| Time intervals and comparison methods for participating in differential electric energy | BS8 |  | 1 |
| Differential over limit relative deviation value | BIN | ％ | 1 |
| Differential over limit absolute deviation value | See Appendix A.3 | kWh | 4 |
| …… | …… |  | …… | …… |
| Differential group number of active total electric energy | BIN |  | 1 | Group n |
| Total group number for comparison | BIN |  | 1 |
| Reference Total Group Number | BIN |  | 1 |
| Time intervals and comparison methods for participating in differential electric energy | BS8 |  | 1 |
| Differential over limit relative deviation value | BIN | ％ | 1 |
| Differential over limit absolute deviation value | See Appendix A.3 | kWh | 4 |
a) The number of configurations for the differential group of secondary active total electric energy is n, with a numerical range of 1 to 8.
b) Differential group number of active total electric energy: numerical range 1-8.
c) Comparison total sum group number, reference total sum group number: numerical range 0-8. If either of these two is "0", it means that there is no total sum group to be compared in this differential group, and it is "deleted".
d) The time interval and comparison method indicators of the electric energy involved in differential:
1) D0-D1 encoding represents the time span of electrical energy, with a value range of 0-2 indicating 60 minute electricity consumption, 30 minute electricity consumption, and 15 minute electricity consumption, respectively. Other values are invalid.
2) D7 represents the comparison method flag, set to "0": relative comparison, formula as shown in formula (1); Set "1": Absolute comparison, see formula (2) for the formula.
3) D2 to D6 are backup.
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
％ （1）
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
（2）
Where:
*Q* ——The total electrical energy of the comparison group;
*q* ——The total electrical energy of the reference group.
5.5.1.3.16 **F16：**Virtual private network username and password
The data unit format is shown in Table 37:
Table 37 Format of Virtual Private Network Username and Password Data Unit
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Virtual private network username | ASCII | 32 |
| Virtual Private Network Password | ASCII | 32 |
The above ASCII character definitions are the same as 5.5.1.3.3 in this section.
5.5.1.3.17 **F17：**Terminal stability value
The data unit format is shown in Table 38:
Table 38 Format of Terminal Stability Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Maintain stability value | See Appendix A.2 | kW | 2 |
5.5.1.3.18 **F18：**Terminal power control period
The data unit format is shown in Table 39:
Table 39 Data Unit Format for Terminal Power Control Period
|  |  |  |
| --- | --- | --- |
| Data content | data format | byte count |
| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| 1：30-2：00 | 1：00-1：30 | 0：30-1：00 | 0：00-0：30 | BS8 | The first byte |
| 3：30-4：00 | 3：00-3：30 | 2：30-3：00 | 2：00-2：30 | BS8 | Second byte |
| …… | …… | …… | …… | …… |  |
| 23：30-24：00 | 23：00-23：30 | 22：30-23：00 | 22：00-22：30 | BS8 | 12th byte |
a) Every half hour, four control states are represented by a two digit code: values from 0 to 3 sequentially indicate no control, control 1, control 2, and hold.
b) Application rules for control state identification: Continuous time units with the same control state identification represent the same control period; Continuous time units have different control state identifiers, representing adjacent time periods. Control 1 and Control 2 are used to distinguish continuous time periods with two different fixed values. When the control state identifier changes, it indicates that the previous control period ends and the next control period begins. For discontinuous control time periods, Control 1 or Control 2 can be used.
5.5.1.3.19 F19: Floating coefficient of power control constant value during terminal period
The data unit format is shown in Table 40:
Table 40 Format of Time Period Power Control Fixed Value Floating Coefficient Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Time period power control constant fluctuation coefficient | Refer to Appendix A.4 | ％ | 1 |
5.5.1.3.20 F20: Terminal monthly electric energy control constant fluctuation coefficient
The data unit format is shown in Table 41:
Table 41 Format of Floating Coefficient Data Unit for Monthly Electricity Control Values
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Floating coefficient of monthly electric energy control value | Refer to Appendix A.4 | ％ | 1 |
5.5.1.3.21 F21: Terminal Energy Rate Period and Rate Number
The data unit format is shown in Table 42:
Table 42 Format of Data Units for Electricity Rate Periods and Rate Numbers
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Rate number during the period of 0:00 to 0:30 | BIN | 1 |
| Rate number during the period of 0:30-1:00 | BIN | 1 |
| …… | …… | …… |
| Rate code for 23:00-23:30 time slot | BIN | 1 |
| Rate code for 23:30-00:00 time slot | BIN | 1 |
| rate number | BIN | 1 |
a) Every 30 minutes is a time period, and the rate numbers for each time period range from 0 to 11, representing rates 1 to 12 in sequence. Other values are invalid.
b) Rate number: Value range 1-12, invalid for others.
5.5.1.3.22 F22: Terminal Energy Rate
The data unit format is shown in Table 43:
Table 43 Format of Terminal Electricity Rate Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Rate number M | BIN | individual | 1 |
| First rate | See Appendix A.3 | Li/Yuan | 4 |
| Second rate | See Appendix A.3 | Li/Yuan | 4 |
| …… | …… | …… | …… |
| M-rate | See Appendix A.3 | Li/Yuan | 4 |
5.5.1.3.23 F23: Terminal payment reminder alarm parameter
The data unit format is shown in Table 44:
Table 44 Data Unit Format for Terminal Expense Reminder Alarm Parameters
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Reminder alarm permission/prohibition flag | BS24 | 3 |
D0-D23 are arranged in sequence to represent 0-23 points, with each point corresponding to 1 hour. Setting "1" indicates an alarm, while setting "0" indicates no alarm. For example, D0=1 indicates an alarm from 0:00 to 1:00.
5.5.1.3.24 F25: Basic parameters of measurement points
The data unit format is shown in Table 45:
Table 45 Format of Basic Parameter Data Units for Measurement Points
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Voltage Transformer Ratio | BIN |  | 2 |
| Current transformer multiplier ratio | BIN |  | 2 |
Table 45 (Continued)
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Rated voltage | Refer to Appendix A.7 | V | 2 |
| rated current | See Appendix A.22 | A | 1 |
| Rated load | See Appendix A.23 | kVA | 3 |
| Power wiring method | BS8 |  | 1 |
Power wiring method:
a) D0-D1 encoding represents the power supply wiring method of the measurement point, with values 1-3 indicating three-phase three wire, three-phase four wire, single-phase meter, and 0 indicating backup;
b) The D2-D3 encoding represents the single-phase meter wiring phase, and the values 0-3 represent uncertain, A-phase, B-phase, and C-phase in sequence;
c) D4 to D7 are on standby.
5.5.1.3.25 F26: Measurement point limit parameter
The data unit format is shown in Table 46:
Table 46 Format of Measurement Point Limit Parameter Data Unit
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Data content | data format | unit | Byte count | Instructions |
| Voltage qualified upper limit | Refer to Appendix A.7 | V | 2 | Voltage qualification rate discrimination parameters |
| Voltage qualified lower limit | Refer to Appendix A.7 | V | 2 |
| Voltage phase failure threshold | Refer to Appendix A.7 | V | 2 |
| Voltage upper limit (overvoltage threshold) | Refer to Appendix A.7 | V | 2 | Overvoltage discrimination parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Voltage lower limit (undervoltage threshold) | Refer to Appendix A.7 | V | 2 | Under voltage discrimination parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Upper limit of phase current (overcurrent threshold) | See Appendix A.25 | A | 3 | Overcurrent discrimination parameter |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Upper limit of phase current (rated current threshold) | See Appendix A.25 | A | 3 | Parameters for distinguishing over rated current |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Zero sequence current upper limit | See Appendix A.25 | A | 3 | Zero sequence current over limit discrimination parameter |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Upper limit of apparent power | See Appendix A.23 | kVA | 3 | The apparent power exceeds the upper limit Discriminant parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
Table 46 (Continued)
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Data content | data format | unit | Byte count | Instructions |
| Upper limit of apparent power | See Appendix A.23 | kVA | 3 | The apparent power exceeds the upper limit Discriminant parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Three phase voltage imbalance limit | See Appendix A.5 | ％ | 2 | Three phase voltage imbalance exceeds the limit Discriminant parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Three phase current imbalance limit | See Appendix A.5 | ％ | 2 | Three phase current imbalance exceeds the limit Discriminant parameters |
| Exceeding the limit duration | BIN | min | 1 |
| Over limit recovery coefficient | See Appendix A.5 | ％ | 2 |
| Continuous voltage loss time limit | BIN | min | 1 |  |
a) Over limit duration: refers to the time that the monitored value remains in an over limit state after exceeding the limit.
b) Exceeding the limit recovery coefficient: refers to the percentage of the monitored value that recovers from exceeding the limit to within the limit.
5.5.1.3.26 F27: Measurement point copper loss and iron loss parameters
The data unit format is shown in Table 47:
Table 47 Data Unit Format for Copper and Iron Loss Parameters at Measurement Points
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| A-phase resistance RA | See Appendix A.26 | Ω | 2 |
| Phase A reactance XA | See Appendix A.26 | Ω | 2 |
| A-phase conductivity GA | See Appendix A.26 | S | 2 |
| A-phase electro nano BA | See Appendix A.26 | S | 2 |
| B-phase resistance RB | See Appendix A.26 | Ω | 2 |
| B-phase reactance XB | See Appendix A.26 | Ω | 2 |
| B-phase conductivity GB | See Appendix A.26 | S | 2 |
| B-phase electrospinning BB | See Appendix A.26 | S | 2 |
| C-phase resistor RC | See Appendix A.26 | Ω | 2 |
| C-phase reactance XC | See Appendix A.26 | Ω | 2 |
| C-phase conductivity GC | See Appendix A.26 | S | 2 |
| C-phase Nano BC | See Appendix A.26 | S | 2 |
5.5.1.3.27 F28: Measurement point power factor segmented limit
The data unit format is shown in Table 48:
Table 48 Data Unit Format for Segmented Limit Values of Power Factor at Measurement Points
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Power factor segmentation limit 1 | See Appendix A.5 | ％ | 2 |
| Power factor segmentation limit 2 | See Appendix A.5 | ％ | 2 |
5.5.1.3.28 F29: Terminal local energy meter display number
The data unit format is shown in Table 49:
Table 49 Format of Display Number Data Unit for Local Energy Meter at Terminal 49
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Local energy meter display number at the terminal | ASCII | 12 |
5.5.1.3.29 F30: Centralized meter reading stop/start reading setting in the substation area
The data unit format is shown in Table 50:
Table 50: Centralized Meter Reading and Stop Reading in District**/**Set the format of the data unit for data copying
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Centralized meter reading stop/start reading setting in the Taiwan area | BIN | 1 |
Centralized meter reading stop/start reading setting in the station area: The numerical range is 0-1, where "1" indicates stop reading and "0" indicates no stop reading (start reading).
5.5.1.3.30 F31: Dependent node address from node
The data unit format is shown in Table 51:
Table 51: Format of Address Data Units for Affiliated Nodes from Nodes
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| The number of subordinate node addresses set this time is n (n ≤ 20) | BIN | 1 |
| The first subordinate node address from the node | Refer to Appendix A.12 | 6 |
| …… | …… | …… |
| The nth subordinate node address from the node | Refer to Appendix A.12 | 6 |
5.5.1.3.31 F33: Terminal Meter Reading Operation Parameter Settings
The data unit format is shown in Table 52:
Table 52 Data Unit Format for Terminal Meter Reading Operation Parameter Settings
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| The number of parameter blocks set this time is n | BIN | 1 |  |
| Terminal communication port number | BIN | 1 | This setting The first parameter block |
| Centralized meter reading operation control word in the station area | BS16 | 2 |
| Meter reading date - date | BS32 | 4 |
| Meter reading date time | Refer to Appendix A.19 | 2 |
| Meter reading interval time | BIN | 1 |
| Broadcast the calibration time for the electricity meter | Refer to Appendix A.18 | 3 |
| Number of allowed meter reading periods m (0 ≤ m ≤ 24) | BIN | 1 |
| The start time of the first allowed meter reading period | Refer to Appendix A.19 | 2 |
| The end time of the first allowed meter reading period | Refer to Appendix A.19 | 2 |
Table 52 (Continued)
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| …… | …… | …… |  |
| The start time of the mth allowed meter reading period | Refer to Appendix A.19 | 2 |
| The end time of the mth allowed meter reading period | Refer to Appendix A.19 | 2 |
| …… | …… | …… |  |
| Terminal communication port number | BIN | 1 | This setting The nth parameter block |
| Centralized meter reading operation control word in the station area | BS16 | 2 |
| Meter reading date - date | BS32 | 4 |
| Meter reading date time | Refer to Appendix A.19 | 2 |
| Meter reading interval time | BIN | 1 |
| Broadcast the calibration time for the electricity meter | Refer to Appendix A.18 | 3 |
| Number of allowed meter reading periods m (0 ≤ m ≤ 24) | BIN | 1 |
| The start time of the first allowed meter reading period | Refer to Appendix A.19 | 2 |
| The end time of the first allowed meter reading period | Refer to Appendix A.19 | 2 |
| …… | …… | …… |  |
| The start time of the mth allowed meter reading period | Refer to Appendix A.19 | 2 |
| The end time of the mth allowed meter reading period | Refer to Appendix A.19 | 2 |
a) The number of parameter blocks set this time is n, with a numerical range of 1 to 31.
b) Terminal communication port number: data range 1-31.
c) Centralized meter reading operation control word in the station area:
1) D15~D6 standby;
2) Setting D5 to "1" requires the terminal to read the "meter status word", while setting it to "0" does not require it;
3) Setting D4 to "1" requires the terminal to search for newly added or replaced electricity meters, while setting it to "0" does not require it;
4) Setting D3 to "1" requires the terminal to broadcast timing calibration to the electricity meter on a regular basis, while setting it to "0" does not require it;
5) Setting D2 to "1" requires the terminal to use broadcast freeze meter reading, while setting it to "0" does not require it;
6) Setting "1" on D1 requires the terminal to only copy key tables, while setting "0" requires the terminal to copy all tables;
7) Setting D0 to "1" does not allow automatic meter reading, and setting it to "0" requires the terminal to automatically read meters based on the meter reading time period.
d) Meter reading days include both date and time, where "date" is represented by 4-byte D0 to D30 arranged in sequence to indicate the 1st to 31st of each month. Setting "1" is valid, and setting "0" is invalid; Time "cannot conflict with" allowed meter reading period ", that is, it should fall within the allowed meter reading period.
e) The interval for terminal meter reading is the time interval for terminal Real-time meter reading, with a value range of 1-60. For 485 meter reading, the unit is minutes, and for carrier meter reading, the unit is hours.
f) Time for broadcasting the calibration of the electricity meter: When the current day is 0 o'clock, it indicates daily calibration.
5.5.1.3.32 F34: Parameter settings for downstream communication module of concentrator
The data unit format is shown in Table 53:
Table 53 Data Unit Format for Parameter Settings of Concentrator Downstream Communication Module
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | Byte count | Instructions |
| The number of parameter blocks set this time is n | BIN | 1 |  |
| Terminal communication port number | BIN | 1 | This setting The first parameter block |
| Communication control word with terminal interface end | BS8 | 1 |
| Communication rate (bps) corresponding to the terminal interface | BIN | 4 |
| …… | …… | …… |  |
| Terminal communication port number | BIN | 1 | This setting The nth parameter block |
| Communication control word with terminal interface end | BS8 | 1 |
| Communication rate (bps) corresponding to the terminal interface | BIN | 4 |
a) The number of parameter blocks set this time is n, with a numerical range of 1 to 31.
b) Terminal communication port number: data range 1-31.
c) The definition of communication control words with the terminal interface is shown in the figure.
5.5.1.3.33 F35: Setting of key households for centralized meter reading in the substation area
The data unit format is shown in Table 54:
Table 54 Data Unit Format for Key Household Settings of Centralized Meter Reading in District 54
|  |  |  |
| --- | --- | --- |
| Data content | data format | Byte count |
| Number of key households for centralized meter reading in Taiwan district n | BIN | 1 |
| Number of the first key household's electric energy meter/AC sampling device | BIN | 2 |
| …… | …… | …… |
| Number of electric energy meter/AC sampling device for the nth key household | BIN | 2 |
a) Number of key households for centralized meter reading in the station area n: numerical range 0-20. If it is "0", it indicates that there are no key households in this terminal.
b) Number of energy meters/AC sampling devices for key households: numerical range 1 to 2040.
5.5.1.3.34 F36: Terminal uplink communication traffic threshold setting
The data unit format is shown in Table 55:
Table 55 Format of Upstream Communication Traffic Data Unit for Terminals
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Monthly communication traffic threshold | BIN | byte | 4 |
——The monthly communication traffic threshold is 0, indicating that the system does not require terminal traffic control.
5.5.1.3.35 F37: Terminal level Unicom communication parameters
The data unit format is shown in Table 56:
Table 56 Format of Terminal Level Unicom Signal Parameter Data Unit
|  |  |  |  |
| --- | --- | --- | --- |
| Data content | data format | unit | Byte count |
| Terminal level Unicom communication port number | BIN |  | 1 |