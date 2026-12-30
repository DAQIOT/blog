<https://zhuanlan.zhihu.com/p/662189047>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/96/96a0e94176b6fa3e.jpg)
**RS485 interface** **[Modbus Communication Protocol](https://zhida.zhihu.com/search?content_id=235281792&content_type=Article&match_order=1&q=modbus%E9%80%9A%E8%AE%AF%E5%8D%8F%E8%AE%AE&zhida_source=entity)**  
**This product supports 4-channel three-phase four wire current monitoring or 12 channel single-phase current monitoring. It can monitor multiple parameters such as voltage, current, and electricity.**  
Installation method: rail installation  
**Modbus Protocol is as follows:**  
Example message:  
Example 1) 0x04 command:  
Request to read the phase voltages corresponding to UAN, UBN, and UCN. Sent: 01 04 10 04 00 03 F5 0A  
Received: 01 04 06 08 9B 08 97 08 98 B1 E1  
Explanation: The read UAN is 220.3V; UBN=219.9V； UCN=220.0V；  
Example 2) 0x10 command:  
Request to change the first circuit CT to 80.  
Sent: 01 10 00 04 00 02 04 00 00 50 F2 60  
Received: 01 10 00 04 00 02 00 09  
Explanation: The length written includes both word length and byte length;  
Example 3) Modify the MODBUS communication address through broadcast mode: Request to change the MODBUS communication address to 5.  
1. Long press“**↑**”Key, send: FF 10 00 00 00 01 02 00 05 2E 37  
2. Received: FF 10 00 00 01 14 17  
**（1）**
**List of General Setting Parameters**
|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | write | data range | Data Remarks |
| Alarm control word | 0106H | 2 | \* |  | See Note 1 |  |
| retain | 0107H | 2 | \* | \* |  |  |
| voltage threshold | 0108H | 2 | \* | \* | 2000~4000 | Voltage alarm above 0.1V |
| Low frequency limit | 0109H | 2 | \* | \* | 45~50 |  |
| High frequency limit | 010AH | 2 | \* | \* | 51~55 |  |
| Current threshold | 010BH | 2 | \* | \* | 0~65535 | Current alarm above 0.01A |
| Power threshold | 010BH | 2 | \* | \* | 0~32767 | 0.01kW power alarm above this value |
**Note 1: Format and Analysis of Active Reporting of Alarm Threshold**  
**Data: 01 40 10 00 0A 8C 03 C0**
|  |  |  |
| --- | --- | --- |
| Serial number | data | Data Description |
| 1 | 01 | MODBUS address |
| 2 | 40 | Proactive reporting function code: 0x40 |
| 3 | 10 00 | Proactively reported MODBUS data address: 1000H, A-phase voltage |
| 4 | 0A 8C | Proactively reported data: 270.0V |
| 5 | 03 C0 | CRC16 checksum |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
**Note 2: Definition of Alarm Control Words**
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
**circuit** **1** **List of instantaneous quantity and electric energy parameter addresses (the following data are all secondary values)**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | data range | unit |
| Positive A-phase active energy is 16 bits high | 2000H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive A-phase active energy is 16 bits low | 2001H |
| Positive B-phase active energy is 16 bits high | 2002H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive B-phase active energy is 16 bits low | 2003H |
| Positive C-phase active energy is 16 bits high | 2004H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive C-phase active energy is 16 bits low | 2005H |
| Positive total active energy is 16 bits high | 2006H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive total active energy is 16 bits low | 2007H |
| Positive A-phase reactive power high by 16 bits | 2008H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive A-phase reactive power low by 16 bits | 2009H |
| Positive B-phase reactive power high by 16 bits | 200AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive B-phase reactive power low by 16 bits | 200BH |
| Positive C-phase reactive power high by 16 bits | 200CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive C-phase reactive power low by 16 bits | 200DH |
| Positive total reactive power is 16 bits high | 200EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive total reactive power is 16 bits low | 200FH |
| Reverse A-phase active energy high by 16 bits | 2010H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse A-phase active energy is 16 bits low | 2011H |
| Reverse B-phase active energy high by 16 bits | 2012H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse B-phase active energy is 16 bits low | 2013H |
| Reverse C-phase active energy high by 16 bits | 2014H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse C-phase active energy is 16 bits low | 2015H |
| Reverse total active energy is 16 bits high | 2016H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse total active energy is 16 bits low | 2017H |
| Reverse A-phase reactive power high by 16 bits | 2018H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse A-phase reactive power low by 16 bits | 2019H |
| Reverse B-phase reactive power high by 16 bits | 201AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse B-phase reactive power low by 16 bits | 201BH |
| Reverse C-phase reactive power high by 16 bits | 201CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse C-phase reactive power low by 16 bits | 201DH |
| Reverse total reactive power is 16 bits high | 201EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse total reactive power is 16 bits low | 201FH |
**（2）**
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
**circuit** **2** **List of instantaneous quantity and electric energy parameter addresses (the following data are all secondary values)**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | data range | unit |
| Positive A-phase active energy is 16 bits high | 4000H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive A-phase active energy is 16 bits low | 4001H |
| Positive B-phase active energy is 16 bits high | 4002H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive B-phase active energy is 16 bits low | 4003H |
| Positive C-phase active energy is 16 bits high | 4004H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive C-phase active energy is 16 bits low | 4005H |
| Positive total active energy is 16 bits high | 4006H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive total active energy is 16 bits low | 4007H |
| Positive A-phase reactive power high by 16 bits | 4008H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive A-phase reactive power low by 16 bits | 4009H |
| Positive B-phase reactive power high by 16 bits | 400AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive B-phase reactive power low by 16 bits | 400BH |
| Positive C-phase reactive power high by 16 bits | 400CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive C-phase reactive power low by 16 bits | 400DH |
| Positive total reactive power is 16 bits high | 400EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive total reactive power is 16 bits low | 400FH |
| Reverse A-phase active energy high by 16 bits | 4010H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse A-phase active energy is 16 bits low | 4011H |
| Reverse B-phase active energy high by 16 bits | 4012H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse B-phase active energy is 16 bits low | 4013H |
| Reverse C-phase active energy high by 16 bits | 4014H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse C-phase active energy is 16 bits low | 4015H |
| Reverse total active energy is 16 bits high | 4016H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse total active energy is 16 bits low | 4017H |
| Reverse A-phase reactive power high by 16 bits | 4018H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse A-phase reactive power low by 16 bits | 4019H |
| Reverse B-phase reactive power high by 16 bits | 401AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse B-phase reactive power low by 16 bits | 401BH |
| Reverse C-phase reactive power high by 16 bits | 401CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse C-phase reactive power low by 16 bits | 401DH |
| Reverse total reactive power is 16 bits high | 401EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse total reactive power is 16 bits low | 401FH |
**（3）**
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
**circuit** **3** **List of instantaneous quantity and electric energy parameter addresses (the following data are all secondary values)**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | data range | unit |
| Positive A-phase active energy is 16 bits high | 6000H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive A-phase active energy is 16 bits low | 6001H |
| Positive B-phase active energy is 16 bits high | 6002H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive B-phase active energy is 16 bits low | 6003H |
| Positive C-phase active energy is 16 bits high | 6004H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive C-phase active energy is 16 bits low | 6005H |
| Positive total active energy is 16 bits high | 6006H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive total active energy is 16 bits low | 6007H |
| Positive A-phase reactive power high by 16 bits | 6008H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive A-phase reactive power low by 16 bits | 6009H |
| Positive B-phase reactive power high by 16 bits | 600AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive B-phase reactive power low by 16 bits | 600BH |
| Positive C-phase reactive power high by 16 bits | 600CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive C-phase reactive power low by 16 bits | 600DH |
| Positive total reactive power is 16 bits high | 600EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive total reactive power is 16 bits low | 600FH |
| Reverse A-phase active energy high by 16 bits | 6010H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse A-phase active energy is 16 bits low | 6011H |
| Reverse B-phase active energy high by 16 bits | 6012H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse B-phase active energy is 16 bits low | 6013H |
| Reverse C-phase active energy high by 16 bits | 6014H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse C-phase active energy is 16 bits low | 6015H |
| Reverse total active energy is 16 bits high | 6016H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse total active energy is 16 bits low | 6017H |
| Reverse A-phase reactive power high by 16 bits | 6018H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse A-phase reactive power low by 16 bits | 6019H |
| Reverse B-phase reactive power high by 16 bits | 601AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse B-phase reactive power low by 16 bits | 601BH |
| Reverse C-phase reactive power high by 16 bits | 601CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse C-phase reactive power low by 16 bits | 601DH |
| Reverse total reactive power is 16 bits high | 601EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse total reactive power is 16 bits low | 601FH |
**（4）**
![图片](https://picx.zhimg.com/v2-4f89913ab376925632be5823a038f938_1440w.jpg)
**circuit** **4** **List of instantaneous quantity and electric energy parameter addresses (the following data are all secondary values)**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | data range | unit |
| Positive A-phase active energy is 16 bits high | 8000H | 4 | \* | 0~ 4294967295 | retain |
| Positive A-phase active energy is 16 bits low | 8001H |
| Positive B-phase active energy is 16 bits high | 8002H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive B-phase active energy is 16 bits low | 8003H |
| Positive C-phase active energy is 16 bits high | 8004H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive C-phase active energy is 16 bits low | 8005H |
| Positive total active energy is 16 bits high | 8006H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Positive total active energy is 16 bits low | 8007H |
| Positive A-phase reactive power high by 16 bits | 8008H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive A-phase reactive power low by 16 bits | 8009H |
| Positive B-phase reactive power high by 16 bits | 800AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive B-phase reactive power low by 16 bits | 800BH |
| Positive C-phase reactive power high by 16 bits | 800CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive C-phase reactive power low by 16 bits | 800DH |
| Positive total reactive power is 16 bits high | 800EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Positive total reactive power is 16 bits low | 800FH |
| Reverse A-phase active energy high by 16 bits | 8010H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse A-phase active energy is 16 bits low | 8011H |
| Reverse B-phase active energy high by 16 bits | 8012H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse B-phase active energy is 16 bits low | 8013H |
| Reverse C-phase active energy high by 16 bits | 8014H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse C-phase active energy is 16 bits low | 8015H |
| Reverse total active energy is 16 bits high | 8016H | 4 | \* | 0~ 4294967295 | 0.1Wh |
| Reverse total active energy is 16 bits low | 8017H |
| Reverse A-phase reactive power high by 16 bits | 8018H | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse A-phase reactive power low by 16 bits | 8019H |
| Reverse B-phase reactive power high by 16 bits | 801AH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse B-phase reactive power low by 16 bits | 801BH |
| Reverse C-phase reactive power high by 16 bits | 801CH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse C-phase reactive power low by 16 bits | 801DH |
| Reverse total reactive power is 16 bits high | 801EH | 4 | \* | 0~ 4294967295 | 0.1varh |
| Reverse total reactive power is 16 bits low | 801FH |
**(5) Voltage and current harmonic content**
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | Data format (BCD code) | unit |
| 1st harmonic content of phase A voltage in channel 1 | 9000H | 2 | \* | XX.XX |  |
| 2nd harmonic content of phase A voltage on channel 1 | 9001H | 22 | \* | XX.XX |  |
| 1st phase A voltage 3rd harmonic content word | 9002H | 2 | \* | XX.XX |  |
| 1st phase A voltage 4th harmonic content word | 9003H | 2 | \* | XX.XX |  |
| 1st phase A voltage 5th harmonic content word | 9004H | 22 | \* | XX.XX |  |
| 6th harmonic content of phase A voltage in channel 1 | 9005H | 2 | \* | XX.XX |  |
| 7th harmonic content of phase A voltage in channel 1 | 9006H | 2 | \* | XX.XX |  |
| 1st phase A voltage 8th harmonic content word | 9007H | 22 | \* | XX.XX |  |
| The 9th harmonic content of phase A voltage in channel 1 | 9008H | 2 | \* | XX.XX |  |
| 1st harmonic content of phase A voltage | 9009H | 2 | \* | XX.XX |  |
| 1st harmonic content of phase A voltage | 900AH | 22 | \* | XX.XX |  |
| The 12th harmonic content of phase A voltage in channel 1 | 900BH | 2 | \* | XX.XX |  |
| The 13th harmonic content of phase A voltage in channel 1 | 900CH | 2 | \* | XX.XX |  |
| The 14th harmonic content of phase A voltage in channel 1 | 900DH | 22 | \* | XX.XX |  |
| Content of 15th harmonic of phase A voltage on channel 1 | 900EH | 2 | \* | XX.XX |  |
| 16th harmonic content of phase A voltage in channel 1 | 900FH | 2 | \* | XX.XX |  |
| The 17th harmonic content of phase A voltage in channel 1 | 9010H | 22 | \* | XX.XX |  |
| The 18th harmonic content of phase A voltage in channel 1 | 9011H | 2 | \* | XX.XX |  |
| 19th harmonic content of phase A voltage in channel 1 | 9012H | 2 | \* | XX.XX |  |
| 1st phase A voltage 20th harmonic content word | 9013H | 22 | \* | XX.XX |  |
| The 21st harmonic content of phase A voltage in channel 1 | 9014H | 2 | \* | XX.XX |  |
| 1st harmonic content of phase B voltage in channel 1 | 9015H | 22 | \* | XX.XX |  |
| 2nd harmonic content of phase B voltage on channel 1 | 9016H | 2 | \* | XX.XX |  |
| 1st phase B voltage 3rd harmonic content word | 9017H | 2 | \* | XX.XX |  |
| 1st phase B voltage 4th harmonic content word | 9018H | 22 | \* | XX.XX |  |
| 1st phase B voltage 5th harmonic content word | 9019H | 2 | \* | XX.XX |  |
| 6th harmonic content of phase B voltage on channel 1 | 901AH | 22 | \* | XX.XX |  |
| 7th harmonic content of phase B voltage on channel 1 | 901BH | 2 | \* | XX.XX |  |
| 1st phase B voltage 8th harmonic content word | 901CH | 2 | \* | XX.XX |  |
| 1st phase B voltage 9th harmonic content word | 901DH | 22 | \* | XX.XX |  |
| 10th harmonic content of phase B voltage on channel 1 | 901EH | 2 | \* | XX.XX |  |
| 1st harmonic content of B-phase voltage | 901FH | 2 | \* | XX.XX |  |
| 12th harmonic content of phase B voltage on channel 1 | 9020H | 22 | \* | XX.XX |  |
| 13th harmonic content of phase B voltage on channel 1 | 9021H | 2 | \* | XX.XX |  |
| The 14th harmonic content of phase B voltage in channel 1 | 9022H | 2 | \* | XX.XX |  |
| Content of 15th harmonic of phase B voltage on channel 1 | 9023H | 22 | \* | XX.XX |  |
| 16th harmonic content of phase B voltage in channel 1 | 9024H | 2 | \* | XX.XX |  |
| 17th harmonic content of phase B voltage on channel 1 | 9025H | 22 | \* | XX.XX |  |
| 1st phase B voltage 18th harmonic content word | 9026H | 2 | \* | XX.XX |  |
| 19th harmonic content of phase B voltage in channel 1 | 9027H | 2 | \* | XX.XX |  |
| 1st phase B voltage 20th harmonic content word | 9028H | 22 | \* | XX.XX |  |
| The 21st harmonic content of phase B voltage in channel 1 | 9029H | 2 | \* | XX.XX |  |
| 1st harmonic content of phase C voltage on channel 1 | 902AH | 2 | \* | XX.XX |  |
| 1st harmonic content of phase C voltage in 1 channel | 902BH | 22 | \* | XX.XX |  |
| 1st harmonic content of C-phase voltage | 902CH | 2 | \* | XX.XX |  |
| Content of 4th harmonic of phase C voltage in 1 channel | 902DH | 2 | \* | XX.XX |  |
| 5th harmonic content of phase C voltage on channel 1 | 902EH | 22 | \* | XX.XX |  |
| 6th harmonic content of phase C voltage on channel 1 | 902FH | 2 | \* | XX.XX |  |
| Content of 7th harmonic of phase C voltage in 1 channel | 9030H | 22 | \* | XX.XX |  |
| 1st phase C voltage 8th harmonic content word | 9031H | 2 | \* | XX.XX |  |
| Content of 9th harmonic of phase C voltage in 1 channel | 9032H | 2 | \* | XX.XX |  |
| 1st harmonic content of C-phase voltage | 9033H | 2 | \* | XX.XX |  |
| 1st harmonic content of C-phase voltage | 9034H | 22 | \* | XX.XX |  |
| Content of 12th harmonic of phase C voltage in 1 channel | 9035H | 2 | \* | XX.XX |  |
| Content of 13th harmonic of phase C voltage in 1 channel | 9036H | 2 | \* | XX.XX |  |
| Content of 14th harmonic of phase C voltage in 1 channel | 9037H | 22 | \* | XX.XX |  |
| Content of 15th harmonic of phase C voltage in 1 channel | 9038H | 2 | \* | XX.XX |  |
| 16th harmonic content word of phase C voltage on channel 1 | 9039H | 22 | \* | XX.XX |  |
| Content of 17th harmonic of phase C voltage in 1 channel | 903AH | 2 | \* | XX.XX |  |
| Content of 18th harmonic of phase C voltage in 1 channel | 903BH | 2 | \* | XX.XX |  |
| 19th harmonic content of phase C voltage on channel 1 | 903CH | 22 | \* | XX.XX |  |
| The 20th harmonic content of the C-phase voltage in channel 1 | 903DH | 2 | \* | XX.XX |  |
| 1 channel C-phase voltage 21st harmonic content word | 903EH | 22 | \* | XX.XX |  |
| 2-channel A-phase voltage 1st harmonic content word~2-channel A-phase voltage 21st harmonic content word | 903FH~9053H | 2 | \* | XX.XX |  |
| 2-channel B-phase voltage 1st harmonic content word~2-channel B-phase voltage 21st harmonic content word | 9054H~9068H | 2 | \* | XX.XX |  |
| 2-channel C-phase voltage 1st harmonic content word~2-channel C-phase voltage 21st harmonic content word | 9069H~907DH | 2 | \* | XX.XX |  |
| 3-channel A-phase voltage 1st harmonic content word~3-channel A-phase voltage 21st harmonic content word | 907EH~9092H | 2 |  | XX.XX |  |
| 3 B-phase voltage 1st harmonic content words~3 B-phase voltage 21st harmonic content words | 9093H~90A7H | 22 |  | XX.XX |  |
| 3 channels of C-phase voltage 1st harmonic content words~3 channels of C-phase voltage 21st harmonic content words | 90A8H~90BCH | 2 |  | XX.XX |  |
| 4-channel A-phase voltage 1st harmonic content word~4-channel A-phase voltage 21st harmonic content word | 90BDH~90D1H | 22 |  | XX.XX |  |
| 4-channel B-phase voltage 1st harmonic content word~4-channel B-phase voltage 21st harmonic content word | 90D2H~90E6H | 2 |  | XX.XX |  |
| 4-channel C-phase voltage 1st harmonic content word~4-channel C-phase voltage 21st harmonic content word | 90E7H~90FBH | 22 |  | XX.XX |  |
| 1st harmonic content of phase A current in channel 1 | 90FCH | 2 |  | XX.XX |  |
| 1st phase A current 2nd harmonic content word | 90FDH | 2 |  | XX.XX |  |
| 1st harmonic content of phase A current | 90FEH | 2 |  | XX.XX |  |
| 4th harmonic content of phase A current in channel 1 | 90FFH | 2 |  | XX.XX |  |
| 1st phase A current 5th harmonic content word | 9100H | 2 |  | XX.XX |  |
| 6th harmonic content of phase A current in channel 1 | 9101H | 2 |  | XX.XX |  |
| 7th harmonic content of phase A current in channel 1 | 9102H | 2 |  | XX.XX |  |
| 1st phase A current 8th harmonic content word | 9103H | 2 |  | XX.XX |  |
| 9th harmonic content of phase A current in channel 1 | 9104H | 2 |  | XX.XX |  |
| 10th harmonic content of phase A current in channel 1 | 9105H | 2 |  | XX.XX |  |
| 1st harmonic content of phase A current | 9106H | 2 |  | XX.XX |  |
| 12th harmonic content of phase A current in channel 1 | 9107H | 2 |  | XX.XX |  |
| 13th harmonic content of phase A current in channel 1 | 9108H | 2 |  | XX.XX |  |
| Content of 14th harmonic of phase A current in channel 1 | 9109H | 2 |  | XX.XX |  |
| Content of 15th harmonic of phase A current in channel 1 | 910AH | 2 |  | XX.XX |  |
| 16th harmonic content of phase A current in channel 1 | 910BH | 2 |  | XX.XX |  |
| 17th harmonic content of phase A current in channel 1 | 910CH | 2 |  | XX.XX |  |
| 18th harmonic content of phase A current in channel 1 | 910DH | 2 |  | XX.XX |  |
| 19th harmonic content of phase A current in channel 1 | 910EH | 2 |  | XX.XX |  |
| 1st phase A current 20th harmonic content word | 910FH | 2 |  | XX.XX |  |
| The 21st harmonic content of phase A current in channel 1 | 9110H | 2 |  | XX.XX |  |
| 1st harmonic content of phase B current in channel 1 | 9111H | 2 |  | XX.XX |  |
| 2nd harmonic content of phase B current in channel 1 | 9112H | 2 |  | XX.XX |  |
| 3rd harmonic content of phase B current in channel 1 | 9113H | 2 |  | XX.XX |  |
| 4th harmonic content of phase B current in channel 1 | 9114H | 2 |  | XX.XX |  |
| 5th harmonic content of phase B current in channel 1 | 9115H | 2 |  | XX.XX |  |
| 6th harmonic content of phase B current in channel 1 | 9116H | 2 |  | XX.XX |  |
| 7th harmonic content of phase B current in channel 1 | 9117H | 2 |  | XX.XX |  |
| 1st phase B current 8th harmonic content word | 9118H | 2 |  | XX.XX |  |
| 9th harmonic content of phase B current in channel 1 | 9119H | 2 |  | XX.XX |  |
| 10th harmonic content of phase B current in channel 1 | 911AH | 2 |  | XX.XX |  |
| 1st harmonic content of B-phase current in channel 1 | 911BH | 2 |  | XX.XX |  |
| 12th harmonic content of phase B current in channel 1 | 911CH | 2 |  | XX.XX |  |
| 13th harmonic content of phase B current in channel 1 | 911DH | 2 |  | XX.XX |  |
| Content of 14th harmonic of phase B current in channel 1 | 911EH | 2 |  | XX.XX |  |
| Content of 15th harmonic of phase B current in channel 1 | 911FH | 2 |  | XX.XX |  |
| 16th harmonic content of phase B current in channel 1 | 9120H | 2 |  | XX.XX |  |
| 17th harmonic content of phase B current in channel 1 | 9121H | 2 |  | XX.XX |  |
| 18th harmonic content of phase B current in channel 1 | 9122H | 2 |  | XX.XX |  |
| 19th harmonic content of phase B current in channel 1 | 9123H | 2 |  | XX.XX |  |
| 1st phase B current 20th harmonic content word | 9124H | 2 |  | XX.XX |  |
| The 21st harmonic content of phase B current in channel 1 | 9125H | 2 |  | XX.XX |  |
| 1st harmonic content of phase C current in channel 1 | 9126H | 2 |  | XX.XX |  |
| 2nd harmonic content of phase C current in channel 1 | 9127H | 2 |  | XX.XX |  |
| 3rd harmonic content of phase C current in channel 1 | 9128H | 2 |  | XX.XX |  |
| Content of 4th harmonic of phase C current in channel 1 | 9129H | 2 |  | XX.XX |  |
| 5th harmonic content of phase C current in channel 1 | 912AH | 2 |  | XX.XX |  |
| 6th harmonic content of phase C current in channel 1 | 912BH | 2 |  | XX.XX |  |
| 7th harmonic content of phase C current in channel 1 | 912CH | 2 |  | XX.XX |  |
| Content of 8th harmonic of phase C current in channel 1 | 912DH | 2 |  | XX.XX |  |
| Content of 9th harmonic of phase C current in channel 1 | 912EH | 2 |  | XX.XX |  |
| 10th harmonic content of phase C current in 1 channel | 912FH | 2 |  | XX.XX |  |
| 1 channel C-phase current 11th harmonic content word | 9130H | 2 |  | XX.XX |  |
| Content of 12th harmonic of phase C current in channel 1 | 9131H | 2 |  | XX.XX |  |
| Content of 13th harmonic of phase C current in channel 1 | 9132H | 2 |  | XX.XX |  |
| Content of 14th harmonic of phase C current in channel 1 | 9133H | 2 |  | XX.XX |  |
| Content of 15th harmonic of phase C current in channel 1 | 9134H | 2 |  | XX.XX |  |
| 16th harmonic content of phase C current in channel 1 | 9135H | 2 |  | XX.XX |  |
| 17th harmonic content of phase C current in channel 1 | 9136H | 2 |  | XX.XX |  |
| Content of 18th harmonic of phase C current in channel 1 | 9137H | 2 |  | XX.XX |  |
| 19th harmonic content of phase C current in channel 1 | 9138H | 2 |  | XX.XX |  |
| 20th harmonic content of phase C current in 1 channel | 9139H | 2 |  | XX.XX |  |
| The 21st harmonic content of phase C current in channel 1 | 913AH | 2 |  | XX.XX |  |
| 2-channel A-phase current 1st harmonic content word~2-channel A-phase current 21st harmonic content word | 913BH~914FH | 2 | \* | XX.XX |  |
| 2-channel B-phase current 1st harmonic content word~2-channel B-phase current 21st harmonic content word | 9150H~9164H | 2 | \* | XX.XX |  |
| 2-channel C-phase current 1st harmonic content word~2-channel C-phase current 21st harmonic content word | 9165H~9179H | 2 | \* | XX.XX |  |
| 3 channels of A-phase current 1st harmonic content words~3 channels of A-phase current 21st harmonic content words | 917AH~918EH | 2 |  | XX.XX |  |
| 3 B-phase current 1st harmonic content words~3 B-phase current 21st harmonic content words | 918FH~91A3H | 22 |  | XX.XX |  |
| 3 channels of C-phase current 1st harmonic content words~3 channels of C-phase current 21st harmonic content words | 91A4H~91B8H | 2 |  | XX.XX |  |
| 4-channel A-phase current 1st harmonic content word~4-channel A-phase current 21st harmonic content word | 91B9H~91CDH | 22 |  | XX.XX |  |
| 4-channel B-phase current 1st harmonic content word~4-channel B-phase current 21st harmonic content word | 91CEH~91E2H | 2 |  | XX.XX |  |
| 4-channel C-phase current 1st harmonic content word~4-channel C-phase current 21st harmonic content word | 91E3H~91F7H | 22 |  | XX.XX |  |
(6) Read harmonic energy
|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| parameter name | address | length | read | Data format (BCD code) | unit |
| 1 positive active harmonic total electrical energy high-order word | 91F8H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 1 channel positive active harmonic total electrical energy low level word | 91F9H |
| Phase A positive active harmonic total electrical energy high-order word | 91FAH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 1 channel A-phase positive active harmonic total electrical energy low level word | 91FBH |
| Phase B positive active harmonic total electrical energy high-order word | 91FCH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Low level word for total electrical energy of positive active harmonic in phase B of channel 1 | 91FDH |
| 1-channel C-phase positive active harmonic total electrical energy high-order word | 91FEH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 1 channel C-phase positive active harmonic total electrical energy low level word | 91FFH |
| 2-channel positive active harmonic total electrical energy high-order word | 9200H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel positive active harmonic total electrical energy low-level word | 9201H |
| 2-channel A-phase positive active harmonic total electrical energy high-order word | 9202H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel A-phase positive active harmonic total electrical energy low-level word | 9203H |
| 2-channel B-phase positive active harmonic total electrical energy high-order word | 9204H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel B-phase positive active harmonic total electrical energy low-level word | 9205H |
| 2-channel C-phase positive active harmonic total electrical energy high-order word | 9206H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel C-phase positive active harmonic total electrical energy low level word | 9207H |
| 3-channel positive active harmonic total electrical energy high-order word | 9208H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 3-channel positive active harmonic total electrical energy low level word | 9209H |
| 3-channel A-phase positive active harmonic total electrical energy high-order word | 920AH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 3-channel A-phase positive active harmonic total electrical energy low level word | 920BH |
| 3-channel B-phase positive active harmonic total electrical energy high-order word | 920CH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Three B-phase positive active harmonic total electrical energy low level words | 920DH |
| 3-channel C-phase positive active harmonic total electrical energy high-order word | 920EH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 3 channels of C-phase positive active harmonic total electrical energy low level words | 920FH |
| 4-channel positive active harmonic total electrical energy high-order word | 9210H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel positive active harmonic total electrical energy low-level word | 9211H |
| 4-channel A-phase positive active harmonic total electrical energy high-order word | 9212H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel A-phase positive active harmonic total electrical energy low-level word | 9213H |
| 4-channel B-phase positive active harmonic total electrical energy high-order word | 9214H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel B-phase positive active harmonic total electrical energy low-level word | 9215H |
| 4-channel B-phase positive active harmonic total electrical energy high-order word | 9216H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel B-phase positive active harmonic total electrical energy low-level word | 9217H |
| 1 channel reverse active harmonic total electric energy high-order word | 9218H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 1 channel reverse active harmonic total electrical energy low-level word | 9219H |
| Phase A reverse active harmonic total electrical energy high-order word | 921AH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Low level word for total electrical energy of reverse active harmonic in phase A of channel 1 | 921BH |
| One B-phase reverse active harmonic total electrical energy high-order word | 921CH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Low level word for total electrical energy of reverse active harmonic in phase B of channel 1 | 921DH |
| 1-channel C-phase reverse active harmonic total electrical energy high-order word | 921EH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Low level word for total electrical energy of reverse active harmonic in phase C of channel 1 | 921FH |
| 2-channel reverse active harmonic total electric energy high-order word | 9220H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel reverse active harmonic total electrical energy low-level word | 9221H |
| 2-channel A-phase reverse active harmonic total electrical energy high-order word | 9222H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel A-phase reverse active harmonic total electrical energy low level word | 9223H |
| 2-channel B-phase reverse active harmonic total electrical energy high-order word | 9224H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel B-phase reverse active harmonic total electrical energy low level word | 9225H |
| 2-channel C-phase reverse active harmonic total electrical energy high-order word | 9226H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 2-channel C-phase reverse active harmonic total electrical energy low level word | 9227H |
| 3-channel reverse active harmonic total electric energy high-order word | 9228H | 4 | \* | xxxxxx.xx | 0.01kwh |
| Three reverse active harmonic total electrical energy low level words | 9229H |
| 3-channel A-phase reverse active harmonic total electrical energy high-order word | 922AH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 3-channel A-phase reverse active harmonic total electrical energy low level word | 922BH |
| Three B-phase reverse active harmonic total electrical energy high-order words | 922CH | 4 | \* | xxxxxx.xx | 0.01kwh |
| Three B-phase reverse active harmonic total electrical energy low-level words | 922DH |
| 3-channel C-phase reverse active harmonic total electrical energy high-order word | 922EH | 4 | \* | xxxxxx.xx | 0.01kwh |
| 3 channels of C-phase reverse active harmonic total electrical energy low level words | 922FH |
| 4-channel reverse active harmonic total electric energy high-order word | 9230H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel reverse active harmonic total electrical energy low-level word | 9231H |
| 4-channel A-phase reverse active harmonic total electrical energy high-order word | 9232H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel A-phase reverse active harmonic total electrical energy low level word | 9233H |
| 4-channel B-phase reverse active harmonic total electrical energy high-order word | 9234H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel B-phase reverse active harmonic total electrical energy low level word | 9235H |
| 4-channel B-phase reverse active harmonic total electrical energy high-order word | 9236H | 4 | \* | xxxxxx.xx | 0.01kwh |
| 4-channel B-phase reverse active harmonic total electrical energy low level word | 9237H |