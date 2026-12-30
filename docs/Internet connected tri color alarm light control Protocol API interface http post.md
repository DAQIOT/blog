<https://zhuanlan.zhihu.com/p/698327185>
## [Networked tri color alarm light control Protocol](https://zhida.zhihu.com/search?content_id=243313949&content_type=Article&match_order=1&q=%E8%81%94%E7%BD%91%E4%B8%89%E8%89%B2%E6%8A%A5%E8%AD%A6%E7%81%AF%E6%8E%A7%E5%88%B6%E5%8D%8F%E8%AE%AE&zhida_source=entity)API interface[http post](https://zhida.zhihu.com/search?content_id=243313949&content_type=Article&match_order=1&q=http+post&zhida_source=entity)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6f/6fbf774ed085e009.jpg)
API address for tri color alarm light:[http://IP:8001/ctrl](https://link.zhihu.com/?target=http%3A//ip%3A8001/ctrl)
Interface Description:
| Green light off | {"green":0} |
| --- | --- |
| Green light on | {"green":1} |
| Yellow light off | {"yellow":0} |
| Yellow light on | {"yellow":1} |
| Red light off | {"red":0} |
| The red light is on. | {"red":1} |
| Buzzer off | {"[buzzer](https://zhida.zhihu.com/search?content_id=243313949&content_type=Article&match_order=1&q=buzzer&zhida_source=entity)":0} |
| Buzzer on | {"buzzer":1} |
Example: Control the buzzer to turn off
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1e/1e89c564d024df39.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6f/6f514bd0b4eae1f3.jpg)