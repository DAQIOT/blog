<https://zhuanlan.zhihu.com/p/30219927422>
As a professional provider of IoT, Data Acquisition, and solution, Shucai IoT*Editor daq iot*Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c0/c031f549c1db3a0f.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0d/0d21fd91d0f91fda.jpg)
[Communication management machine](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=%E9%80%9A%E8%AE%AF%E7%AE%A1%E7%90%86%E6%9C%BA&zhida_source=entity)Supports 9-48V DC power supply and rail installation. The configuration ofHardwareis as follows:
4 routes [RS485 interface](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=RS485+%E6%8E%A5%E5%8F%A3&zhida_source=entity), 2 of them [RJ45 Ethernet port](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=RJ45+%E7%BD%91%E5%8F%A3&zhida_source=entity), Route 1 [4G or WiFi interface](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=4G+%E6%88%96+WiFi+%E6%8E%A5%E5%8F%A3&zhida_source=entity)。
**Overview of Built in Software**
built-in [DAQ for IIOT](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=DAQ+for+IIOT&zhida_source=entity) The general industrialData Acquisitionsystem is a set of systems that run onEdge Computingmachines, industrialGatewaymachines, or ordinary machines
The device management softwareData Acquisitionon a computer is mainly used for various industrial instruments and equipment PLC、 Injection molding machine, CNC machine tool
Collect, control, store, analyze, and upload data.
**1.3 Operating Environment**
**project**
**Requirement**
Operating system
Windows、Linux
Software infrastructure environment
[.NET5](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=.NET5&zhida_source=entity)
[Client browser](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%B5%8F%E8%A7%88%E5%99%A8&zhida_source=entity)
Edge, Chrome, Firefox, Safari, Opera, etc
**1.4 Supporting Devices**
TheData Acquisitionsystem collects data by connecting to devices, and supports connection methods including serial ports (232, 485) and TCP
Client, TCP server, UDP, etc.[Data Acquisition system](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=3&q=%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)Supports a wide range of device communication Protocol, including [Modbus](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=Modbus&zhida_source=entity)、
OPC-UA, etc.
**1.5 Noun Explanation**
Equipment (collected device)
The software collects data from a device, which needs to have a communication interface and use a specific communication Protocol for communication
Letter. The device can be a detection instrument, a small instrument, aSensor, or even a standalone PLC.
factor
Factors are attributes of devices, including measurement values, status, control units, etc. For example, for an air conditioner,
The following attributes can be referred to as a factor:
link
The physical connection method and basic communication between theProtocolsystem and devices. For example, it could be using a serial communication cable,
Use RS232 or RS485 interface; Or use Ethernet RJ45 interface, use [TCP/IP communication Protocol](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=TCP%2FIP+%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE&zhida_source=entity). Supports multiple devices Shanghai DAQ-IoT Network Technology Co., Ltd
Share one link.
drive
The parsing program for the communication between theProtocolsystem and devices. On the one hand, it parses the data collected from the device into data collection
The data format used by the system, on the other hand, parses the commands sent by the collection system to the device into data grids understood by the device
Formula.
(1) The software first needs to be installed and authenticated.
(2) Before Data Acquisition, the system needs to be configured.
(3) After the configuration is completed, it enters daily use, usually for monitoring and data collection start stop.
**2**
**service idea**
**Our company solemnly promises:**
You are not only purchasing products, but also providing meticulous and thoughtful technical support services**！！！(**
=^\_^=
**)**
For most of our wireless products, ordinary workers only need to connect and install them on site! No debugging required!
We provide free remote guidance, remote configuration and debugging services, and send data to the user's designated cloud platform. （Hardware）
Free consultation service forIoTsolution!Shanghai DAQ-IoTNetwork Technology Co., Ltd
6
**3**
**Software installation and certification**
**3.1 Software Installation**
Before installing the software, please ensure that NET5 runtime has been successfully installed. You can download and install it from Microsoft's official website
（ [https://download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c](https://link.zhihu.com/?target=https%3A//download.visualstudio.microsoft.com/download/pr/f92c52da-2ef6-44f2-a296-487f94c2c)
37a/258dc2e61ff8bec7d90aee3ca1e7d8a3/dotnet-sdk-5.0.406-win-x64.exe）。
On the Windows system, after downloading the installation package, run the installation program as shown in the following figure:
Select the installation directory, agree to the user license Protocol, and click the start installation button to complete the software installation.
**3.2 Open the management page**
After the software installation is completed, it starts running in the background. If configuration, management, authentication, and other operations are required, they need to be done
Open the software management page.
Using a modern browser (recommended Edge or Chrome), input http://localhost:28901/ , can access management
Page, as shown in the following figure: Shanghai DAQ-IoT Network Technology Co., Ltd
7
**3.3 Software Certification**
The software requires authentication to function properly (otherwise the software cannot collect data). The authentication operation is completed on the software's About page:
The authentication process is as follows:
1.
Copy the machine code and provide it to the supplier.
2.
Obtain certification documents from suppliers.Shanghai DAQ-IoTNetwork Technology Co., Ltd
8
3.
Upload the authentication file.
It should be noted that one authentication file can only authenticate one computer.
**4**
**collection configuration**
**4.1 Driver Management**
The driver management page is shown in the following figure:
You can download the corresponding device driver from the official website, upload it to the system, and it can be used by the device.
**4.2 Link Configuration**
The link configuration page is shown in the following figure:
The currently supported links and the required configurations are shown in the table below: Shanghai DAQ-IoT Network Technology Co., Ltd
9
**Link type**
**Content to be configured**
**Remark**
TCP client
Server IP and port
serial port
Serial port number, baud rate, parity bit, data bit
stop bit
TCP server
Server IP and port
UDP
Remote IP, port, local IP, port
OPC-UA client
Server URL, username, password
Only supports anonymous and username login methods
If the user is empty, it means anonymous
no transmission
None
Used for virtual devices
**4.3 Equipment Configuration**
The device configuration page is shown in the following figure: Shanghai DAQ-IoT Network Technology Co., Ltd
10
The device uses different drivers, and the configuration information may vary. But some information needs to be configured for all devices, such as
As shown in the table below:
The device contains factors, and the factor configuration page is shown in the following figure:
Similarly, for devices with different drivers, the information required to configure factors also varies. Two common attributes are described as follows
Below:
**Configuration content**
**Explanation**
Using Drivers
The driver used by the device can be selected from the driver management page.
Using links
The link used by the device can be selected from the link configuration page.
Sending waiting time
The frequency at which the system sends commands to devices during data collection. Unit milliseconds.
Receiving waiting time
The expected time for the device to respond normally after the system sends a command to the device. Unit milliseconds.
Stop collecting errors
number
In a send receive loop, if an error occurs, the number of errors is incremented by 1. When the number of errors exceeds this value,
Wait for a while before starting the collection.
Stop collecting time
The time, in milliseconds, for stopping data collection after exceeding the error count limit.Shanghai DAQ-IoTNetwork Technology Co., Ltd
11
**4.2.1 Expression**
If there is a discrepancy between the expected displayed/uploaded values and the original values collected by the device, it can be matched through an expression
Set. For example, if the unit of data collected is mg, but uploading data requires the unit to be g, then the original value needs to be divided by 1000
Upload later. Expressions support basic operations, including arithmetic operations, exponentiation operations[Trigonometric function operation](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0%E8%BF%90%E7%AE%97&zhida_source=entity)Wait, all the branches
Refer to section A1 for the calculation.
The reference to itself in the expression is {self}, and the reference to other factors is {device name. factor name}, for example:
**occasion**
**Existence factor**
**Expression writing**
The original unit is mg, and the unit g needs to be uploaded
Electronic scale. weight
{self}/1000
There are Celsius measurement values that need to be uploaded in Fahrenheit at the same time
thermometer. Celsius
Temperature gauge. Celsius \* 1.8+32
**4.2.2 Numerical Conversion**
Some values may not necessarily be displayed in numerical form, especially the status of the device. For example, for a certain device, state 0
Represents standby, 1 represents measurement in progress, and 2 represents measurement completed. After collecting data, users may want to see that
The words' machine ',' measurement in progress', and 'measurement completed' should be used instead of '0', '1', and '2'. At this point, numerical conversion can be configured. Grid for numerical conversion
The formula is:
Original value 1=>Display value 1 | Original value 2=>Display value 2 |... | Original value n=>Display value n
For example, for the above example, the numerical conversion configuration is: "0=>standby | 1=>measurement in progress | 2=>measurement completed".
**4. Database Management**
The database management page is shown in the following figure: Shanghai DAQ-IoT Network Technology Co., Ltd
12
On this page, you can:

Choose the database type, currently available as SQLite, MySQL, and SQL Server.

The storage timing can be stored every few minutes or at a specified time point.

Clean the data and delete factor columns that no longer exist.

Clearing data usually involves clearing all data after the device configuration is completed.
**5**
**Software Usage**
**5.1 Start stop collection**
TheData Acquisitionsystem can start collecting data after the computer is turned on, and no additional operations are required for normal daily use.
Under certain circumstances, such as equipment maintenance or configuration modification, data collection can be temporarily stopped. Click on the pause button in the title bar/
Start and run button to complete this operation:
Additionally, it should be noted that every time**modify configuration**Afterwards, it is necessary to**Restart collection**Only then will it take effect.
**5.2 Viewing device collection status**
If you need to view the current collection status, you can open the device monitoring page, as shown in the following figure: Shanghai DAQ-IoT Network Technology Co., Ltd
13
On this page, you can:

Check the Real-time status of the device.

Check the Real-time value of each factor and the current data time.

Enable or disable the device.

Reverse control equipment, modify factor values.
**5.3 Viewing System Messages**
If you need to view the specific communication messages between the Data Acquisition system and the device, you can open the system message page, as shown in the following figure: Shanghai DAQ-IoT Network Technology Co., Ltd
14
On this page, you can view three types of messages, namely:

System message: a message generated by the operation of the system.

Collecting messages: Byte stream messages generated during the collection process.

Counter control message: a byte stream message generated during the counter control process.
**6**
**Appendix expression supports operations**
The operations supported in the expression include:
**Operational grouping**
**operation**
**example**
Basic operations
add
1+2
reduce
4-8
ride
9 \* 20 Shanghai DAQ-IoT Network Technology Co., Ltd
15
**Operational grouping**
**operation**
**example**
divide
6/4
exponentiation
6^3
modulo
10%3
scientific notation
3.45e5
square root
sqrt(4)
natural logarithm
ln(5)
Common logarithms
lg(7)
Trigonometric function operation
sine
sin(3)
Inverse sine wave
asin(4)
[cosine](https://zhida.zhihu.com/search?content_id=255066257&content_type=Article&match_order=1&q=%E4%BD%99%E5%BC%A6&zhida_source=entity)
cos(5)
arccosine
ACOS (4.3) Shanghai DAQ-IoT Network Technology Co., Ltd
16
**Operational grouping**
**operation**
**example**
tangent
tan(7.3)
Anyway, cut it
atan(3)
logical operation
and
1&&0
or
1||FALSE
not
!TRUE
comparison operation
equal to
3==4
not equal to
3!=4
less than
3<4
less than or equal to
3<=4
greater than
3>Shanghai DAQ-IoTNetwork Technology Co., Ltd
17
**Operational grouping**
**operation**
**example**
greater than or equal to
3>=4
bitwise operation
bitwise AND
75&39
Position or
12|83
Bitwise XOR
43432^|21
Reverse position
~43432
Move to the left
123<<4
sftr
43432>>2
Statistical operations
minimum
min(1,2,3)
maximum
max(1,2,3)
average value
AVG (1,2,3) Shanghai DAQ-IoT Network Technology Co., Ltd
18
**Operational grouping**
**operation**
**example**
cumulative value
sum(1,2,3)