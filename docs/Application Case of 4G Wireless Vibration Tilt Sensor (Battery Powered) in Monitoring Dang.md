<https://zhuanlan.zhihu.com/p/2080258337820751214>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=283038919&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution professional provider, industrial IoT Data Acquisition expert (professional account), Shanghai DAQ-IoT Network Technology Co., Ltd. editor daq iot would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT [data acquisition](https://zhida.zhihu.com/search?content_id=283038919&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
1、 Product Technical Parameters
Tilt angle: Range ≥ ± 90 °;
Resolution: 0.001 °;
Accuracy 1: (F-QJ10AL) ± 0.05 ° (± 15 °);
Accuracy 2: (F-QJ10AH) ± 0.005 ° (± 15 °);
Temperature drift: (F-QJ10AL: ＜ ± 0.05 ° (-20~+50 ℃);
(F-QJ10AH:＜±0.005°（-20～+50℃）；
Acceleration: Range ± 2g;
Resolution: 0.01mg;
Accuracy: 1mg;
Vibration: Vibration frequency resolution: 1Hz;
Range: 1-128Hz;
Amplitude: Resolution 1mg, accuracy 3mg;
[LBS positioning](https://zhida.zhihu.com/search?content_id=283038919&content_type=Article&match_order=1&q=LBS%E5%AE%9A%E4%BD%8D&zhida_source=entity)Accuracy of 150m (standard);
Reporting interval: 0-24 hours, default is 12 hours;
Communication method: Wireless communication 4G;
Power supply mode: Lithium ion batteries can work continuously for 60 months (reporting cycle of 12 hours);
Average power consumption: less than 0.15mA@DC 3.6V (reporting cycle of 12 hours);
Communication protocol:[MQTT v3.1.1](https://zhida.zhihu.com/search?content_id=283038919&content_type=Article&match_order=1&q=MQTT+v3.1.1&zhida_source=entity)Standard Protocol;
Product material: high-strength, anti-aging engineering polyurethane;
Protection level: IP68.
http://weixin.qq.com/r/mp/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f0/f00abd500d4b4ade.jpg)![图片](https://picx.zhimg.com/v2-9f3aa5c146bf77441e867e78715a5263_1440w.jpg)
http://weixin.qq.com/r/mp/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
Report data field format
{
"success": true,
"message": "",
"code": 200,
"result": {
"records": [
{
"id": "2086974316930400258",
"createBy": null,
"createTime": "2026-08-11 08:33:46",
"updateBy": null,
"updateTime": null,
"sysOrgCode": null,
"deviceCode": "863237089586139",
"dataId": "2086974316699713538",
"devTime": 968716800000,
"signalValue": null,
"linePos": null,
"voltage": 3.501,
"tilt": -0.067,
"[eigenvalue](https://zhida.zhihu.com/search?content_id=283038919&content_type=Article&match_order=1&q=eigenvalue&zhida_source=entity)": null,
"xzAxis": -1011.751,
"yzAxis": -28.687,
"zzAxis": 178.078,
"longitude": null,
"latitude": null,
"deviceTransTime": "2000-09-12 08:00:00",
"redLight": null,
"yellowLight": null,
"blueLight": null,
"amplitude": null,
"frequency": null,
"tiltabs": 80.013,
"lon": null,
"lat": null,
"flag": "1",
DeviceCode\_dectText ":" Tilt Monitoring 57 "
}
],
"total": 4,
"size": 1,
"current": 1,
"pages": 4
},
"timestamp": 1786423980613
}
Format 2:
{
"id": "2029389163958124546",
"createBy": null,
"createTime": "2026-03-05 10:50:56",
"updateBy": null,
"updateTime": null,
"sysOrgCode": null,
"deviceCode": "863237088122530",
"dataId": "2029389163878432770",
"devTime": 1772679046000,
"signalValue": 20,
"linePos": "A-0",
"voltage": 3.423,
"tilt": 2.177,
"eigenvalue": 212.124,
"xzAxis": -81.0,
"yzAxis": 86.0,
"zzAxis": 1212.0,
"longitude": "118.87522053133128",
"latitude": "31.928125410244014",
"deviceTransTime": "2026-03-05 10:50:46",
"redLight": null,
"yellowLight": null,
"blueLight": null
}
Field Name Field Remarks Data Type
ID primary key string
Created by creator string
Create Time Creation Date string (date time)
UpdateBy Updating Person string
UpdateTime update date string (date time)
SysOrgCode department string
DeviceCode device encoding string
DataId Original Data ID string
DevTime device current time integer (int64)
SignalValue signal strength integer
LinePos section position string
Voltage (V) number
Tilt angle (°) number
Eigenvalue vibration characteristic value number
XzAxis x axis (mg) number
YzAxis y-axis (mg) number
ZzAxis z-axis (mg) number
Longitude string
Latitude string
DeviceTransTime device time string (date time)
RedLight red light status string
YellowLight status string
BlueLight blue light status string