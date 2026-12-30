<https://zhuanlan.zhihu.com/p/2048090604039582807>
## 1 **Product Overview**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dc4800b9be774886.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a8/a85ee7ea2505d41b.jpg)![图片](https://picx.zhimg.com/v2-26249259da63d38d8361e4e1332497d1_1440w.jpg)
**HD color camera 5 megapixels [MV-CS050-L16](https://zhida.zhihu.com/search?content_id=276642766&content_type=Article&match_order=1&q=MV-CS050-L16&zhida_source=entity) is a wireless timed photo/snapshot video FTP photo upload camera launched by Shanghai DAQ-IoT Technology Co., Ltd. based on 4G or WiFi, with a built-in white light source. It can be widely used for reading and recognizing instrument displays, and for photo capture and video monitoring in cultural relics, geotechnical, hydrological and water conservancy fields.**
**This product supports WiFi/4G Ethernet network access, takes timed photos, and uploads photos to a specified FTP server or stores them on an SD card. With a 4G wireless network card, it can be used in outdoor scenarios without WiFi.**
## **2 service idea**
**Our Zhengzhou company promises:**
**You are not only purchasing products, but also receiving meticulous and thoughtful technical support services.**
**We provide free remote guidance, remote configuration and debugging services, and send data to the server specified by the customer.**
**Free consultation service forIoTsolution!**
## **3 Product characteristic parameters**
## **3.1 Camera parameters and selection**
**Pixel: 2 million, 3 million, 5 million optional, default 2 million**
**Lens: 2.8mm/4mm/6mm**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/90ed5ce830ad9ad7.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e1ea8f0e87e5229.jpg)
**Memory card function: Supports**
**Power supply: 12V DC**
**Weight: 0.35kg**
## **3.2 Electrical Characteristics**
**Power supply mode: 12V DC or battery power supply**
**(Power interface: DC5.5 \* 2.1mm female socket, positive inside and negative outside)**
## **3.3 communication characteristic**
**Default networking methods: Ethernet/WiFi, 4G**
**Image upload: FTP server**
## **3.4 structural characteristics**
**Antenna type: Rubber stick external antenna**
**Material: PC plastic (shell)**
**Main protection level: IP65**
**Size: 50mm × 50mm × 30mm**
## **3.5 work environment**
**Environmental temperature -30 ° C to 70 ° C, humidity 0 to 95% (non condensing)**
## **4 component pairing**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/db/db1c753d40bf3cc1.jpg)
**Supporting 12V lithium battery pack**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/51/51ecdab8667a4103.jpg)
**Time control switch (cuts off power when idle to save energy)**
![图片](https://picx.zhimg.com/v2-7d734d1df264a83d3db899dd65902bbf_1440w.jpg)
**Camera bottom fixed bracket**
## **5 Core advantages of the product**
**u Easy installation, quick deployment, helping the IoT project to land quickly**
**u compact size**
**u Rainproof design, suitable for outdoor environments**
**u Comes with fill light, suitable for night photography**
**u Support remote configuration of parameters**
## **6 WiFi camera configuration**
## **6.1 connect to the computer**
**Connect the camera to the power supply and use a network cable to connect to the computer.**
**Check the IP address on the camera label, which defaults to 192.168.1.88 (the actual one on the camera label shall prevail).**
**Set the computer IP to match the camera Same network segment Enter the camera IP in the browser, press enter to enter the login interface**
**The default username and password are both admin (actual subject to the label on the camera).**
## **6.2 WiFi settings**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/39/39cb2e20e646279b.jpg)
## **7 Scheduled photo upload settings**
**You can set any time and interval to capture photos and store them on an SD card or upload them to an FTP server.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d9ef056ae08b4d7.jpg)
**Set the interval for timed photography**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b0/b0015cba161a1468.jpg)
**FTP parameter settings**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/7002e7f081fa4587.jpg)
**Example of Image Upload Results**
## **8 Customized development of dashboard recognition software**
## **8.1 Introduction to pointer instrument recognition/OCR algorithm**
**For the collected images, generally first use [Gaussian Filtering](https://zhida.zhihu.com/search?content_id=276642766&content_type=Article&match_order=1&q=Gaussian+Filtering&zhida_source=entity) for image noise reduction; for the preprocessed image, use Canny Edge Detection for edge detection, precisely filter various non-key targets, and find the contours of the instrument and panel. Then use [Hough transform](https://zhida.zhihu.com/search?content_id=276642766&content_type=Article&match_order=1&q=Hough%E5%8F%98%E6%8D%A2&zhida_source=entity)  to detect instrument scales and pointers; Hough transform can also be used for liquid level detection. For targets in the image that need image classification, deep learning methods are used, such as digit recognition, instrument style recognition, and text position detection in natural scenes. The model adopts a deep learning convolutional neural network model [CNN](https://zhida.zhihu.com/search?content_id=276642766&content_type=Article&match_order=1&q=CNN&zhida_source=entity), and different network models are built according to image features.**
**Pointer instrument recognition mainly targets pointer-type instruments; this is automatic recognition of industrial instruments through video images.**
**The recognition process is: use some special methods to complete effective area screening and instrument pointer positioning; based on features such as the angle between the line from the dial center to the pointer rotation center and the 0-scale line of the sub-dial, calculate the angle between the sub-dial 0-scale line and the pointer line segment, and further identify and read the pointer reading. Experimental results show that the positioning and recognition algorithm is simple to calculate, has high accuracy, and overcomes the influence of random dial tilt on the reading recognition algorithm.**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/25/259ef41178517635.jpg)
**Instrument types that support recognition**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a3/a310d0f4f0e03685.jpg)
**(This image is generated based on openCV)**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/26d6844175759add.jpg)
**(The software is developed based on OpenCV)**
## **9 Application Cases**
![图片](https://picx.zhimg.com/v2-4df031de1e3e1def1ab389718c3a003f_1440w.jpg)
**Night fill light effect**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/17/1708c31820191997.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2c/2cd0dc7180ecb750.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/62/622dfcc0a3a88015.jpg)
**Industrial instrument photo recognition**