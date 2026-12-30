<https://zhuanlan.zhihu.com/p/546629360>
[Communication protocol](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E9%80%9A%E8%AE%AF%E8%A7%84%E7%BA%A6&zhida_source=entity)MODBUS\_STU communication protocol
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/34/341aab45cf17db9e.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/79/79b2980aae944c12.jpg)
The upper computer is the host, and LM300+and LM310+are the slaves. The slave machine receives data through interrupt mode and sends it through query mode. Asynchronous serial communication, RS-485 interface,[Half duplex](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E5%8D%8A%E5%8F%8C%E5%B7%A5&zhida_source=entity)1 start bit, 1 or 2 stop bits, 8 data bits; One parity bit (odd or even), baud rate 9600BPS or 19200BPS.
Adopting MODBUS-RTU communication Protocol.
G4: Protection of investment and withdrawal signs: 1 investment; 0 refunds
Protect the return of PA1
Position 0: Start timeout protection
First place:[phase failure protection](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E6%96%AD%E7%9B%B8%E4%BF%9D%E6%8A%A4&zhida_source=entity)
2nd place:[Stall protection](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E5%A0%B5%E8%BD%AC%E4%BF%9D%E6%8A%A4&zhida_source=entity)
3rd position: Single phase grounding protection
4th place:[Three phase current imbalance](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E4%B8%89%E7%9B%B8%E7%94%B5%E6%B5%81%E4%B8%8D%E5%B9%B3%E8%A1%A1&zhida_source=entity)Protect
5th place:[Thermal overload protection](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E7%83%AD%E8%BF%87%E8%BD%BD%E4%BF%9D%E6%8A%A4&zhida_source=entity)
6th position: External fault protection
7th place: tE time protection
Protect investment and withdrawal PA2
Position 0: Reverse phase sequence protection
First place:[Leakage current protection](https://zhida.zhihu.com/search?content_id=209606506&content_type=Article&match_order=1&q=%E6%BC%8F%E7%94%B5%E6%B5%81%E4%BF%9D%E6%8A%A4&zhida_source=entity)
2nd digit: External fault automatic/manual reset flag,=1 automatic reset,=0 manual reset