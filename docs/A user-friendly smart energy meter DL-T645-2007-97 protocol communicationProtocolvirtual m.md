<https://zhuanlan.zhihu.com/p/481374182>
## [Intelligent energy meter](https://zhida.zhihu.com/search?content_id=195103880&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E7%94%B5%E8%83%BD%E8%A1%A8&zhida_source=entity)DLT645[Virtual Table](https://zhida.zhihu.com/search?content_id=195103880&content_type=Article&match_order=1&q=%E8%99%9A%E6%8B%9F%E8%A1%A8&zhida_source=entity)Simulator software tools
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c9be8f033b7c7f70.jpg)
Virtual electricity meter software designed using DL/T645-1997 protocol, DL/T645-2007 protocol, Shanghai protocol, and BNC intelligent terminal protocol
The parameters of the electricity meter in the drop-down menu include:
Functional categories: relay testing, listening testing, whitelist testing, blacklist testing, interval form testing, unrecognized table number
1. Relay testing is only applicable to[TCT monitoring module](https://zhida.zhihu.com/search?content_id=195103880&content_type=Article&match_order=1&q=TCT%E7%9B%91%E6%8E%A7%E6%A8%A1%E5%9D%97&zhida_source=entity)Virtual table mode;
The listening test can target the TCT module of monitoring 645, the TCT module of monitoring carrier, or the interaction of monitoring serial port data, and parse the received data (if it is monitoring carrier)[Dingxin Message](https://zhida.zhihu.com/search?content_id=195103880&content_type=Article&match_order=1&q=%E9%BC%8E%E4%BF%A1%E6%8A%A5%E6%96%87&zhida_source=entity)By selecting single/three-phase display, the display of listening records/listening messages can be switched between "screen splitting by phase" and "no screen splitting";
The whitelist is valid for the selected table number;
The selected table number on the blacklist is invalid;
The 5 interval form received invalid table numbers within the blacklisted interval;
6. Unrecognized table number is valid for any table number command.
Command class: Set Bottom Degree - Set the bottom degree of the battery level.
Enabling classes: preamble FE, programming switch, support for cross phase, channel chip, long frame testing, self setting reply, loop reply.
1. Leading symbol FE - Select 4 0xFE as leading symbols in the response frame;
2. Programming switch - Only when selected can the device address be written to be valid;
3 supports cross phase testing - only valid during relay testing. If selected, no phase comparison will be performed, and the returned phase information will be the phase of the table itself (currently, the phase of the table is determined by the table number, divided by 3, the remainder is 0, and the phase is phase C); The remainder of the phase is 1, and the phase is phase A; The remainder is 2, and the phase is B-phase;
4-channel chip - invalid during relay testing, response message with 1-byte phase information when not selected;
5 Long frame testing - Customize data identification for long frame testing.
Set the long frame command to indicate that when receiving this command, the data content after data identification will be stored, with a maximum of 255 bytes, and the data field of the response message will only have the data identification;
The read long frame command means that when receiving this command, reply to the previously stored data content according to the length set after the data identifier (1 byte, less than the length of the previously sent stored data).
6 Self designed replies - Customize the content of response messages
After selecting the self set reply, any command will respond according to the customized message.
Control code: 1 byte
Data field: Users can customize the content of the data field and freely choose whether to add 0x33 or flip the data field, with a maximum of 255 bytes.
Subsequent bytes: User defined content added after the 645 response frame.
6-Loop Reply - Respond to specific messages in a regular loop, allowing users to customize the number of starting and ending bytes, ranging from 0 to 255.
Note: The options for self setting replies and loop replies cannot be used simultaneously.
Table type: New[Carrier table](https://zhida.zhihu.com/search?content_id=195103880&content_type=Article&match_order=1&q=%E8%BD%BD%E6%B3%A2%E8%A1%A8&zhida_source=entity)Collector, unboxing monitor, old carrier meter
2. Event reporting function
Note: Users can define the content of the four input boxes themselves
Command box: Command to read event reports
Response box: Reported event
Cancel box: Command to cancel the event reporting status
End box: Reply that the event reporting status has been cancelled
I/O configuration: Select Hardware as the setting, simply click "Event Enable" to set the event reporting status; Do not select as a software setting, only set the event reporting status upon receiving a specific message after clicking "Event Enable".
3. Shortcut keys
ALT+S: Quickly switch serial port baud rates between 1200/2400/4800/9600bps.
ALT+A: Quickly switch between cyclic replies.
4. Variable rate
When selected, this table is a variable rate table that supports automatic upward shifting from 1200, 2400, 48009600, with the condition of correctly responding to the user's specified number of times.
5. Command selection
Users can customize which commands respond and which commands do not respond, with the selected commands responding.
Note: Currently, only the two read table number commands for DL/T645-1997 are available.
6. Prompt explanation
When the software is launched, the main menu options will be prompted in the operation record to help users better determine the conditions under which the software is applied.
7.645 display
Only process DL/T645 Protocol messages.
8. Delay selection
Only enabled when 645 is selected.
(1) Response delay
Response delay after receiving command frame, ranging from 0-5000ms.
(2) Byte delay
The pause time between bytes ranges from 0-5000ms.
(3) Delay after the first byte
The pause time after the first byte response ranges from 0-500ms.
Only after the first byte response, the virtual table will delay the response for subsequent bytes.
If random is selected, the virtual table will randomly delay the command after a certain period of time from 0 to the selected time.
9. Dingxin Display
Only display Dingxin Protocol message in listening test mode and parse the message.
10. Dingxin does not analyze
Only display Dingxin Protocol message in listening test mode, without parsing the message.
11. Custom data
Fill in some 645 data items according to the testing requirements.
12. Group Command Frame
Pop up the command sending frame window, which simulates the device under the channel chip as the active initiator. The command frame format must comply with the 645 protocol format.
The table numbers that require communication will be listed in the list. Users can directly import the table numbers using a txt document, or enter and edit them one by one. Double click the table number to change its selection status, or right-click to select/cancel all.
Control code: 1 byte
Data domain content:
(1) 645 Data Identification
97 is 2 bytes, 07 is 4 bytes, and there is no need to add 0x33 or flip the filled content.
(2) 645 Data Frame Format
The complete 645 frames require three parts: table number, control code, and data content.
(3) Customize data format
The content of the data field is customized by the user.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e4/e46b0856149ea3fe.jpg)
Related information software[Download link](https://link.zhihu.com/?target=https%3A//item.taobao.com/item.htm%3Fspm%3Da2oq0.12575281.0.0.50111debZ0vZp9%26ft%3Dt%26id%3D653226220267)