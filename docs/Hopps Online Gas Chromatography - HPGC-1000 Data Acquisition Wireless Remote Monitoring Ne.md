<https://zhuanlan.zhihu.com/p/1995551592221536972>
As a professional provider ofIoT,Data Acquisition, andsolution,[Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Expert (professional), data acquisition IoT editor daq iot would like to introduce the following content here, and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq-iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
——————————————————————————
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/21/2105b01b04e7d27b.jpg)
**[MODBUS](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=MODBUS&zhida_source=entity) Instructions for Data Read Command**
Serial port settings:
Baud rate: 9600 Stop bits: 1 Data bits: 8 Check bits: None
Address Position: 1
Read the value of the register - Command:
|  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Grid format | Address (\*) | function code | The high-order address of the first register (\*) | Low order address of the first register (\*) | High bit of register quantity (\*) | Low order of register quantity (\*) | [CRC](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=CRC&zhida_source=entity)Low level (\*) | CRC high bit (\*) |
| example | 01H | 03H | 00H | 00H | 00H | 01H | 0AH | 84H |
Return data:
|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Format | Address (\*) | function code | Byte count (\*) | High byte data (\*) | Low byte data (\*) | CRC Low Bit (\*) | CRC high bit (\*) |
| example | 01H | 03H | 02H | 08H | A7H | 3EH | FEH |
Note: The items marked with (\*) can be modified according to the actual situation
The program adopts the swapped FP type data transmission, with each data occupying 2 bytes (single floating point precision).
For example, the command to read the data of the first unit -2 bytes is as follows:
Send: 01 03 00 00 00 02 C4 0B
Receive: 01 03 04 43 6A 00 CF AB Data: 43 6A 00 00=234.00
The following examples are the corresponding transmissions
[CH4](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=CH4&zhida_source=entity): 01 03 00 00 00 02 C4 0B
[NMHC](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=NMHC&zhida_source=entity): 01 03 00 02 00 02 65 CB
[THC](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=THC&zhida_source=entity): 01 03 00 04 00 02 24 0A
Benzene: 01 03 00 06 00 02 45 C9
.......
See Appendix Register Address for details.
Appendix: Register Address
|  |  |
| --- | --- |
| component | address |
| CH4 | 40001、40002 |
| NMHC | 40003、40004 |
| THC | 40005、40006 |
| -- | 40007、40008 |
| -- | 40009、40010 |
| -- | 40011、40012 |
| Flow velocity | 40013、40014 |
| pressure | 40015、40016 |
| temperature | 40017、40018 |
| Humidity | 40019、40020 |
| Standard flow rate | 40021、40022 |
| oxygen | 40023、40024 |
| system status | 40025, 40026 (1: measurement; 2: maintenance; 3: calibration; 4: malfunction) |
| CH4 dry basis | 40027、40028 |
| NMHC dry basis | 40029、40030 |
| THC dry basis | 40031、40032 |
| Dry oxygen | 40033、40034 |
| Backup 1 | 40035、40036 |
| Backup 2 | 40037、40038 |
| Backup 3 | 40039、40040 |
| Backup 4 | 40041、40042 |
|  |  |
Analog input:
|  |  |
| --- | --- |
| component | [Analog Channel](https://zhida.zhihu.com/search?content_id=269127522&content_type=Article&match_order=1&q=%E6%A8%A1%E6%8B%9F%E9%87%8F%E9%80%9A%E9%81%93&zhida_source=entity) |
| Flow velocity | Channel 1 |
| pressure | Channel 2 |
| temperature | Channel 3 |
| Humidity | Channel 4 |
| oxygen | Channel 5 |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
Analog output:
|  |  |
| --- | --- |
| component | Analog Channel |
| Flow velocity | Channel 1 |
| pressure | Channel 2 |
| temperature | Channel 3 |
| Humidity | Channel 4 |
| oxygen | Channel 5 |
| Methane | Channel 6 |
| Non A | Channel 7 |
| Total hydrocarbons | Channel 8 |
|  |  |