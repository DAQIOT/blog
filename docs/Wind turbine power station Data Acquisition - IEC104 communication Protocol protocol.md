<https://zhuanlan.zhihu.com/p/706755955>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3f/3fcf407d21a12c02.jpg)![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f8/f81880cf1c4df470.jpg)
Project background: Forwarding through Protocol converter[Wind turbine data](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E9%A3%8E%E6%9C%BA%E6%95%B0%E6%8D%AE&zhida_source=entity)It can be done through Ethernet cable, 104 or Modbus
Application scenario requirements: The operating status of the unit, operational data, fault data, etc. can be viewed on the mobile phone or computer, and power data can be queried
Fan Number, Fan Name, Point Number, Description (English) Target Data Type, Unit, Maximum Value, Minimum Value, Global Number, Original Data Type, Function Code, Station Number
Description Explanation (English) Target Data Type Unit Maximum Value Minimum Value Global Number Original Data Type Function Code Station/Point Number
Wind turbine active power limit status Power Limiting Flag UINT 8 1 0 20 UINT 8 1 2
Locking User WT Lock User UIN8 0 34 UIN8 1 2
Limit power stop state UINT 8 0 35 UINT 8 1 2
Wind turbine cable removal activation Cable Untwisting UINT 8 1 0 421 UINT 8 1 2
Hydraulic Oil Level Normal UIN8 1 0 425 UIN8 1 2
Hydraulic Pump Operation UIN8 1 0 426 UIN8 1 2
[Yaw hydraulic brake action](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E5%81%8F%E8%88%AA%E6%B6%B2%E5%8E%8B%E5%88%B9%E8%BD%A6%E5%8A%A8%E4%BD%9C&zhida_source=entity) Yaw Brake of Hydraulic System Activated UINT8 1 0 427 UINT8 1 2
Yaw hydraulic zero pressure valve action Zero Pressure Valve of Hydraulic System Activated UIN8 10 428 UIN8 1 2
[Tower bottom UPS battery mode](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E5%A1%94%E5%BA%95UPS%E7%94%B5%E6%B1%A0%E6%A8%A1%E5%BC%8F&zhida_source=entity) Tower Base UPS Battery Mode UINT8 1 0 433 UINT8 1 2
Waring Status of Low Tower Base UPS Battery UIL8 1 0 434 UIL8 1 2
[Cabin UPS battery mode](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E6%9C%BA%E8%88%B1UPS%E7%94%B5%E6%B1%A0%E6%A8%A1%E5%BC%8F&zhida_source=entity) Nacelle UPS Battery Mode UINT8 1 0 435 UINT8 1 2
Nacelle UPS Battery Low Warning Status INT8 1 0 436 INT8 1 2
1 # Pitch Safety Position Limit Switch Status UIN8 0 446 UIN8 1 2
2 # Pitch Safety Position Limit Switch Status UIN8 1 0 447 UIN8 1 2
3 # Pitch Safety Position Limit Switch Status UIN8 1 0 448 UIN8 1 2
1 # Pitch Manual Mode Activated UIN8 1 0 452 UIN8 1 2
2 # Pitch Manual Mode Activated UIN8 1 0 453 UIN8 1 2
3 # Pitch Manual Mode Activated UIN8 1 0 454 UIN8 1 2
1 # Pitch Forced Manual Mode Activated UIN8 0 455 UIN8 1 2
2 # Pitch Forced Manual Mode Activated UIN8 1 0 456 UIN8 1 2
3 # Pitch Forced Manual Mode Activated UIN8 1 0 457 UIN8 1 2
1 # The pitch control power generation position is close to the switch state 1#Pitch Power Production Position Proximity Switch Status UINT8 1 0 461 UINT8 1 2
2 # The pitch control power generation position is close to the switch state 2#Pitch Power Production Position Proximity Switch Status UINT8 1 0 462 UINT8 1 2
The 3 # variable pitch power generation position is close to the switch state 3#Pitch Power Production Position Proximity Switch Status UINT8 1 0 463 UINT8 1 2
1 # Pitch Safe Position Proximity Switch Status UIN8 1 0 467 UIN8 1 2
2 # Pitch Safe Position Proximity Switch Status UINT 8 1 0 468 UINT 8 1 2
3 # Pitch Safe Position Proximity Switch Status UINT 8 1 0 469 UINT 8 1 2
Nacelle Safety Door Activated UIN8 1 0 471 UIN8 1 2
[Inverter low voltage ride through state](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E5%8F%98%E6%B5%81%E5%99%A8%E4%BD%8E%E7%94%B5%E5%8E%8B%E7%A9%BF%E8%B6%8A%E7%8A%B6%E6%80%81&zhida_source=entity) LVRT Flag from Converter Activated UINT8 1 0 472 UINT8 1 2
Converter LVRT End Flag for low voltage ride through timeout status: UIN18 1 0 475 UIN18 1 2
[Inverter high voltage ride through state](https://zhida.zhihu.com/search?content_id=245188035&content_type=Article&match_order=1&q=%E5%8F%98%E6%B5%81%E5%99%A8%E9%AB%98%E7%94%B5%E5%8E%8B%E7%A9%BF%E8%B6%8A%E7%8A%B6%E6%80%81&zhida_source=entity) HVRT Flag from Converter Activated UINT8 1 0 477 UINT8 1 2
Converter HVRT Timeout Flag, high voltage ride through timeout flag, UINT 8 1 0 478 UINT 8 1 2
Regular Maintenance Status UINT 8 1 0 480 UINT 8 1 2
Maintenance status Service Mode Activated UIN8 1 0 481 UIN8 1 2
Locked Feedback of 1 # Rotor Locking Pin UIL8 1 0 483 UIL8 1 2
Unlocked Feedback of 1 # Rotor Locking Pin UIN8 1 0 484 UIN8 1 2
Cable Twisting Switch Activated UINT 8 1 0 485 UINT 8 1 2
Vibration Switch Activated UIL8 1 0 486 UIL8 1 2
Impeller overspeed status 2 # Overspeed Module Activated UIN8 1 0 488 UIN8 1 2
Nacelle E-Stop Button Activated UIN8 1 0 489 UIN8 1 2
Tower bottom emergency stop button action status M.C.C. E-Stop Button Activated UIN8 1 0 490 UIN8 1 2
Power Supply Status of Tower Base Control Station UIL8 1 0 491 UIL8 1 2
Power Supply Status of Nacelle Control Station UIN8 0 492 UIN8 1 2
Tower bottom control substation power fuse status Power Supply Fuse Status of Tower Base Control Station UINT8 1 0 493 UINT8 1 2
Power Supply Fuse Status of Nacelle Control Station UIN8 1 0 494 UIN8 1 2
Auxiliary Power Supply Fuse Status of Nacelle UIN8 1 0 496 UIN8 1 2
Cooling System Fuse Status UIL8 1 0 497 UIL8 1 2
3-phase Power Supply in Converter Cabinet Normal UIN8 0 498 UIN8 1 2
Power Supply Status of Water Cooling Station UIL8 1 0 499 UIL8 1 2
Power Supply Fuse Status of Water Cooling Station UIL8 1 0 500 UIL8 1 2
Water Cooling Pump Operation Status UINT 8 1 0 515 UINT 8 1 2
Water Cooling 1 # Fan Operation Status UIN8 1 0 516 UIN8 1 2
Water Cooling 2 # Fan Operation Status UINT 8 1 0 517 UINT 8 1 2
Water Cooling 3 # Fan Operation Status UINT 8 1 0 518 UINT 8 1 2
Water Cooling Heater Operation Status UIN8 1 0 519 UIN8 1 2
Water Cooling Valve Full Open Status UIL8 1 0 520 UIL8 1 2
Water Cooling Valve Full Closed Status UIL8 1 0 521 UIL8 1 2
Yawing Lubrication Activated UIL8 1 0 525 UIL8 1 2
Overspeed Relay Normal UIN8 0 526 UIN8 1 2
Impeller overspeed status 1 Overspeed module 1 # action UIN8 0 527 UIN8 1 2
Pitch Safety Chain Activated UIN8 1 0 529 UIN8 1 2
Locked Feedback of 2 # Rotor Locking Pin UIN8 1 0 539 UIN8 1 2
Unlocked Feedback of 2 # Rotor Locking Pin UIN8 1 0 540 UIN8 1 2
Cabin Smoke Sensor Status Nacelle Smoke Detection Sensor Status UIN8 1 0 550 UIN8 1 2
Nacelle Dehumidifier Operation Status UIN8 0 551 UIN8 1 2
Tower Base Dehumidifier Operation Status UIN8 0 552 UIN8 1 2
Power Supply Status of Hub Measurement Station UIL8 1 0 553 UIL8 1 2
Power Supply Fuse Status of Hub Measurement Station UIN8 1 0 554 UIN8 1 2
Tower bottom control cabinet three-phase auxiliary power supply circuit breaker status Auxiliary 3-phase Power Supply in M.C.C. Normal UIN8 0 560 UIN8 1 2
3-phase Power Supply in Water Cooling Cabinet Normal UIN8 0 561 UIN8 1 2
Single Phase Auxiliary UPS Inverter Feedback UIN8 0 562 UIN8 1 2
Single phase auxiliary power supply UPS battery status Feedback UIL8 1 0 563 UIL8 1 2
Generator Switchgear Arrester Feedback UIL8 1 0 564 UIL8 1 2
Cabin cabinet three-phase auxiliary power supply lightning arrester status S.P.D. on Auxiliary Power Supply in Topbox Normal UIN8 0 565 UIN8 1 2
State of lightning arrester for three-phase auxiliary power supply in tower bottom control cabinet S.P.D. on Auxiliary Power Supply in M.C.C. Normal UIN8 0 566 UIN8 1 2
Rotor Hydraulic Brake Activated UIN8 1 0 567 UIN8 1 2
Left Yawing Activation Request UIN8 1 0 568 UIN8 1 2
Right Yawing Activation Request UIN8 1 0 569 UIN8 1 2
Generator Cooling Fan Operation in Slow Speed UIN8 0 573 UIN8 1 2
Generator Cooling Fan Operation in High Speed UIN8 10 574 UIN8 1 2
Local Control Mode Activated UIN10 575 UIN18 1 2
Reset Request for Central Control Platform Reset Instruction by SCADA UIN8 1 0 630 UIN8 1 2
Central control platform startup command Start Request by SCADA UIN8 1 0 631 UIN8 1 2
Central control platform shutdown instruction Stop Request by SCADA UIN8 1 0 632 UIN8 1 2
Data availability status: UINT8 0 0 661 SINT8 1 2
Wind turbine active power limit status Power Limiting Flag UIN8 0 878 UIN8 1 2
Locking User WT Lock User UIN8 0 892 UIN8 1 2
Limit power stop state UIN8 0 893 UIN8 1 2
Wind turbine cable removal activation Cable Untwisting UIN8 0 1279 UIN8 1 2
Hydraulic Oil Level Normal UIN8 1 0 1283 UIN8 1 2
Hydraulic Pump Operation UIN8 10 1284 UIN8 1 2
Yaw Brake of Hydraulic System Activated UIN8 1 0 1285 UIN8 1 2
Yaw hydraulic zero pressure valve action Zero Pressure Valve of Hydraulic System Activated UIN8 1 0 1286 UIN8 1 2
Tower Base UPS Battery Mode UIN8 1 0 1291 UIN8 1 2
Waring Status of Low Tower Base UPS Battery UIN8 1 0 1292 UIN8 1 2
Cabin UPS Battery Mode Nacelle UPS Battery Mode UIN8 1 0 1293 UIN8 1 2
Nacelle UPS Battery Low Warning Status UIN8 1 0 1294 UIN8 1 2
1 # Pitch Safety Position Limit Switch Status UIN8 1 0 1304 UIN8 1 2
2 # Pitch Safety Position Limit Switch Status UIN8 1 0 1305 UIN8 1 2
3 # Pitch Safety Position Limit Switch Status UIN8 0 1306 UIN8 1 2
1 # Pitch Manual Mode Activated UIN8 1 0 1310 UIN8 1 2
2 # Pitch Manual Mode Activated UIN8 1 0 1311 UIN8 1 2
3 # Pitch Manual Mode Activated UIN8 1 0 1312 UIN8 1 2
1 # Pitch Forced Manual Mode Activated UIN8 1 0 1313 UIN8 1 2
2 # Pitch Forced Manual Mode Activated UIN8 1 0 1314 UIN8 1 2
3 # Pitch Forced Manual Mode Activated UIN8 1 0 1315 UIN8 1 2
1 # The pitch control power generation position is close to the switch state 1#Pitch Power Production Position Proximity Switch Status UINT8 1 0 1319 UINT8 1 2
2 # The pitch control power generation position is close to the switch state 2#Pitch Power Production Position Proximity Switch Status UINT8 1 0 1320 UINT8 1 2
The 3 # variable pitch power generation position is close to the switch state 3#Pitch Power Production Position Proximity Switch Status UINT8 1 0 1321 UINT8 1 2
1 # Pitch Safe Position Proximity Switch Status UIN8 1 0 1325 UIN8 1 2
2 # Pitch Safe Position Proximity Switch Status UINT 8 1 0 1326 UINT 8 1 2
3 # Pitch Safe Position Proximity Switch Status UINT 8 1 0 1327 UINT 8 1 2
Nacelle Safety Door Activated UIN8 1 0 1329 UIN8 1 2
Converter low voltage ride through state LVRT Flag from Converter Activated UIN8 1 0 1330 UIN8 1 2
Converter LVRT End Flag under low voltage ride through timeout status: UIN8 1 0 1333 UIN8 1 2
Inverter high voltage ride through state HVRT Flag from Converter Activated UIN8 1 0 1335 UIN8 1 2
Converter HVRT Timeout Flag: UIN8 1 0 1336 UIN8 1 2
Regular Maintenance Status UIN8 1 0 1338 UIN8 1 2
Maintenance status Service Mode Activated UIN8 1 0 1339 UIN8 1 2
Locked Feedback of 1 # Rotor Locking Pin UIN8 1 0 1341 UIN8 1 2
Unlocked Feedback of 1 # Rotor Locking Pin UIN8 1 0 1342 UIN8 1 2
Cable Twisting Switch Activated UIN8 1 0 1343 UIN8 1 2
Vibration Switch Activated UIN8 1 0 1344 UIN8 1 2
Impeller overspeed status 2 # Overspeed Module Activated UIN8 1 0 1346 UIN8 1 2
Nacelle E-Stop Button Activated UIN8 1 0 1347 UIN8 1 2
Tower bottom emergency stop button action status M.C.C. E-Stop Button Activated UIN8 1 0 1348 UIN8 1 2
Power Supply Status of Tower Base Control Station UIN8 1 0 1349 UIN8 1 2
Power Supply Status of Nacelle Control Station UIN8 1 0 1350 UIN8 1 2
Tower bottom control substation power fuse status Power Supply Fuse Status of Tower Base Control Station UINT8 1 0 1351 UINT8 1 2
Power Supply Fuse Status of Nacelle Control Station UIN8 1 0 1352 UIN8 1 2
Auxiliary Power Supply Fuse Status of Nacelle UIN8 1 0 1354 UIN8 1 2
Cooling System Fuse Status UIL8 1 0 1355 UIL8 1 2
3-phase Power Supply in Converter Cabinet Normal UIN8 1 0 1356 UIN8 1 2
Power Supply Status of Water Cooling Station UIN8 1 0 1357 UIN8 1 2
Power Supply Fuse Status of Water Cooling Station UIN8 1 0 1358 UIN8 1 2
Water Cooling Pump Operation Status UIL8 1 0 1373 UIL8 1 2
Water Cooling 1 # Fan Operation Status UIN8 1 0 1374 UIN8 1 2
Water Cooling 2 # Fan Operation Status UINT 8 1 0 1375 UINT 8 1 2
Water Cooling 3 # Fan Operation Status UINT 8 1 0 1376 UINT 8 1 2
Water Cooling Heater Operation Status UIN8 1 0 1377 UIN8 1 2
Water Cooling Valve Full Open Status UIL8 1 0 1378 UIL8 1 2
Water Cooling Valve Full Closed Status UIL8 1 0 1379 UIL8 1 2
Yawing Lubrication Activated UIL8 1 0 1383 UIL8 1 2
Overspeed Relay Normal UIN8 1 0 1384 UIN8 1 2
Impeller overspeed status 1 Overspeed module 1 # action UIN8 1 0 1385 UIN8 1 2
Pitch Safety Chain Activated UIN8 1 0 1387 UIN8 1 2
Locked Feedback of 2 # Rotor Locking Pin UIN8 1 0 1397 UIN8 1 2
Unlocked Feedback of 2 # Rotor Locking Pin UIN8 1 0 1398 UIN8 1 2
Cabin Smoke Sensor Status Nacelle Smoke Detection Sensor Status UIN8 1 0 1408 UIN8 1 2
Nacelle Dehumidifier Operation Status UIN8 1 0 1409 UIN8 1 2
Tower Base Dehumidifier Operation Status UIN8 1 0 1410 UIN8 1 2
Power Supply Status of Hub Measurement Station UIN8 1 0 1411 UIN8 1 2
Power Supply Fuse Status of Hub Measurement Station UIN8 1 0 1412 UIN8 1 2
Tower bottom control cabinet three-phase auxiliary power supply circuit breaker status Auxiliary 3-phase Power Supply in M.C.C. Normal UIN8 1 0 1418 UIN8 1 2
Three phase auxiliary power circuit breaker status for water cooling cabinet Normal UIN8 0 1419 UIN8 1 2
Single Phase Auxiliary UPS Inverter Feedback UIN8 1 0 1420 UIN8 1 2
Single Phase Auxiliary UPS Battery Feedback UIN8 1 0 1421 UIN8 1 2
Generator Switchgear Arrester Feedback UIN8 1 0 1422 UIN8 1 2
Cabin cabinet three-phase auxiliary power supply lightning arrester status S.P.D. on Auxiliary Power Supply in Topbox Normal UIN8 1 0 1423 UIN8 1 2
Tower bottom control cabinet three-phase auxiliary power lightning arrester status S.P.D. on Auxiliary Power Supply in M.C.C. Normal UIN8 1 0 1424 UIN8 1 2
Rotor Hydraulic Brake Activated UIN8 1 0 1425 UIN8 1 2
Left Yawing Activation Request UIN8 1 0 1426 UIN8 1 2
Right Yawing Activation Request UIN8 1 0 1427 UIN8 1 2
Generator Cooling Fan Operation in Slow Speed UIN8 1 0 1431 UIN8 1 2
Generator Cooling Fan Operation in High Speed UIN8 1 0 1432 UIN8 1 2
Local Control Mode Activated UIN8 1 0 1433 UIN8 1 2
Central control platform reset command Reset Request by SCADA UIN8 1 0 1488 UIN8 1 2
Central control platform startup command Start Request by SCADA UIN8 1 0 1489 UIN8 1 2
Central control platform shutdown instruction Stop Request by SCADA UIN8 1 0 1490 UIN8 1 2
Data availability status: UINT8 0 1519 SINT8 1 2
Start the fan Start Wtb REAL32 No 0 0-2 UIN8 1 2
Stop the fan Stop Wtb REAL32 No 0 0-2 UIN8 1 2
Reset fan Reset Wtb REAL32 No 0 0-2 UIN8 1 2
Start the fan Start Wtb REAL32 No 0 0-2 UIN8 1 2
Stop the fan Stop Wtb REAL32 No 0 0-2 UIN8 1 2
Reset fan Reset Wtb REAL32 No 0 0-2 UIN8 1 2