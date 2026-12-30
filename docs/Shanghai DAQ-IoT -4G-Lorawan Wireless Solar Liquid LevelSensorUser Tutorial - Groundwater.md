<https://zhuanlan.zhihu.com/p/2078889957716915783>
Received[Solar liquid level Sensor](https://zhida.zhihu.com/search?content_id=282817836&content_type=Article&match_order=1&q=%E5%A4%AA%E9%98%B3%E8%83%BD%E6%B6%B2%E4%BD%8D%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)After the product is produced, the device needs to be placed in a place with sufficient sunlight.
1. Place the probe at the bottom of the liquid being tested. As shown in Figure 1 below.
![图片](https://picx.zhimg.com/v2-473758dfd0e6d152fa1e3dd29853f7b6_1440w.jpg)
**Figure 1**
1. open[solar energy equipment](https://zhida.zhihu.com/search?content_id=282817836&content_type=Article&match_order=1&q=%E5%A4%AA%E9%98%B3%E8%83%BD%E8%AE%BE%E5%A4%87&zhida_source=entity)On the upper panel, turn the switch to the ON position and wait for a moment for the red power indicator light (NET) to flash. As shown in Figure 2
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cb/cba52e34a1200edb.jpg)
**Figure 2**
1. Log in to the platform based on your existing account and password to check if the data has been updated. As shown in Figure 3
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d361240173a0b7f.jpg)
**Figure 3**
1. Just fix the device with screws. As shown in Figure 4
![图片](https://picx.zhimg.com/v2-ccfb6e405dea83682b5ffa2f0d48f82c_1440w.jpg)
**Figure 4**
(5) Platform trigger alarm addition:
[Trigger function](https://zhida.zhihu.com/search?content_id=282817836&content_type=Article&match_order=1&q=%E8%A7%A6%E5%8F%91%E5%99%A8%E5%8A%9F%E8%83%BD&zhida_source=entity)Function: Push alarm messages (SMS, voice, email)
The trigger function depends on the device Real-time reporting data to trigger execution, which means that the trigger condition will only be judged when the device sends data to the server, and will be triggered if the condition is met.
From top to bottom, it includes four types of settings: binding devices and Sensor, triggering conditions[Alarm contact person](https://zhida.zhihu.com/search?content_id=282817836&content_type=Article&match_order=1&q=%E6%8A%A5%E8%AD%A6%E8%81%94%E7%B3%BB%E4%BA%BA&zhida_source=entity)As shown in Figure 5:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/48/484b5b1cfb55dc44.jpg)
**Figure 5**
**trigger condition**
Multiple triggering conditions can be added, each corresponding to an independent trigger that does not affect each other. (Recommended to add a condition for the first time)
The conditions included are as follows:
Value higher than X: Determine how much Sensor is greater than;
Value below Y: Determine how much Sensor is less than;
Value higher than X or lower than Y: logical or relationship, triggered as long as one is met, note that X must be greater than Y;
Value higher than X or lower than Y for more than M minutes: Logic or relationship, triggered as long as one condition is met and lasts for M minutes, note that X must be greater than Y;
Alarm for values higher than X and recovery for values lower than Y: Alarm for values greater than X, but do not recover when they are less than X, and must be less than Y to recover. Note that X must be greater than Y;
Alarm for values below X and recovery for values above Y: Alarm for values below X, but do not recover when they are above X. They must be above Y to recover. Note that X must be less than Y;
Value between X and Y: Logic and condition, triggered only when the value is greater than X and less than Y, note that X must be less than Y;
Values between X and Y exceeding M minutes: Logic and condition, values between X and Y must be greater than X and less than Y and last for M minutes before triggering. Note that X must be less than Y;
The value exceeds M minutes and is higher than X: it is triggered only when it is greater than X and lasts for M minutes;
The value exceeds M minutes and is lower than Y: it is triggered only when it is less than Y and lasts for M minutes;
Sensor Not connected: Triggered when Sensor drops;
Sensor has not been connected for more than M minutes: Sensor will only be triggered after being disconnected for M minutes;
Switch ON: For switch type Sensor, if the switch is turned on (or the value is 1), it triggers.
Switch OFF: For switch type Sensor, if the switch is turned off (or the value is 0), it will trigger.
Value equals X: Triggered when data equals X.
Value not equal to X: Triggered when data is not equal to X.
**Alarm contact person**
To contact HR, you need to add it in the user center (contact list) first. When adding triggers,
Just select the already added contacts, each contact has 3 alarm methods to choose from. As shown in Figure 6 below
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/90dc392936a2c8a3.jpg)
**Figure 6**
Select the alarm method that is actually needed and check it. It is not recommended to check all of them. Each method also corresponds to a separate trigger (multiple contacts checking the same alarm method share the same trigger).
Alarm method description:
SMS: A fee of 0.08 yuan per message is required, and purchases can be made in the user center;
Voice: A fee of 0.08 yuan per message is required, which can be purchased in the user center;
Email: A fee of 0.01 yuan per item is required for purchase in the user center.
[User Center] - [Cost Center] - [Account Assets] Purchase, as shown in the following figure
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/cd/cdd5b5b3e426fc13.jpg)
**Figure 7**