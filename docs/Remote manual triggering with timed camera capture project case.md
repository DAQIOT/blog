<https://zhuanlan.zhihu.com/p/714724150>
1. Project Background
On site instruments（[Electromagnetic water meter flowmeter](https://zhida.zhihu.com/search?content_id=246957402&content_type=Article&match_order=1&q=%E7%94%B5%E7%A3%81%E6%B0%B4%E8%A1%A8%E6%B5%81%E9%87%8F%E8%AE%A1&zhida_source=entity)）The communication interface is occupied and cannot be remotely collected. But there is a LCD screen that can display values normally.
1. Project requirements
A project of a company in Xinjiang requires two instruments to be photographed at regular intervals, and on the mobile phone, manual commands from the app can also trigger photography and upload images to oneself[FTP server](https://zhida.zhihu.com/search?content_id=246957402&content_type=Article&match_order=1&q=FTP%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)On site, an external 220V power supply can be connected, and data can be uploaded to the public network.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f5/f5b975ab23489daf.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/949e05985bd78fe0.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6f/6fd633b92a14319e.jpg)
\*On site photos\*
2、 Technical solution
As this project can be powered externally and connected to the public network, the overall solution adopts the 800W pixel 4G provided by our company[Timed trigger camera for photography](https://zhida.zhihu.com/search?content_id=246957402&content_type=Article&match_order=1&q=%E5%AE%9A%E6%97%B6%E8%A7%A6%E5%8F%91%E5%BC%8F%E6%8B%8D%E7%85%A7%E7%9B%B8%E6%9C%BA&zhida_source=entity)Paired with data acquisition IoT 4G trigger[Intelligent Gateway](https://zhida.zhihu.com/search?content_id=246957402&content_type=Article&match_order=1&q=%E6%99%BA%E8%83%BD%E7%BD%91%E5%85%B3&zhida_source=entity)Principle: Through[4G Smart Gateway](https://zhida.zhihu.com/search?content_id=246957402&content_type=Article&match_order=1&q=4G%E6%99%BA%E8%83%BD%E7%BD%91%E5%85%B3&zhida_source=entity)The relay signal is connected to the trigger circuit of the camera to enable the APP to manually issue instructions for taking photos. In addition, Gateway can set the collection frequency to achieve automatic photography function.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/77/77746cf668b7cb9d.jpg)
\*4G triggered intelligent Gateway\*
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/45/45e1d6db0cda1619.jpg)
\*4G trigger camera\*
3、 Implementation process
1. Our company conducts Gateway and camera debugging before shipment, and confirms the automatic upload and manual issuance upload functions. After successful debugging, send it to the customer.
2. After receiving the equipment, the customer contacted our personnel to debug and configure the camera parameters, confirm the shooting angle and storage location. The bracket for installing the fixed camera needs to be ordered or customized according to the on-site environment.
3. After installation, cooperate with our personnel to remotely debug the trigger photography function and timed photography function. If both can operate normally, the implementation of this project is completed.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cd/cd22845ff06ddb2a.jpg)
\*Camera configuration\*
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/98/98747e3cf5a15c76.jpg)
\*Gateway Configuration\*
4、 On site installation display
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a5/a54649913e1b00cf.jpg)\*Fix the camera 10cm away from the instrument panel\*![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/93/933537000f8234ca.jpg)
\*4G Gateway powered on\*
![图片](https://picx.zhimg.com/v2-5f6fea819a0149f184c0f34da6ed6270_1440w.jpg)
\*External overall installation
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/31/31b01d75104e5f3d.jpg)
\*Computer control interface\*
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/63/63bcb1e1e489ac26.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/14/14ef95b76b0907a8.jpg)
\*Mobile control interface\*