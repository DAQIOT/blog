<https://zhuanlan.zhihu.com/p/397514544>
Data Acquisition Feasibility Confirmation:
The protocol uses shielded communication cables as the medium[RS-485](https://zhida.zhihu.com/search?content_id=176467064&content_type=Article&match_order=1&q=RS-485&zhida_source=entity) Designed for communication purposes, it must comply with RS-485 serial communication
Configure the serial port based on the relevant definitions of the port.
The protocol can support 1-to-multipoint (1: n) form, and RS-485 interface is used between the upper computer and the testing instrument: the default speed is
9600bps， 1 start bit, 8 data bits, no checksum, 1 stop bit; The serial communication parameters can be set.
The protocol can be roughly divided into two categories: command messages and[data packet](https://zhida.zhihu.com/search?content_id=176467064&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8A%A5%E6%96%87&zhida_source=entity)The detailed information is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c0743c36a6b7f1e6.jpg)
Command message format:
7EH
→ Message header<PC ->Tester>
High slave address
→ Address code 31H 31H
Low slave address
Data length H
Data length L
→ Data length (ASCII code)
command code
→ Command code
Data 1
→ Data Content
Data 2
.[Reset command](https://zhida.zhihu.com/search?content_id=176467064&content_type=Article&match_order=1&q=%E5%A4%8D%E4%BD%8D%E5%91%BD%E4%BB%A4&zhida_source=entity)message **40H** (PC → Tester) 7E 31 31 30 31 40 3F 0D
Note: Return the tester from other states to the start menu state
2. Enter the single-phase parameter setting interface command 38H (PC → Tester) 7E 31 31 30 31 38 47 0D
3. Enter the three-phase parameter setting interface command 39H (PC → Tester) 7E 31 31 30 31 39 46 0D
4. Enter the time setting interface command 3AH (PC → Tester) 7E 31 30 31 3A 45 0D
6. Transmission message of three-phase parameters **42H**(PC → Tester)
Note: The command is only valid when in the three-phase parameter setting interface state
8. Re measure the message **45H** (PC → Tester) 7E 31 30 31 45 3A 0D
**7、 0x31** The test length for single-phase parameter setting is 32H and 37H. During testing, the data is 0x20. When the test is completed,
The data is for testing purposes. The data format is as follows:
Variable value (6-digit ASCII code)+Error value (6-digit ASCII code)+Current value (7-bit ASCII code)+Polarity (1-bit)
ASCII code+tap bit (2-digit ASCII code)
**8、0x40** During the three-phase automatic test with a length of 35H and 32H, the data is 0x20. When the test is completed, the data
For testing data. The data format is as follows:
Variable ratio value A (6-digit ASCII code)+Variable ratio value B (6-digit ASCII code)+Variable ratio value C (6-digit ASCII code)+Current value
Single phase automatic testing instructions (similar to three-phase automatic testing)
**Single phase automatic testing**No need to input any parameters. When the tester is in the main menu interface, send the startup command
Test (single-phase automatic test) command, the tester automatically enters the single-phase automatic test interface and performs testing
At this point, the upper computer software should continuously send request data commands, and the tester will receive the commands
Automatically return the latest status and data. After the test is completed, if you need to conduct the test again, please send a resend
New test command. When you need to exit the current interface, please send a reset command to exit to the main menu