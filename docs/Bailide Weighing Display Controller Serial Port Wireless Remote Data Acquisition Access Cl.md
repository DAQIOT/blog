<https://zhuanlan.zhihu.com/p/606249047>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
The weight transmitter adopts Delta sigma analog-to-digital conversion and digital filtering processing technology. By digitally processing the weak weight signal output from the weighing Sensor (group), corresponding analog electrical signals are output to the user's upper system. Through RS232/485 serial communication, it is easy to form a weighing system with a touch screen or PLC, and can also form a remote weighing display control system with data acquisition IoT Gateway. Support viewing data through computer browsers and mobile apps![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/33/33c34ff733ee1ab6.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/47/475c31c807a48cdd.jpg)
Set communication to Modbus
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bf2fe2106f7b0507.jpg)
0 0- Gross weight, 1- Net weight
1 0- positive weight, 1- negative weight
2 1- Overloading up or down
3 1- Dynamic 4 0- Unit in lb, 1- Unit in kg
5 constant is 1 6 0- normal working state, 1- instrument power on initialization in progress
7 check bits
Set  to 
General output
Set  to  baud rate
After setting the parameters of COM1, press the F key to exit to the normal working interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/20/20e28d9d1b29d883.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/35/35c72c2472c56567.jpg)