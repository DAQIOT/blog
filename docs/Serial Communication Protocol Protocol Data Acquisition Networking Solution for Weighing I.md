<https://zhuanlan.zhihu.com/p/714707555>
As IoT[Data Acquisition](https://zhida.zhihu.com/search?content_id=246953742&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution is a professional provider, and Daq iot, the editor of IoT, would like to introduce the following content here. We sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
**Serial communication protocol for electronic weighing instruments of weighing scales Protocol:**
All data is in ASCII code, with each group consisting of 10 bits. The first bit is the start bit, the tenth bit is the stop bit, and the middle 8 bits are used
For data bits. The communication methods are divided into:
1. Continuous mode:
The transmitted data is the current weighing (gross weight or net weight) displayed on the instrument. Each frame of data consists of 12 sets of data. Format
As follows:
| Xth byte | Content and Annotations |
| --- | --- |
| 1 | Starting from 02 (XON) |
| 2 | +Or - symbol bit |
| 3 | Weighing data high position |
| ： | Weighing data: |
| ： | Weighing data: |
| 8 | Low level of weighing data |
| 9 | Number of decimal places from right to left (0-4) |
| 10 | [XOR checksum](https://zhida.zhihu.com/search?content_id=246953742&content_type=Article&match_order=1&q=%E5%BC%82%E6%88%96%E6%A0%A1%E9%AA%8C&zhida_source=entity) High four |
| 11 | XOR check low four digits |
| 12 | 03 (X0FF) End |
XOR=2 ⊕ 3 ⊕... 8 ⊕ 9
(2). Instruction method:
Instrument press[host computer](https://zhida.zhihu.com/search?content_id=246953742&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)The instructions sent output corresponding data, and every time the upper computer sends an instruction, the instrument outputs a frame of data accordingly. The upper computer sends instructions:
| Xth byte | Content and Annotations |
| --- | --- |
| 1 | Starting from 02 (XON) |
| 2 | Address numbers A to Z |
| 3 | Command A to E: Handshake |
|  | Command B: Read gross weight |
|  | Command C: Read tare weight |
|  | Command D: Read net weight |
| 4 | XOR check high four digits |
| 5 | XOR check low four digits |
| 6 | 03 (X0FF) End |
XOR=2 ⊕ 3
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
Instrument output content:
| Xth byte | Content and Annotations |
| --- | --- |
| 1 | Starting from 02 (XON) |
| 2 | Address numbers A to Z |
| 3 | Command A to E: Handshake |
|  | Command B: Send gross weight |
|  | Command C: Send tare weight |
|  | Command D: Send net weight |
| 4 | Output corresponding data according to the command content |
| ： | Output corresponding data according to the command content |
| n-1 | Output corresponding data according to the command content |
| n | Output corresponding data according to the command content |
| n+1 | XOR check high four digits |
| n+2 | XOR check low four digits |
| n+3 | 03 (X0FF) End |
XOR=2 ⊕ 3 ⊕**(** n-1 **)** ⊕n
The content of 4~n when the instrument outputs is as follows:
| Command A | No data | Each frame consists of 6 sets of data |
| --- | --- | --- |
| Command B | For gross weight, format: | Each frame consists of 14 sets of data |
|  | a: Symbol (+or -) |  |
|  | b: Gross weight value (6-digit) |  |
|  | (From high to low) |  |
|  | g |  |
|  | h: Decimal point from right to left (0-4) |  |
| Command C | For tare weight, format: | Each frame consists of 14 sets of data |
|  | a: Symbol (+or -) |  |
|  | b: Tare weight value (6-digit) |  |
|  | (From high to low) |  |
|  | g |  |
|  | h: Decimal point from right to left (0-4) |  |
| Command D | Net weight, format: | Each frame consists of 14 sets of data |
|  | a: Symbol (+or -) |  |
|  | b: Net weight value (6-digit) |  |
|  | (From high to low) |  |
|  | g |  |
|  | h: Decimal point from right to left (0-4) |  |
Note 1: Determination of XOR checksum high and low 4 bits: If the XOR and high and low 4 bits are less than or equal to 9, then add 30h to become ASCII code digits for transmission. For example, if the XOR checksum high 4 bits are 6, add 30h to obtain 36h[ASCII code](https://zhida.zhihu.com/search?content_id=246953742&content_type=Article&match_order=3&q=ASCII%E7%A0%81&zhida_source=entity)Of 6
send out; If the XOR and the high and low 4 bits are greater than 9, then add 37h to form ASCII code letters for transmission. For example, if the XOR checksum has the high 4 bits as B, add 37h to form 42h, which is the ASCII code B for transmission.