<https://zhuanlan.zhihu.com/p/2047714898831004382>
## **Motherboard Overview**
1bl7if\_0004 (QR code automatic recognition)
This motherboard is used[LTE Cat.1 bis](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=1&q=LTE+Cat.1+bis&zhida_source=entity)Communication module, powered by 3.6-4.2V lithium battery, using built-in[patch antenna](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=1&q=%E8%B4%B4%E7%89%87%E5%A4%A9%E7%BA%BF&zhida_source=entity)It is mainly suitable for battery powered scenarios where the dial parameters are read through camera photography.
## **Functional Overview**
support[4G full network connectivity](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=1&q=4G+%E5%85%A8%E7%BD%91%E9%80%9A&zhida_source=entity)
support[Low power active sleep mode](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=1&q=%E4%BD%8E%E5%8A%9F%E8%80%97%E4%B8%BB%E5%8A%A8%E4%BC%91%E7%9C%A0&zhida_source=entity)characteristic
Support 30W pixel camera remote transmission
Comes with flash feature
Support configuring collection parameters through cloud platform (after accumulating 200 sets of devices theoretically)
Support periodic sleep and scheduled wake-up work
Support external triggering wake-up work
Support HTTP scheduled image push
## **Interface Overview**
This motherboard provides the following:[X2.54 socket](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=1&q=X2.54+%E6%8E%A5%E6%8F%92%E5%8F%A3&zhida_source=entity)：
Battery powered input port
The interface diagram is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8d/8d25573163de51f5.jpg)
**Work interaction logic**
1. The platform should update the configuration and save it
2. Wake up the device
3. The device automatically retrieves updated configurations
4. Restart
5. Networking - After success - Take photos - Upload to the cloud
6. After completion, sleep and wait for the next cycle (automatic task interval time: unit minutes)
Sleep configuration parameters
It is recommended to use multiples of 5 within 1 hour here. Or a multiple of 60 minutes.
This way, the motherboard will proactively align the time, making the reporting time more aesthetically pleasing from a business perspective.
For example, if the sleep parameter is set to 10 minutes.
The device will wake up and start working at 0, 10, 20, 30, 40, and 50 minutes per hour.
Indicator light logic:
During the networking phase, the indicator light flashes rapidly,
Connected successfully, always on;
Networking failure, turn off, sleep mode, retry in 10 minutes.
After the data report, the indicator light flashes and then goes to sleep.
3. The flashing logic will only be executed when restarting or waking up. Default no flicker, saving power consumption.
## **power consumption test**
Scenario 1:
Collect every 5 minutes, immediately enter sleep mode after collection, collect 12 times, and report (once an hour for online reporting).
Use 1ua low-power Hall element.
24-hour power consumption monitoring is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/89/89a13adeb6a9b0d2.jpg)
Scenario 2:
Collect every 5 minutes, immediately enter sleep mode after collection, collect 12 times, and report (once an hour for online reporting).
Use 3ua low-power Hall elements.
\*\*If removed[Hall](https://zhida.zhihu.com/search?content_id=276559037&content_type=Article&match_order=3&q=%E9%9C%8D%E5%B0%94&zhida_source=entity)Wake up and sleep power consumption can be controlled within 3ua
The 30 hour power consumption monitoring is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6c/6cea6fa3ff2c2034.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4f/4fdd2b374cb687d1.jpg)
## **Production customization**
This motherboard supports the following customization for logarithmic acquisition:
Ø Hall wake-up or mechanical switch wake-up (button) can be selected
Ø Can specify the shell type