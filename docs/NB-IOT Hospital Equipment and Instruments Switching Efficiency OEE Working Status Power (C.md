<https://zhuanlan.zhihu.com/p/371491189>
Electric power monitoring instruments
Socket type wireless current acquisition Sensor, using 4G/NB-[IOT](https://zhida.zhihu.com/search?content_id=170683416&content_type=Article&match_order=1&q=IOT&zhida_source=entity)Establish communication with the cloud platform using theNB-IoTmethod. Report the detected working current of the equipment to the cloud platform for users to monitor the working status of the electrical equipment.
Easy to use, no user configuration required, simply plug in and it will automatically connect to[cloud platform](https://zhida.zhihu.com/search?content_id=170683416&content_type=Article&match_order=3&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)And automatically report data.
This product comes with a plug and socket, which is easy to install and widely used for current monitoring and collection of 220V electrical equipment. It can be used to determine the on/off working status of the equipment, analyze the usage rate of the equipment, and other scenarios.
Application scenario: Hospital equipment power monitoring
Requirement description:
1. Current tag, built-in 260mAH rechargeable lithium polymer battery, supports precise positioning and monitoring level current monitoring up to the room level;
2. Input AC current: 0-10A;
3. AC voltage transmission: 220V measurement current accuracy: 0.01A, supports monitoring equipment's actual power demand, supports monitoring N current items, supports current limit alarm; Wake up distance: 2-4 meters;
4. Status indicator light: low battery warning
Data format:
Default TCP/UDPProtocol, reported in JSON string format. Contains current value and device ID number.
{
"U": 221, //Voltage value
"I": 2.62, //Current value
"P": 579, //Power value
"ID": "860344048491162", //ID
"lon":106, //Longitude
Lat ": 29//Latitude
T ": 1623727703//Latitude
}
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4b/4bbac30d1d67ab14.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/8638aaa80cb3ef9f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/37/370c03095e54cafe.jpg)