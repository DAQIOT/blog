<https://zhuanlan.zhihu.com/p/644525869>
Project requirement: Collection[Weighing Sensor](https://zhida.zhihu.com/search?content_id=231358755&content_type=Article&match_order=1&q=%E7%A7%B0%E9%87%8D%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)data[Non standard Protocol](https://zhida.zhihu.com/search?content_id=231358755&content_type=Article&match_order=1&q=%E9%9D%9E%E6%A0%87%E5%8D%8F%E8%AE%AE&zhida_source=entity)）Wireless transmission of cloud platform for displaying webpage data curves and conducting analysis
Physical case:
![图片](https://picx.zhimg.com/v2-8626d693810941546def609d46b9ec7e_1440w.jpg)
The non-standard Protocol content is as follows:
1: Read data instruction (function code 03, weighing data register address=0001)
n 03 00 01 00 02 crc16
Return data format: n 03 04 HG FE DC BA [crc16](https://zhida.zhihu.com/search?content_id=231358755&content_type=Article&match_order=2&q=crc16&zhida_source=entity)
Data format (4): n 03 04 HG FE DC BA crc16
**Explanation: H=0 positive, H=1 negative; G=0 is unstable, G=1 is stable; F=is the number of decimal places;** [[1]](#ref_1)
This is the part that needs to be parsed according to high and low positions
The E DC BA data is 2.5 bytes, weight value, without decimal point (E is the highest byte).
Example 1: Address=01, weighing data=-1.000 (1000=00 03 E8H (HEX)), stable data.
Command: 01 03 00 01 00 02 95 CB (FF 03 00 01 00 02 80 15)
Return data: 01 03 04 11 30 03 E8 FF BE
Example 2: Address=01, weighing data=120.00 (120000=01D4C0 (HEX)), stable data.
Return data: 01 03 04 01 31 D4 C0 F5 50
## reference
1. [^](#ref_1_0)annotation