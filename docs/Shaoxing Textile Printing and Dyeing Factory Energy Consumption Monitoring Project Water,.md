<https://zhuanlan.zhihu.com/p/721851479>
1Project background and requirements
Project location: Zhejiang Province[Shaoxing Jinxianghui Textile Printing and Dyeing Factory](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E7%BB%8D%E5%85%B4%E9%87%91%E7%A5%A5%E6%83%A0%E7%BA%BA%E7%BB%87%E5%8D%B0%E6%9F%93%E5%8E%82&zhida_source=entity)
Shaoxing Jinxianghui Textile Printing and Dyeing Co., Ltd. was established in May 2007, formerly known as Shaoxing County Jinxianghui Textile Printing and Dyeing Co., Ltd. The company is located in[Shaoxing City](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E7%BB%8D%E5%85%B4%E5%B8%82&zhida_source=entity)No. 1688 Zhenghai Road, Ma'an Street, Keqiao District, is a professional enterprise engaged in various textile fabric dyeing and finishing processing.
Project background: Energy consumption monitoring of printing and dyeing factories
To achieve internal energy consumption statistics in the factory and monitor water, electricity, and coal data Real-time, it is now necessary to
Electricity meter, water meter, gas meter[Electric energy efficiency monitoring terminal](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E7%94%B5%E5%8A%9B%E8%83%BD%E6%95%88%E7%9B%91%E6%B5%8B%E7%BB%88%E7%AB%AF&zhida_source=entity)Data Acquisition。 Especially for mechanical water meters that do not have external communication interfaces[State Grid Protocol electric meter](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E5%9B%BD%E7%BD%91%E5%8D%8F%E8%AE%AE%E7%94%B5%E8%A1%A8&zhida_source=entity)Implement Data Acquisition when the 485 communication interface is occupied or the electricity meter is sealed with lead. Realize low-cost, simple wiring, and wireless transmission method implementation Data Acquisition.
## one point one State Grid Electric Meter Data Remote Real-time Collection
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dca16554ff325335.jpg)
Electricity meter in the factory area
## one point two Visual data collection for industrial water meters and gas meters
![图片](https://picx.zhimg.com/v2-4809c172751821619bc62bf72a06d6a0_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bc/bcc5b513d78e6efd.jpg)
Left gas meter, right industrial water meter
## one point three Electric energy efficiency monitoring terminal Data Acquisition
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e0/e033a55daf6b1653.jpg)
Electric energy efficiency monitoring terminal
This device brand is Lin Yang, model TLY2565, supports 645 Protocol, can collect data through the 485 interface, and requires 4G transmission to the customer platform.
# two Project Technical Proposal
## two point one Electricity meter collection plan
We adopt our main 4G infrared meter reading product (SC-GP-IR4G), which utilizes the infrared communication port Data Acquisition of the electric meter to transmit data to the customer platform in 4G mode, achieving non-invasive installation and collection.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a5/a572e990f635df53.jpg)
Electricity meter collection plan
## two point two Water and gas meter collection plan
Collection and use of industrial water meters and gas meters within the factory area[Micro power wireless camera meter reader](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E5%BE%AE%E5%8A%9F%E8%80%97%E6%97%A0%E7%BA%BF%E6%8B%8D%E7%85%A7%E6%8A%84%E8%A1%A8%E5%99%A8&zhida_source=entity)（SC-LP-CAM)， Perform OCR recognition and transmit data to the platform.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/93/93b6c8d180660157.jpg)
Water and gas meter collection plan
## two point three Power Energy Efficiency Monitoring Terminal Data Acquisition Solution
The TLY2565 power energy efficiency monitoring terminal supports 485 communication, and RS-485 interface communication Protocol can be optionally configured to support DL/T645.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee48c8d0e5d9e150.jpg)
Power Energy Efficiency Monitoring Terminal Data Acquisition Solution
# three On site implementation process and installation docking
## three point one On site installation of electric meter Data Acquisition
The integration of electricity meter collection is relatively simple. First, align the 4G infrared meter reading probe with the infrared communication port of the electricity meter, fix it, and then power on the collection device. After remote technical debugging, the electricity meter data can be collected and pushed to the customer platform. Ordinary workers can install it, greatly reducing labor costs.
Attention on site: The suction cup antenna and other accessories that come with it need to be placed in an open area to avoid a sealed environment affecting 4G signal transmission.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aa620bc8eb2ed9c5.jpg)
![图片](https://picx.zhimg.com/v2-445aeb77ba11af9065e9b7e387e9db10_1440w.jpg) [4G infrared meter reader](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=4G%E7%BA%A2%E5%A4%96%E6%8A%84%E8%A1%A8%E5%99%A8&zhida_source=entity)On site installation diagram
## three point two On site installation and collection of water and gas meters
The low-power wireless camera meter reading device is directly covered on the water meter and gas meter, fixed with zip ties or 3m glue. The device has a good camera frequency and transmits data to the platform for data recognition at regular intervals. This device is suitable for on-site installation of gas meters due to its explosion-proof, battery powered, and low-power characteristics.
![图片](https://picx.zhimg.com/v2-72e0bef046c85d2ba74d0324e0a1c1c1_1440w.jpg)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/628026ef7c2b23a0.jpg)
On site installation diagram of low-power wireless camera meter reader
## three point three Electric energy efficiency monitoring terminal Data Acquisition
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2b/2b9f3249c9ad72e9.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/61/613c4785872f164e.jpg)
On site collector[Installation wiring diagram](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E5%AE%89%E8%A3%85%E6%8E%A5%E7%BA%BF%E5%9B%BE&zhida_source=entity)
The terminal provides a 485 interface and communication Protocol supports DL/T 645. It can be connected to our 4G acquisition module through a twisted pair 485 interface, and remotely debugged withProtocolto push the third-party cloud platform specified by the customer in 4G mode.
# four Third party format for data push
Our 4G devices support direct data push to third parties, with free TCP/UDP transmission by default Protocol, in JSON data format. Below is[Client server](https://zhida.zhihu.com/search?content_id=248541680&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Received data format.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c3/c32e206070abbac3.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fc/fc176e8b0e47fdda.jpg)
# five List of some instruments in the park
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f6/f6558f801f186c7e.jpg)