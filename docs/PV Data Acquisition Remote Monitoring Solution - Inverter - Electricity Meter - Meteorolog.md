<https://zhuanlan.zhihu.com/p/30963286447>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d21fd91d0f91fda.jpg)
1**Project background and requirements**
Project location: Luyang District, Hefei, Anhui
Project Background:[PV Power generation and grid connection](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E5%85%89%E4%BC%8F%E5%8F%91%E7%94%B5%E5%B9%B6%E7%BD%91&zhida_source=entity)Project equipment monitoring
To achieve data analysis of electricity meters[Power Quality Analysis](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%B4%A8%E9%87%8F%E5%88%86%E6%9E%90&zhida_source=entity)Collect Real-time equipment data and anti arc island equipment data, effectively monitor electrical data, and achieve Real-time monitoring. Low cost, simple wiring, and wireless transmission method implementation Data Acquisition.
1. State Grid electricity meters Data Acquisition, Real-time collection, Remote Monitoring。
2、[Electric energy quality online detection device](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%B4%A8%E9%87%8F%E5%9C%A8%E7%BA%BF%E6%A3%80%E6%B5%8B%E8%A3%85%E7%BD%AE&zhida_source=entity)(Nanjing Canneng, model: NBQS-581)[Anti arc island protection device](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E9%98%B2%E5%BC%A7%E5%B2%9B%E4%BF%9D%E6%8A%A4%E8%A3%85%E7%BD%AE&zhida_source=entity)(Kezi Electric Power, model: KZB-300F)Data Acquisition, the conventional wiring method is complicated, and it is not a prerequisite for implementing a large number of wiring on site.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a2/a2516352a1bd7334.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/500f495b3c2f4f9a.jpg)
[Online monitoring of power quality](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%B4%A8%E9%87%8F%E5%9C%A8%E7%BA%BF%E7%9B%91%E6%B5%8B&zhida_source=entity)device
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/85973e1adaea6e06.jpg)
Corresponding to the devices that need to be collected
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d6/d6b42673b6ac1b3a.jpg)
Corresponding to the devices that need to be collected
1**Project Technical Proposal**
Overall implementation of technical solution architecture:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/502a25463ab63064.jpg)
Figure 2: Overall Implementation Plan
For electric meters, adopt[4G infrared meter reading product](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=4G%E7%BA%A2%E5%A4%96%E6%8A%84%E8%A1%A8%E4%BA%A7%E5%93%81&zhida_source=entity)（SC-GP-IR4G）， Implement non immersive installation collection.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/69/69d24504b8c2adc1.jpg)
Electricity meter collection plan
For the online detection device of power quality, the protection device of arc island, and the collection through the original equipment 485 communication port, supporting[4G wireless data acquisition terminal](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=4G%E6%97%A0%E7%BA%BF%E6%95%B0%E9%87%87%E7%BB%88%E7%AB%AF&zhida_source=entity)(SC-GP-GWRTU) implementation.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0b/0bee593617f7ebab.jpg)
Figure 4: Arc proof island[Power quality monitoring](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E7%94%B5%E8%83%BD%E8%B4%A8%E9%87%8F%E7%9B%91%E6%B5%8B&zhida_source=entity)Equipment collection plan
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/57/5788d1a38ad7e777.jpg)
Monitoring and collecting parameters for power quality
1**On site implementation process and installation docking**
**3.1** **Electricity meter Data Acquisition**
The integration of electricity meter collection is relatively simple, with a fixed probe and power acquisition equipment. After remote technical debugging of Protocol, Real-time can collect electricity meter data
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/65605209aabc7a36.jpg)
Implementation diagram for electricity meter collection
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2d/2d6f380013212bc1.jpg)
Implementation diagram for electricity meter collection
3.2 Online detection device for power quality and anti arc island protection device
Determine the 485 communication port of the device being collected and ensure that the collector can collect data through the 485 communication interface before wiring it on site.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4eea648a738171c8.jpg)
On site 485 communication wiring legend
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c3/c3170c3debcedc0f.jpg)
On site 485 communication wiring legend
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/48/485c6d3849b3224d.jpg)
On site 485 communication wiring legend
The communication interface cable of the collection device is fixed, and after the collection device is fixed and installed, power is supplied on site. The suction cup antenna and other accessories that come with it need to be placed in an open area to avoid the impact of a closed environment on 4G signal transmission.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/15/157210b5dffdf369.jpg)
On site collector[Installation wiring diagram](https://zhida.zhihu.com/search?content_id=255215258&content_type=Article&match_order=1&q=%E5%AE%89%E8%A3%85%E6%8E%A5%E7%BA%BF%E5%9B%BE&zhida_source=entity)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2e/2e2b05d5b4d0fa78.jpg)
Installation wiring diagram of on-site collector
1**Implementation of Data Acquisition Final Display**
The 4G infrared meter reading product and 4G wireless collection terminal are equipped with a dedicated data viewing cloud platform (Figure 8, Figure 9, Figure 10)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/01/01d82e8f9b5e5dc1.jpg)
Display of electricity meter data in the backend
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e7/e7ec7d4e67d75776.jpg)
Display of backend data for power quality monitoring
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1a/1a4aec5a77311784.jpg)
Display of backend data for anti arc island device