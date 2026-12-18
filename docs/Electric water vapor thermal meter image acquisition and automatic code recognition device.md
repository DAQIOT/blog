<https://zhuanlan.zhihu.com/p/2116148046576760754>
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data acquisition, the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
Mail:export@daq-iot.com
As a professional provider of IoT Data Acquisitionsolutionand an expert (professional account) in the industrial IoT Data Acquisition, daq iot, the editor of Shanghai DAQ-IoT Network Technology Co., Ltd., would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data acquisition solutions and an expert specializing in industrial IoT data acquisition, daq-iot, editor of Shanghai Data-Acquisition IoT Technology Co., Ltd., hereby presents the following introduction, and sincerely welcomes discussions and exchanges with all.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/90ebda661da69f28.jpg)
http://weixin.qq.com/r/U0gPF\_XEorjdraF09x1B (QR code automatic recognition)
![图片](https://picx.zhimg.com/v2-a4d54aed24ee46d978f333e5ab90b931_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/32/324e30bdf891f2d4.jpg)
**The specialized software for data acquisition IoT instrument recognition is a visual recognition product launched byShanghai DAQ-IoTTechnology Co., Ltd**It mainly uses cameras to automatically read and collect readings from various industrial instruments, solving the problems of old instruments being unable to connect to the internet and low efficiency of manual meter reading. ‌‌
### 📷 Core functions
1. ‌**Identification method**Supports two modes: manual box selection and automatic instrument area recognition+box selection. Manual mode requires no training and recognition is fast; The automatic mode requires sample collection and annotation training, and supports small movements of the instrument.
2. ‌**recognition accuracy**Optimized for industrial digital tubes, with a recognition accuracy of ≥ 99.5%, anti reflection, and anti dust properties.
3. ‌**One multi meter**A single high-definition camera can simultaneously recognize 4-8 instruments, with low cost Hardware.
4. ‌**data output**: Supports multiple Protocol outputs such as Modbus TCP, MQTT, HTTP, etc., and can be docked[SCADA](https://zhida.zhihu.com/search?content_id=289538830&content_type=Article&match_order=1&q=SCADA&zhida_source=entity)、 MES and other systems.
5. ‌**System compatibility**Running on Windows 64 bit operating system, green software is free to install and can be copied to run. ‌‌
### 🛠️ Key points for use
1. ‌**Main program**Identify the main program as`CDialRecService.exe`。
2. ‌**Image acquisition**Support local directory/FTP/HTTP/CGI and other methods to obtain images. The commonly used method is CGI, which can be configured to automatically connect to the camera for scheduled capture.
3. ‌**Runtime environment**Need to install VS runtime environment.
4. ‌**The configuration takes effect**After adjusting the recognition parameters, it can take effect without restarting the software. ‌‌
### 🔗 data integration
The software provides multiple local data access interfaces, including MODBUS (master-slave service, TCP/RTU connection), HTTP service, support for database storage (accessed through ODBC), and third-party data push (RabbitMQ publishing, HTTP, etc.). ‌‌
> Example of recognition result query: Accessing through HTTP interface`http://127.0.0.1:9998/query_recogn_result`The instrument recognition result can be obtained, and the returned data includes the instrument ID, recognition area ID, and recognition result value. ‌‌
### 📋 Typical Applications
Widely used in industries such as chemical engineering, metal surface treatment, and mechanical processing, especially suitable for the renovation of old factories. In a practical case, on the Langxi Delong metal passivation production line, the software achieved automatic collection and abnormal alarm of data from more than ten pH meters and temperature control meters through camera visual recognition without replacing the original instruments or stopping production. The inspection frequency was increased from 2 hours/time to 5 minutes/time, and the abnormal detection time was shortened by 92%. ‌‌
**1. Explanation**
1.1 This software requires registration during use, and the registration code must be obtained from the manufacturer.
1.2 This software can continuously improve recognition accuracy by dynamically adding recognition templates and can be applied to the recognition of all digital instruments.
1.3 The instrument recognition software can recognize the image to be recognized by configuring the image preprocessing parameters. In order to improve the recognition speed, the area to be recognized must be selected first.
1.4 Identify the main program as CDialRecService.exe.
1.5 This software is developed using VS2015 and requires the installation of the VS015 operating environment.
1.6 The data source of this software supports local directory/FTP/HTTP.
**2. Instructions for use**
2.1 Software Installation
This software is a pure green software that does not require installation. Simply copy it to any location in the system to run.
2.2 Software Description
1. Software Catalog
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bd/bd2ff7d8ee086f40.jpg)
2. Software startup
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/52/52104b6a07818e7c.jpg)
The software startup interface is shown in the figure above, and you can switch to the application software parameter page for parameter settings.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4d/4d3bdef1948a3041.jpg)
Automatic restart: When manually exiting the software, it will automatically restart.
Startup: When the computer is turned on, the software automatically starts.
Operation mode: After configuration is complete, it can be modified to service mode. Configuration mode (if the software is being configured, the background recognition thread will not run).
Retention time: The retention time of the image, beyond which it will be deleted (and database records will also be deleted).
Restart time: You can set the software to restart at what time.
**3. Add identification instruments**
Switch to the data source configuration interface and follow the arrow direction flow to operate.
First, enter the name of the data source ->click+add data source ->select the data source (local) ->select the local file path (which can be directly filled in the input box) ->click the save parameter button to save the parameters.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a9/a9192c1b030eba39.jpg)
**4. Add recognition template**
Switch to the recognition template configuration interface and configure the recognition template as shown in the following figure. Enter the dial name ->click+add dashboard ->select the corresponding instrument image ->select the recognition area in the pop-up interface ->click save (the parameters will be automatically saved to the recognition area) ->modify the recognition parameters (basic image processing skills are required) ->save parameters ->region recognition (an image selection window will pop up, and after selecting the image, the image processing results will pop up, while updating the OCR template) ->recognition test (an image selection window will pop up, and after selecting the image, the recognition results will pop up).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9f/9f1802badcc9ad7b.jpg)
The following is the window that pops up after clicking the image selection button. For specific operations, please refer to the red instructions on the software interface.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/84/8406d89a119ca04a.jpg)
**5. Improve OCR recognition templates**
In order to adapt to more recognition situations, template matching is used for OCR in instrument digital recognition. The method can dynamically adjust the recognition template image to continuously improve recognition accuracy.
The identification template directory is as follows (wocrdata \ font):
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94520b893ed006a3.jpg)
You can manually place the image in the corresponding digital directory, and it will take effect after restarting the software (or using the software's area recognition function to recognize it once).
The process of improving the OCR template is as follows:
Confirm that the value of the isDebug configuration item in the DialRecongnCfg.ini configuration file is 2, as shown in the following figure:
IsDebug instructions:
When it is 0:
No recognition intermediate files will be generated.
At 1 hour:
Generate recognition result images for each image and save them to the digit directory (note that the software itself will not delete or change the directory, you need to manually delete them).
Save the generated character recognition image to the regcon\_temp directory (note that the software itself will not delete or change the directory, you need to manually delete it).
At 2 o'clock:
Save the generated character recognition image to the regcon\_temp directory (note that the software itself will not delete or change the directory, you need to manually delete it).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e3/e32bd39734efa4a9.jpg)
2. Check the regcon\_temp directory and manually sort out the images with recognition errors. The directory is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7a/7adc34cb386cdcab.jpg)
Check the 0-9 directories one by one and compare whether the images match the values of the corresponding directories. Taking the 0 directory as an example, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3a/3af7e645875d35ce.jpg)
Go to the font \ 0 directory and find the image that is not 0. The arrows in the above figure indicate 6 and 8 respectively. Copy the image that is 6 to the wocrdata \ font \ 6 directory; Copy the image with the number 8 to the wocrdata \ font \ 8 directory, and repeat the above steps by traversing through the 0-9 directory to complete the OCR template.
After all the images have been processed, you can delete the regcon\_temp directory and restart the software. Software exit (right-click on the taskbar icon ->exit, as shown below).
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/87/87d9af4d07833ce7.jpg)
**6. Camera FTP configuration**
1. Open Google Chrome, enter the IP address of the camera in the browser, and enter the camera's account password in the pop-up interface. The default account is admin and the default password is admin (or admin123), as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6b/6b3cf384e25ceca7.jpg)
2. Select Parameter Settings ->Advanced Settings, as shown in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1a/1af0791ba954dbdc.jpg)
3. Configure the image saving parameters, follow the arrow process in the following figure, click once to fill in, and finally click the apply button to save the configuration.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aaee96a9efae6e08.jpg)
4. Click the FTP settings button in the above picture to enter the FTP configuration interface,
Server: 192.168.12.33, Port: 21, Username: Administrator, Password: ABCabc123. Configure as shown by the arrow in the following figure:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4d/4d1bd6ce6d3d2295.jpg)
Finally, click on 'Test'. If the configuration is correct, the following prompt will pop up:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fc/fcc144b15419b18b.jpg)