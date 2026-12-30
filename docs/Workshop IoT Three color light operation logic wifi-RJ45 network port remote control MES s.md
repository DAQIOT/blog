<https://zhuanlan.zhihu.com/p/26230711232>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=254268631&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=254268631&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
[Three color light operation logic](https://zhida.zhihu.com/search?content_id=254268631&content_type=Article&match_order=1&q=%E4%B8%89%E8%89%B2%E7%81%AF%E8%BF%90%E8%A1%8C%E9%80%BB%E8%BE%91&zhida_source=entity)：
1. After clicking on start, the light will turn green;
2. Click the pause button and the light will turn yellow;
3. Click the exception button and the light will turn red;
4. When the workstation is paused due to various abnormalities during the production process of the first task and the next production task is carried out, the color of the light depends on the production line status of the last task
{"buzzer1":0,"green1":0,"red1":0,"yellow1":0，"buzzer2":,"green2":0,"red2":0,"yellow2":0，"buzzer3":0,"green3":0,"red3":0,"yellow3":0}
Three-color warning light[API endpoint](https://zhida.zhihu.com/search?content_id=254268631&content_type=Article&match_order=1&q=API%E5%9C%B0%E5%9D%80&zhida_source=entity)：[http://IP:8001/ctrl](https://link.zhihu.com/?target=http%3A//ip%3A8001/ctrl)
JSON interface description:
| Green light off | {"green":0} |
| --- | --- |
| Green light on | {"green":1} |
| Yellow light off | {"yellow":0} |
| Yellow light on | {"yellow":1} |
| Red light off | {"red":0} |
| The red light is on. | {"red":1} |
| Buzzer off | {"buzzer":0} |
| Buzzer on | {"[buzzer](https://zhida.zhihu.com/search?content_id=254268631&content_type=Article&match_order=5&q=buzzer&zhida_source=entity)":1} |
Example: Control the buzzer to turn off
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9d56d8498747e7a0.jpg)