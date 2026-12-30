<https://zhuanlan.zhihu.com/p/2066236191750592116>
As a professional provider of IoT, Data Acquisition, and solution, and an expert (professional account) in the industrial Data Acquisition field, daq iot, the technology editor of Shanghai DAQ-IoT website, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data acquisition solutions and an expert (specialist) in industrial data acquisition, the editor from Shanghai DAQ-IoT Technology Co., Ltd. (daq-iot) introduces the following content here and sincerely welcomes everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c6/c6ae604b10ea1444.jpg)
1、 Overall Overview of the System
This system is based on**[YOLOv8](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=YOLOv8&zhida_source=entity) Object detection+ [RANSAC](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=RANSAC&zhida_source=entity) Least squares circle fitting algorithm**Build an industrial grade steel pipe visual inspection platform, relying on [Python](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=Python&zhida_source=entity)+OpenCV+[PyQt](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=PyQt&zhida_source=entity) Develop a visual client to achieve automatic positioning of steel pipes, extraction of inner and outer circular contours[concentricity](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E5%90%8C%E5%BF%83%E5%BA%A6&zhida_source=entity)(Center deviation), wall thickness numerical calculation, automatic warning for exceeding standards, data report export[Quality statistical analysis](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E8%B4%A8%E9%87%8F%E7%BB%9F%E8%AE%A1%E5%88%86%E6%9E%90&zhida_source=entity)Full process closed-loop, suitable for batch steel pipe quality inspection scenarios.  
 From the actual test results, it can be seen that 22 steel pipes were identified in a single image. Only the ID13 workpiece had a center deviation of 0.744mm and a wall thickness range of 1.49mm, triggering a non conformance warning. All other workpieces met the standard, and the testing time was only 71ms, meeting the requirements of industrial online testing Real-time.
Definition of core testing indicators
table
| detection parameters | Computational Logic | Judgment rule (default 10% wall thickness tolerance in the system) |
| --- | --- | --- |
| Outer radius/inner radius | RANSAC fits the outer and inner contour of the steel pipe to obtain the standard circular radius | Pixel scale (0.1mm/px) converted to physical millimeter values |
| Concentricity (center deviation) | Outer circle center coordinates and inner circle center coordinates[Euclidean distance](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E6%AC%A7%E5%BC%8F%E8%B7%9D%E7%A6%BB&zhida_source=entity) | The larger the value, the worse the coaxiality, and it is judged as unqualified if it exceeds the standard |
| Single point wall thickness | Distance from each point of the outer circle contour to the outer center - distance from the corresponding point of the inner circle to the inner center | Extract the maximum and minimum wall thickness, calculate the wall thickness range=maximum wall thickness - minimum wall thickness |
| Qualification judgment | The relative value of wall thickness range is less than the set value[Tolerance percentage](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E5%85%AC%E5%B7%AE%E7%99%BE%E5%88%86%E6%AF%94&zhida_source=entity) &The deviation of the center of the circle is within the allowable range | Any parameter exceeding the limit is marked as a 'FAIL' warning, and a 'PASS' is marked as normal |
II[Overall system architecture](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84&zhida_source=entity)(Four layer structure)
plaintext
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/16/1642a74e3c0f4232.jpg)
Visual interaction layer (PyQt client) ↓ Algorithm processing layer (YOLOv8 detection+RANSAC circle fitting)+ [geometric computation](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E5%87%A0%E4%BD%95%E8%AE%A1%E7%AE%97&zhida_source=entity)） ↓ [Data management layer](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E7%AE%A1%E7%90%86%E5%B1%82&zhida_source=entity)(Real-timetable, statistical plotting, Excel/CSV export, warning records) ↓ Hardware acquisition layer (industrial camera captures steel pipe images/local image loading and debugging)
1. Visual interaction module (corresponding to interface panel)
Using PyQt5/[PyQt6](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=PyQt6&zhida_source=entity) Build a GUI window and divide it into four major functional areas
1. **System Control Panel**
* Function buttons: Load steel pipe image, start concentricity detection, export Excel/CSV quality inspection report
* Industrial parameter configuration: pixel scale (conversion factor between image pixels and actual millimeters), wall thickness deviation tolerance threshold (user-defined percentage)
* Status bar: Display detection progress, detection time, total number of identified steel pipes, and operating status
1. **Multi label display page**
* Annotation Preview Page: The original image is overlaid with a green outline on the outer ring and a red outline on the inner ring, with ID number, deviation value, and qualified status annotation
* Inspection details page: QTableWidget table displays the number, inner and outer diameters, center deviation, maximum/minimum wall thickness, wall thickness range, and qualified status of each steel pipe
* Quality distribution page: Draw histograms of center deviation distribution, wall thickness range distribution, and pie charts of qualified/unqualified quantities
* Qualified analysis report page: Summarize the qualified rate, list of unqualified workpieces, and statistics of exceeding parameters
1. **Visual representation of early warning**
* Image annotation: Unqualified workpieces are marked in red with the word 'FAIL', while qualified ones are displayed in green with the word 'PASS'
* Table cells: Unqualified rows are highlighted in red, while qualified rows are marked in green
* Local log recording of excessive data and retention of warning ledger
2. Core Algorithm Module
(1) YOLOv8 steel pipe area inspection
* Training dataset: Real time photos of steel pipe end faces, annotated with circular end face bounding boxes of steel pipes
* Function: Accurately segment the ROI region of interest for each steel pipe in batch images, remove background supports and excess debris, and perform independent calculations on each steel pipe end face separately
* Performance: Tested 22 steel pipes with a inference time of 71ms, meeting the fast detection requirements of the assembly line
(2) RANSAC robust circle fitting (core contour extraction)
1. Grayscale the ROI of a single steel pipe cut by YOLO[Gaussian filtering](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E9%AB%98%E6%96%AF%E6%BB%A4%E6%B3%A2&zhida_source=entity)Noise reduction, Canny edge detection, extracting pixel sets of inner and outer circular ring edges
2. Use RANSAC algorithm to iteratively screen effective contour points, remove abnormal noise caused by burrs, reflections, and stains, and fit the optimal outer and inner circle equations  
    The standard equation for a circle is \ ((x-x\_0) ^ 2+(y-y\_0) ^ 2=r ^ 2 \), which is solved to obtain the center \ ((x\_0, y\_0) \) and radius r
