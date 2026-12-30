<https://zhuanlan.zhihu.com/p/467231388>
**1. Single machine version**
## **（1） Main interface introduction**
After logging in, enter[Centralized meter reading system](https://zhida.zhihu.com/search?content_id=191959875&content_type=Article&match_order=1&q=%E9%9B%86%E4%B8%AD%E6%8A%84%E8%A1%A8%E7%B3%BB%E7%BB%9F&zhida_source=entity)The main interface
This is the user information management section, through which customer information can be modified and customer electricity usage status can be managed. The user information corresponding to the circuit and meter cabinet can be managed through circuit management and[Electricity meter cabinet management](https://zhida.zhihu.com/search?content_id=191959875&content_type=Article&match_order=1&q=%E7%94%B5%E8%A1%A8%E6%9F%9C%E7%AE%A1%E7%90%86&zhida_source=entity)Manage in the middle.
Existing user information can be queried through the user information query interface.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/99/9904f0f9361dd6d7.jpg)
This interface is the user meter reading query interface, which mainly queries the various attributes of the customer's electricity meter and can be exported as an Excel spreadsheet. Abnormal meter reading query can query the problems that occur in the cyclic meter reading.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/304209636b335318.jpg)
This interface is maintained by the electricity user and mainly stores some information about the electricity user
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/22/2202322ac43cebb4.jpg)
The operator maintenance interface is mainly responsible for operations such as adding, deleting, and modifying permissions. If password modification is required, it needs to be done through the operator password modification function
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3c/3cb5a4837065d995.jpg)
This interface is the operation log query interface, where you can view some modifications made by the operator to the system.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/de/de36bc02ad037956.jpg)
The maintenance interface for meter types is quite important, mainly for modifying the types of meters and some restrictions.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b3/b3f85ceece495934.jpg)
This interface is the meter reading activation interface, where you can set a cycle for timed meter reading.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a2/a205f0fcdbff3281.jpg)
## **（2） Detailed steps for automatic meter reading**
2.1 Modify Communication Method
Enter the meter cabinet management interface and check the communication method currently used for the meter cabinet (RS485 communication,[GPRS communication](https://zhida.zhihu.com/search?content_id=191959875&content_type=Article&match_order=1&q=GPRS%E9%80%9A%E8%AE%AF&zhida_source=entity)）And define the serial port parameters.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f0/f0ef5b28d89877c8.jpg)
2.2 Setting up electricity meter information and collecting information
In the maintenance of meter types, set the relevant information of the meter and select the data that needs to be read.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d5/d5c122c2f55c3214.jpg)
2.3 Configuring Communication Address and Testing
Set the communication address and communication mode of the electricity meter in the user information management interface, modify the type of electricity meter, and then test whether the connection is successful by reading the operating parameters and reading the parameters (communication).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/ead2de582d961289.jpg)
2.4 Activate meter reading
Click the system meter reading button in the upper left corner to enter the meter reading interface, and click start meter reading to proceed.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a8/a8df8ac78aeff2af.jpg)
**2. Cloud platform version**
Provide login URL and sub account. Support viewing data through computer web pages, mobile apps, WeChat, and other methods.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f7/f7166653c50204d2.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/da/da025f467065b603.jpg)
Related detailed information link:[Centralized meter reading software link](https://link.zhihu.com/?target=https%3A//item.taobao.com/item.htm%3Fspm%3Da2oq0.12575281.0.0.50111deb027Fmg%26ft%3Dt%26id%3D658884201155)