<https://zhuanlan.zhihu.com/p/2032836017716188481>
### Requirements for data acquisition and control of grazing field processing equipment
As a professional provider of IoT Data Acquisition solution, an expert (professional account) in the industrial IoT Data Acquisition industry, daq iot, the editor of Shanghai DAQ-IoT Technology Company, would like to introduce the following content here and sincerely welcome everyone to discuss and exchange ideas. Our company can handle the following common communication interfaces: CAN/RS485/Bus/4~20mA/Profibus/CC Link/HART/IO switch values and other industrial Protocol:
Modbus RTU TCP/HJ212/IEC104/DLT645/DLMS/IEC61850/MQTT, etc
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data acquisition, the editor of Shanghai Data Acquisition IOT Technology Co., Ltd， (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: Modbus RTU/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/92/92c98877cf7c7e15.jpg)
1. Through program calls; Interface testing has been completed
The following interfaces have been developed for two grazing field devices:; Currently, we have only tested one
[http://127.0.0.1:11061/query\_device\_status](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/query_device_status)
Execute program (default 7001 is reset program, there will be status judgment during execution)
[http://127.0.0.1:11061/device\_control?cmd=prgexec&prgno=7000](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/device_control%3Fcmd%3Dprgexec%26prgno%3D7000)
Set program number
[http://127.0.0.1:11061/device\_control?cmd=setprg&prgno=7000](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/device_control%3Fcmd%3Dsetprg%26prgno%3D7000)
Begin execution
[http://127.0.0.1:11061/device\_control?cmd=start](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/device_control%3Fcmd%3Dstart)
Reset
[http://127.0.0.1:11061/device\_control?cmd=reset](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/device_control%3Fcmd%3Dreset)
Stop
[http://127.0.0.1:11061/device\_control?cmd=stop](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A11061/device_control%3Fcmd%3Dstop)
2. Unfinished interfaces
CNC tool position rotation control for Makino processing
Current tool position number query and whether there is an unfinished material interface for the tool position number in front of the tool
After completion, provide source code information,
3. Usage issues and requirements:
Currently, there are restrictions on the usage time, making it impossible to test and use it for a long time
Ensure that the existing Makino processing machines are tested normally without time constraints,
Two unfinished projects require development testing;
[13:24:29:643]SetMsgExitRcv ===>RmConnect Connect Error
[13:26:05:178]Connect ret: 0
[13:26:16:672]EdmMelVersion 0,dwMajorVersion:0,dwMinorVersion:0
[13:26:20:762]EdmNcVersion 0,dwMajorVersion:0,dwMinorVersion:0
[13:26:24:816]GetMesInfo dwErrStatus:1009,dwNcType:15987220
[13:26:29:142]GetAlmStatus Error -3
[13:26:33:192]GetAlmNum dwRet:-3,dwErrStatus:3133061,dwAlmNumBzrOff:3133161,dwAlmNumBzrOn:-760645358,dwAlmNumStop:15989636,dwAlmNumAlarm:1008,dwAlmNumServoOff:0
[13:26:37:252]GetAlmNewMsg dwRet:-3,dwErrStatus:-2,dwAlmNewMsgNo:0,dwAlmNewMsgType:15987436
[13:26:41:312]GetAlmList dwRet:-3,dwErrStatus:28988,dwListAttr:96257,dwListNum:-1872979096
[13:26:53:458]GetPosition EDM\_POS\_WORK dwRet:-3,dwErrStatus:3573199,dwAxisFlg:789020,dwAxisData[0]:19034812,dwAxisData[1]:789136,dwAxisData[2]:15987312
[13:26:53:491]GetPosition EDM\_POS\_MACHINE dwRet:-3,dwErrStatus:19034812,dwAxisFlg:789136,dwAxisData[0]:0,dwAxisData[1]:3154380,dwAxisData[2]:3144071
[13:26:57:569]GetPosition EDM\_POS\_MDLWORK dwRet:-3,posString[0]:\*\*\*\*\*\*\*\*\*,posString[1]:\*\*\*\*\*\*\*\*\*,posString[2]:\*\*\*\*\*\*\*\*\*
[13:27:01:643]GetPosition EDM\_POS\_MDLWORK dwRet:-3,posString[0]:\*\*\*\*\*\*\*\*\*,posString[1]:\*\*\*\*\*\*\*\*\*,posString[2]:\*\*\*\*\*\*\*\*\*
[13:27:09:733]GetPosition EDM\_MODE\_MAIN dwRet:-3,melMdlG17:0,melMdlG90:0
[13:28:12:684],
[13:28:16:756]GetSelPrgNo dwRet:-3,dwOno:15989636,dwNno:1011
[13:28:20:805]Makino EDM O15989636 : N1011
[13:28:24:903]Makino EDM O14538752, 526828[block],
[13:29:07:592]GetPrgRemain Makino EDM 0[M]
[13:30:31:690]Connect ret: 0
[13:32:36:993]SetMsgExitRcv ===>RmConnect Connect Error
[13:33:48:690]Connect ret: 1
[13:33:52:619]EdmMelVersion 0,dwMajorVersion:0,dwMinorVersion:0
[13:33:52:625]EdmNcVersion 0,dwMajorVersion:1,dwMinorVersion:302
[13:33:52:637]GetMesInfo dwErrStatus:0,dwNcType:0
[13:33:54:505]GetAlmNum dwRet:0,dwErrStatus:0,dwAlmNumBzrOff:1,dwAlmNumBzrOn:0,dwAlmNumStop:0,dwAlmNumAlarm:0,dwAlmNumServoOff:0
[13:33:54:512]GetAlmNewMsg dwRet:0,dwErrStatus:0,dwAlmNewMsgNo:2031,dwAlmNewMsgType:2
[13:33:54:531]GetAlmNewMsg dwRet:0,
[13:33:54:549]GetAlmList dwRet:0,dwErrStatus:0,dwListAttr:263,dwListNum:1
[13:33:56:370]GetOpeMode MANUAL
[13:33:56:384]GetPosition EDM\_POS\_WORK dwRet:0,dwErrStatus:0,dwAxisFlg:7,dwAxisData[0]:-71872,dwAxisData[1]:194931,dwAxisData[2]:216664
[13:33:56:399]GetPosition EDM\_POS\_MACHINE dwRet:0,dwErrStatus:0,dwAxisFlg:7,dwAxisData[0]:-226720,dwAxisData[1]:-142,dwAxisData[2]:0
[13:33:56:424]GetPosition EDM\_POS\_MDLWORK dwRet:0,posString[0]:-71.551,posString[1]:195.195,posString[2]:219.883
[13:33:56:440]GetPosition EDM\_POS\_MDLWORK dwRet:0,posString[0]:-71.551,posString[1]:195.195,posString[2]:219.883
[13:33:56:467]GetPosition EDM\_MODE\_MAIN dwRet:0,melMdlG17:17,melMdlG90:90
[13:33:57:985]AUTO,RESET
[13:33:57:994]GetSelPrgNo dwRet:0,dwOno:12220,dwNno:1000
[13:33:58:013]Makino EDM O0 : N0
[13:33:58:030]Makino EDM O0, 0[block],
[13:33:59:901]GetPrgRemain Makino EDM 969[M]
[13:34:01:713]GetAxisAttr 0, [X] : 41, [Y] : 42, [Z] : 43, [C] : 44, [ ] : 45, [ ] : 46, [] : 47, [] : 4
[13:34:03:564]GetMacValue 600:0.0000
601:1.0000
602:3.0000
603:1.0000
604:0.3050
605:1.0000
606:429493.2776
607:0.0000
608:100.0000
609:5270.5420
610:11.0000
611:0.0000
612:0.0090
613:429492.7296
614:0.0000
615:0.0000
616:3200.0000
617:500.0000
618:500.0000
619:64000.0000
[13:34:05:306]GetAxesOffset X:4294617.343
Y:4294799.333
Z:4294650.880
[13:34:05:318]GetToolOffset 1:0.000
2:0.000
3:0.000
4:0.000
5:0.000
6:0.000
7:0.000
8:0.000
9:0.000
10:0.007
[13:34:06:858]GetScheSts dwScheSts:1,dwScheExecProc:-1
[13:34:09:504]GetFuncSw DRY\_RUN : OFF
SINGLE\_BLOC : OFF
BLOCK\_SKIP : ON
OPTIONAL\_STOP : ON
[13:34:11:072]GetEfctSpCondData E:331 1 - 8 DF : 4[%]
[13:34:11:095]GetEfctSpCond dwErrStatus:0,dwDummy:19917484
[13:34:12:568]GetCutTraceTime dwItemNum:163
[13:34:12:597]GetLogTime dwLogTime:1615968970