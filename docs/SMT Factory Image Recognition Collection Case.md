<https://zhuanlan.zhihu.com/p/8950753942>
![图片](https://picx.zhimg.com/v2-4c47fa905c9d788d48cbd5b407d040be_1440w.jpg)
[SMT](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=SMT&zhida_source=entity)Workshop photos
![图片](https://picx.zhimg.com/v2-926064ce16f6afe088290ee714f72050_1440w.jpg)
Workshop photos
As shown in the above picture, located in Yiwu, Zhejiang Province[SMT factory](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=SMT%E5%B7%A5%E5%8E%82&zhida_source=entity)The SMT machine[host computer](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=%E4%B8%8A%E4%BD%8D%E6%9C%BA&zhida_source=entity)The software has a numerical display interface that can display the operating status data of the surface mount machine. The project requirement is to collect equipment operation status data, according to[MQTT network Protocol](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=MQTT%E7%BD%91%E7%BB%9C%E5%8D%8F%E8%AE%AE&zhida_source=entity)upload to[MES system](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)。
The following is a list of equipment for project research:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/49/49bbb765aaf18bda.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d2/d23b794289f2583c.jpg)
If you want to obtain the operating data of the SMT machine and connect it with the MES system, you need to contact the SMT machine manufacturer, open authorization, and the fee is very high, estimated to be 50000 to 100000 yuan.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/652502803dc925bc.jpg)
Photo of the upper computer of the SMT equipment in the workshop
Therefore, in order to help customers reduce implementation costs, we have chosen[Screen recognition scheme](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=%E5%B1%8F%E5%B9%95%E8%AF%86%E5%88%AB%E6%96%B9%E6%A1%88&zhida_source=entity)We adopted a compromise solution of taking timed screenshots to identify software interface data on the screen. We use the instrument recognition software provided by our company.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/36/36899bd68f999e53.jpg)
Screen recognition software interface
As shown in the above figure, after recognizing the screen values, follow the requirements[mqttProtocol](https://zhida.zhihu.com/search?content_id=250812909&content_type=Article&match_order=1&q=mqtt%E5%8D%8F%E8%AE%AE&zhida_source=entity)， Upload data in JSON format and connect to MES system. This solution eliminates the hassle of Protocol docking and costs only about one tenth of the activation authorization fee.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/db/db303b4f4d19747e.jpg)
MQTTProtocoldata upload and debugging interface