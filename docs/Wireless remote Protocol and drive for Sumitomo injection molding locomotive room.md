<https://zhuanlan.zhihu.com/p/512755242>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c4/c4c2673bcbf57f18.jpg)
Using a molding machine[MMC](https://zhida.zhihu.com/search?content_id=202077961&content_type=Article&match_order=1&q=MMC&zhida_source=entity)And Ethernet（[IEEE 802.3](https://zhida.zhihu.com/search?content_id=202077961&content_type=Article&match_order=1&q=IEEE+802.3&zhida_source=entity)）10BASE-T/100BASE-TX can communicate to obtain actual values and change set values.
Please change iii System to [iii System] and enter [IP Adress]. After setting, please press the [Call Out] button. After 2-3 minutes, please restart the molding machine. After startup, communication cannot be carried out for 2-3 minutes due to initialization communication.
Permitted matters
Specifically, you can perform the following actions by installing this option:
In addition, within the capabilities allowed by the forming controller and the connected PC
Combining several can achieve more advanced functions.
● Read the forming conditions
Conditions can be changed during operation.
It is also possible to monitor the number of injections, so it can be done after designated injection molding
Change the conditions.
● Collect data (data recording)
By monitoring the number of shots and reading the actual value upon completion of counting,
Can achieve data recording.
The data is not restricted by product monitoring items,
Collect any actual value or set value within the allowed time range.
■ Communication specifications
The communication between PC molding machines is through
Implemented using standard Ethernet interfaces installed on PCs from various companies.
The Ethernet interface specifications on the molding machine side are as follows:
● Interface specifications
1) Interface Ethernet (IEEE 802.3) 10BASE-T/100BASE-TX
2) Connector specification RJ-45
3) Recommended cable standards CAT5E and CAT6 double-layer shielding
4) Communication method TCP/IP
5) IP address IPv4 address (arbitrarily set)
6) Port number 33333 (fixed)
7) Master-slave mode master: molding machine slave: PC
8) Transmission code JIS/ASCII
9) Chinese character code Shift JIS
General Project
The transmission control symbols used for communication between PC molding machines are as follows:
EOT
End of transmission [Transmission](https://zhida.zhihu.com/search?content_id=202077961&content_type=Article&match_order=1&q=Transmission&zhida_source=entity)) 04H
ENQ Inquiry 05H
Acknowledgment 06H
NAK Negative Acknowledge 15H
STX Start of Text 02H
End of Text 03H
The abbreviation meaning of the transmission control symbol in the communication step example is as follows:
ASCII character 20H representing blank space
BCC is used to detect horizontal parity of BCC errors, from characters after STX to
The last 8 bits of XOR for all characters in ETX.
data
Data refers to values greater than those displayed on the controller screen of the molding machine
The resolution.
Even if 100.5 is displayed on the screen, it may change to 100.50000 during communication.
Timeout
If the other party does not respond within 3 seconds, an EOT will be sent to interrupt the operation steps
Read data
Read data (EOT: step interrupt)
Regarding the method of reading data, if a set ID is specified from the PC side (please refer to the resources),
Then the molding machine will return this value.
PC side molding machine side
① Send the desired ID
EOT ENQ
04H 05H
② Return the specified ID value
STX
＿
ETX BCC
③ Because it can be received normally
02H 20H 03H
Interrupt operation steps
EOT
04H
Attention points when reading data
When EOT (04H) is sent from the molding machine, it is as follows:
① When there is an error in the communication steps
② When the specified ID does not exist
③ When there is no response within 3 seconds on the PC side
Read data (NAK: data error, request to resend)
The PC requests data for a specific project and has received the data,
However, due to the detection of an error, the request to resend is as follows:
PC side molding machine side
① Send the desired ID
EOT ENQ
04H 05H
② Return the specified ID value
STX
＿
ETX BCC
③ Data error, request to resend
02H 20H 03H
NAK
(Repeat operations ③ to ④ if necessary)
15H
④ Resend data
STX
＿
ETX BCC
02H 20H 03H
⑤ Because it can be received normally
EOT
Interrupt operation steps
04H
Notes on Sending NAK on PC
Limit of reproducing data transmission: As long as the PC continues to respond to NAK, the molding machine
We will resend the data, but it is limited to about 3 times,
So it is best to interrupt data requests on the PC side and handle communication exceptions.
ID Data
communication
direction
ID
ID Data
→
ID Data
communication
direction
→
ID
→
←
←
←
→
Data setting
Data setting (ACK: normal data change)
PC sends data for a specific project, and the molding machine is functioning normally
After receiving the data, change the project to the received data as follows:
PC side molding machine side
① Attach Data to the set ID and send it
STX
＿
ETX BCC
02H 20H 03H
② After receiving the project normally, proceed with it
Change to received data
ACK
(Repeat operations ① and ② if necessary)
06H
Points to note when setting data
Please leave at least one empty space (20H) between the set ID and data.
The molding machine sends EOT in the following situations.
① When there is an error in the communication steps
② When the PC stops sending for more than 3 seconds during the operation steps
Data setting (NAK: unable to change data)
The PC has sent data for a specific project, but the molding machine is not executing it
The data changes are as follows:
PC side molding machine side
① Attach Data to the set ID and send it
STX
＿
ETX BCC
02H 20H 03H
② Cannot change data
NAK
③ Resend data
15H
STX
＿
ETX BCC (repeated operations ②~③ if necessary)
02H 20H 03H
④ Resend data
ACK
06H
Points to note when sending NAK from the molding machine
The molding machine sends NAK in the following situations.
① When communication is abnormal
② When BCC error occurs
③ When there is no corresponding setting ID
④ When the corresponding setting ID cannot be changed
Limit of resending data: The molding machine sends NAK multiple times in the above situation,
But resending data is limited to about 3 times, so please send EOT on the PC side
And interrupt the operation steps.
Registration Data Change Notice
When monitoring the specific actual and set values of the molding machine on the PC side,
It is necessary to constantly read data from the PC side,
The efficiency is very low. Therefore, when communicating between this PC, it has the following functions: from the PC side, it hopes to
The monitored items are registered on the forming machine and monitored on the forming machine side
Notify the PC side of the changes after they occur.
When registering, if there is a change in the specific ID data set on the PC side,
The molding machine side will send a notification.
According to the response of the molding machine, it can be divided into the following two types.
Registration Data Change Notice (ACK: Change Notice Registration Completed)
After the following steps are completed, it means that the molding machine has received data from the PC normally
Registration of data change notifications. Afterwards, when there is a change in the data of the molding machine,
We will send a data change notification to the PC.
PC side molding machine side
① Attach data change notification requirements in the set ID
Send after ASCII uppercase letter 'A'
EOT STX
＿ A ETX BCC
② After normal reception
04H 02H 20H 41H 03H
Afterwards, notify of data changes
ACK
06H
Notes on Data Change Notification Registration
The change notice only notifies the value (selection) setting.
Character settings (such as forming condition names) are not accepted for change notification registration.
The molding machine sends EOT in the following situations.
① When there is an error in the communication steps
② When the PC stops sending for more than 3 seconds during the operation steps
Registration Data Change Notice (NAK: Unable to Register Change Notice)
After the molding machine responds to NAK, it means that the molding machine has not accepted it
Registration of data change notifications from PC.
PC side molding machine side
① Attach data change notification requirements (ASCII) in the set ID
Send after uppercase letter 'A'
② Cannot change data
EOT STX
＿ A ETX BCC NAK
04H 02H 20H 41H 03H 15H
③ Resend data
(Repeat operations ②~③ if necessary)
STX
＿ A ETX BCC
④ Resend data
02H 20H 41H 03H
ACK
04H
Notes on NAK when registering data change notifications
The molding machine sends NAK in the following situations.
① When communication is abnormal
② When BCC error occurs
③ When the specified setting ID does not exist
Limit of resending data: The molding machine sends NAK multiple times in the above situation,
But resending data is limited to about 3 times, so please send EOT on the PC side
And interrupt the operation steps
Data Change Notice
If there is a data change notification registration, the molding machine monitors the set ID,
If there is a change in the data, a data change notice will be issued as follows.
According to the response from the PC side, it can be divided into the following two types.
Data Change Notification (EOT: Step Interruption)
Because the PC can receive data change notifications from the molding machine normally,
I hope to end the steps as follows:
PC side molding machine side
① Notify of data changes for the specified ID
STX
＿
ETX BCC
③ Because it can be received normally
02H 20H 03H
Interrupt operation steps
EOT
04H
Notes on Data Change Notification
The data change notification starts with the operation steps of the unique molding machine.
This step will not be interspersed between other steps,
But according to the content of the set ID and the number of registrations, frequent communication will occur
May damage the Real-time nature of important communication.
The minimum requirement for registering data change notifications is
Immediately cancel the registration after achieving the goal.
Data Change Notice (NAK: Resend Request)
Due to the inability of the PC to receive data change notifications from the molding machine,
So when requesting to resend data, it is as follows:
PC side molding machine side
① Notify of data changes for the specified ID
STX
＿
ETX BCC
② Due to abnormal reception, a new request has been made
02H 20H 03H
data
NAK (repeated operations ②~③ if necessary)
15H
③ Resend data
③ Because it can be received normally
STX
＿
ETX BCC
Interrupt operation steps
EOT
02H 20H 03H
04H
Notes on NAK Response to Data Change Notification
Limit of resending data
As long as the PC continues to respond to NAK, the molding machine will resend the data,
The data resend operation is limited to about 3 times, so it is best to interrupt the data on the PC side
Request and handle communication exceptions.
ACK response
Unlike data reading from a PC, even if the PC responds with an ACK,
The molding machine also does not need to send the following data.
Cancel the registration of data change notification
As shown below, cancel the registration in the molding machine
The registration of the setting ID for data changes should be notified.
According to the response of the molding machine, it can be divided into two types. In addition, as a special step
There are also types of cancellations for all registrations.
Cancellation of Data Change Notification Registration (ACK: Cancellation Registration Completed)
After the following steps are completed, it means that the molding machine has responded to the PC's request
Cancel the registration of data change notification.
Even if the data changes later, the molding machine will not send a data change notification to the PC.
PC side molding machine side
① Request logout from the set ID
Registration of Data Change Notification
Send after ASCII uppercase letter 'U'
② Normal reception and subsequent
EOT STX
＿ U ETX BCC
Do not notify of data changes
04H 02H 20H 55H 03H
ACK
04H
Notes on Cancelling Data Change Notification Registration
Please set the registration cancellation request ('U ') between the ID and the data change notification
At least one empty space (20H).
The molding machine sends EOT in the following situations.
① When there is an error in the communication steps
② When the PC stops sending for more than 3 seconds during the operation steps
Cancel data change notification registration (NAK: unable to cancel registration)
After the molding machine responds to NAK, it means that the molding machine has not accepted it
The operation of registering the cancellation data change notification from PC.
PC side molding machine side
① Request logout from the set ID
Registration of Data Change Notification
Send after ASCII uppercase letter 'U'
② Failed to cancel data changes
EOT STX
＿ U ETX BCC
When notifying registration
04H 02H 20H 55H 03H
NAK
③ Resend data
15H
STX
U ETX BCC (Repeat steps ② to ③ if necessary)
02H 20H 55H 03H
④ Received normally
ACK
06H
Notes on NAK when canceling data change notification registration
The molding machine sends NAK in the following situations.
① When communication is abnormal
② When BCC error occurs
③ When a data change notification is not registered with the specified setting ID
Limit of resending data
In the above situation, even if the molding machine sends NAK multiple times, the data is resent to
The limit is around 3 times, so please send the EOT on the PC side and interrupt the operation steps.
Cancel all change notification registrations
PC cannot query current data from the molding machine
Change registration status.
If the registration status of the data change notification is unclear, it should be temporarily cancelled
Re register all necessary items after registration.
Cancel all change notification registrations as follows:
PC side molding machine side
① Cancel all data change notification registrations
send request
EOT STX A ＿ U ETX BCC
04H 02H 41H 20H 55H 03H
② All registrations have been cancelled
ACK
06H
Notes on Cancelling All Change Notice registrations
The molding machine sends NAK in the following situations.
① When there is a communication error
② When BCC error occurs
The molding machine sends EOT in the following situations.
① When there is an error in the communication steps
② When the PC stops sending for more than 3 seconds during the operation steps
Add a list of representative IDs such as record items on the following page.
When adding the option function,
IDs that are not in this list may be added.
**ID**
VAT1T300
VAT1T301
VAT1T302
VAT1T303
VAS1S330
VAT1T304
VAT1T274
Crosshead (mold protection) position
M2C2SCF3 automatic correction
VAP1P300 maximum filling pressure
VAP1P305 pre measurement pressure
VAP1P303 maximum pressure throughout the entire process
VAC1PS04
End position of pressure holding
Minimum buffer position
V-P switching position
VAS1S350
VAS1S365
VAS1S311
Top pin position
Position of mold opening and closing
Actual record of peak pressure monitoring injection quantity
**Name**
Cycle Time
Fill in time
Measurement time
Closing time
Mold opening time
Fill Time 1
JZS1S532
VAS1S301
VAS1S302
VAS1S303
VAS1S304
VAT1T306
VAT1T307
VAS1S306
VAS1S305
Position before filling
Measurement correction: reference position
**ID Name**
VAP1PPAK packaging pressure
VAF1P314
When fully closed: mold closing force
VAF1PPCF peak clamping force
Spiral movement time during pressure maintenance
Screw position at maximum pressure
Position before measurement
Top needle total time
T2H1H000 Zone0
T2H1H001 Zone1
T2H1H002 Zone2
VAF1PICF
Closing force (filling start)
VAF1PVCF mold clamping force (VP position)
VAF1PHCF
Clamping force (pressure holding completed)
T2H1H006 Zone15
T2H1H008 water cooling
T1CAC600
Temperature regulation control output: Z0
T2H1H003 Zone3
T2H1H004 Zone4
T2H1H005 Zone5
Clamping force
M5CAMG49
Mold protection: actual load 1st
T1CAC601
Temperature regulation control output: Z1
T1CAC602
Temperature regulation control output: Z2
T1CAC603
Temperature regulation control output: Z3
Mold thickness position
T1CAC604
Temperature regulation control output: Z4
T1CAC605
Temperature regulation control output: Z5
T1CAC606
Temperature regulation control output: Z15
VAC3A073 Forming Machine Status
M5S1MG53 maximum load position 2nd
M5S1MG54 maximum load position 3rd
Back pressure during VAP1PBP measurement
M5CAMG50
Mold protection: actual load 2nd
M5CAMG51
Mold protection: actual load 3rd
M5S1MG52 maximum load position 1st
VAC1C392
Start correcting the remaining number of shots
VAF1P306
T1CAC608
Temperature regulation control output: water cooling
N1WKK800 Forming Condition Name
VAP1IM05
Actual Injection Pressure Performance 5
Actual Injection Pressure Performance 1
T2H1H016
Main setting for forming temperature: Mold 6
Main setting for forming temperature: Mold 5
T2H1H014
VAP1IM01
N1WKK801
Injection pressure performance 4
VAP1IM03
Actual injection pressure 3
VAP1IM02
T2H1H015
Main setting for forming temperature: Mold 4
T2H1H012
Main setting for forming temperature: Mold 2
T2H1H011
Main setting for forming temperature: Mold 1
T2H1H013
Main setting for forming temperature: Mold 3
0: (Blank)
Actual Injection Pressure 2
quantity
N1H1K806 mold temperature
Unit N1C6K807
N1C5K805
VAP1IM04
Mold Name
N1WKK802 resin name
N1WKK803 Product Name
N1WKK804 Remarks
1: Running
2: Stop in progress
3: Exception occurred
4: Unable to automate
Q2C1C301 good product injection quantity
Q2C1C300 total number of shots fired
P2C5C002 scheduled production quantity
Q2C1C302 total number of defects
Q2C1C304 excludes the number of shots fired
P1C1C002 Good Product Injection