<https://zhuanlan.zhihu.com/p/1897968970868451074>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=256786332&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=256786332&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
4. Pause playback task
Send: MP3 PAUSE; Mobile APP user 011234; Task name;
Return: OK, task name
5. Resume playback task
Send: MP3 RESUME; Mobile APP user 011234; Task name;
Return: OK, task name
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/33/334702b32d31845b.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9f/9fa62c6a0682a231.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/01/010eb9073b1a4f21.jpg)
Task function below: Modify the playback status of the platform to pause or resume playback,[mqttProtocol](https://zhida.zhihu.com/search?content_id=256786332&content_type=Article&match_order=1&q=mqtt%E5%8D%8F%E8%AE%AE&zhida_source=entity)The corresponding JSON format is {'play\_stus': 'pause playback'}
{'play\_stus': 'Continue playing'}, forward according to UDP mode, control MP3 playback status