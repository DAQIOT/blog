<https://zhuanlan.zhihu.com/p/30977943498>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a5/a56ef49233ebb126.jpg)
## Product Overview
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/83/835dde1fc874f935.jpg)
[DAQ-GP-CL4G](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=DAQ-GP-CL4G&zhida_source=entity)The cleanliness monitoring terminal is[Shanghai DAQ-IoTNetwork Technology Co., Ltd](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E4%B8%8A%E6%B5%B7%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zhida_source=entity)A multifunctional dust particle counting device based on 4G wireless transmission has been launched, which extracts air samples through a built-in air pump and calculates the number of particles of different sizes using a built-in microprocessor. Can collect data on dust particle count, temperature and humidity, dew point, wind direction and speed in the environment.
The cleanliness monitor supports 4G/WIFI/RJ45 network port communication, with simple and convenient operation, intuitive interface, built-in lithium battery, and standard Type-C charging port, making it easy to carry. Suitable for environmental air quality testing in authoritative institutions such as blood centers, disease control centers, quality supervision institutes, as well as production enterprises and research departments such as pharmaceutical workshops and semiconductor workshops.
## Ordering specifications and selection
| model | transmission method | Feature Description |
| --- | --- | --- |
| DAQ -GP-CL4G | wireless | 4G communication, 220V AC/12V DC power supply, suitable for situations with high acquisition frequency or convenient external power supply. Because the device is set to be online for a long time by default, it can support remote configuration parameter debugging, and only needs to be installed and powered on on-site. |
| DAQ -GP-CLWIFI | wireless | WIFI communication, 220V AC/12V DC power supply, suitable for situations with high acquisition frequency or convenient external power supply. Only supports internal LAN data transmission. |
| DAQ -GP-CLRJ45 | wired | RJ45 communication, 20V AC/12V DC power supply, suitable for high acquisition frequency or convenient connection of external power supply and network port. |
## Service Philosophy
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## Product characteristic parameters
### Collection characteristics
* Particle detection range: 0.3-10 μ m
* Particle detection resolution: 1 μ g/m ³
* Particle range: 0~200000 particles/L
* Pressure detection range: ± 500 Pa
* Pressure detection error range: 0~1%
* Temperature measurement error range: ± 0.5 ℃
* Flow velocity measurement error range: ± 5% @ 2.83L
### Electrical Characteristics
* Power supply method: 12V DC power supply (power interface: DC5.5 \* 2.1mm female socket)
* Charging method: 5V DC power supply (power interface: Type-C)
* Battery capacity: 2000mA
* Working current: 550mA
* Standby current: 200mA  
  **Communication characteristics**
* Transmission method: 4G (default)/RJ45/WiFi
* Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP can customize other Protocol
* Data forwarding: supports any public network server
* [heartbeat packet](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packages.
* Registration Package: Supports custom registration packages that can be set as IMEI codes.  
  **structural characteristics**
* Antenna type: Rubber stick external antenna
* Screen: 480 \* 480 color LCD display screen (capacitive touch screen)
* Material: ABS plastic (shell)
* Weight: 800g
* Main body size: 215 \* 114 \* 48MM
|  |
| --- |
* Main installation method: adhesive, screw fastening installation  
  **Working environment**
* Temperature: -10 ℃~60 ℃
* Humidity: 0%~95% RH
## Core advantages of the product
* **Supports wireless transmission, simple installation, reduces wiring workload**
* **Supports built-in lithium battery and supports both handheld and online monitoring usage modes**
* **Support any[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Integrate with third-party software such as MES system to provide data integration Protocol**
* **Alarm over limit reminder function, in compliance with ISO14644-1 international standard and GB/T16292-1996 national standard**
* **Support remote data viewing through mobile apps and computer browsers**
* **Support historical data query function**
## Communication Protocol
### Protocol Explanation
Multiple push methods such as TCP/MQTT require users to provide the public IP (or domain name) address and port number of the cloud server when receiving data.
**Example of JSON format data message:**
{"flag0.3":51707.00,"flag0.5":9214.00,"flag1":622.00,"flag2.5":56.00,"flag5":16.00,"flag10":0,"tmp":16.75,"humi":26.28,"dp":-2.78,"diff":-0.01,"ID": " 30204BR221TODE88 "}
**Message parsing:**
{
Flag0.3 ": 51707.00,//0.3um particle count
Flag0.5 ": 9214.00,//0.5um particle count
'flag1': 622.00,//1um particle count
Flag2.5 ": 56.00,//2.5um particle count
Flag5 ": 16.00,//5um particle count
Flag10 ": 0,//10um particle count
" tmp ": 16.75, //Temperature value
" humi ": 26.28, //Humidity value
" dp ": -2.78, //Dew point value
" diff ": -0.01, //Differential pressure
ID ":" 30204BR221TODE88 "//Device ID
}
### Protocol Customization
If you need to customize other communication Protocol, you can contact the business personnel for communication.
## platform integration
### Default platform
The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2e/2e3be28e3a8a1ad2.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/17/1731c54b47030428.jpg)
Mobile access interface
### User specified platform
Taking Alibaba Cloud platform integration as an example, users are[Alibaba Cloud IoT platform](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)After creating products and adding devices, users need to provide a[triple](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E4%B8%89%E5%85%83%E7%BB%84&zhida_source=entity): {ProductKey, DeviceName, DeviceSecret} and the MQTT topic to be published.
For example, the values of a triplet are:
ProductKey = b0FMK1Ga5cp
DeviceName = 862991419835241
DeviceSecret = y7MTCG6Gk33Ux26bbWSpANl4OaI0bg5Q
## Precautions
This product comes with a default built-in feature upon leaving the factory[IoT SIM card](https://zhida.zhihu.com/search?content_id=255218237&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91SIM%E5%8D%A1&zhida_source=entity)The traffic fee is about 20 yuan per year, including free technical support fees and lifetime maintenance fees. If you need to use your own SIM card, please inform us in advance.