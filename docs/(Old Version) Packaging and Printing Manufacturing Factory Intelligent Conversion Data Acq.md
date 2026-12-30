<https://zhuanlan.zhihu.com/p/1927041181633745669>
**[Data Collection IoT](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94%E7%BD%91&zhida_source=entity)Smart Conversion Project**
1、 Project Background 3 2. Construction Objectives 3 3. Scheme Design 41. Architecture Design 42. Remote Virtual Local Area Network 63. Equipment Data Acquisition 72.1 Printing Machine 72.2 Film Coating Machine 82.3 Wire Colliding Machine 92.4 Paper Mounting Machine 112.5 Covering Machine 132.6 Watermarking Machine 152.7 Die Cutting Machine 172.8 Nailing Machine 212.9 UV Light Fixing Machine 232.10 Adhesive Box Machine 242.11 Environmental Protection Equipment 274[Edge data acquisition platform](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=%E8%BE%B9%E7%BC%98%E6%95%B0%E9%87%87%E5%B9%B3%E5%8F%B0&zhida_source=entity)283.1 Platform Overview 283.2 Platform Architecture 293.3 Platform Functions 29 IV. Construction Checklist 33
1. **Project Background**
IoTis a comprehensive packaging manufacturing enterprise of X Packaging Co., Ltd. It is equipped with diversified production equipment such as printing machines, laminating machines, die-cutting machines, and box nailing machines, covering the entire process of paper product packaging. However, there are currently the following issues in the production process:
1. Device data islanding: Each device operates independently, and data is not interconnected. Production status relies on manual recording, which is inefficient and prone to errors.
2. Insufficient production transparency: The management is unable to grasp key indicators such as equipment operation and productivity, making it difficult to respond quickly to production anomalies.
3. The ERP system lacks underlying support: the existing ERP system only relies on manual data input and cannot directly obtain equipment Real-time data, which limits the accuracy of production planning, cost accounting, and quality traceability.
4. Equipment utilization needs to be optimized: there is a lack of quantitative analysis of equipment OEE (overall efficiency), making it difficult to explore opportunities for capacity improvement.
Based on the current situation, enterprises urgently need to build a digital production management system by integrating their production equipment with ERP systems and promoting the transformation from "experience driven" to "data-driven".
1. **Construction Goals**
**Overall objective**
Build aData Acquisitionplatform that covers the entire factory, connect the data link between production equipment and ERP system, achieve transparency in the entire production process, intelligence inDevice Management, scientific decision support, and support cost reduction, efficiency improvement, and lean management for enterprises.
**Specific objectives**
1. Equipment interconnection: Implement the collection and standardized access of core equipment data (operating status, output, energy consumption, process parameters) such as printing machines and die-cutting machines.
2. Data integration: Build a unified edge data acquisition platform to aggregate the collected device data and production data, allowing for data viewing and statistics.
3. Production Transparency: Real-time monitors the progress of each process, equipment data, etc., to improve the response speed of production scheduling.
4. ERP data integration: Provide equipment and production data to the ERP system to support financial accounting, cost analysis, and order delivery tracking.
5. Quality traceability loop: By analyzing the correlation between process parameters and quality data, rapid traceability and improvement of quality issues can be achieved.
6. **Scheme Design**
7. **Architectural Design**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dcfff3bcac3bb161.jpg)
1. Network infrastructure layer: Factory wide WiFi coverage  
   Wireless network deployment: through[Industrial grade wireless access point](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E7%BA%A7%E6%97%A0%E7%BA%BF%E6%8E%A5%E5%85%A5%E7%82%B9&zhida_source=entity)(AP) Achieve full coverage of production workshops, warehouses, and other areas, supporting 2.4GHz/5GHz dual band to ensure high stability and Low Latency.  
   Mesh networking technology: using wireless Mesh network to eliminate signal blind spots and support seamless roaming during device movement or production line adjustment.
2. Edge Data Acquisition layer:[[[TERM006TOKEN]] i Edge Gateway](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=DAQ-IOTi%E8%BE%B9%E7%BC%98%E7%BD%91%E5%85%B3&zhida_source=entity)deploy  
   Interface adaptation: Each [TERM006TOKEN] edge Gateway is connected to the PLC of equipment in the factory (such as printing machines, die-cutting machines, nail box machines, etc.) through an RS-485 interface. Real-time collects the operating status, output, energy consumption, and process parameters of the equipment.  
   Multiple Protocol Compatibility: Supports[Modbus](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)Wait for the industrial Protocol to adapt to different brands of PLCs.  
   Network interruption continuation: Cache data in case of network interruption, automatically supplement transmission after recovery, and ensure data integrity.
3. Data transmission layer: WiFi wireless communication  
   Data transmission path: The edge Gateway uploads the collected device data Real-time to the edge data acquisition platform through the factory's global WiFi network.
