<https://zhuanlan.zhihu.com/p/502368299>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ee/ee28d932cba7e2e9.jpg)
This scheme is implemented using SC-GP-CAM timed capture cameras. You can set the photo upload to[FTP server](https://zhida.zhihu.com/search?content_id=199769343&content_type=Article&match_order=1&q=FTP%E6%9C%8D%E5%8A%A1%E5%99%A8&zhida_source=entity)Or an SD card.
A camera based on 4G or WiFi for wireless scheduled photography/video capture and FTP upload of photos. It can be widely used for the recognition of instrument readings, photo capture and video surveillance in the fields of cultural relics, geotechnical engineering, hydrology and water conservancy.
Support WiFi/4G Ethernet access to the network, take regular photos and upload them to a designated FTP server or store them on an SD card. Combined with 4G wireless network card, it can be used in outdoor scenarios without WiFi network.
## **1.1** **Electrical Characteristics**
Power supply mode: 12V DC or battery power supply
(Power interface: DC5.5 \* 2.1mm female socket, positive inside and negative outside)
## **1.2** **Communication characteristics**
Default networking methods: Ethernet/WiFi, 4G
Image upload: FTP server
## **1.3** **structural characteristics**
Antenna type: Rubber stick external antenna
Material: PC plastic (shell)
Main protection level: IP65
Size: 50mm × 50mm × 30mm
## **1.4** **Working environment**
Environmental temperature -30 ° C to 70 ° C, humidity 0 to 95% (non condensing)
## **2** **component pairing**
Camera bottom fixed bracket
**u** **Easy installation, quick deployment, helping the IoT project to land quickly**
**u** **compact size**
**u** **Rainproof design, suitable for outdoor environments**
**u** **Comes with fill light, suitable for night photography**
**u** **Support remote configuration of parameters**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e9/e9e71246af4f2b90.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/70/7002e7f081fa4587.jpg)
## **1** **Customized development of dashboard recognition software**
## **1.1** **Introduction to pointer instrument recognition/OCR algorithm**
For the collected images, Gaussian Filtering is generally used for graphic denoising, and Canny Edge Detection is used for edge detection of preprocessed images. By accurately filtering various non key targets, the contours of instruments and panels are found The Hough transform can be used for instrument scale and pointer detection, and it can also be achieved through[Hough transform](https://zhida.zhihu.com/search?content_id=199769343&content_type=Article&match_order=2&q=Hough%E5%8F%98%E6%8D%A2&zhida_source=entity)Perform liquid level detection. For targets that require image class fitting in the image, the Deep Learning method is used, such as number recognition, instrument style recognition, and text position detection in natural scenes. The model adopts Deep Learning[Convolution Neural Network](https://zhida.zhihu.com/search?content_id=199769343&content_type=Article&match_order=1&q=%E5%8D%B7%E7%A7%AF%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C&zhida_source=entity)Model CNN, build different network models based on the features of images
[Pointer instrument](https://zhida.zhihu.com/search?content_id=199769343&content_type=Article&match_order=2&q=%E6%8C%87%E9%92%88%E5%BC%8F%E4%BB%AA%E8%A1%A8&zhida_source=entity)Recognition is mainly aimed at pointer instruments, which is an automatic recognition of industrial instruments through video images
The recognition process is to use some special methods to complete effective area screening and pointer positioning of the instrument. Based on the characteristics of the angle between the line connecting the center of the dial to the center of pointer rotation and the zero scale line of the sub dial, the angle between the zero scale line of the sub dial and the line segment pointed by the pointer is calculated, and further recognition and judgment are made[Pointer reading](https://zhida.zhihu.com/search?content_id=199769343&content_type=Article&match_order=1&q=%E6%8C%87%E9%92%88%E8%AF%BB%E6%95%B0&zhida_source=entity)The experimental results show that the positioning and recognition algorithm is computationally simple, has high accuracy, and overcomes the influence of random dial angle tilt on the reading recognition algorithm.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/25/254f734ace3cb4d0.jpg)