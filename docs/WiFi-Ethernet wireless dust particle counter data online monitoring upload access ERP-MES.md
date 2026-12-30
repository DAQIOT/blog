<https://zhuanlan.zhihu.com/p/1903167663154374278>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
[DAQ-GP-CL4G](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=DAQ-GP-CL4G&zhida_source=entity)The cleanliness monitoring terminal is a multifunctional dust particle counting device based on 4G wireless transmission launched byShanghai DAQ-IoT. It extracts air samples through a built-in air pump and calculates the number of particles of different sizes using a built-in microprocessor. Can collect data on dust particle count, temperature and humidity, dew point, wind direction and speed in the environment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a7/a7616ca60294c950.jpg)
WiFi wireless[Dust particle counter](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=%E5%B0%98%E5%9F%83%E7%B2%92%E5%AD%90%E8%AE%A1%E6%95%B0%E5%99%A8&zhida_source=entity)
The cleanliness monitor supports 4G/WIFI/RJ45 network port communication, with simple and convenient operation, intuitive interface, built-in lithium battery, and standard Type-C charging port, making it easy to carry. Suitable for authoritative institutions such as blood centers, disease control centers, quality supervision institutes, as well as production enterprises and research departments such as pharmaceutical workshops and semiconductor workshops[Air quality testing](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=%E7%A9%BA%E6%B0%94%E8%B4%A8%E9%87%8F%E6%A3%80%E6%B5%8B&zhida_source=entity)。
Ordering specifications and selection
model
transmission method
Feature Description
DAQ-GP-CL4G wireless 4G communication, powered by 220V AC/12V DC, suitable for situations with high acquisition frequency or convenient external power supply. Because the device is set to be online for a long time by default, it can support remote configuration parameter debugging, and only needs to be installed and powered on on-site.
DAQ-GP-CLFWIFI wireless WIFI communication, powered by 220V AC/12V DC, suitable for high acquisition frequency or convenient external power supply occasions. Only supports internal LAN data transmission.
DAQ-GP-CLRRJ45 wired RJ45 communication, 20V AC/12V DC power supply, suitable for high acquisition frequency or convenient connection of external power supply and network port.
service idea
Our company solemnly promises:
You are not only purchasing products, but also receiving meticulous and thoughtful technical support services!!! ( =^\_^= )
This product only requires ordinary workers to connect and install it on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
Product characteristic parameters
Collection characteristics
Particle detection range: 0.3-10 μ m
Particle detection resolution: 1 μ g/m ³
Particle range: 0~200000 particles/L
Pressure detection range: ± 500 Pa
Pressure detection error range: 0~1%
Temperature measurement error range: ± 0.5 ℃
Flow velocity measurement error range: ± 5% @ 2.83L
Electrical Characteristics
Power supply method: 12V DC power supply (power interface: DC5.5 \* 2.1mm female socket)
Charging method: 5V DC power supply (power interface: Type-C)
Battery capacity: 2000mA
Working current: 550mA
Standby current: 200mA  
Communication characteristics
Transmission method: 4G (default)/RJ45/WiFi
Communication Protocol:[MQTT](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/TCP can customize other Protocol
Data forwarding: supports any public network server
[heartbeat packet](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=%E5%BF%83%E8%B7%B3%E5%8C%85&zhida_source=entity)Support custom heartbeat packages.
Registration Package: Supports custom registration packages, which can be set as[IMEI](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=IMEI&zhida_source=entity)The code.  
structural characteristics
Antenna type: Rubber stick external antenna
Screen: 480 \* 480 color LCD display screen (capacitive touch screen)
Material: ABS plastic (shell)
Weight: 800g
Main body size: 215 \* 114 \* 48MM
Main installation method: adhesive, screw fastening installation  
Working environment
Temperature: -10 ℃~60 ℃
Humidity: 0%~95% RH
Core advantages of the product
Supports wireless transmission, simple installation, reduces wiring workload
Supports built-in lithium battery and supports both handheld and online monitoring usage modes
Support any IoT cloud platform and[MES system](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)Waiting for third-party software to provide data docking Protocol
Alarm over limit reminder function, in compliance with ISO14644-1 international standard and GB/T16292-1996 national standard
Support remote data viewing through mobile apps and computer browsers
Support historical data query function
Communication Protocol
Protocol Explanation
Multiple push methods such as TCP/MQTT require cloud servers for users to receive data[public IP](https://zhida.zhihu.com/search?content_id=257390857&content_type=Article&match_order=1&q=%E5%85%AC%E7%BD%91IP&zhida_source=entity)(or domain name) address and port number.
Example of JSON format data message:
{"flag0.3":51707.00,"flag0.5":9214.00,"flag1":622.00,"flag2.5":56.00,"flag5":16.00,"flag10":0,"tmp":16.75,"humi":26.28,"dp":-2.78,"diff":-0.01,"ID": " 30204BR221TODE88 "}
Message parsing:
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
Protocol Customization
If you need to customize other communication Protocol, you can contact the business personnel for communication.
platform integration
Default platform
The product is connected to our designated open industrial IoT platform by default when it leaves the factory. The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c08b1ec06cab7aef.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/33/3381181042902034.jpg)
Mobile access interface