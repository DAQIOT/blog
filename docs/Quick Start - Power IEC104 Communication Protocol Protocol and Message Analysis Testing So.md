<https://zhuanlan.zhihu.com/p/722253194>
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas
Introduction to Protocol 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/14fef480e96042dc.jpg)
[IEC104 Communication Protocol](https://zhida.zhihu.com/search?content_id=248622659&content_type=Article&match_order=1&q=IEC104%E9%80%9A%E8%AE%AF%E8%A7%84%E7%BA%A6&zhida_source=entity)It is an international standard widely used in industries such as electricity and urban rail transit.
2. Explanation of Professional Terminology
Remote pulse (electrical measurement): refers to a remote counting operation that accumulates the pulse signals emitted by a certain device on site in a periodic manner. In fact, remote pulse can also be seen as a telemetry method that is specifically defined to use pulse counting as a measurement method, and it is a type of telemetry. In the traditional sense, there is no mention of the term 'yao mai' in the Four Yao.
Four remote refers to: remote signaling, telemetry, remote control, and remote adjustment (setting points); Corresponding to digital input DI, analog input AI, digital output DO, and analog output AO respectively
The difference between single point and double point, taking remote signaling as an example, single point is to use one bit to identify a remote signaling quantity, such as switch position, and only collect one normally open auxiliary contact, with a value of 1 indicating closed position and 0 indicating open position; And the dual point needs to collect the positions of two auxiliary contacts that are normally open and normally closed. When the normally open point value is 1 and the normally closed point value is 0, that is, 10, it is considered that the switch is in the closed position; When the normally open point value is 0 and the normally closed point value is 1, i.e. 01, it is considered that the switch is in the split position; When both position values are 1 or 0, it is considered that the switch position cannot be determined. The same principle applies to remote control, where SPI represents the remote signaling status value. Single point remote signaling, 0 minutes and 1 combination; Two point remote signaling, 1 open and 2 close, with 0 and 3 in the intermediate state.
The main methods of telemetry uplink include timed active uplink (01H), response to total call uplink (14H), and over limit uplink (03H), and telemetry values are divided into normalized values, scaled values, and short floating-point numbers.
Each telemetry message. The main structure of its message remains unchanged, with the change being the transmission reason and type identification.
Normalized Value (NVA)
The range of values is [-1, 1]. Normalization is the process of mapping numbers greater than 1 to a space within 1, typically by dividing the actual value by the nominal value to obtain the normalized decimal. The specific representation can have F13 or F16 bits. Occupy 2 bytes.
Scaling Value (SVA), with a range of [-32768,~32767], which is a signed integer. Occupy 2 bytes. Its true value is the scale value multiplied by the number of decimal places, and the range and decimal position are fixed parameters. (Equivalent to a 16 bit signed integer)
Note: Normalized and scaled values are both two bytes. The highest bit of a high byte is the sign bit, where 0 represents a positive number and 1 represents a negative number. 15 data bits, positive numbers are the original code, negative numbers are the complement code.
Short floating-point number (R32-IEEE STD 754) is the representation of floating-point numbers in a computer, occupying 4 bytes
Dual transmission, information body elements can be constructed into different ASDUs using the same information object address, that is, single point information with or without time stamps.
The telemetry can be configured with up to 16384 units, the telemetry can be configured with up to 4096 units, the remote control can be configured with up to 256 units, and the remote pulse can be configured with up to 512 units.
Communication process between 3 104 master and slave stations
104 Communication process:
a, Establish a chain and initiate transmission
b, Whether to start confirmation (waiting for the start frame to return a if not confirmed)
c, Station Summoning
d, Answer all data
e, Answered 'No' (waiting for'd 'to end, returning'd' if not completed)
f, Is there a scheduled task
g, Remote control and adjustment
h, Time synchronization testing
i, timeout handler
j, Receive change data
k. S-FORM confirmation (confirmation completed, return to f)
4. Structure of IEC104 Protocol
The first byte: The startup character is a fixed hexadecimal number of 68H, with a decimal value of 104 (which exactly represents the 104 protocol) and a binary value of 0110 1000.
The second byte: APDU length. Note that APDU length does not include the 1-byte startup character and the 1-byte APDU length itself. Since only 1-byte represents the data length, its maximum value is 255 (2 ^ 8-1), so the maximum value is 255-2=253. Also, since APCI includes a 4-byte control field (1-4) in addition to these two bytes, the remaining ASDU (optional application service data unit) length is 253-4=249 bytes.
5 104 message frame classification
There are three frame formats for IEC104 Protocol: I-frame, U-frame, and S-frame
I-frames are information frames used for transmitting data, with a length greater than 6 bytes, and are considered long frames;
S frame is a confirmation frame used to confirm the received I frame, with a length of 6 bytes, and is a short frame;
The U-frame is a control frame used to control start/stop/test, with a length of 6 bytes and is a short frame;
5.1 U format:
An uncountable type of control function used to transmit control command messages. The U format APDU only contains APCI and has a frame length of 6 bytes. ）
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/85500e30eb6cc65c.jpg)
5.2 S format:
The monitoring function type of counting is used to transmit confirmation messages to the station end. The APDU in S format only contains APCI and has a frame length of 6 bytes. ）
Format
The frame content of the APDU in S format is as follows: 68 04 01 00 98 53. The first four bytes are fixed, and the last two bytes represent the receiving sequence number.
The combination of S-frames and I-frames is used for information confirmation. The main station and sub stations can send according to frequency, such as receiving 8 I-frames to answer one S-frame, or requesting to receive one I-frame to answer one S-frame.
5.3 I format:
Information transmission format type, used for transmitting messages containing information bodies and confirming information messages in the I-format of the other party. (APDU in I format includes APCI and ASDU)
I-frame is the core of 104, which includes ASDU. Data transmission belongs to I-frame, such as total call frame, sending correspondence message, electricity total call, remote control and other command issuance. Received data frames such as remote signaling, telemetry, remote pulse, SOE frames belong to I-frame.
6 Remote control process
Remote control is divided into direct control and selective control. Direct control actually removes the selection command and directly sends the execution command. Generally speaking, the protection of the pressure plate and the restoration of protection are directly controlled; The lifting and stopping of the measuring and controlling pressure plate, knife switch, and tap are optional controls.
The general process of selection control is as follows: the main station issues a selection command → the device responds with a selection confirmation message → the main station issues an execution command → the device responds with an execution confirmation message → the completion message is completed.
The general process of direct control is as follows: the main station issues an execution command → the device responds with an execution confirmation message → the completion message is completed.
Throughout the entire remote control process, it can be performed until the device confirms its execution
The format of the remote control command is as follows:
S/E is the selection/execution bit, 0 represents execution, 1 represents selection; QU represents the quality of remote control commands, 0 represents the determined remote control output mode within the controlled station, which is not selected by the control station, 1 represents the short pulse mode output, with the duration determined by the system parameters of the controlled station, 2 represents the long pulse mode output, with the duration determined by the system parameters of the controlled station, 3 represents the continuous pulse mode, and other values are not defined;
SCS represents single point remote control command status, 0 represents open/open, 1 represents closed/closed; DCS represents the dual point remote control command status, 1 represents open/open, 2 represents closed, 0 and 3 represent not allowed.
QU is generally 0, so single point remote control - remote control selection score: 0x80; Remote control execution or remote control revocation score: 0x00; Remote control selection: 0x81; Remote control selection or remote control cancellation: 0x01; Dual point remote control - remote control selection score: 0x81; Remote control execution or remote control revocation score: 0x01; Remote control selection: 0x82; Remote control selection or remote control cancellation: 0x02
7 Interaction Process
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/eadf005b2b011beb.jpg)
7.1 Step 1: First handshake (U-frame)
Send ->Activate Transmission Start:
68 (initiator) 04 (length) 07 (control domain)
00 00 00
Receive ->Confirm activation of transmission start:
68 (initiator) 04 (length) 0B (control domain)
00 00 00
7.2 Step 2: Total Summon, Summon YC, YX (Variable Length I-frame) Initialize and send the total summon at regular intervals
Send ->Call of Duty:
68 (initiator) 0E (length)
00 00 (sending sequence number, 2 bytes) 00 00 (receiving sequence number, 2 bytes) 64 (type identifier) 01 (variable structure qualifier) 06
00 (transmission reason, 2 bytes) 01 00 (public address, i.e. RTU station address, 2 bytes) 0000
00 (information body address, 3 bytes) 14 (QOI, distinguish between total call and group call, if it is a 2002 version base address without group call)
Receive ->S frames: (Record the received long frames, both parties can send them according to frequency. The text stipulates that a maximum of 8 frames of I frames can be received to answer one S frame, but we require receiving one frame of I frame to answer one S frame)
68 04 01 00 02 00:
Receive ->Call of Duty Confirmation (mirror image of the sent frame, except for different transmission reasons):
68 (initiator) 0E (length) 00
00 (send serial number, 2 bytes)
00 00 (receive serial number, 2 bytes)
64 (Type Identification) 01 (Variable Structure Qualifier)
07 00 (Reason for transmission, 2 bytes)
01 00 (public address, i.e. RTU station address, 2 bytes) 00
00 00 (Information Body Address, 3 bytes)
14 （QOI）
Send ->S frames record the received long frames, both parties can send according to frequency. The text stipulates that a maximum of 8 frames of I frames can be received to answer one S frame, but we require receiving one frame of I frame to answer one S frame
68 04 01 00 02 00
Receive ->YX frames: (taking type identifier 1 as an example)
68 (initiator)
1A (length)
02 00 (send sequence number, 2 bytes) 02 00 (receive sequence number, 2 bytes)
01 (Type identification, single point remote signaling)
04 (Variable structure qualifier, with 4 remote signaling uploads)
14 00 (transmission reason, 2 bytes, response to total call) 01 00
(Public address, i.e. RTU site address, 2 bytes) 03
00 00 (Information Body Address, 3 bytes, 3rd Telegram)
00 (remote signaling score)
05 00 00 (Information Body Address, 3 bytes, 5th Telegram) 00 (Telegram Division)
08 00 00 (Information Body Address, 3 bytes, Telegram No. 8) 01
(Yaoxinhe) 09 00 00
(Information body address, 3 bytes, remote signaling on the 9th) 00 (remote signaling component)
Send ->S frames:
68 04 01 00 04 00
Receive ->YX frames: (taking type identifier 3 as an example)
68 (initiator)
1E (length)
04 00 (send serial number, 2 bytes)
02 00 (receive serial number, 2 bytes) 03 (type identification, dual point remote signaling)
05 (Variable structure qualifier, with 5 remote signaling uploads) 14 00 (Reason for transmission, 2 bytes, responding to the total call)
01 00 (Public Address, i.e. RTU Station Address, 2 bytes) 01
00 00 (Information Body Address, 3 bytes, 1st Telegram) 02 (Telegram Union)
06 00 00 (Information Body Address, 3 bytes, 6th Telegram) 02 (Telegram Union)
0A 00 00 (Information Body Address, 3 bytes, 10th Telegram) 01 (Telegram Division)
0B 00 00 (Information Body Address, 3 bytes, 11th Telegram) 02 (Telegram Union)
0C 00 00 (Information Body Address, 3 bytes, 12th Telegram) 01 (Telegram Division)
Send ->S frames:
68 04 01 00 06 00
Reception ->YC frame: (taking type identifier 9 as an example)
68 (initiator)
13 (length)
06 00 (send serial number, 2 bytes) 02 00
(Received serial number, 2 bytes) 09
(Type identification, telemetry with quality description) 82 (Variable structure qualifier, with 2 consecutive telemetry)
14 00 (transmission reason, 2 bytes, response to total call) 01 00 (public address, i.e. RTU station address, 2 bytes)
01 07 00 (Information body address, 3 bytes, starting from telemetry 0 at 0x701) A1
10 (telemetry value 0x10A)
00 (Quality Description)
89 15 (telemetry value 0x1589)
00 (Quality Description)
Send ->S frames:
68 04 01 00 08 00
Receive ->End Total Summon Frame:
68 (initiator)
0E (length) 08 00
(Sending sequence number, 2 bytes) 02 00 (Receiving sequence number, 2 bytes)
64 (Type Identification) 01 (Variable Structure Qualifier) 0A 00
(Reason for transmission, 2 bytes) 01 00
(Public address, i.e. RTU site address, 2 bytes) 00
00 00 (Information Body Address, 3 bytes)
14（QOI）
Send ->S frames:
68 04 01 00 0A 00
7.3 Step 2: Send the correspondence message \* \* (By setting the "time interval" unit in the RTU parameter table to minutes, the default is around 20 minutes.) )\*\*
Send ->Timing command:
68 (initiator) 14 (length)
02 00 (sending sequence number, 2 bytes) 0A 00 (receiving sequence number, 2 bytes) 67 (type identifier) 01 (variable structure qualifier) 06
00 (transmission reason, 2 bytes) 01 00 (public address, i.e. RTU station address, 2 bytes) 0000
00 (Information Body Address, 3 bytes) 01 (Millisecond Low Bit)
02 (milliseconds high) 03 (minutes)
04 (hour) 81 (day and week)
09 (month) 05 (year)
Receive ->Time Confirmation:
68 (initiator) 14 (length)
0C 00 (sending sequence number, 2 bytes) 04 00 (receiving sequence number, 2 bytes) 67 (type identifier) 01 (variable structure qualifier) 07
00 (transmission reason, 2 bytes) 01 00 (public address, i.e. RTU station address, 2 bytes) 0000
00 (Information Body Address, 3 bytes)\*\*
(Millisecond Low Bit) (Millisecond High Bit)
(minute) 04 (hour)
81 (day and week) 09 (month)
05 (Year)
Send ->S frames:
68 04 01 00 0E 00
7.4 Step 3: Electricity Total Summoning (If there is no electricity, this step can be omitted and sent before synchronization. The DF8900 system sets the "Full Data Scan Interval" unit in minutes in the RTU parameter table.) The DF1800/DF8002 system is programmed to call once every 15 minutes. If it is not necessary to call electricity, the number of electricity must be set to 0 in the RTU parameter table\*\*
Send ->Summon Electricity:
68 (initiator) 0E (length)
04 00 (sending sequence number, 2 bytes) 0E 00 (receiving sequence number, 2 bytes) 65 (type identifier) 01 (variable structure qualifier) 06
00 (transmission reason, 2 bytes) 01 00 (public address, 2 bytes) 0000
00 (Information Body Address, 3 bytes) 45 (QCC)
Reception ->Summon Confirmation (mirror image of the sent frame, except for different transmission reasons):
68 (initiator) 0E (length) 10
00 (send serial number, 2 bytes)
06 00 (receive serial number, 2 bytes)
65 (Type Identification) 01 (Variable Structure Qualifier)
07 00 (Reason for transmission, 2 bytes)
01 00 (public address, 2 bytes) 00 00 00 (information body address, 3 bytes)
45 （QCC）
Send ->S frames:
68 04 01 00 12 00
Received ->Electricity data: 68 (startup symbol)
1A (length)
12 00 (send serial number, 2 bytes)
06 00 (receive serial number, 2 bytes)
0F (type identifier) 02 (variable structure qualifier, 2 electrical values)
05 00 (transmission reason, 2 bytes) 01 00 (public address, 2 bytes) 01
0C 00 (Information Body Address, 3 bytes, 0xc01, 0 kWh) 00
00 00 00 (Electricity value) 00 (Description information) 02 0C 00 (Information body address, 3 bytes, 0xc01, Electricity level 1) 00
00 00 00 (Electricity value) 01 (Description information)
Send ->S frames:
68 04 01 00 14 00
Receive ->End Total Summon Frame:
68 (initiator)
0E (length) 14 00
(Sending sequence number, 2 bytes) 06 00 (Receiving sequence number, 2 bytes)
65 (type identification) 01 (variable structure qualifier) 0A 00
(Reason for transmission, 2 bytes) 01 00
(Public address, 2 bytes) 00 00 00 (Information body address, 3 bytes)
45（QCC）
Send ->S frames:
04 01 00 16 00
7.5 Step 4 \* \*: If there are any changes in the RTU \* \* \*, actively upload the data\*\*
Proactively transmit remote signals for displacement, with type identification of 1 or 3
Receiving ->Remote signal of displacement:
68 (initiator)
0E (length)
16 00 (sending sequence number, 2 bytes) 06
00 (receive serial number, 2 bytes) 01 (type identification, single point remote signaling)
01 (Variable structure qualifier, 1 inflection occurs)
03 00 (transmission reason, 2 bytes, table unexpected event) 01 00 (public address, 2 bytes)
03 00 00 (Information body address, 3 bytes, 3rd remote signal) 00 (minutes)
Send ->S frames:
04 01 00 18 00
Receiving ->Remote signal of displacement:
68 (initiator) 0E (length)
18 00 (sending sequence number, 2 bytes) 06
00 (receive serial number, 2 bytes)
03 (Type identification, dual point remote signaling) 01 (Variable structure qualifier, 1 displacement occurs)
03 00 (Reason for transmission, 2 bytes, table unexpected event)
01 00 (public address, 2 bytes) 06
00 00 (information body address, 3 bytes, remote signal number 6)
01 (points)
Send ->S frames:
04 01 00 1a 00
SOE \* \* \* \* actively sends, with type identification as 0x1e or 0x1f
Received ->SOE:
68 (initiator)
15 (length)
1a 00 (send serial number, 2 bytes)
06 00 (receive serial number, 2 bytes)
1E (type identification, single point) 01 (variable structure qualifier, 1 SOE)
03 00 (Reason for transmission, 2 bytes, table unexpected event) 01
00 (public address, 2 bytes) 08 00 00 (message body address, 3 bytes, remote signaling on the 8th)
00 (points) AD 39
(Milliseconds, 2 bytes) 1C (minutes)
10 (hour) 7A (day and week)
0B (month)
05 (Year)
Send ->S frames:
04 01 00 1c 00
Received ->SOE:
68 (initiator)
15 (length) 1c 00 (sending sequence number, 2 bytes)
06 00 (receive sequence number, 2 bytes) 1F (type identifier, double dot) 01 (variable structure qualifier, 1 SOE)
03 00 (Reason for transmission, 2 bytes, table unexpected event) 01
00 (public address, i.e. RTU station address, 2 bytes) 0A
00 00 (information body address, 3 bytes, remote signal number 10) 01 (information body element)
2F 40 (milliseconds, 2 bytes) 1C (minutes)
10 (hour) 7A (day and week)
0B (month)
05 (Year)
Step 5: If the main station fails to send any messages or the RTU does not send any messages after a certain period of time, both parties can send U frames and test frames according to the frequency
Send ->U frame:
68 04 43 00 00 00
Reception ->Response:
68 04 83 00 00 00
7.7 Step 6 Remote Control
Send ->Remote control preset: 68 (startup symbol)
0E (length) \* \* \* (sending sequence number, 2 bytes)
\*\*\* \* (Receive serial number, 2 bytes)
2E (Type Identification) 01 (Variable Structure Qualifier)
06 00 (Reason for transmission, 2 bytes)
01 00 (public address, 2 bytes)
05 0B 00 (Information body address, 3 bytes, remote control number=0xb05-0xb01)=
4）
82 (Control)
Receive ->Remote control reverse calibration: 68 (startup symbol)
0E (length)
0E 00 (sending sequence number, 2 bytes)
06 00 (receive sequence number, 2 bytes) 2E (type identifier) 01 (variable structure qualifier)
07 00 (transmission reason, 2 bytes) 01 00 (public address, 2 bytes)
05 0B 00 (Information body address, 3 bytes, remote control number=0xb05-0xb01)=
4）
82 (Control)
Send ->Remote control execution: 68 (startup symbol)
0E (length)
04 00 (send serial number, 2 bytes)
18 00 (receive sequence number, 2 bytes) 2E (type identifier) 01 (variable structure qualifier) 06
00 (transmission reason, 2 bytes) 01 00 (public address, i.e. RTU station address, 2 bytes)
05 0B 00 (Information body address, 3 bytes, remote control number=0xb05-0xb01)=
4）
02 (Control)
Received ->Execution confirmation: 68 (initiator)
0E (length)
12 00 (send serial number, 2 bytes) 08
00 (receive sequence number, 2 bytes) 2E (type identifier) 01 (variable structure qualifier)
07 00 (Reason for transmission, 2 bytes) 01
00 (public address, i.e. RTU station address, 2 bytes) 05
0B 00 (Information Body Address, 3 bytes, Remote Control Number=0xb05-0xb01=4) 02 (Control Close)
Send ->Remote control undo: 68 (startup symbol)
0E (length)
04 00 (send serial number, 2 bytes)
18 00 (receive serial number, 2 bytes) 2E (type identifier) 01 (variable structure qualifier) 08 (transmission reason, 2 bytes) 01
00 (Public address, i.e. RTU station address, 2 bytes)
05 0B 00 (Information body address, 3 bytes, remote control number=0xb05-0xb01)=
4) 02 (Control)
Received ->Revocation Confirmation: 68 (Initiator)
0E (length)
12 00 (send serial number, 2 bytes) 08
00 (receive sequence number, 2 bytes) 2E (type identifier) 01 (variable structure qualifier)
09 00 (Reason for transmission, 2 bytes, stop activation confirmation) 01
00 (public address, i.e. RTU station address, 2 bytes) 05
0B 00 (Information Body Address, 3 bytes, Remote Control Number=0xb05-0xb01=4) 02 (Control Close)
Conversion between 8 104 Protocol and other Protocol
In practical engineering projects, it is often necessary to convert the Protocol of IEC104 into other Protocol, such as[modbus RTU /TCP](https://zhida.zhihu.com/search?content_id=248622659&content_type=Article&match_order=1&q=modbus+RTU+%2FTCP&zhida_source=entity)， Profinet and others. Sometimes it is also necessary to convert Modbus to 104 and connect it to the power 104 system, which requires the use of Protocol conversion software for conversion. As shown in the following figure.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
Industrial Data Acquisition Protocol Conversion Software
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/14225d97fbf2d3f3.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/eb/ebceba54cb3d4d2a.jpg)
For details, please refer to the official Tiktok number: shucai.wulian
Feel free to leave a message anytime if you have project requirements or technical issues
[[TERM006TOKEN] Data acquisition IoT: Wind turbine power plant Data Acquisition - IEC104 communication Protocol protocol](https://zhuanlan.zhihu.com/p/706755955)