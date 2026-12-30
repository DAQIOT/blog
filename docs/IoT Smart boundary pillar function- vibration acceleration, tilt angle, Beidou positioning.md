<https://zhuanlan.zhihu.com/p/714414777>
as[IoTData Acquisitionsolution](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88&zhida_source=entity)Professional provider, Daq IoT, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
[Smart boundary markers](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=%E6%99%BA%E6%85%A7%E7%95%8C%E6%A1%A9&zhida_source=entity)Appearance and Function Introduction
1. Project Background  
   The Department of Civil Affairs of XX Province is building a smart boundary marker intelligent perception service system throughout the province, breaking the manual on-site inspection mode of boundary markers through the use ofIoT. There are over 2000 boundary markers in the province. At present, the design method is to drill cylindrical holes above the boundary posts made of marble material, embed the smart boundary posts with integrated IoT functions, cover them with marble covers, and achieve IoT Real-time monitoring of the status of the boundary posts, including vibration acceleration[angle of inclination](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E8%A7%92&zhida_source=entity)Information such as location (Beidou) and power consumption of smart boundary markers.  
   The boundary markers are as follows:
![图片](https://picx.zhimg.com/v2-60de2440b60c07453728385902c2b16a_1440w.jpg)![图片](https://picx.zhimg.com/v2-72c9421bd28ca2817e006ff8ebf838ee_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5d/5d57447f247377aa.jpg)
1. Appearance  
   The intelligent boundary pillar requires a cylindrical shape as a whole. Height less than or equal to 15cm, diameter less than or equal to 5cm. The battery can be disassembled and replaced. The top cover is easy to lift. The material and design should be waterproof and dustproof.  
   The similar rendering is shown below.
![图片](https://picx.zhimg.com/v2-5d26f118bfd74b44ae490ff5a010bac3_1440w.jpg)![图片](https://picx.zhimg.com/v2-13c84d69ba238bc724bd0bf71c5be7db_1440w.jpg)
Side view Top view
1. function
1. Smart boundary markers need to integrate monitoring of vibration acceleration, tilt angle, positioning (Beidou), and electricity monitoring[NB-IOT communication](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=NB-IOT%E9%80%9A%E8%AE%AF&zhida_source=entity)、 The modules related to MCU and other functions, such asIoT, transmit data to our unit's server when the device experiences vibration acceleration, tilt angle, and position exceeding the set threshold (our unit will develop corresponding backend interfaces to receive message information). The data includes information such as vibration acceleration, tilt angle, position, and electricity level. During non tilting, vibration, and position movement times, all working devices are in a sleep state except for waking up all devices once a week to send data.
2. The battery life of the smart boundary pillar is 3 to 5 years, and users can disassemble and replace the battery themselves.
3. The transmission of intelligent boundary pillar messages Protocol is HTTPS.
4. The monitoring terminal should meet the following environmental safety requirements:  
   Temperature: It should be able to work normally in an environment of at least -20 ℃~60 ℃;  
   Humidity: It should be able to work normally in an environment with a relative humidity of ≤ 95%;  
   Waterproof and dustproof performance: should reach[IP65](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=IP65&zhida_source=entity)Above and above, and in compliance with the relevant provisions of GB/T 4208-2017;  
   Corrosion resistance: should be able to withstand at least[salt fog](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=%E7%9B%90%E9%9B%BE&zhida_source=entity)Normal operation in ≤ 5% NaCl environment.
5. Smart boundary marker transmission message format
The message format design should refer to Figure 1 and meet the following requirements:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a9836d7e1a965b1.jpg)
Example message format
①[IMEI](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=IMEI&zhida_source=entity)Code: Each device has a unique and fixed 15 digit device IMEI code;
②[tilt angle](https://zhida.zhihu.com/search?content_id=246888850&content_type=Article&match_order=1&q=%E5%80%BE%E6%96%9C%E8%A7%92%E5%BA%A6&zhida_source=entity)Under normal conditions, the tilt angle is 0.0 °, and under extreme complete tilt conditions, it is 90.0 °, which means the tilt angle range is 0.0-90.0 ° with an accuracy of 0.1 °;
③ Acceleration: Under normal conditions, the acceleration is 0.0G with an accuracy of 0.1G;
④ Electricity percentage: The percentage status of electricity, which is an integer from 0 to 100;
⑤ ⑥ Longitude and latitude: ⑤ is longitude ⑥ is latitude. When the positioning is unsuccessful, ⑤ and ⑥ become 0 (i.e. 0,0) respectively;
A complete piece of data includes', 'as a delimiter.