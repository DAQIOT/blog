<https://zhuanlan.zhihu.com/p/7517315119>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider, data acquisition IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas. As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
The data acquisition dashboard is a report display client software tool launched byShanghai DAQ-IoTNetwork Technology for large screen devices such as Windows and Android systems. It is a set of out of the box productivity tools. Can be installed on industrial computers, Android boxes[Conference tablet all-in-one machine](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E4%BC%9A%E8%AE%AE%E5%B9%B3%E6%9D%BF%E4%B8%80%E4%BD%93%E6%9C%BA&zhida_source=entity)On advertising machines and other equipment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/26/267b100d84ab3de7.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b9/b96cc269ad11c3da.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c1/c18b5f0432e7fd65.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5a/5aed59627a3a7e90.jpg)
This product can help enterprise users easily implement Data Visualization viewing for report analysis, data reporting, leadership cockpit dashboards, IoT data display[Industrial Cloud](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E4%BA%91&zhida_source=entity)Scenarios such as configuration and company promotion. The product can solve the following pain points: scattered equipment, labor-intensive content maintenance costs; The large screen equipment is suspended at a high place, making it difficult to turn on/off and maintain content display; When the content often needs to be changed or replaced, manual maintenance is not timely. Especially suitable for private deployment scenarios.
Product support import[EXCEL](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=EXCEL&zhida_source=entity)、 CSV and other data files ERP、[OA](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=OA&zhida_source=entity)Waiting for the number of system databases and third-party systems[API interface](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=API%E6%8E%A5%E5%8F%A3&zhida_source=entity)data You can upload image materials, fonts, audio and video resources, map data, custom developed pages, etc. to the data acquisition dashboard software for use. The product supports drag and drop layout design, zero code binding of data, built-in dozens of chart components, and supports display terminal devices with different resolutions such as PC, mobile phone, and large screen devices.
## Service Philosophy
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(** =^\_^= **)**
This product only requires ordinary workers to install on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform.
Free consultation service forIoTsolution!
## Product Features and Advantages
* Drag and drop design to quickly respond to changing business needs; Low code secondary development, easily meeting personalized needs.
* Rich data sources: relational databases, Big Data components, data files, external data APIs, IoT, etc.
* Drag and drop design: Flexible combination, design the Data Visualization report like a puzzle, what you see is what you get.
* Multi terminal support: Supports designing visual large screens for display terminals with different resolutions such as computer, mobile, Pad, and splicing screens.
* Configure interaction: Implement interactive requirements such as clicking, jumping, pop ups, drilling down, chart linkage, and data filtering through configuration.
* Report push: Fully automatic push to enterprise WeChat groups, DingTalk groups Email、 Channels such as large screen devices.
* Internal network privatization deployment: autonomous control of data security.
## Product Features
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f2/f202e60e81668c1d.jpg)
System functional architecture
### [data access](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%85%A5&zhida_source=entity)
| Level 1 function | Secondary sub function | Functional Description |  |
| --- | --- | --- | --- |
| Real-time Data access | Business system push | HTTP PUSH， Push data to the visual dashboard Real-time, either in single screen or group batch push. |  |
|  | IoT platform push | support[MQTT](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=MQTT&zhida_source=entity), access[EMQX](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=EMQX&zhida_source=entity) Waiting for IoTMiddleware |  |
| Database access | database[data source](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E6%BA%90&zhida_source=entity) | Theoretically supporting all[JDBC](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=JDBC&zhida_source=entity)Database connected to HTTP API |  |
|  | SQL[dataset](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E9%9B%86&zhida_source=entity) | Write SQL statements (editor supports code prompts) and query results as chart data; Support pagination query and data permission filtering; Support custom data conversion and custom formatting; | The dataset supports serving as a data API for other systems to call |
| Dataset access | HTTP API | Accessing third-party HTTP API data, supporting dynamic parameters, custom headers, custom data parsing and conversion, equivalent to a web crawler |  |
|  | data file | Supports file formats such as Excel (multi sheet), JSON, CSV, XML, etc. Support local uploading and reading of files from specified directories on the server side. |  |
|  | Online spreadsheet | Maintain data online using spreadsheets, just like using office software Excel |  |
|  | JSON Text | Dynamic parameters, result preview, field formatting |  |
|  | CSV Text | Dynamic parameters, result preview, field formatting |  |
| API online development | [multiple data sources](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E5%A4%9A%E6%95%B0%E6%8D%AE%E6%BA%90&zhida_source=entity)Database query and data conversion processing | For example, interfaces such as filtering by conditions, pagination, etc. to retrieve data from the database | Online development, Real-time is effective and can be used as a data API interface[Rapid development platform](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E5%BF%AB%E9%80%9F%E5%BC%80%E5%8F%91%E5%B9%B3%E5%8F%B0&zhida_source=entity) |
|  | Third party data capture and conversion processing | For example, online development calls third-party APIs, web pages, etc. to capture data,[Data parsing](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E8%A7%A3%E6%9E%90&zhida_source=entity)Conversion interface, a more free crawler |  |
|  | File reading | For example, developing and reading Excel file data specified in the server |  |
|  | File Download | For example: development[Data export interface](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%AF%BC%E5%87%BA%E6%8E%A5%E5%8F%A3&zhida_source=entity)wait |  |
|  | Scheduled task | Regularly execute various data processing tasks. For example, regularly extracting business system data and pushing it to the data dashboard | Lightweight data[ETL](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=ETL&zhida_source=entity)tool |
| Form data collection | Custom Form | Create a data collection form independently | Not currently supported |
|  | Form collection | Publish forms that allow users to fill in data; Form data query, etc | Not currently supported |
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/5f/5f8dc4256e25f840.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/aa/aae5177aa34ccf0b.jpg)
### [Visual Design](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E5%8F%AF%E8%A7%86%E5%8C%96%E8%AE%BE%E8%AE%A1&zhida_source=entity)
| Level 1 function | Secondary sub function | Third level sub functions | Functional Description |
| --- | --- | --- | --- |
| Design Assets | Image assets |  | Upload design materials |
|  | Font Assets |  | Upload font |
|  | map data |  | Add map data |
|  | motion effects |  | Upload custom animation page |
| Chart management | Create Chart |  | Starting from code conversion V3.6.0 from dataset to chart 0, priority should be given to using the zero code data binding feature in the designer. |
|  | Custom Chart Plugin |  | Customize personalized chart plugins to meet the needs of business personnel for creating charts with zero code |
| Kanban management | Create a Kanban board |  | Basic information, Kanban grouping, etc |
|  | Basic information editing of kanban |  | Modify basic information |
|  | Data push robot |  | Configure a data push robot to allow the business system Real-time to push data to the large screen |
|  | Copy Kanban |  | One click Copy Kanban |
|  | Kanban short URL |  | One click Copy of Kanban Short URL |
|  | Import/Export Kanban |  | One click export and import of data dashboards, facilitating dashboard migration and publishing between different environments |
|  | Share Dashboard | Specify viewing permissions | The designed data big screen/kanban is shared with users who need to view it, supporting multiple sharing strategies: public viewing, logged in user viewing, designated user viewing, password viewing, IP whitelist, etc |
|  | Design Kanban | Drag and drop designer | Add dozens of large screen components such as charts, text, images, videos, etc. with just one click. |
|  |  | Design Image Library | Quickly select design images from the design image library |
|  |  | Global Parameters | The parameters passed in the URL will be synchronously passed to all charts, and support obtaining parameters through expressions |
|  |  | Design auxiliary line | Alignment assistance |
|  |  | Layer Management | Stacking order to achieve personalized display effect |
|  |  | Layer Copy | Support cross screen copying and shortcut key operations |
|  |  | Source code editing mode | Can export and import design configuration source code |
|  |  | Instant push | Support configuring instant push connection information |
|  |  | Large screen watermark | Support custom watermarking, displaying watermarks when users browse the large screen |
|  |  | Multi terminal support | Custom resolution, suitable for special resolution screens such as PC, mobile, PAD, and splicing screens |
|  |  | Zero code data binding | No coding required to bind charts and data |
|  | Design component | chart component | Common charts+custom charts |
|  |  | Map component | Common map types+custom maps |
|  |  | Text component | Text components such as text, hyperlinks, rich text, and graphic lists |
|  |  | Media components | Media components such as images, videos, surveillance video streaming, carousel focus images, warning messages, and image browsing |
|  |  | Indicator component | Indicator components such as data cards, dashboards, progress bars, etc |
|  |  | Table component | Basic tables, complex tables, etc |
|  |  | Decorative components | Components such as borders and decorations |
|  |  | [Interactive components](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=1&q=%E4%BA%A4%E4%BA%92%E7%BB%84%E4%BB%B6&zhida_source=entity) | Interactive components such as query forms, tab pages, tab focus maps, countdowns, 3D slideshows, etc |
|  |  | IoT Cloud Configuration Component | Fluid pipelines, flying objects, etc |
|  |  | Integrated components | Data portal components, predefined charts, and more |
| Visual Template Library |  |  |  |
|  | Large screen template |  | Official Template Library |
|  | Chart Template |  | Official Template Library |
|  | Code template |  | Official Template Library |
### Automatic push of data dashboard
### large screen display
The product supports mobile phones, computers[video wall](https://zhida.zhihu.com/search?content_id=250526196&content_type=Article&match_order=3&q=%E6%8B%BC%E6%8E%A5%E5%B1%8F&zhida_source=entity)Waiting for Hardware large screen display device
| Level 1 function | Secondary sub function | Functional Description |
| --- | --- | --- |
| WeCom group chat | Support timed automatic sending of specified dashboards |  |
| DingTalk group | Support timed automatic sending of specified dashboards |  |
| email | Support timed automatic sending of specified dashboards |  |
| Large screen equipment | Support automatic scheduled sending of carousel billboards |  |
| External business system | Support timed automatic sending of carousel boards and sending custom messages |  |
### Data Portal
You can view data reports anytime and anywhere in the mobile app client
### Low code extension