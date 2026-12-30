<https://zhuanlan.zhihu.com/p/24864216332>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
The power plant project, through[OPC ua](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=OPC+ua&zhida_source=entity)/daProtocol， Data collection room[DCS](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=DCS&zhida_source=entity)System data, through firewall, forward and reverse[Unidirectional isolation gateway](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=%E5%8D%95%E5%90%91%E9%9A%94%E7%A6%BB%E7%BD%91%E9%97%B8&zhida_source=entity)Afterwards, forward the application layer configuration server according to MQTT Protocol
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/be/bec70be20ca24b32.jpg)
As shown in the above figure, install data acquisition software on the collection and transmission end and data reception end of the unidirectional isolation gateway. There is a problem with the OPC DA collection set. Data cannot be collected and there are float types that need to be added. Basically, they are all floating-point values.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e3f44f1a7003b706.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/622737c63ad366ff.jpg)
After OPC da Protocol Data Acquisition, install CSV file format and write it to the server. The data is converted to CSV file format and forwarded to the isolator.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4ea1531d3d083015.jpg)
As shown in the above figure, it is the data received at the receiving end after passing through the single-phase isolation network gate.
The types of collected parameters are as follows:
Main steam flow rate (cumulative value) (main\_fow "ate\_stum)
Steam temperature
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
domestic[industrial control system](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%8E%A7%E5%88%B6%E7%B3%BB%E7%BB%9F&zhida_source=entity)The OPC Protocol used cannot meet the transmission standards of unidirectional network isolation products, and its Protocol lower layer uses DCOM/[MSRPC](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=MSRPC&zhida_source=entity)Dynamic port technology has many security vulnerabilities. If conventional network isolation devices are used, two additional sets of data are usually required[Communication network](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=%E9%80%9A%E4%BF%A1%E7%BD%91&zhida_source=entity)To ensure synchronous transmission of OPC data, it is necessary to turn it off, and on-site configuration is quite cumbersome. The company provides a dual machine structure[OPC network isolation device](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=OPC%E7%BD%91%E7%BB%9C%E9%9A%94%E7%A6%BB%E8%A3%85%E7%BD%AE&zhida_source=entity)Provide OPC service interface proxies on both the internal and external networks. The proxy service receives OPC Protocol data and transmits it through the device's internal one-way communication program for one-way communication, meeting the on-site needs for one-way communication[Network isolation](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=4&q=%E7%BD%91%E7%BB%9C%E9%9A%94%E7%A6%BB&zhida_source=entity)The protection requirements of Protocol meet the communication needs of OPC Protocol service, saving the configuration and application modification costs of communication Gateway, and greatly simplifying the network structure and communication process.
OPC network isolation device can be specifically applied to industries including energy[distributed control system](https://zhida.zhihu.com/search?content_id=253995122&content_type=Article&match_order=1&q=%E9%9B%86%E6%95%A3%E6%8E%A7%E5%88%B6%E7%B3%BB%E7%BB%9F&zhida_source=entity)The isolation between DCS and plant level monitoring information systems, DCS control systems for petroleum and petrochemical process industries, and MES production information management systems, as well as the network security protection of on-site industrial control systems in industries such as rail transit and water management, has strong specificity and can provide communication agency services.