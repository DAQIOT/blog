<https://zhuanlan.zhihu.com/p/669097833>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8d/8d007bf865d4b3d3.jpg)
Low power solar powered wireless RTU collector, downstream supports timed acquisition of various 485 interfaces Sensor, outputs 5V/12V voltage externally, and upstream supports various[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Access.
DAQ-SP-X4G is a solar powered wireless series launched byShanghai DAQ-IoTTechnology. It supports 4G wireless communication by default and can remotely monitor and connect with various RS485 communication basedSensoror probes, such as immersion liquid level, temperature and humidity, illumination, etc[Wind speed and direction Sensor](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E9%A3%8E%E9%80%9F%E9%A3%8E%E5%90%91%E4%BC%A0%E6%84%9F%E5%99%A8&zhida_source=entity)Tilt angle Sensor, electronic water gauge and other outdoor scenes Sensor.
The product is equipped with a rechargeable lithium battery, outdoor rainproof, and comes with a versatile bracket for easy outdoor installation. The built-in 4G IoT SIM card can directly access the IoT cloud platform and view data information directly on mobile WeChat or websites. Suitable for various remote monitoring scenarios where outdoor power supply is inconvenient.
## **1** **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## **2** **Product characteristic parameters**
## **2.1** **Collection characteristics**
Acquisition interface: RS485
External output voltage: 5V/12V @ 1A
## **2.2** **Electrical Characteristics**
l [solar panel](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E5%A4%AA%E9%98%B3%E8%83%BD%E6%9D%BF&zhida_source=entity)Power: 4.2W
Device power consumption:<=3W (default)
Battery capacity: 4Ah (expandable)
## **2.3** **Communication characteristics**
Support 4G network
Customizable WiFi/[LoRa](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=LoRa&zhida_source=entity)Waiting for other communication methods
## **2.4** **structural characteristics**
Overall dimensions of the host: 175 × 165 × 45mm
Protection level: IP65
## **2.5** **storage environment**
Temperature range: -20 ℃ to 60 ℃
## **3** **Core advantages of the product**
**u** **Self powered, using clean energy to achieve 'zero carbon'**
**u** **Easy installation, quick deployment, helping the IoT project to land quickly**
**u** **Support custom registration packages and[heartbeat packet](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Facilitate platform differentiation of devices.**
**u** **Support any IoT cloud platform and[configuration software](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E7%BB%84%E6%80%81%E8%BD%AF%E4%BB%B6&zhida_source=entity)Provide data Protocol docking**
**u** **support[Alibaba Cloud](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91&zhida_source=entity)Baidu[Heavenly Craft](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E5%A4%A9%E5%B7%A5&zhida_source=entity)、OneNet、[Tencent Cloud](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E8%85%BE%E8%AE%AF%E4%BA%91&zhida_source=entity)Mainstream cloud platforms**
**u** **Support external multiple channels Sensor**
**u** **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to minimize personnel costs for on-site construction and maintenance**
## **4** **Communication Protocol**
The data upload method supports RS485, TCP, UDP, HTTP[MQTT](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)Waiting for mainstream communication methods, data formats can be used[modbus](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=modbus&zhida_source=entity)Or integrate with third-party platforms through JSON.
## **4.1** **[data reporting](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%8A%A5&zhida_source=entity)Explanation of Communication Protocol Analysis**
Example of parsing JSON format data message:
{
"tempeature":18.5, //Temperature ° C
"wind":4.2, //Wind speed m/s
"liquid level":8, //Liquid level depth m
"illumination":476, //Illuminance value [Lux](https://zhida.zhihu.com/search?content_id=236818814&content_type=Article&match_order=1&q=Lux&zhida_source=entity)
"energy":0, //Electricity consumption 6 kWh
"power":0, //Power 4 W
"id":"861658062222974", //Device ID
}