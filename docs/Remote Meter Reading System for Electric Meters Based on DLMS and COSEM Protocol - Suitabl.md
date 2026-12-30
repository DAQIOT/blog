<https://zhuanlan.zhihu.com/p/508818049>
**DLMS driver usage instructions**
## **Time Configuration**
The entire collection process of DLMS includes steps such as establishing connections, collecting data, and disconnecting connections, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/81/81643fbb1666bf44.jpg)
A complete collection includes a sequence of instructions, and the interval between instructions is determined by**Collection interval time**appoint. The time from the completion of one collection to the next collection is determined by**Collection waiting time**appoint.
When the frequency of Data Acquisition is not high, the following parameters can be set:
Collection interval time: 500
Reception waiting time: 500
Collection waiting time: 20000
## **Address configuration**
The service address is usually 1, and the customer address is usually 16. If the service address is not 1, you can search for it in the device manual, display screen, label, and other places.
## **Encoding configuration**
In factor configuration, it is necessary to configure categories and OBIS, with categories commonly being selected**register**Some commonly used values for OBIS are configured as follows (actual device conditions may vary):
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| physical quantity | phase | direction | Reactive power | DLMS encoding |
| electric energy | Total | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | A | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | B | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | C | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  |  |  |  |
| power | Total | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | A | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | B | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  | C | Total | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | positive | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  | reverse | meritorious |  |
|  |  |  | no merit |  |
|  |  |  | View in |  |
|  |  |  |  |  |
| voltage | A |  |  |  |
|  | B |  |  |  |
|  | C |  |  |  |
|  | zero |  |  |  |
|  |  |  |  |  |
| electric current | A |  |  |  |
|  | B |  |  |  |
|  | C |  |  |  |
|  | zero |  |  |  |
|  |  |  |  |  |
| grid frequency |  |  |  |  |
## **Magnification configuration**
If there is a magnification deviation between the final collected data and the actual value, it needs to be processed in the expression. For example, if the collected value is 25307 and the actual value should be 253.07, with a difference of 100 times, then the expression needs to be filled in with: {this}/100
## **Configuration Example**
The device configuration is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/af/af9e396107a4bfa0.jpg)
The factor configuration is shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9d/9dc548f5a729d822.jpg)