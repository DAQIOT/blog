<https://zhuanlan.zhihu.com/p/1928044827695650638>
## as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=260310370&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution is a professional provider, and Shanghai DAQ-IoT website editor daq iot would like to introduce the following content here. We sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of data acquisition solutions for the Internet of things, Shanghai Digital Internet of Things daq-iot is here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6d/6d39cc1ee0993e7f.jpg)
Visual recognition requirements for mining projects: 1. Recognition of the vertical diameter of crushed materials on the conveyor belt of the belt scale, 2. Monitoring of materials exceeding 50mm is required[aggregate](https://zhida.zhihu.com/search?content_id=260310370&content_type=Article&match_order=1&q=%E9%AA%A8%E6%96%99&zhida_source=entity)3. The size of the aggregate (circled in yellow, see picture) needs to be identified
1. Installation height of 1.5 meters, belt speed of 1.6 meters per second, horizontal material width of 800mm2, and crushed material on the conveyor belt of about 30mm are normal. 3. Previously used on site[Hikvision solution](https://zhida.zhihu.com/search?content_id=260310370&content_type=Article&match_order=1&q=%E6%B5%B7%E5%BA%B7%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88&zhida_source=entity)Not very satisfied, needs to improve accuracy. The customer accepts the soft Hardware combination solution and needs to replace the on-site installation Hardware 4. Only inspect the surface (if the larger surface is pressed underneath)
Inspection Plan
The distance between the item and the camera mounting material is shown in the figure.
light source
camera
The total length of the camera, lens, and cable head is 150mm
light source
200 mm
The lower end of the camera is 200mm away from the product, and the field of view at this height is 230 \* 192. Therefore, for an 800 conveyor belt, 4 cameras are needed to cover it
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4c/4c9f9a9fd4f39953.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a4/a49feb60c0811c7f.jpg)
Detecting stones and rendering them can determine the length and width of each stone, and determine its length and width
Risk assessment:
1. There is excessive dust on site, and the customer needs to make their own dust cover. If there is too much dust, it needs to be cleaned regularly without affecting the camera's light collection
2. The initial speed provided is 1.6m/s, which cannot be exceeded during operation
3. Confirm if the installation height is feasible
4. Only detect the captured stones. If they are pressed at the bottom, they cannot be detected