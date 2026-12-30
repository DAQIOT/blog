<https://zhuanlan.zhihu.com/p/684742095>
*DAQ*-As a professional provider of IoT Data Acquisition solution, IoT data acquisitionIoT*Editor daq iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6f/6fe7e6b86e37d2b1.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/17/176338ba65752fd8.jpg)
[SC-LP-CAM](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=SC-LP-CAM&zhida_source=entity)The series battery powered wireless timed camera meter reading terminal is a terminal launched by TERM009TOKEN Technology Co., Ltd. for fast meter reading of traditional old mechanical instruments (water meters, electricity meters, gas meters, pressure gauges, etc.) or instruments that cannot communicate directly. The camera terminal takes photos at set time intervals and uploads them to the server for analysis and recognition, obtaining instrument readings. Users can view the original images and recognition result data.
The terminal is equipped with a long-life lithium battery that supports data collection[NB-IOT](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=NB-IOT&zhida_source=entity)/The LoRa/WiFi communication method can overcome wireless communication obstruction caused by special on-site environments, greatly simplifying on-site deployment time and reducing construction costs.
|  |  |
| --- | --- |
| model | Feature Description |
| SC-LP-CAM | NB IoT/LoRa communication, powered by long-life lithium batteries, suitable for situations with low acquisition frequency and difficult external power supply. Used with cloud platform and standard instrument recognition algorithm. Can only be used one-on-one. |
| [SC-GP-CAM](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=SC-GP-CAM&zhida_source=entity) | 4G/WiFi communication, 220V AC/12V DC power supply, suitable for situations with high acquisition frequency or convenient external power supply. Support timed photo uploading to FTP, recognition software needs to be customized separately, supports one to many use. |
| SC-GP-CAMEXT | 4G/WiFi communication, 220V AC/12V DC power supply, suitable for situations with high acquisition frequency or convenient external power supply. Support external signal triggered photo upload FTP, which can be used for production line, vehicle body capture and other scenarios. |
## **2** **service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to install on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's cloud platform.
Free consultation service forIoTsolution!
## **3** **Product Features**
## **3.1** **Characteristics of instrument photo collection**
Image format type: jpg
Image Pixel: Supports 640 \* 480
Collection frequency: 1 minute to 30 days, supports remote configuration
Wake up mode: Interval wake-up; Timed wake-up; Alarm clock wake-up
## **3.2** **Electrical Characteristics**
Power supply method: 3.6V long-life lithium battery power supply (non rechargeable)
Battery capacity: 9000mAh
Power consumption: current less than 200mA
Standby current: less than 5uA
## **3.3** **structural characteristics**
Material: PC plastic (shell)
Main protection level: IP68
Water meter size: 135mm × 95mm × 55mm
Meter size: 120mm × 110mm × 50mm
Main installation method: adhesive or narrow band clamp fastening
## **3.4** **Working environment**
Environmental temperature -25 ° C to 75 ° C, humidity 0 to 95% (non condensing)
## **4** **Micro power consumption working mode**
## **4.1** **Interval time mode:**
Interval time mode refers to the collection of data by users at certain intervals and reporting after a few samples. The interval time should be greater than 1 minute. For example, a user needs to collect data every 10 minutes, with a sampling interval (M) of 10. Please refer to the platform settings interface for specific configuration.
## **4.2** **Alarm mode**
The working principle of the hourly mode is similar to that of an alarm clock, which is set for the clock to work from 0:00 to 23:00. The "sampling time" and "reporting time" represent the hours from 23:00 to 0:00 in order from left to right. Please refer to the platform settings interface for specific configurations.
## **4.3** **Magnet manual activation mode**
The device cannot update parameters during sleep and must wait for automatic wake-up before communicating with the platform server and updating parameters. If immediate wake-up is required for manual debugging. You can bring a small piece of strong magnet close to the device area for 1-2 seconds and move it away. The device will automatically reset and restart, entering the wake-up photography mode.
## **5** **Core advantages of the product**
* **Easy installation, quick deployment, helping the IoT project to land quickly**
* **Provide original photos for easy verification and validation**
* **Non invasive collection that does not affect the normal operation of the equipment**
* **Support remote configuration of parameters,[FOTA](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=FOTA&zhida_source=entity)Remote upgrade to reduce personnel costs for on-site construction and maintenance**
## **6** **Platform operation**
## **6.1** **Default platform**
The product is connected to our company by default when it leaves the factory[IoT platform](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)The platform interface is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c0e9297a9f6f4a90.jpg)
Computer browser interface
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ac/ac91f15c701fb679.jpg)
Parameter configuration interface
After logging in, click on Device Management - Manage to configure the corresponding device parameters.
## **7** **Application Cases**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/30/301973e19563917f.jpg)
Instrument collection
## **8** **Installation guide for NB-IOT low-power timed photography and meter reading terminal**
When installing equipment, the camera should be aimed at the dial numbers as much as possible, and the flip cover should be kept in a normally closed state.
After installation, please do not move it again to avoid affecting recognition. If you need to adjust the position, please contact the technical personnel to reconfigure the recognition algorithm after adjustment
3. The equipment should be kept away from damp, rainy and other installation environments.
4. After the equipment installation is completed, it can be fixed with zip ties if necessary.
5. It is recommended that the wake-up cycle for platform settings should not be too short, otherwise it may cause frequent data uploads and lead to power depletion. The device can upload photos 2000~3000 times.
When the iron cover of the dial rusts or the dial is dirty, be sure to clean the dial with a scraper or shovel to make its surface dry and free of dust or oil stains.
9. For outdoor equipment, attention should be paid to preventing fogging, and a package weighing 1g can be pasted on the inner wall[Calcium chloride desiccant](https://zhida.zhihu.com/search?content_id=240295050&content_type=Article&match_order=1&q=%E6%B0%AF%E5%8C%96%E9%92%99%E5%B9%B2%E7%87%A5%E5%89%82&zhida_source=entity)。
## **8.1** **Installation of water meter (pointer)**
1. Wipe the water meter dial clean and apply a circle of nail free adhesive around the dial.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/9a/9a27d46fbcabe9d9.jpg)
2. Insert desiccant according to the installation environment of the water meter.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1d/1d659305776f5ac1.jpg)
3. Try to ensure that the orientation of the meter reader installation is as aligned as possible with the dial numbers.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/bf/bffb4b553a266092.jpg)
4. Wait for the device to automatically wake up (according to platform settings) and check if the photos taken are clear. Magnetic activation devices can also be used, and the activation is successful when the light is on.
5. After the image upload is successful, contact the technical personnel to configure the equipment and make it read normally.
## **8.2** **Installation of electricity meter (gas meter)**
1. Peel off the 3M backing adhesive
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a7/a7bcbabe4d9aa508.jpg)
* Open the outer cover of the meter reader.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ac/acf409ebe63b9cfd.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1d/1d25b7181ee9548e.jpg)
According to the actual situation, use zip ties or adhesive methods to fix it
3. Try to ensure that the orientation of the meter reader installation is as aligned as possible with the dial numbers.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/ca03f08c261a527b.jpg)
4. Wait for the device to automatically wake up (according to platform settings) and check if the photos taken are clear. Magnetic activation devices can also be used, and the activation is successful when the light is on.
5. After the image upload is successful, contact the technical personnel to configure the equipment and make it read normally.
## **9** **Precautions**
* This product comes with a default built-in IoT SIM card at the factory, with no data usage fee for the first year and a data usage fee of 10-20 yuan per device starting from the following year, including free technical support services.