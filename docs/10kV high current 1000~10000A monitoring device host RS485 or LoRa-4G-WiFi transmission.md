<https://zhuanlan.zhihu.com/p/23478981243>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
Adopting a flexible Roche coil scheme, suitable for collecting ultra-high currents
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/51/51cf3c5b7b606484.jpg)
Technical solution for collecting 4000A ultra-high current using flexible Roche coil
1、 Overview of Technical Solutions
1. [Roche coil](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=3&q=%E7%BD%97%E6%B0%8F%E7%BA%BF%E5%9C%88&zhida_source=entity)Principle: Rogowski Coil is a type of current Sensor, based on[Faraday's law of electromagnetic induction](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=%E6%B3%95%E6%8B%89%E7%AC%AC%E7%94%B5%E7%A3%81%E6%84%9F%E5%BA%94%E5%AE%9A%E5%BE%8B&zhida_source=entity)Calculate the current value by measuring the magnetic field changes around the coil.
2. Characteristics of flexible Roche coils: Flexible Roche coils have the advantages of small size, light weight, easy installation, fast response speed, and wide measurement range, and are suitable for measuring ultra-high currents.
2、 Detailed design of technical solution
1. Roche coil design
(1) Coil material: Choose flexible magnetic materials with high magnetic permeability and low loss, such as[Iron silicon aluminum magnetic tape](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=%E9%93%81%E7%A1%85%E9%93%9D%E7%A3%81%E8%83%B6%E5%B8%A6&zhida_source=entity)。
(2) Coil size: Calculate the diameter, number of turns, and wire diameter of the coil based on the current of 4000A. Generally, the coil diameter is between 200-300mm, the number of turns is between 1000-2000, and the wire diameter is between 0.5-1.0mm.
(3) Coil structure: Multiple turns are tightly wound to ensure high sensitivity and linearity of the coil.
1. Design of Signal Processing Circuit
（1）[Integral circuit](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=%E7%A7%AF%E5%88%86%E7%94%B5%E8%B7%AF&zhida_source=entity)The output of the Roche coil is a voltage signal, which needs to be converted into a current signal through an integration circuit.
(2) Filter circuit: Design a low-pass filter to filter out high-frequency interference signals and improve measurement accuracy.
(3) Amplification circuit: Design appropriate amplification factors based on actual measurement requirements to ensure that the output signal meets subsequent processing requirements.
1. Collection system design
（1）[Data Acquisition module](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E6%A8%A1%E5%9D%97&zhida_source=entity)Adopting high-precision and high-speed technology[Analog-to-Digital Converter (ADC)](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=AD%E8%BD%AC%E6%8D%A2%E5%99%A8&zhida_source=entity)Realize the digitization of current signals.
(2) Data processing unit: Using a microprocessor to process the collected current signals, achieving the calculation, display, and transmission of current values.
(3) Communication interface: Design RS485[CAN](https://zhida.zhihu.com/search?content_id=253717767&content_type=Article&match_order=1&q=CAN&zhida_source=entity)Wait for the communication interface to achieve data communication with the upper computer.
1. Installation and Debugging
(1) Installation: Fix the flexible Roche coil above the current wire to be tested, ensuring that the coil is parallel and tightly attached to the wire.
(2) Debugging: Adjust the parameters of the integration circuit, filtering circuit, and amplification circuit to ensure stable and accurate output signals.
3、 Precautions
1. Protective measures: Due to the possibility of high temperature, high humidity, and strong electromagnetic interference in the measurement environment, it is necessary to provide corresponding protection for the Roche coil and its circuit.
2. Safe distance: Ensure a certain safe distance is maintained between the Roche coil and the measured wire to avoid measurement errors caused by excessive electromagnetic fields.
3. Calibration: Regularly calibrate the Roche coil to ensure measurement accuracy.
Through the above technical solutions, accurate measurement of ultra-high current of 4000A can be achieved. In practical applications, the plan can be adjusted and optimized according to specific needs.