<https://zhuanlan.zhihu.com/p/1898790115943363331>
As a professional provider ofIoT,Data Acquisition, andsolution, Shanghai DAQ-IoT website*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
Project requirement: What is collected[Weisheng](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=%E5%A8%81%E8%83%9C&zhida_source=entity)The electric energy data acquisition terminal outputs as a network port[ModbusTCP](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=ModbusTCP&zhida_source=entity)Can.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d2/d2aa6968d9f207a9.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
[IEC 60870-5-102](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=IEC+60870-5-102&zhida_source=entity) It is part of the International Electrotechnical Commission (IEC) 60870 family, which is a set of materials used for[Power system automation](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E7%B3%BB%E7%BB%9F%E8%87%AA%E5%8A%A8%E5%8C%96&zhida_source=entity)The standard for communication Protocol. More specifically, IEC 60870-5-102 is a standard for remote communication with measuring and control devices.
This standard defines how devices using this Protocol should exchange information to ensure compatibility and reliability in power control and monitoring systems. It includes relevant definitions such as data model, data transmission process, and data content. At the same time, there is a clear definition of the physical layer and communication Protocol[Data Link Layer](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%93%BE%E8%B7%AF%E5%B1%82&zhida_source=entity)。
In IEC60870-5-102 Protocol,[RA](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=RA&zhida_source=entity) Record Address refers to the information recording address used to identify a specific information point address. Each type of information has a fixed range in the information object address space.
### [IOA](https://zhida.zhihu.com/search?content_id=256916658&content_type=Article&match_order=1&q=IOA&zhida_source=entity)[​](https://link.zhihu.com/?target=https%3A//docs.emqx.com/zh/neuronex/latest/configuration/south-devices/iec-102/iec-102.html%23ioa)
In IEC60870-5-102 Protocol, IOA (Information Object Address) refers to the address of an information object, which is used to uniquely identify a data object and specify the address of an information object.
### Supported data types for reading[​](https://link.zhihu.com/?target=https%3A//docs.emqx.com/zh/neuronex/latest/configuration/south-devices/iec-102/iec-102.html%23%25E6%2594%25AF%25E6%258C%2581%25E7%259A%2584%25E8%25AF%25BB%25E5%258F%2596%25E7%259A%2584%25E6%2595%25B0%25E6%258D%25AE%25E7%25B1%25BB%25E5%259E%258B)
* M\_SP\_TA\_2
* M\_IT\_TA\_2
* M\_IT\_TB\_2
* M\_IT\_TC\_2
* M\_IT\_TD\_2
* M\_IT\_TE\_2
* M\_IT\_TF\_2
* M\_IT\_TG\_2
* M\_IT\_TH\_2
* M\_IT\_TI\_2
* M\_IT\_TK\_2
* M\_IT\_TL\_2
* M\_IT\_TM\_2