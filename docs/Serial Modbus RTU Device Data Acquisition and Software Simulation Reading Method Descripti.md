<https://zhuanlan.zhihu.com/p/511128793>
1. Open it first[Virtual serial port to software](https://zhida.zhihu.com/search?content_id=201716578&content_type=Article&match_order=1&q=%E8%99%9A%E6%8B%9F%E4%B8%B2%E5%8F%A3%E5%AF%B9%E8%BD%AF%E4%BB%B6&zhida_source=entity)Add a pair of serial port numbers, as shown in Figure 1
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/dff92ebaf6fe0a03.jpg)
Figure 1 Virtual serial port to software
2. Open it[MODBUS simulation software](https://zhida.zhihu.com/search?content_id=201716578&content_type=Article&match_order=1&q=MODBUS%E4%BB%BF%E7%9C%9F%E8%BD%AF%E4%BB%B6&zhida_source=entity)Enter 20 (decimal) in the address field of 40001, as shown in Figure 2.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1c/1c06cd6ee5ef464f.jpg)
Figure 2 MODBUS simulation software
3. Click the serial port settings button inside the circular box in Figure 3 to enter the serial port settings page. In the PORT drop-down box, select one of the serial port numbers in the virtual serial port pair (if the virtual serial port pair is COM4 or COM5, select one of COM4).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/43/435beaab9404e747.jpg)
Figure 3 Serial port settings of MODBUS simulation software
4. Open it[MODBUS Debugging Assistant](https://zhida.zhihu.com/search?content_id=201716578&content_type=Article&match_order=1&q=MODBUS%E8%B0%83%E8%AF%95%E5%8A%A9%E6%89%8B&zhida_source=entity)As shown in Figure 4, click on "Set Serial Port" to enter the serial port settings page and select COM5. Set the input box of instruction 03 to 485 address 1, register address 0, and register number 1, and then click the read button to read the register value 0014.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/96/9635497c320bb180.jpg)
Figure 4 MODBUS Debugging Assistant Settings
5. Open it[Serial port debugging assistant](https://zhida.zhihu.com/search?content_id=201716578&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E8%B0%83%E8%AF%95%E5%8A%A9%E6%89%8B&zhida_source=entity)As shown in Figure 5, select COM5 for the serial port number, then open the middle port. Select "hexadecimal display" for the receiving and sending areas respectively. Enter the command: 01 03 00 00 01 84 0A in the sending area, and the receiving area will return data: 01 03 02 00 14 B8 4B, where 14 (hexadecimal) is the read register value.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b0/b02585554a72addb.jpg)
Figure 5 Serial Debugging Assistant Settings
The following is a brief explanation based on the above example:
Send instruction: 01 03 00 00 01 84 0A
01 is the address of the MODBUS device, and 03 indicates that the read is from the hold register; 00 00 represents the starting address of the register being read; 00 01 represents the number of register addresses read; 84 0A is[CRC check code](https://zhida.zhihu.com/search?content_id=201716578&content_type=Article&match_order=1&q=CRC%E6%A0%A1%E9%AA%8C%E7%A0%81&zhida_source=entity), is the CRC-16/MODBUS checksum for the 6 bytes 01 03 00 00 01, as shown in Figure 6.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/af/afcd0f9fb5c1c6f3.jpg)
Figure 6 CRC Verification Tool
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/148b45ba69db7972.jpg)
modbus[Related software information links](https://link.zhihu.com/?target=https%3A//item.taobao.com/item.htm%3Fspm%3Da1z09.8149145.0.0.6e595fa2qKrTxh%26id%3D651715548947%26_u%3D82022f9lum27ba)