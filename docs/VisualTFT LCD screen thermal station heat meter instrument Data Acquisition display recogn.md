<https://zhuanlan.zhihu.com/p/7100862687>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f3/f314934048e70afc.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4e/4e839bc663aa5062.jpg)
1.1 Identify the main program as CDialRecService.exe
1.2 Supports multiple types of[digital instrument](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=%E6%95%B0%E5%AD%97%E4%BB%AA%E8%A1%A8&zhida_source=entity)distinguish.
1.3 Supports two modes: manual box selection and automatic instrument area recognition+box selection. Manual selection does not require training and has fast recognition speed, but it has poor tolerance for instrument movement and must ensure that the relative position between the camera and the instrument remains unchanged. Automatic instrument area recognition+box selection, requires collecting sample images for annotation training, supports small movements of the instrument, and has a slow recognition speed.
1.4 It is necessary to install the VS runtime environment.
1.5 Supports local directory/FTP/HTTP/[CGI](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=CGI&zhida_source=entity)The commonly used method to obtain images is CGI.
1.6 CGI mode can automatically connect the camera to capture images and store them in a specified directory.
1.7 After adjusting the recognition parameters in the configuration interface, it will take effect without restarting the software.
1.8 Support[Modbus service](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=modbus%E6%9C%8D%E5%8A%A1&zhida_source=entity)And the client publishes data.
1.9 Support[RMQ](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=RMQ&zhida_source=entity)/AMQ/[MQTT](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)Publish data.
1.10 Support[MySQL database](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=mysql%E6%95%B0%E6%8D%AE%E5%BA%93&zhida_source=entity)record.
1.11 Provide local recognition result query and scheduled export function
2.**Instructions for Use**
2.1**software installation**
[Green software](https://zhida.zhihu.com/search?content_id=250442827&content_type=Article&match_order=1&q=%E7%BB%BF%E8%89%B2%E8%BD%AF%E4%BB%B6&zhida_source=entity)No installation required, copy to any location and double-click on the main program to run.
2.2**software documentation**
1. Software Catalog
2. Software startup
The software startup interface is shown in the figure above, and you can switch to the application software parameter page for parameter settings