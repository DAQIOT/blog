<https://zhuanlan.zhihu.com/p/1981753964434309436>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)solution Professional provider,[Industrial Data Acquisition](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E5%B7%A5%E4%B8%9A%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Expert (professional), data acquisition IoT editor daq iot would like to introduce the following content here, and sincerely welcome everyone to discuss and exchange ideas.
As a professional internet of things data acquisition solutions provider, industrial data acquisition experts (professional households), digital internet of things editor daq - iot here to do the following introduction, and sincerely welcome everyone to discuss and exchange.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
Field Data Type Description
SERIAL\_[COD](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=COD&zhida_source=entity)E nvarchar(16) [Data Collection IoT DAQ-IoT](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E6%95%B0%E9%87%87%E7%89%A9%E8%81%94DAQ-IOT&zhida_source=entity)serial number
IP\_SDREESS nvarchar (16) Data Acquisition IoT DAQ-IoT IP Address
MACH\_TYPE bit data acquisition IoT DAQ-IoT type (1: [Horizontal machine](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E6%A8%AA%E6%9C%BA&zhida_source=entity) 2: Underwear machine 3: Stocking machine)
TYPE-CODE nvarchar (8) models such as GDN-8
DIAMETER bit data acquisition IoT DAQ-IoT tube diameter
NEEDLES small needle count
SERVO\_TYPE bit [Servo board](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E4%BC%BA%E6%9C%8D%E6%9D%BF&zhida_source=entity)type
STEP\_TYPE bit [Step board](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E6%AD%A5%E8%BF%9B%E6%9D%BF&zhida_source=entity)type
SHUTTLE\_TYPE bit [Shuttle board](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E6%A2%AD%E5%AD%90%E6%9D%BF&zhida_source=entity)type
NEEDLE\_TYPE bit [Needle selection board](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E9%80%89%E9%92%88%E6%9D%BF&zhida_source=entity)type
SWITCH\_TYPE bit [adapter board](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E8%BD%AC%E6%8E%A5%E6%9D%BF&zhida_source=entity)type
TRIANGLE\_TYPE bit [Triangle type](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E4%B8%89%E8%A7%92%E7%B1%BB%E5%9E%8B&zhida_source=entity)
DENSITY\_TYPE bit [Density type](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E5%AF%86%E5%BA%A6%E7%B1%BB%E5%9E%8B&zhida_source=entity)
CTRL169-PODE bit 169 control mode
NEEDLE\_EXE\_MODE bit [Needle selection execution method](https://zhida.zhihu.com/search?content_id=267411449&content_type=Article&match_order=1&q=%E9%80%89%E9%92%88%E6%89%A7%E8%A1%8C%E6%96%B9%E5%BC%8F&zhida_source=entity)
HEADLES\_TTYPE bit headless machine type
DIAMETER-ZERO-POS small syringe zero position
FAULTRA-NEEDLE small fault-tolerant needle
HEAD-ZERO-POS smallint machine head zero position
HEAD-INDUCT\_SHILDE bit head induction shielding
Fast\_SHIELD bit fast forward function blocked
FASTBACK\_SHIELD bit fast return function is blocked
INTERRUPT\_ERROR bit interrupt error detection
BTSR\_Filter bit BTSR filtering
BTSR\_COMM-PODE bit BTSR communication mode
PLAY nvarchar (16) location
Responsor nvarchar (16) responsible person
SETUP\_daTE smalltimestamp factory entry date
MANU\_SACTOR nvarchar (32) supplier
Smallint communication method
PRO\_VERSION nvarchar (50) application version
MAINPRO\_VERSION nvarchar (50) main program version
INTPRO\_VERSION nvarchar (50) Interrupt Program Version
VIEWPRO\_VERSION nvarchar (50) interface program version
Nvarchar (50) group number
2、 State Table of Data Acquisition IoT DAQ-IoT
The operational status and production information ofReal-timein the data collection IoT system.
Field Data Type Description
Serial Number: DAQ-IoT
MACH\_CODE nvarchar (16) machine number
RECORD\_TIME DATE records data collection IoT time
RUN Status Small Running Status
Work State Small Work Status
WORK\_SRDERCODE nvarcha (32) Dispatch Order Number
CODEFHIR nvarchar (32) program name
PLAN AMOUNT int Planned Production
DONEPAMOUNT int completed production
Waste quantity of WASTEPAMOUNT smallint
Waste loss of WASTE\_LOSS int (%)
FRONT\_SCOND smallint front piece count IoT time (seconds)
SPEED smallint data acquisition IoT DAQ-IoT speed
ALL-COURSE smallint total horizontal column
NOW-COURSE smallint current horizontal column
RUN\_COINTE int Run data acquisition IoT time
TOTAL-MINTE int Power on data acquisition IoT time
OTHER\_MINUTE int
Smallint job type (0, normal 1, sampling)
The smallint team completed the output
Quantity of scrap products in the smallint team
Waste loss of int team (%)
The operation data and IoT time of the GROUP \_ RUN\_ MENT small team are collected
GROUP, STOP, MENT, small team downtime data collection, IoT time
Shift No Small Current Shift Number
SHIFT-NAME nvarchar (16) Current shift name
TOTAL-AMOUNT\_KNUM int completed production \* opening quantity
Waste Quantity \* Open Quantity
KNUM int opening number
3、 Alarm Information Table (NET\_LARN-IN)
List of alarm information for data collection IoT DAQ-IoT.
Field Data Type Description
Warning CODE int Error Number
MACH\_TYPE tinyint data acquisition IoT DAQ-IoT type
Warning DESCRIBE nvarchar (50) Error Description
4、 Data Collection IoT DAQ-IoT Alarm Table (NETVNet Warning)
Historical record table of data collection IoT DAQ-IoT alarm information.
Field Data Type Description
ID int automatic numbering
MACH\_CODE nvarchar (16) machine number
Warning CODE int Error Number
BEGIN\_TIME start data collection IoT time
END\_TIME DATE End data collection IoT time
5、 Data Collection IoT DAQ-IoT Status Record Table (NET\_STATE\_LOG)
Historical record table of data collection IoT DAQ-IoT status information.
Field Data Type Description
ID Int automatic numbering
MACH\_CODE nvarchar (16) machine number
CODEFHIR nvarchar (32) program name
PLAN AMOUNT int Planned Production
DONEPAMOUNT int completed production
Waste quantity of WASTEPAMOUNT smallint
Waste loss of WASTE\_LOSS int (%)
RUN\_COINTE int Run data acquisition IoT time
TOTAL-MINTE int Power on data acquisition IoT time
START\_TIME start data collection IoT time
END\_TIME DATE End data collection IoT time
6、 Shift Information Table (NET-DUTY-INFO)
The schedule information table for factory employees.
Field Data Type Description
ID int automatic numbering
MACH\_CODE nvarchar (16) data acquisition IoT DAQ-IoT number
FACTORYNAME nvarchar (16) Factory Name
WORKERCODE nvarchar (8) Worker ID
Worker Name nvarchar (16)
Shift No Tinint
Shift Name (16)
BEGIN\_TIME start data collection IoT time
END\_TIME DATE End data collection IoT time
7、 Shift Production Table (NET-DUTY-LOG)
According to the employee's scheduling information, the data acquisition IoT DAQ-IoT automatically records the production information table.
Field Data Type Description
ID int automatic numbering
MACH\_CODE nvarchar (16) data acquisition IoT DAQ-IoT number
Work Order Number (16)
TOTAL\_ AMOUNT int Total production
Waste quantity of WASTEPAMOUNT smallint
WASTE\_LOSS int Waste Loss
The number of defective products (manually entered)
INFERIOR\_CDE smallint defect code (manually entered)
RUN-MINTE smallint operation data collection IoT time
STOP\_MENT smallint shutdown data collection IoT time
BEGIN\_TIME\_StartDate starts counting IoT time
END\_TIME\_ End Date Data Collection IoT Time
CODEFHIR nvarchar (64) program name
TOTAL-AMOUNT\_KNUM int completed production \* opening quantity
Waste Quantity \* Open Quantity
KNUM int opening number
8、 Factory Table (NET-DEPARTMENT INFO)
Factory information table.
Field Data Type Description
FACTORY-CODE nvarchar (8) Factory Number
Factory\_NAME nvarchar (16) Factory Name
9、 Factory Department Table (NET-DEPARTMENT INFO)
Factory Department Information Table.
Field Data Type Description
DEPARTMENT CODE nvarchar (8) Department Number
DEPARTMENT NAME nvarchar (16) Department Name
10、 Worker List (NETWORKERS-IN)
List of factory department workers.
Field Data Type Description
WORKERCODE nvarchar (8) Worker ID
FACTORY-CODE nvarchar (8) Factory Number
DEPARTMENT CODE nvarchar (8) Department Number
Worker Name nvarchar (16)
11、 Defective Product Code Table
Defective product code editing table.
Field Data Type Description
CODE smallint defective product code
DESCRIBE nvarchar (50) Defective Product Description
12、 Data Collection IoT Order Table
Data Collection IoT Order Dispatch Form.
Field Data Type Description
ORDERCODE nvarchar (16) Data Acquisition IoT Order Number
WORK\_SRDERCODE nvarcha (32) Dispatch Order Number
TARGET\_ AMOUNT small number of targets
SAMPLE-CODE nvarchar (16) model number
SIZE nvarchar (8) size
COLOR nvarchar (8) colors
MATERIAL-CODE nvarchar (16) raw material batch
CODEFHIR nvarchar (32) program name
DESCRIBE nvarchar (32) Description
Nvarchar (32) Product Name
UNIT-NAME nvarchar (16 unit names)
TIZISE nvarchar (16 tone color)
nvarchar(16
START\_TIME start data collection IoT time
13、 Shift Model Table (NET\_Shift\_MODEL)
Shift information setting table.
Field Data Type Description
MODEL\_NAME nvarchar (16) shift model name
SHIFT-NAME1 nvarchar (16) shift name 1
BEGIN\_TIME1 nvarchar (8) shift starts data collection IoT time 1
END\_TIME1 nvarchar (8) end of shift data acquisition IoT time 1
The team to which GROUP P1 nvarchar (8) belongs
SHIFT-NAME2 nvarchar (16) shift name 2
BEGIN\_TIME2 nvarchar (8) shift starts data collection IoT time 2
END\_TIME2 nvarchar (8) End of shift data acquisition IoT time 2
The team to which GROUP 2 nvarchar (8) belongs
SHIFT-NAME3 nvarchar (16) shift name 3
BEGIN\_TIME3 nvarchar (8) shift starts data collection IoT time 3
END\_TIME3 nvarcha (8) End of shift data acquisition IoT time 3
The team to which GROUP P3 nvarchar (8) belongs
SHIFT-NAME4 nvarchar (16) shift name 4
BEGIN\_TIME4 nvarchar (8) shift starts data collection IoT time 4
END\_TIME4 nvarchar (8) End of shift data acquisition IoT time 4
The team to which GROUP 4 nvarchar (8) belongs
SHIFT-NAME5 nvarchar (16) shift name 5
BEGIN\_TIME5 nvarchar (8) shift starts data collection IoT time 5
END\_TIME5 nvarchar (8) End of shift data acquisition IoT time 5
The team to which GROUP 5 nvarchar (8) belongs
SHIFT-NAME6 nvarchar (16) shift name 6
BEGIN\_TIME6 nvarchar (8) shift starts data collection IoT time 6
END\_TIME6 nvarchar (8) End of shift data acquisition IoT time 6
The team to which GROUP P6 nvarchar (8) belongs
14、 Number of shifts: IoT order production record (NET-AMUNT\_LOG)
A production record table containing complete fields of data acquisition IoT order information and employee information.
Field Data Type Description
ORDERCODE nvarchar (16) Data Acquisition IoT Order Number
MACH\_CODE nvarchar (16) data acquisition IoT DAQ-IoT encoding
TOTAL\_ AMOUNT int Total production
Waste quantity of WASTEPAMOUNT smallint
WASTE\_LOSS int Waste Loss
The number of defective products (manually entered)
INFERIOR\_CDE smallint defect code (manually entered)
RUN-MINTE smallint operation data collection IoT time
STOP\_MENT smallint shutdown data collection IoT time
BEGIN\_TIME\_StartDate starts counting IoT time
END\_TIME\_ End Date Data Collection IoT Time
Factory\_NAME nvarchar (16) Factory Name
WORKERCODE nvarchar (8) Worker ID
Worker Name nvarchar (16)
Shift No Tinyint
Shift Name (16)
ORDERCODE nvarcha (16) Data Collection IoT Order Number
WORK\_SRDERCODE nvarcha (32) Dispatch Order Number
CODEFHIR nvarchar (32) program name
Target production of TARGET\_ AMOUNT smallint
SAMPLE-CODE nvarchar (16) model number
SIZE nvarchar (8) size
COLOR nvarchar (8) colors
MATERIAL-CODE nvarchar (16) raw material batch
DESCRIBE nvarchar (32) Description
SAMPLE-NAME nvarchar (32) Product Name
UNIT-NAME nvarchar (16 unit names)
TIZISE nvarchar (16 tone color)
CODETYPE nvarchar (16 flower patterns)
START\_TIME start data collection IoT time
15、 Shutdown Information Table (NET\_STOP LIST)
Shutdown information setting table.
Field Data Type Description
STOP\_CODE small shutdown code
STOP\_MENT nvarchar (50) Shutdown Content
16、 Shutdown Record Table (NET-STOP\_LOG)
Shutdown Information History Table.
Field Data Type Description
ID int automatic numbering
MACH\_CODE nvarchar (16) machine number
STOP\_CODE small shutdown code
BEGIN\_TIME start data collection IoT time
END\_TIME DATE End data collection IoT time
17、 Data Collection IoT Order Sending Table (NET\_SENDORDERRECORD)
Data Collection IoT Order Sending Record Form
Field Data Type Description
ID int automatic numbering
MACH\_CODE nvarchar (16) machine number
WORK\_SRDERCODE nvarcha (32) Dispatch Order Number
SEND\_FANG smallint successfully sends data collection IoT order information flag
SEND\_TIME DATE Send data collection IoT time
SEND\_COD\_FLAG smallint sends pattern file success flag
RESET-COUNTER smallint resets counter
Removed F1 from F1 1 smallint
SET\_SHIFT\_F1 smallint SHIFT+F1
SEND\_COD smallint sends pattern files
ACTIVE-COD smallint activation pattern file
DELETE-COD smallint removes pattern files
RENAME-COD smallint renaming pattern file