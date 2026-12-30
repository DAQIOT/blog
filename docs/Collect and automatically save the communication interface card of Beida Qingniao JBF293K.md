<https://zhuanlan.zhihu.com/p/635940215>
[JBF293K](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=JBF293K&zhida_source=entity) The communication interface card is [CAN interface](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=CAN+%E6%8E%A5%E5%8F%A3&zhida_source=entity)Input, standard [RS232](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=RS232&zhida_source=entity)/RS485 output, JBF293K connection
On the external CAN of 11S, 11SF, 501X, electrical fire, and fire door controllers. Through RS232/485
Output to other controllers or monitoring centers.
There are two communication methods, one is active sending, and the other is inquiry sending. Two automatic methods
Identification: The interface card switches to active sending mode after 3 seconds without receiving a query command
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0e/0e2fe50b0ca700fb.jpg)
The software system communicates through serial ports and interface cards, parses the data, and stores it in the database.
**[Electrical fire detector](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=%E7%94%B5%E6%B0%94%E7%81%AB%E7%81%BE%E6%8E%A2%E6%B5%8B%E5%99%A8&zhida_source=entity)state**
0x1
Electrical fire detector alarm
0x2
Electrical fire detector malfunction
0x3
Electrical fire detector malfunction cancellation
0x4
Automatic tripping action of electrical fire detector
0x5
Electrical fire detector trip stop (automatic)
0x6
Electrical fire detector trip action (manual)
0x7
Electrical fire detector trip stop (manual)
0x8
Electrical fire detector shielding
0x9
Removal of shielding for electrical fire detectors
The parsing method for the supplementary component type (Data 13) and the previous component type (Data 5)
Same law. When the detector status is "electrical fire detector alarm", the alarm value (data 15
The meaning of data 16 is as follows:
a.[Residual current detector](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=%E5%89%A9%E4%BD%99%E7%94%B5%E6%B5%81%E6%8E%A2%E6%B5%8B%E5%99%A8&zhida_source=entity): With 1 digit[Decimal decimal](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=%E5%8D%81%E8%BF%9B%E5%88%B6%E5%B0%8F%E6%95%B0&zhida_source=entity)， mA \* 10;
b.[temperature detector](https://zhida.zhihu.com/search?content_id=229451607&content_type=Article&match_order=1&q=%E6%B8%A9%E5%BA%A6%E6%8E%A2%E6%B5%8B%E5%99%A8&zhida_source=entity): with 1 decimal place:, Celsius \* 10, and the highest bit=1 indicates
Sub zero temperature;
c. Fault arc: The product is currently not available;
d. Overcurrent detector: with 2 decimal places, A \* 100;