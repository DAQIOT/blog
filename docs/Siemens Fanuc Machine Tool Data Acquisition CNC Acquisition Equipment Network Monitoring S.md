<https://zhuanlan.zhihu.com/p/23757030515>
As a professional provider of IoT, Data Acquisition, and solution, Daq iot, the editor of IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/04/04fc428fb70beddf.jpg)
The software supports mainstream Protocol systems such as MQTT HTTP to interface with various Device Management systems [MES system](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)
### 1. Determine the communication Protocol
Firstly, it is necessary to determine Siemens and[Fanuc CNC Machine Tool](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E5%8F%91%E9%82%A3%E7%A7%91%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A&zhida_source=entity)The commonly used communication Protocol includes:
* **[OPC UA](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=OPC+UA&zhida_source=entity)**: Suitable for[Siemens CNC machine tools](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E8%A5%BF%E9%97%A8%E5%AD%90%E6%95%B0%E6%8E%A7%E6%9C%BA%E5%BA%8A&zhida_source=entity), is an open and cross platform communication Protocol.
* **[Fanuc FOCAS](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=Fanuc+FOCAS&zhida_source=entity)**Suitable for Fanuc CNC machine tools, it is an API that provides machine tool data reading and writing.
### 2. Hardware Preparation
* **network cable**Used to connect CNC machine tools and data acquisition devices.
* **[Industrial Ethernet Switches](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E4%BB%A5%E5%A4%AA%E7%BD%91%E4%BA%A4%E6%8D%A2%E6%9C%BA&zhida_source=entity)**If network expansion or long-distance transmission is required.
* **[Data Acquisition device](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E8%AE%BE%E5%A4%87&zhida_source=entity)**It can be an industrial PC,Embedded System, or a professional one[Data Acquisition Device](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E5%99%A8&zhida_source=entity)。
### 3. Software preparation
* **communication software**Select appropriate software and drivers based on Protocol. Here we use the general industrial Data Acquisition system from the IoT company.
* **Data storage and processing software**Used for storing collected data and subsequent processing, it can be[Database software](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BD%AF%E4%BB%B6&zhida_source=entity)Or professional Data Acquisition software.
### 4. Implementation steps of the collection plan
### Step 1: Network Connection
* Ensure that the CNC machine tool and data acquisition equipment are within the same local area network.
* Connect the network port of the CNC machine tool to the acquisition device using a network cable.
### Step 2: Configure the CNC machine tool
* Enable network communication function in the settings of CNC machine tools.
* Configure communication parameters such as IP address, port, etc.
### Step 3: Install and configure communication software
* Install the corresponding communication software on the collection device.
* Configure software parameters based on the communication Protocol of the machine tool.
### Step 4: Data Acquisition
* Establish a connection with the CNC machine tool through communication software.
* Write scripts or use software provided features for Data Acquisition.
### Step 5: Data Storage and Processing
* Store the collected data in a database or file.
* use[Data processing software](https://zhida.zhihu.com/search?content_id=253773232&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86%E8%BD%AF%E4%BB%B6&zhida_source=entity)Perform Data Analytics, monitoring, and report generation.
### 5. Safety and Maintenance
* Ensure network security and prevent unauthorized access.
* Regularly inspect and maintain network equipment and software to ensure the stability and reliability ofData Acquisition.