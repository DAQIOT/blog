<https://zhuanlan.zhihu.com/p/866362502>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0c/0c0be062a209ad6b.jpg)
Generally, the weighing scale is set to[Continuous data output mode](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E8%BF%9E%E7%BB%AD%E8%BE%93%E5%87%BA%E6%A8%A1%E5%BC%8F&zhida_source=entity) Example of Communication Message:
-- 02 2d 30 32 33 30 39 30 30 31 35 03 -01023080014.
[Communication message parsing process](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=%E9%80%9A%E4%BF%A1%E6%8A%A5%E6%96%87%E8%A7%A3%E6%9E%90%E6%B5%81%E7%A8%8B&zhida_source=entity)
[weight](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=weight&zhida_source=entity) Setting 1 means enabling this feature
[start](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=start&zhida_source=entity) The byte position at the beginning of the data in the message, calculated from 1
[len](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=len&zhida_source=entity) The byte length of data in the message
[nx](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=nx&zhida_source=entity) The byte position of the decimal place in the message, calculated from 1
Inch input data source, 1 represents serial port 1, 3 represents serial port 3
[outch](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=outch&zhida_source=entity) Output data source, 26 represents custom 6, needs to be unique
[rev](https://zhida.zhihu.com/search?content_id=248974439&content_type=Article&match_order=1&q=rev&zhida_source=entity) Reverse data
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/94/94def3baa380a55a.jpg)