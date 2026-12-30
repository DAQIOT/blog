<https://zhuanlan.zhihu.com/p/540723373>
[Project case: High-temperature steam temperature and pressure monitoring of a steel plant pipeline based on NB-IoT micro-power wireless temperature/pressure integrated sensor\_iDAQ-IoT - Shanghai/Henan Blog - CSDN Blog](https://link.zhihu.com/?target=https%3A//blog.csdn.net/qq_15627707/article/details/122037549%3Fspm%3D1001.2014.3001.5501)
![图片](https://picx.zhimg.com/v2-573f72cdcb7af0eaf3ae718ae39618c8_1440w.jpg)
Reports once per hour, NB-IoT battery-powered, measures steam temperature and pressure; one device leads out two sensor probes, one for temperature and one for pressure
The accuracy requirement is not high; 2%~5% is sufficient. The probes are preferably threaded so they can be screwed onto the pipeline; this makes installation firm and less likely to fall off.
Monitoring purpose: monitor whether the valve leaks; if the valve leaks, both temperature and pressure will change significantly.
Pressure range: 0~6.5MPa (65 kg)
Temperature range: 300~350°C
Reporting protocol:[MQTT](https://zhida.zhihu.com/search?content_id=208293709&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/http
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4d/4d00b434b6b19304.jpg)