4. Data aggregation layer: edge data acquisition platform  
   Data processing: Built in Rule Engine is used to clean, denoise, and standardize the format of raw data, filtering out invalid data.  
   Device Management: mainly involves the management of edgeGatewaydevices.  
   Data aggregation and storage: Receive data from all edges Gateway, persistently store it in the database, and support historical data queries.  
   [MQTTProtocol](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=MQTT%E5%8D%8F%E8%AE%AE&zhida_source=entity)Communication: Push structured data to the ERP system through MQTT Protocol.
5. Platform and System Integration Layer: Edge Data Acquisition Platform and ERP Integration  
   Interface docking: Receive device Real-time data through ERP open APIs or databases.
6. Architectural advantages
* Low cost transformation: [TERM006TOKEN] edge Gateway is compatible with new and old devices, avoiding large-scale Hardware replacement.
* Flexible Expansion: WiFi wireless architecture adapts to device additions or production line adjustments, reducing wiring complexity.
* High reliability: Edge Computing+network interruption and continuation mechanism ensures that data is not lost and production continuity is guaranteed.
* Real-time Performance guarantee: MQTT Protocol lightweight design achieves second level data synchronization, meeting the requirements of ERP systems for timeliness.
1. **Remote Virtual Local Area Network**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/6590bfaa304f1194.jpg)
TheGatewaysoftware is used to operate a virtual network card on the computer.Gatewayassigns an IP address to the network card, which is in the same network segment as the LAN port IP ofGateway(the PLC is connected to the LAN network segment ofGateway). At this point, the network card and PLC are on the same network segment. By selecting this network card for PLC programming software, it can communicate with the PLC as if it were really on a local area network.  
Through the remote virtual LAN function of Edge Computing Gateway, achieve[MES system](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=1&q=MES%E7%B3%BB%E7%BB%9F&zhida_source=entity)Remote issuance of PLC update program to Edge Computing Gateway, pushing the update program to the PLC of each device for program updates through Gateway.
1. **Device Data Acquisition**
### 2.1 Printing Machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/29/29e026ac72405abb.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c014229c85011be1.jpg)
One printing machine, which is currently undergoing equipment upgrade and is expected to be completed by April. After the upgrade, the printing machine is equipped with a main control computer and can be equipped with a data acquisition IoT edge Gateway to perform Data Acquisition on the PLC or main control computer through the RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.2 Film laminating machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/be/bec965348213b778.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fa/fae27629db6af75c.jpg)
One laminating machine with PLC, brand Omron. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment manufacturer is required to provide a data point table.**
### 2.3 Wire collision machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4c/4c8249b270b86276.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/66/66dc6e0635ad7d61.jpg)![图片](https://picx.zhimg.com/v2-324e30b41f2d52c0d1b996ef402d5375_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5d/5d043f6de250c821.jpg)
One wire collision machine with PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.4 Paper mounting machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/22/22d1cccab5e77e93.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/ea45720f14d26b3f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/85/85b5584653253f00.jpg)
One laminating machine with PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment manufacturer is required to provide a data point table.**
### 2.5 Covering machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/12/12a94cb29483ede0.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0e/0e8861585be5ce4d.jpg)
One laminating machine with PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.6[Watermark machine](https://zhida.zhihu.com/search?content_id=260223119&content_type=Article&match_order=2&q=%E6%B0%B4%E5%8D%B0%E6%9C%BA&zhida_source=entity)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/80/804cc0956d5bd027.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/03/03b64fde41aba103.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/57/5780f2fe63b262cc.jpg)
There are multiple watermark machines, and all watermark machine data will be aggregated to the front-end main control computer, which has a PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment manufacturer is required to provide a data point table.**
### 2.7 Die cutting machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/41/41012793969334cb.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df741bf3542cd1cb.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b7/b73c631885345500.jpg)![图片](https://picx.zhimg.com/v2-7169c55e723f16cb6663f492bcaf0f35_1440w.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3d/3daf8f903b3bf979.jpg)
There are multiple die-cutting machines, including 2 Jinya machines, 2 AOER machines, and 1 MK1 machine, all of which have PLCs. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.8 Nailing machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/72/72f71c2679589a1a.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ea/eaeb0f78c9085b4f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/76/76eee8bafec43bec.jpg)
One nail machine with PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.9 UV curing machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f6/f6b710c8f51743fe.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6c/6cf93debc56058a8.jpg)
One UV curing machine with PLC, brand Omron. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment manufacturer is required to provide a data point table.**
### 2.10 Box gluing machine
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/1f/1f4e7992688f9daf.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/28/28f18a5ac6858e4a.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aaae44080faf6491.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/42/42fa056dec8b45bc.jpg)
Two box gluing machines, one Changrong machine, and one HONGJING machine, all equipped with PLCs. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**
### 2.11 Environmental Protection Equipment
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/48/48e698dd279bab71.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a2/a2c7e4f18587e16c.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/2643579fb41b0c16.jpg)
One environmental protection device with PLC. Edge Gateway can be installed to perform Data Acquisition on PLC through RS-485 interface.
**Explanation: The equipment PLC manufacturer is required to provide interface documentation and the equipment manufacturer is required to provide a data point table.**