3. Geometric operations:
* Concentricity deviation: \ (Dev=\ sqrt {(x\_ {out}-x\_ {in})^2+(y\_ {out}-y\_ {in})^2}\)， Multiply by pixel scale to convert to physical mm
* Multi point sampling around the circumference to calculate the wall thickness at each point, calculate the maximum and minimum values, and calculate the range of wall thickness
(3) Warning judgment logic code logic
python  
run  
#Input parameter tolerance\_ratio=ui.dubleSpinBox\_tol.value()/100 # wall thickness tolerance ratio wall\_thick\_max, wall\_thick\_min = max\_thick, min\_thick wall\_diff = wall\_thick\_max - wall\_thick\_min avg\_wall = (wall\_thick\_max + wall\_thick\_min) / 2 # Wall thickness relative deviation wall\_ error rate=wall\_iff/avg wall # Dual condition warning judgment if wall\_error\_rate > tolerance\_ratio or center\_deviation > allow\_dev: status = " Unqualified "tag\_text=" [FAIL] "else: status=" Qualified "tag\_text=" [PASS]“
3. Data management and report warning archiving
1. Real-time Memory Data Table: Upon completion of detection, immediately backfill all physical parameters and synchronously refresh the front-end table
2. File export: One click export to Excel, with fields including: number, outer radius, inner radius, center deviation, maximum wall thickness, minimum wall thickness, wall thickness range, qualified status, and detection time
3. Warning log: All non-conforming workpieces are automatically written to the local warning log. txt, recording the value, type (concentricity/uneven wall thickness), and detection time of the exceedance, facilitating quality traceability
3、 Complete workflow of the system
1. **Load images**Local steel pipe end face image loading, supports docking with industrial camera Real-time for stream reading
2. **Parameter Configuration**Calibrate pixel physical scale, set allowable wall thickness tolerance (default 10%)
3. **One click start detection**
* YOLOv8 batch positioning of all steel pipe end faces
* Perform edge extraction and RANSAC fitting of inner and outer circles for each ROI one by one
* Convert physical dimensions and calculate various indicators such as concentricity and wall thickness
* Automatically determine qualified/unqualified based on threshold and trigger visual warning
1. **View Results**Preview annotation renderings, view detailed data tables, and view quality distribution statistics charts
2. **Data landing**Export inspection report and automatically archive non conformance warning data
4、 Highlights of System Functions&Industrial Value
1. **Strong anti-interference ability**RANSAC algorithm resists edge noise caused by corrosion, water stains, and reflection on the end face of steel pipes, resulting in higher fitting accuracy
2. **Dual warning mechanism**Interface visualization highlighting warning+file log retention warning, balancing online prompts and offline traceability
3. **Parameter configurable**Adapt to different specifications of steel pipes and industry quality inspection tolerance standards, with strong universality
4. **Efficient detection**Dozens of steel pipes can be inspected in milliseconds and can be retrofitted for online quality control on the production line, replacing manual caliper measurements and reducing human errors
5. **Complete Quality Analysis**Not only single point testing, but also statistical distribution and qualification rate reports are attached to support the optimization of factory quality control
6、 Expansion and optimization direction (industrial landing upgrade)
1. access[Gigabit industrial camera](https://zhida.zhihu.com/search?content_id=280203007&content_type=Article&match_order=1&q=%E5%8D%83%E5%85%86%E5%B7%A5%E4%B8%9A%E7%9B%B8%E6%9C%BA&zhida_source=entity)Replace local image loading to achieve production line Real-time capture and detection
2. Add sound and light Hardware warning: When a non-conforming steel pipe is detected, the serial port outputs a signal, and an external buzzer and indicator light sound an alarm on site
3. Connect to the database (SQLite/MySQL), store all detection data for a long time, support historical data queries, and monthly quality report statistics
4. Add temperature compensation calibration to eliminate small detection errors caused by temperature deformation in industrial sites