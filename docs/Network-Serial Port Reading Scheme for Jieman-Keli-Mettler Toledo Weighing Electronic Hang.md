<https://zhuanlan.zhihu.com/p/523440485>
The weighing of raw materials and finished products in the factory is generally carried out using weighing equipment, which is used to[Toledo](https://zhida.zhihu.com/search?content_id=204452322&content_type=Article&match_order=1&q=%E6%89%98%E5%88%A9%E5%A4%9A&zhida_source=entity)For the transformation of intelligent factories, the weighing scaleData Acquisitionis an urgent issue. At present, there are mainly two types of Data Acquisition solutions: serial port and network port.
1、[serial communication](https://zhida.zhihu.com/search?content_id=204452322&content_type=Article&match_order=1&q=%E4%B8%B2%E5%8F%A3%E9%80%9A%E4%BF%A1&zhida_source=entity)method
Toledo T800 instrument does not support[modbus RTU](https://zhida.zhihu.com/search?content_id=204452322&content_type=Article&match_order=1&q=modbus+RTU&zhida_source=entity) Protocol， The instrument serial port supports the use of Toledo[TOLENDO continuous mode](https://zhida.zhihu.com/search?content_id=204452322&content_type=Article&match_order=1&q=TOLENDO%E8%BF%9E%E7%BB%AD%E6%96%B9%E5%BC%8F&zhida_source=entity)，
The data format is shown in the following figure
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8c/8cc954026be6b982.jpg)
3. The 6 bytes in 4 places indicate the weight value we need. In addition, when Bit3=0 in the SWB state, it is steady state, and when it=1, it is dynamic. Based on this bit, it can be determined whether the scale is in a stable weighing state.
2. Network communication method
In addition, the instrument can also be used through[Ethernet](https://zhida.zhihu.com/search?content_id=204452322&content_type=Article&match_order=1&q=%E4%BB%A5%E5%A4%AA%E7%BD%91&zhida_source=entity)The interface transmits data, which can be in the Ethernet continuous format or Ethernet command format of the instrument.
Before using the network port to read instrument data, it is necessary to first set the communication parameters.
First, enter Communication>Network and set the appropriate IP address and Gateway address; Set the weighing scale data to continuous output (this is important); Finally, check the port number of the network connection.
Analyze the data format of the weighing scale based on the above parameters to obtain kilogram weight data.
Overall scheme architecture diagram:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9c/9c1407b486fb3f29.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ec/ecd8fcf8a13e0d25.jpg)