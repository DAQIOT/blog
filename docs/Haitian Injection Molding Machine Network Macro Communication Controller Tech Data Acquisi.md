<https://zhuanlan.zhihu.com/p/602158275>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7a01232b84f80924.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d6798783a17c5a2.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/67/676f114d6584c6c2.jpg)
Software usage precautions:
1. The HMI display and controller of the injection molding machine will both emit data
2. The software demo only receives data from one serial port at a time, so it is necessary to connect the data cables of HMI and controller separately to display the complete data
3. The controller will first send initialization data when powered on, and will continue to send data when there are changes during normal operation. During the trial production, the controller is likely not working. To obtain controller data, it is necessary to connect the wires, run the demo software, and then power on the controller again