<https://zhuanlan.zhihu.com/p/722046342>
The power plant project, through[OPC ua](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=OPC+ua&zhida_source=entity)/daProtocol， Data collection room[DCS system](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=DCS%E7%B3%BB%E7%BB%9F&zhida_source=entity)Data, through firewall, forward and reverse[Unidirectional isolation gateway](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=%E5%8D%95%E5%90%91%E9%9A%94%E7%A6%BB%E7%BD%91%E9%97%B8&zhida_source=entity)Afterwards, according to[MQTTProtocol](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=MQTT%E5%8D%8F%E8%AE%AE&zhida_source=entity)Forwarding application layer configuration server
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/be/bec70be20ca24b32.jpg)
As shown in the above figure, install the collection and transmission end and data reception end of the unidirectional isolation gateway separately[data acquisition](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87&zhida_source=entity)Software. There is a problem with the OPC DA collection set. Data cannot be collected and there is a float type that needs to be added. Basically, it is[Floating point value](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=%E6%B5%AE%E7%82%B9%E5%80%BC&zhida_source=entity)。
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e3f44f1a7003b706.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/622737c63ad366ff.jpg)
After OPC da Protocol Data Acquisition, install[CSV file format](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=CSV%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F&zhida_source=entity)Write to the server. The data is converted to CSV file format and forwarded to the isolator.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4ea1531d3d083015.jpg)
As shown in the above figure, it is the data received at the receiving end after passing through the single-phase isolation network gate.
The types of collected parameters are as follows:
[Main steam flow rate](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=%E4%B8%BB%E8%92%B8%E6%B1%BD%E6%B5%81%E9%87%8F&zhida_source=entity)(Cumulative value) (main\_fow "ate\_stum)
[steam temperature](https://zhida.zhihu.com/search?content_id=248584073&content_type=Article&match_order=1&q=%E8%92%B8%E6%B1%BD%E6%B8%A9%E5%BA%A6&zhida_source=entity)(steam\_ temperature)
Main steam pressure (steam\_pressure)
Power generation load
Daily electricity amount
Monthly total electricity generation (total)
Total electricity generation for the month (total)
Total electricity generation for the year (year\_ electricity total)
Total electricity generation in that year (year\_ilectricity origin)
Main steam flow rate (cumulative value) (main\_fow "ate\_stum)
Steam temperature
Main steam pressure (steam\_pressure)
Power generation load
Daily electricity amount
Monthly total electricity generation (total)
Total electricity generation for the month (total)
Total electricity generation for the year (year\_ electricity total)
Total electricity generation in that year (year\_ilectricity origin)