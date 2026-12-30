<https://zhuanlan.zhihu.com/p/714817706>
## Overview
Air corrosion monitoring instrument[DAQ-GP-AC](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=DAQ-GP-AC&zhida_source=entity)As a highly sensitive corrosion monitoring instrument, it can be applied to environmental corrosion monitoring in fields such as refineries, power system towers, chemical plants, paper mills, control rooms, computer rooms, and purification rooms.
This product adopts[Cu thin film resistor grid](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=cu%E8%96%84%E8%86%9C%E5%BC%8F%E7%94%B5%E9%98%BB%E6%A0%85%E6%A0%BC&zhida_source=entity)With precision resistor technology, it has high metal thinning resolution and can automatically compensate for environmental temperature drift, making measurement results stable and reliable.
This product can monitor the atmospheric corrosion rate of PCB boards in precision electronic devices and can be used to evaluate environmental corrosion levels.[Corrosion level standard for atmospheric environment](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E5%A4%A7%E6%B0%94%E7%8E%AF%E5%A2%83%E8%85%90%E8%9A%80%E7%AD%89%E7%BA%A7%E6%A0%87%E5%87%86&zhida_source=entity)It is an important criterion for evaluating the degree of corrosion of metal materials under different environmental conditions. By evaluating the corrosion level, suitable materials and corrosion protection measures can be selected to improve the durability and reliability of materials. Application cases in the fields of engineering and manufacturing have shown that atmospheric corrosion level standards play an important role in ensuring the performance and functionality of materials.
## Ordering specifications and selection
| model | Feature Description |
| --- | --- |
| DAQ-GP-AC485 | 485 transmission, conventional 220V/12V power supply |
| DAQ-GP-AC4G | 4G transmission |
| DAQ-GP-AC[LoRa](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=LoRa&zhida_source=entity) | [Lora wireless transmission](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=lora%E6%97%A0%E7%BA%BF%E4%BC%A0%E8%BE%93&zhida_source=entity) |
## service idea
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
For those who purchase our wireless products, we provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
[Data collection IoT](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94&zhida_source=entity)As an industrial Data Acquisition expert, we provide free IoT solution consulting services!
## Product Features
**Collection characteristics**
Measurement parameters: corrosion rate, corrosion allowance
**Communication characteristics**
* Transmission method: RS485/4G/WiFi/[Ethernet](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E4%BB%A5%E5%A4%AA%E7%BD%91&zhida_source=entity)/LoRa
* Communication Protocol: Modbus RTU/mqtt/http/other customized Protocol  
  **structural characteristics**
* Material: ABS plastic (shell)
* Installation method: snap on installation  
  **Working environment**
* Temperature -20 ° C to 70 ° C  
  **storage environment**
* Temperature -20 ° C to 80 ° C
## Core advantages of the product
* Using high-precision measuring chips, with high measurement accuracy
* Open and close design, easy to install
* Easy installation, quick deployment, helping the IoT project to land quickly
## platform integration
### Default platform
The device data is uploaded to our designated location by default[IoT Cloud Platform](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity)Support remote data viewing through computer browsers and mobile apps.
### Integration with other systems
Data support UDP/TCP/[MQTT](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=MQTT&zhida_source=entity)/Multiple push methods such as HTTP require users to provide cloud servers to receive data[public IP](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E5%85%AC%E7%BD%91IP&zhida_source=entity)(or domain name) address and port number.
JSON format[data packet](https://zhida.zhihu.com/search?content_id=246978299&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8A%A5%E6%96%87&zhida_source=entity)Example:
{"T":27.8,"H":67.1,"ID":"860344048491162"}
Message parsing:
{
"Corrosion Level":1, //Corrosion grade
"Corrosion Rate":0.12, //Corrosion rate: 0.12 micrometers per year
Corrosion Amount ": 0.2176//Corroded Amount: 0.2176 microns
Corrosion Remaining: 231.7024//Corrosion Remaining: 231.7024um
ID ":" 860344048491162 "//Device ID
}
## Application Cases
![图片](https://picx.zhimg.com/v2-78842f4312b3d47394c8d9a2d67c439f_1440w.jpg)