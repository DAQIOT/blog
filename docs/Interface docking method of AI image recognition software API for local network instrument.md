<https://zhuanlan.zhihu.com/p/666187939>
User Manual
Explanation on the docking method of local instrument recognition software for data acquisition and IoT
2023-7-6
catalogue[Catalog 2](https://zhuanlan.zhihu.com/p/666187939/%5Cl)[1. Explanation 3](https://zhuanlan.zhihu.com/p/666187939/%5Cl)[2. Description of Local Data Access Interface 3](https://zhuanlan.zhihu.com/p/666187939/%5Cl)[2.1 MODBUS Service 3](https://zhuanlan.zhihu.com/p/666187939/%5Cl)[2.2 HTTP Service 6](https://zhuanlan.zhihu.com/p/666187939/%5Cl)[2.3 Database docking 8](https://zhuanlan.zhihu.com/p/666187939/%5Cl)
1. Explanation
1.1 The local recognition software runs on the Windows 64 bit operating system;
1.2 Provide multiple local data access interfaces, including MODBUS (master-slave service, TCP/RTU connection), HTTP service;
1.3 Support for storing in databases and using [odbc](https://zhida.zhihu.com/search?content_id=236171083&content_type=Article&match_order=1&q=odbc&zhida_source=entity) Accessing databases supports any database that can be accessed through ODBC. As the software is 64 bit, a 64 bit ODBC database driver needs to be installed.
1.4 Support third-party data push (RabbitMQ release, HTTP, etc.), customizable and developed according to customer requirements.
**2.** Local Data Access Interface Description
**2.1.MODBUS** service
The MODBUS service supports TCP and serial RTU modes, and the specific software configuration is as follows
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/90/90a2fb9944623458.jpg)
The software register configuration associated with the recognition result, the specific register address and data type can be modified according to the actual situation
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/84/840b672e19c94fc2.jpg)
The specific connection example is as follows:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f2/f2083c4b1bc88bd2.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/43/430b9c0e9f2124be.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b2/b21174d363d65542.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/ca/ca08d2dc2d740231.jpg)
**2.2** **HTTP** service
HTTP service is a built-in web service for local recognition software, which can access recognition results through this interface.
Instrument data query (get method):
[http://127.0.0.1:9998/query\_recogn\_result](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A9998/query_recogn_result)
Note that when accessing remotely, 127.0.0.1 needs to be replaced with the actual local identification server IP address.
The returned result is as follows:
{
"result": 0,
"msg": "OK",
"meter": [
[{
"meterid": "SteamMeter",
"id": "sm\_pressure",
"value": ""
}, {
"meterid": "SteamMeter",
"id": "sm\_temperature",
"value": ""
}, {
"meterid": "SteamMeter",
"id": "sm\_total",
"value": ""
}]
]
}
Field Description:
Result is the return result, 0 successful, other failures
Message: Error message returned
List of Meter Instrument Recognition Results
Meterid instrument ID, changing parameters can be configured in the software configuration interface
Set,
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/42/42832cddf2fa13f4.jpg)
Id: ID of the identification area
Value: Region recognition result
Usage example:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/df/df887d54e7939737.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/65/651fefab65455ae1.jpg)
**2.3** Database docking
The local recognition software will store the recognition results in the database, and the specific operation process is as follows: 1) Create a new ODBC database connection, double-click the function option in the red box with the left mouse button
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/10/1028eb2e5603c57e.jpg)
Operate in the direction of the following arrow once
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/06/062c2fcc987ef56a.jpg)
After clicking to complete, fill in the following information according to the actual situation
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d3/d38ce85bd90a5bd9.jpg)
Click OK after completion.
Use the database connection tool to run the tiot.SQL script to create a new database table
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fb/fbfa510a87d294f3.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/74/7456ff37004ce5c2.jpg)
Software configuration database connection information:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/73/73a970bc46860619.jpg)
The specific database script is as follows:
/\*
Navicat MySQL Data Transfer
Source Server : mysql
Source Server Version : 50733
Source Host
Source Database
: 10.100.28.84:9934
: tiot
Target Server Type : MYSQL
Target Server Version : 50733
File Encoding : 65001
Date: 2022-07-06 01:24:45
\*/
SET FOREIGN\_KEY\_CHECKS=0 ;
-- ----------------------------
-- Table structure for tiot
-- ----------------------------
DROP TABLE IF EXISTS `tiot` ;
CREATE TABLE `tiot` (
`F\_MeterCode` varchar(30) CHARACTER SET utf8mb4 COLLATE utf8mb4\_bin NULL DEFAULT NULL COMMENT ' Instrument number ',
`F\_MeterParamCode` varchar(255) CHARACTER SET utf8mb4
COLLATE utf8mb4-bin NULL DEFAULT NULL COMMENT 'parameter name default
Recognize LJLL ',
`F\_MeterFile` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_bin NULL DEFAULT NULL COMMENT ' Image name ',
`The default time for receiving data is once every 5 minutes,
`F\_OrigValue` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_bin NULL DEFAULT NULL COMMENT ' Accumulated value ',
UNIQUE INDEX `t\_ov\_metervalue\_pk` (`F\_MeterCode`, `F\_MeterParamCode`) USING BTREE
) ENGINE = InnoDB CHARACTER SET = utf8mb4 COLLATE = utf8mb4\_bin ROW\_FORMAT = Dynamic ;
-- ----------------------------
-- Records of tiot
-- ----------------------------