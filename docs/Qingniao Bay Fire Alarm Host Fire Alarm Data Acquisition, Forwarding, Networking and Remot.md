<https://zhuanlan.zhihu.com/p/2040865410682204924>
As a professional provider of IoT Data Acquisition solution and an expert (professional account) in the industrial IoT Data Acquisition field, daq iot, the editor of Shanghai DAQ-IoT website, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas. Can handle the following common communication interfaces:
CAN/RS485/Bus/4~20mA/Profibus/CC Link/HART/IO switch quantity and other industrialProtocol:
modbus RTU TCP/[HJ212](https://zhida.zhihu.com/search?content_id=275315711&content_type=Article&match_order=1&q=HJ212&zhida_source=entity)/IEC104/DLT645/[DLMS](https://zhida.zhihu.com/search?content_id=275315711&content_type=Article&match_order=1&q=DLMS&zhida_source=entity) /IEC61850/MQTT and other SCADA monitoring software provided for upper computer development
As a professional provider of IoT data acquisition solutions and an expert in industrial IoT data [acquisition](https://zhida.zhihu.com/search?content_id=275315711&content_type=Article&match_order=2&q=acquisition&zhida_source=entity), the editor of Shanghai Data Acquisition IoT (daq-iot) hereby presents the following introduction, and sincerely welcomes discussions and exchanges.
Supported Communication Interfaces: CAN, RS485, Mbus, 4–20mA, Profibus, CC-Link, HART, digital I/O, etc.
Industrial Protocols: [Modbus RTU](https://zhida.zhihu.com/search?content_id=275315711&content_type=Article&match_order=1&q=Modbus+RTU&zhida_source=entity)/TCP, HJ212, IEC104, DLT645, DLMS, IEC61850, MQTT, etc.
![图片](https://picx.zhimg.com/v2-6784161d6f198807c34ff58a84d432c0_1440w.jpg)
---------------------------------------------------------------------------------------------------
Device number: 105
Alarm number: 0508001
Loop number: 05 (digits 1-2)
Zone number: 08 (digits 3-4)
Event type: 001 (digits 5-7); parse by digit positions like this
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/fb/fb09e13defa7bbc0.jpg)
{
device: "alarm",
data: [
{
"key": "DeviceId",
"value": "105"
},
{
"key": "AlarmCode",
"value": "0608168"
},
{
"key": "Time",
"value": "2026-05-21 10:49:24"
}
],
}
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/b7/b725502fdf7233e8.jpg)
————————————————————————————————————————
Office building code table summary
Controller No. | Loop No. | Zone No. | Chinese annotation
0 1 2 Building 1 Meeting Room
0 1 3 Building 1 Meeting Room
0 1 4 Building 1 Meeting Room
0 1 5 Meeting Room 1 Doorway
0 1 6 No. 1 Meal Preparation Room
0 1 7 No. 1 Air Conditioning Machine Room
0 1 8 No. 1 Air Conditioning Machine Room
0 1 9 No. 1 Air Conditioning Machine Room
0 1 10 Building 1 Meal Preparation Room
0 1 11 Meal Preparation Room Doorway
0 1 12 Meal Preparation Room Doorway
0 1 13 East Corridor Fire Hydrant
0 1 14 Building 1 East Corridor
0 1 15 Building 1 East Corridor
0 1 16 Building 1 East Corridor
0 1 17 Building 1 East Corridor
0 1 18 Building 1 East Corridor
0 1 19 Building 1 Operation Room
0 1 20 Building 1 Operation Room
0 1 21 Building 1 Operation Room
0 1 22 Building 1 Operation Room
0 1 23 Building 1 Operation Room
0 1 24 Building 1 Operation Room
0 1 25 Building 1 Operation Room
0 1 26 Restaurant East Doorway
0 1 27 Restaurant East Doorway
0 1 28 Building 1 Restaurant
0 1 29 Building 1 Restaurant
0 1 30 Building 1 Restaurant
0 1 31 Building 1 Restaurant
0 1 32 Building 1 Restaurant
0 1 33 Building 1 South Corridor
0 1 34 Room 103
0 1 35 Room 102
0 1 36 Bedroom 102
0 1 37 102 Dressing Room
0 1 38 South Corridor Fire Hydrant
0 1 39 Building 1 South Corridor
0 1 40 Restaurant Service Room
0 1 41 Restaurant Service Room
0 1 42 No. 1 Restaurant Front Hall
0 1 43 No. 1 Restaurant Machine Room
0 1 44 No. 1 Restaurant Machine Room
0 1 45 Reception Hall Outside Corridor
0 1 46 Reception Hall Outside Corridor
0 1 47 Reception Hall Doorway
0 1 48 Reception Hall Doorway
0 1 49 Reception Hall Outside Corridor
0 1 50 Room 101 Doorway
0 1 51 Room 102 Doorway
0 1 52 Bedroom 101
0 1 53 Study 101
0 1 54 Study 101
0 1 55 Bedroom 101
0 1 56 101 Reception Room
0 1 57 101 Reception Room
0 1 58 Building 1 Reception Hall
0 1 59 Building 1 Reception Hall
0 1 60 Building 1 Reception Hall
0 1 61 Building 1 Reception Hall
0 1 62 Building 1 Reception Hall
0 1 63 Building 1 Reception Hall
0 66 1 Building 1 Fire Pump
0 66 2 Building 1 Sprinkler Pump
0 66 3 Grand Auditorium Sprinkler Pump
0 66 4 Grand Auditorium Fire Pump
0 66 5 Building 10 Fire Pump
0 66 6 Building 10 Sprinkler Pump
0 66 7 West Garden Building Supply Fan
0 66 8 West Garden Building Exhaust Fan
0 67 1 Building 12 Fire Pump
0 67 2 Building 12 Sprinkler Pump
0 67 3 Area 12A North Positive Pressure
0 67 4 Area 12A South Smoke Exhaust
0 67 5 Area 12C Smoke Exhaust Fan
0 67 6 Area 12B North Positive Pressure
0 67 7 Area 12B Central Positive Pressure
0 67 8 Area 12B Central Smoke Exhaust
0 68 1 Area 12B South Smoke Exhaust
0 68 2 Area 12B South Positive Pressure 1
0 68 3 Area 12B South Positive Pressure 2
0 68 4 Area 12A2 2F East Exhaust
0 68 5 Area 12A2 2F West Exhaust
0 68 6 Area 12A2 1F Smoke Exhaust
0 68 7 Area 12A2 3F Positive Pressure
0 68 8 Area 12A2 3F Smoke Exhaust
0 69 1 Area 12A2 3F Smoke Exhaust
0 69 2 Area 12A2 3F Smoke Exhaust
0 69 3 Area 12A2 3F Smoke Exhaust
0 69 4 Area 12A2 Passage Smoke Exhaust
0 69 5 Area 12A2 Fire Smoke Exhaust 1
0 69 6 Area 12A2 Fire Smoke Exhaust 2
0 69 7 Area 12A2 Fire Smoke Exhaust 3
0 69 8 Area 12A2 Fire Smoke Exhaust 1
0 64 199 Shaanxi Hotel Office Building
0 64 200 18-02.XB.SX.0051104Z
0 1 64 Restroom Doorway
0 1 65 Building 1 Lobby
0 1 66 Building 1 Lobby
0 1 67 Building 1 Doorway
0 1 68 Building 1 Disinfection Room
0 1 69 Building 1 Doorway
0 1 70 Building 1 Service Room
0 1 71 Building 1 Restroom
0 1 72 Building 1 Machine Room
0 1 73 Building 1 Service Room
0 1 74 Building 1 Service Room
0 1 75 Building 1 Service Room
0 1 76 Building 1 Service Room
0 1 77 Bedroom 104
0 1 78 Outside Corridor 104
0 1 79 104 Reception Room
0 1 80 105 Reception Room
0 1 81 Study 105
0 1 82 Bedroom 105
0 1 83 Building 1 Power Distribution Room
0 1 84 Building 1 Power Distribution Room
0 1 85 Building 1 Main Machine Room
0 1 86 Outside Corridor 105
0 1 87 Outside Corridor 104
0 1 88 West Fire Hydrant Corridor
0 1 89 Outside Corridor 107
0 1 90 Outside Corridor 108
0 1 91 Room 106
0 1 92 Room 107
0 1 94 Room 108
0 1 95 Building 1 West Corridor
0 1 96 Building 1 West Corridor
0 1 97 Building 1 West Corridor
0 1 98 West Corridor Fire Hydrant
0 1 99 Room 112
0 1 100 Room 111
0 1 101 Room 110
0 1 102 Room 110
0 1 103 Room 109
0 1 104 Building 1 Power Distribution Room
0 1 105 Building 1 Power Distribution Room
0 1 106 Building 1 Refrigeration Room
0 1 107 Building 1 Refrigeration Room
0 1 108 Building 1 Refrigeration Room
0 1 109 Building 1 Refrigeration Room
0 1 110 Building 1 Operation Room
0 1 123 Pump Room Signal Valve
0 1 124 Pump Room Pressure Switch
0 1 125 Pump Room Signal Valve
0 1 126 Pump Room Fire Damper
0 1 127 Pump Room Signal Valve
0 1 129 Building 1 Broadcast
0 1 138 Fire Pump Start
0 1 200 Building 1 Broadcast
0 2 2 Building 1 Meeting Room
0 2 3 Building 1 Meal Preparation Room
0 2 4 Building 1 Air Conditioning Room
0 2 5 Building 1 Meal Preparation Room
0 2 6 Building 1 East Corridor
0 2 7 Building 1 East Corridor
0 2 8 Building 1 East Corridor
0 2 9 Building 1 East Corridor
0 2 10 Building 1 East Corridor
0 2 11 Building 1 East Restaurant
0 2 12 Building 1 East Restaurant
0 2 13 Building 1 East Corridor
0 2 14 Building 1 Service Room
0 2 15 Building 1 Front Hall
0 2 16 Building 1 Machine Room
0 2 17 Building 1 South Corridor
0 2 18 Building 1 South Corridor
0 2 19 Building 1 Reception Hall
0 2 20 Building 1 Reception Hall
0 2 21 Building 1 101
0 2 22 Building 1 101
0 2 23 Building 1 101
0 2 24 Study 101
0 2 25 Building 1 Service Room
0 2 26 Building 1 West Corridor
0 2 27 Building 1 West Corridor
0 2 28 Building 1 North Corridor
0 2 29 Building 1 West Corridor
0 2 30 Building 1 Service Room
0 2 31 Building 1 104
0 2 32 104 Reception Room
0 2 33 105 Reception Room
0 2 34 Study 105
0 2 35 Bedroom 106
0 2 36 Power Distribution Room
0 2 37 Building 1 Main Machine Room
0 5 1 Building 10 201
0 5 2 Building 10 202
0 5 3 Building 10 203
0 5 4 Building 10 204
0 5 5 Outside Corridor 203
0 5 6 2F East Staircase Entrance
0 5 7 2F Meeting Room
0 5 8 2F East Fan Room
0 5 9 Building 10 205
0 5 10 Building 10 207
0 5 11 Building 10 209
0 5 12 Building 10 211
0 5 13 Building 10 213
0 5 14 Building 10 215
0 5 15 Building 10 217
0 5 16 Outside Corridor 215
0 5 17 Outside Corridor 207
0 5 18 Building 10 206
0 5 19 Building 10 208
0 5 20 Building 10 210
0 5 21 Building 10 212
0 5 22 Building 10 214
0 5 23 Building 10 216
0 5 24 Building 10 218
0 5 25 Building 10 220
0 5 26 Building 10 219
0 5 27 Building 10 221
0 5 28 Building 10 223
0 5 29 Building 10 225
0 5 30 Outside Corridor 223
0 5 31 Building 10 222
0 5 32 Building 10 224
0 5 33 Building 10 226
0 5 34 Building 10 227
0 5 35 Building 10 228
0 5 36 2F West Fan Room
0 5 37 2F Service Room
0 5 38 2F Office
0 5 39 2F Meeting Room
0 5 40 Service Room Outside Corridor
0 5 41 2F Elevator Hall
0 5 42 2F Meeting Room
0 5 43 2F Meeting Room
0 5 44 2F Multi-function Hall
0 5 45 2F Meeting Room
0 5 46 2F Staircase Hall
0 5 47 2F Meeting Room
0 5 48 2F Meeting Room
0 5 49 2F Utility Room
0 5 50 2F Changing Room
0 5 51 2F Hot Water Room
0 5 52 2F West Corridor
0 5 53 Building 10 229
0 5 54 Building 10 231
0 5 55 Building 10 233
0 5 56 Building 10 235
0 5 57 Building 10 237
0 5 58 Building 10 239
0 5 59 Building 10 241
0 5 60 Outside Corridor 239
0 5 61 Building 10 230
0 5 62 Building 10 232
0 5 63 Building 10 234
0 5 64 Building 10 236
0 5 65 Building 10 238
0 5 66 Building 10 240
0 5 67 Building 10 242
0 5 68 Building 10 244
0 5 69 Building 10 246
0 5 70 Outside Corridor 247
0 5 71 Building 10 243
0 5 72 Building 10 245
0 5 73 Building 10 247
0 5 74 Building 10 249
0 5 75 Building 10 251
0 5 76 Building 10 253
0 5 77 Building 10 255
0 5 78 Outside Corridor 255
0 5 79 Building 10 248
0 5 80 Building 10 250
0 5 81 Building 10 252
0 5 82 Building 10 254
0 5 83 Building 10 256
0 5 84 2F West Fan Room
0 5 85 2F West Staircase Entrance
0 5 86 Building 10 257
0 5 87 Building 10 257
0 5 88 2F Multi-function Hall
0 5 89 2F Multi-function Hall
0 5 90 2F Multi-function Hall
0 5 91 2F Central Staircase Entrance
0 5 92 North Elevator Shaft Top
0 5 93 South Elevator Shaft Top
0 5 94 Elevator Machine Room
0 5 95 4F Meeting Room
0 5 96 4F Meeting Room
0 5 97 4F Meeting Room
0 5 98 4F Meeting Room
0 5 99 4F Elevator Hall
0 5 100 4F Elevator Hall
0 5 101 4F Central Staircase Entrance
0 5 102 Building 10 412
0 5 103 Building 10 413
0 5 104 Building 10 414
0 5 105 Building 10 415
0 5 106 Outside Corridor 413
0 5 107 4F Service Room
0 5 108 Building 10 416
0 5 109 Building 10 417
0 5 110 Building 10 418
0 5 111 Outside Corridor 417
0 5 112 Building 10 419
0 5 113 Building 10 420
0 5 114 Building 10 421
0 5 115 Outside Corridor 421
0 5 116 4F West Corridor
0 5 117 Building 10 422
0 5 118 Building 10 423
0 5 119 Building 10 424
0 5 120 4F West Corridor
0 5 121 2F Multi-function Hall
0 5 124 2F West Water Flow
0 5 125 2F Central Water Flow
0 5 127 2F East Water Flow
0 6 1 Building 10 301
0 6 2 Building 10 302
0 6 3 Building 10 303
0 6 4 Building 10 304
0 6 5 Outside Corridor 303
0 6 6 3F East Staircase
0 6 7 3F East Meeting Room
0 6 8 3F East Fan Room
0 6 9 Building 10 305
0 6 10 Building 10 307
0 6 11 Building 10 309
0 6 12 Outside Corridor 307
0 6 13 Building 10 306
0 6 14 Building 10 308
0 6 15 Building 10 310
0 6 16 Building 10 312
0 6 17 Building 10 314
0 6 18 Building 10 316
0 6 19 Building 10 318
0 6 20 Building 10 320
0 6 21 Outside Corridor 315
0 6 22 Building 10 317
0 6 23 Building 10 315
0 6 24 Building 10 313
0 6 25 Building 10 311
0 6 26 Building 10 319
0 6 27 Building 10 321
0 6 28 Building 10 323
0 6 29 Building 10 325
0 6 30 Outside Corridor 323
0 6 31 Building 10 322
0 6 32 Building 10 324
0 6 33 Building 10 326
0 6 34 Building 10 327
0 6 35 Building 10 328
0 6 36 3F Service Room
0 6 37 3F Service Room Outside
0 6 39 3F West Corridor
0 6 40 3F Elevator Hall
0 6 41 3F Office
0 6 42 3F Meeting Room
0 6 43 3F Meeting Room
0 6 44 3F Meeting Room
0 6 45 Building 10 329
0 6 46 Building 10 331
0 6 47 Building 10 333
0 6 48 Building 10 335
0 6 49 Outside Corridor 331
0 6 50 3F Central Staircase
0 6 51 3F Utility Room
0 6 52 3F Changing Room
0 6 53 3F Hot Water Room
0 6 54 Building 10 330
0 6 55 Building 10 332
0 6 56 Building 10 334
0 6 57 Outside Corridor 332
0 6 58 Building 10 337
0 6 59 Building 10 339
0 6 60 Building 10 341
0 6 61 Building 10 343
0 6 62 Building 10 345
0 6 63 Building 10 347
0 6 64 Building 10 349
0 6 65 Building 10 351
0 6 66 Building 10 353
0 6 67 Outside Corridor 347
0 6 68 Outside Corridor 350
0 6 69 Building 10 356
0 6 70 Building 10 356
0 6 71 3F West Corridor
0 6 72 3F West Fan Room
0 6 73 Building 10 355
0 6 74 Building 10 354
0 6 75 Building 10 352
0 6 76 Building 10 350
0 6 77 Building 10 348
0 6 78 Building 10 346
0 6 79 Building 10 344
0 6 80 Building 10 342
0 6 81 Building 10 340
0 6 82 Building 10 338
0 6 83 Building 10 336
0 6 90 Outside Corridor 402
0 6 91 4F Meeting Room
0 6 92 4F East Staircase
0 6 93 4F East Fan Room
0 6 94 Building 10 401
0 6 95 Building 10 402
0 6 96 Building 10 403
0 6 97 Building 10 404
0 6 98 Building 10 405
0 6 99 Building 10 406
0 6 100 Building 10 407
0 6 101 Outside Corridor 406
0 6 104 Building 10 408
0 6 105 Building 10 409
0 6 106 Building 10 410
0 6 107 Building 10 411
0 6 108 Outside Corridor 410
0 6 110 3F West Water Flow
0 6 111 3F Central Water Flow
0 6 112 3F East Water Flow
0 6 113 4F East Water Flow
0 6 114 4F West Water Flow
0 6 115 4F Central Water Flow
0 6 129 Elevator Emergency Landing
0 9 1 Building 9 Front Hall
0 9 2 Building 9 Front Hall
0 9 3 1F South Corridor
0 9 4 1F East Corridor
0 9 5 1F Meeting Room
0 9 6 1F Meeting Room
0 9 7 Building 9 107
0 9 8 Building 9 106
0 9 9 Building 9 103
0 9 10 Building 9 103
0 9 11 Building 9 105
0 9 12 Building 9 104
0 9 13 Building 9 102
0 9 14 Building 9 102
0 9 15 Building 9 101
0 9 16 Building 9 101
0 9 17 Building 9 101
0 9 18 1F North Corridor
0 9 19 1F North Corridor
0 9 20 1F North Corridor
0 9 21 1F North Staircase
0 9 22 1F North Corridor
0 9 23 1F North Corridor
0 9 24 Building 9 110
0 9 25 Building 9 109
0 9 26 Building 9 108
0 9 27 Building 9 111
0 9 28 Building 9 108
0 9 29 Building 9 112
0 9 30 Building 9 113
0 9 31 1F Restaurant Private Room
0 9 32 1F Restaurant Private Room
0 9 33 1F Restaurant
0 9 34 1F Restaurant
0 9 35 1F Restaurant
0 9 36 1F Restaurant
0 9 37 1F Restaurant Corridor
0 9 38 1F Operation Room
0 9 39 1F Operation Room
0 9 40 1F Operation Room
0 9 41 1F Operation Room
0 9 42 1F Operation Room
0 9 43 1F Service Room
0 9 44 1F North Corridor
0 9 45 2F Lobby
0 9 46 2F Lobby
0 9 47 Outside Corridor 205
0 9 48 Outside Corridor 204
0 9 49 2F Meeting Room
0 9 50 2F Meeting Room
0 9 51 Building 9 207
0 9 52 Building 9 206
0 9 53 Building 9 203
0 9 54 Building 9 203
0 9 55 Building 9 201
0 9 56 Building 9 201
0 9 57 Building 9 201
0 9 58 Building 9 202
0 9 59 Building 9 202
0 9 60 Building 9 204
0 9 61 Building 9 205
0 9 62 2F West Corridor
0 9 63 2F West Corridor
0 9 64 Building 9 215
0 9 65 Building 9 214
0 9 66 2F East Corridor
0 9 67 2F Rear Corridor
0 9 68 2F Rear Corridor
0 9 69 Building 9 210
0 9 70 Building 9 209
0 9 71 Building 9 208
0 9 72 Building 9 211
0 9 73 Building 9 212
0 9 74 Building 9 208
0 9 75 Building 9 213
0 9 76 2F Rear Corridor
0 9 77 2F Staircase Entrance
0 9 129 Building 9 Fire Broadcast
0 10 1 West Garden Building Screening Hall
0 10 2 West Garden 2F Stage
0 10 3 West Garden 2F Stage
0 10 4 2F Meeting Room
0 10 6 2F Meeting Room
0 10 7 2F Meeting Room
0 10 8 2F Small Meeting Room
0 10 9 2F Small Meeting Room
0 10 10 2F South Corridor
0 10 11 2F South Corridor
0 10 12 VIP Room Doorway
0 10 13 2F Corridor Central
0 10 14 2F North Corridor
0 10 15 2F North Corridor
0 10 16 2F Service Room
0 10 17 2F Service Room
0 10 18 2F Equipment Room
0 10 19 2F VIP Room
0 10 20 2F VIP Room
0 10 21 Basement Meeting Room
0 10 22 Basement Meeting Room
0 10 23 Basement Meeting Room
0 10 24 Basement Meeting Room
0 10 25 Basement Power Distribution Room
0 10 26 Basement Power Distribution Room
0 10 27 Basement Equipment Room
0 10 28 Basement Equipment Room
0 10 29 Basement Equipment Room
0 10 30 Basement Equipment Room
0 10 31 Basement Equipment Room
0 10 32 Basement Equipment Room
0 10 33 Basement Equipment Room
0 10 34 Basement Duty Room
0 10 35 Basement Domestic Water Pump Room
0 10 36 Basement Pump Room
0 10 37 Basement Pump Room
0 10 38 Basement Pump Room
0 10 39 Basement Equipment Room
0 10 40 Basement North Corridor
0 10 41 Basement North Corridor
0 10 42 Basement South Corridor
0 10 43 Basement South Corridor
0 10 44 Basement South Corridor
0 10 45 Basement South Corridor
0 10 46 Basement North Corridor
0 10 47 Basement North Corridor
0 10 51 West Garden Building Restaurant North
0 10 52 West Garden Building Restaurant North
0 10 53 West Garden Building Restaurant Central
0 10 54 West Garden Building Restaurant Central
0 10 55 West Garden Building Restaurant South
0 10 56 West Garden Building Restaurant South
0 10 57 West Garden Building Restaurant South
0 10 58 West Garden Building Restaurant Central
0 10 59 West Garden Building Restaurant Central
0 10 60 West Garden Building Restaurant North
0 10 61 Restaurant Office
0 10 62 Restaurant Private Room
0 10 63 Restaurant South Doorway
0 10 64 Restaurant Private Room Doorway
0 10 65 Restaurant North Doorway
0 10 66 West Garden Building Detector
0 10 67 West Garden Building Detector
0 10 68 Restaurant Outside Long Corridor East
0 10 69 Restaurant Outside Long Corridor East
0 10 70 Restaurant South Doorway
0 10 71 Restaurant Outside Long Corridor East
0 10 72 Restaurant Outside Long Corridor East
0 10 73 Restaurant Air Conditioning Machine Room
0 10 74 Operation Room Corridor
0 10 129 West Garden Building Broadcast
0 10 130 Basement Fire Damper
0 12 200 Building 12 Emergency Broadcast
3 17 1 1F Changing Room
3 17 2 Room 136
3 17 3 Room 134
3 17 4 Room 132
3 17 5 Room 130
3 17 6 Room 128
3 17 7 Room 126
3 17 8 Room 124
3 17 9 Room 122
3 17 10 Room 120
3 17 11 1F Power Distribution Room
3 17 12 1F Outside Duty Room
3 17 13 1F West Duty Room
3 17 14 1F Central Power Distribution Room
3 17 15 1F Elevator Lobby
3 17 16 1F Elevator Lobby
3 17 17 1F Elevator Lobby
3 17 18 1F Low-Voltage Room
3 17 19 Room 119
3 17 20 Room 118
3 17 21 Room 117
3 17 22 Room 116
3 17 23 Room 114
3 17 25 Room 110
3 17 26 Room 108
3 17 27 Room 106
3 17 28 Room 104
3 17 29 Room 102
3 17 30 Doorway 104
3 17 31 1F West Power Distribution Room
3 17 32 Doorway 108
3 17 33 Doorway 114
3 17 34 Doorway 118
3 17 35 Restroom Doorway
3 17 36 1F Lobby
3 17 37 1F Lobby
3 17 38 1F Lobby
3 17 40 Doorway 120
3 17 41 Doorway 126
3 17 42 Doorway 132
3 17 43 1F West Power Distribution Room
3 17 44 Doorway 136
3 17 45 Fire Control Room
3 17 46 Fire Control Room
3 17 48 1F West Linen Room
3 17 49 1F Air Conditioning Machine Room
3 17 50 Room 135
3 17 51 Room 133
3 17 52 Living Room 131
3 17 54 Room 129
3 17 55 Room 127
3 17 56 Room 125
3 17 57 Room 123
3 17 58 Living Room 121
3 17 60 1F Customer Service Center
3 17 61 1F Cashier
3 17 63 1F General Service Desk
3 18 1 Room 240
3 18 2 Room 239
3 18 3 Room 238
3 18 4 Room 236
3 18 5 Room 234
3 18 6 Room 232
3 18 7 Room 230
3 18 8 Room 228
3 18 9 Room 226
3 18 10 Room 224
3 18 11 Room 222
3 18 12 2F Outside Duty Room
3 18 13 2F West Duty Room
3 18 14 2F West Power Distribution Room
3 18 15 2F Elevator Lobby
3 18 16 2F Elevator Lobby
3 18 17 2F Elevator Lobby
3 18 18 2F Elevator Lobby
3 18 19 2F East Duty Room
3 18 20 2F East Duty Room
3 18 21 Room 220
3 18 22 Room 219
3 18 23 Room 218
3 18 24 Room 216
3 18 26 Room 212
3 18 27 Room 210
3 18 28 Room 208
3 18 29 2F East Power Distribution Room
3 18 30 Room 206
3 18 31 Room 204
3 18 32 Room 202
3 18 33 Doorway 204
3 18 34 Doorway 208
3 18 35 Doorway 214
3 18 36 Doorway 219
3 18 38 2F Lobby
3 18 39 2F Lobby
3 18 40 2F Lobby
3 18 41 2F Central Staircase Entrance
3 18 42 Doorway 224
3 18 43 Doorway 230
3 18 45 2F West Power Distribution Room
3 18 46 Doorway 239
3 18 47 2F Outside Linen Room
3 18 48 Room 237
3 18 49 2F Air Conditioning Machine Room
3 18 50 2F West Linen Room
3 18 51 Room 235
3 18 52 Room 233
3 18 53 Living Room 231
3 18 54 Bedroom 231
3 18 55 Room 229
3 18 56 Room 227
3 18 58 Room 223
3 18 59 Living Room 221
3 18 60 Bedroom 221
3 18 62 2F Meeting Room 1#
3 18 63 Atrium Lobby
3 18 64 Atrium Lobby
3 18 65 2F Meeting Room 2#
3 18 66 2F Meeting Room 2#
3 18 67 Bedroom 217
3 18 68 Living Room 217
3 18 69 Room 215
3 18 70 Room 213
3 18 71 Room 211
3 18 72 Room 209
3 18 73 Room 207
3 18 74 Living Room 205
3 18 75 Bedroom 205
3 18 76 Room 203
3 18 77 2F East Linen Room
3 18 78 2F Air Conditioning Machine Room
3 18 79 Room 201
3 18 80 2F Disinfection Room
3 18 81 Doorway 233
3 18 82 Doorway 224
3 18 83 2F Central Staircase
3 18 84 2F Outside Restroom
3 18 85 Doorway 218
3 18 86 Doorway 205
3 18 87 Doorway 201
3 18 88 Doorway 207
3 18 89 Doorway 217
3 18 90 2F Restroom Entrance
3 18 91 2F Central Staircase Entrance
3 18 92 Doorway 223
3 18 93 Doorway 231
3 18 94 Doorway 237
3 18 95 2F Signal Valve
3 18 96 2F Water Flow
3 17 64 1F Office
3 17 65 1F Business Center
3 17 66 Room 115
3 17 67 Living Room 113
3 17 68 Bedroom 113
3 17 69 Room 111
3 17 70 Room 109
3 17 71 Room 107
3 17 72 Living Room 105
3 17 73 Bedroom 105
3 17 74 Room 103
3 17 75 1F East Linen Room
3 17 76 1F Air Conditioning Machine Room
3 17 77 Room 101
3 17 78 1F Disinfection Room
3 17 79 1F Changing Room
3 17 80 Outside Door 133
3 17 81 Outside Door 122
3 17 82 1F Lobby West
3 17 84 1F Lobby East
3 17 85 Outside Door 117
3 17 86 Outside Door 105
3 17 87 Outside Door 101
3 17 88 Outside Door 101
3 17 89 Outside Door 107
3 17 91 1F Outside Restroom
3 17 92 1F Central Staircase Entrance
3 17 93 Outside Door 125
3 17 94 Doorway 131
3 17 95 1F West Beside Elevator
3 17 96 1F West Signal Valve
3 17 97 1F West Signal Valve
3 17 98 1F Central Signal Valve
3 17 99 1F Water Flow
3 17 100 1F West Pressure
3 17 129 1F West Forced Cutoff
3 17 130 1F East Forced Cutoff
3 17 131 1F Broadcast
3 17 163 Baobao Chentun?
3 20 1 Room 442
3 20 2 Room 441
3 20 3 Room 440
3 20 4 Room 438
3 20 5 Room 436
3 20 6 Room 434
3 20 7 Room 432
3 20 8 Room 430
3 20 9 Room 428
3 20 10 Room 426
3 20 11 Room 424
3 20 12 4F Outside Duty Room
3 20 13 4F Central Duty Room
3 20 14 4F Central Power Distribution Room
3 20 15 4F Central Elevator Front
3 20 16 4F Meeting Room 1#
3 20 17 4F Meeting Room 1#
3 20 18 4F Meeting Room 1#
3 20 19 4F Meeting Room 1#
3 20 20 4F East Duty Room
3 20 21 4F East Duty Room
3 20 22 Room 419
3 20 23 Room 418
3 20 24 Room 417
3 20 25 Room 416
3 20 26 Room 414
3 20 27 Room 412
3 20 28 Room 410
3 20 29 Room 408
3 20 30 Room 406
3 20 31 Room 404
3 20 32 Room 402
3 20 33 Doorway 404
3 20 34 4F East Power Distribution Room
3 20 35 Doorway 408
3 20 36 Doorway 414
3 20 37 Doorway 418
3 20 38 Restroom Doorway
3 20 39 4F Middle Section Corridor
3 20 40 4F Middle Section Corridor
3 20 41 4F Middle Section Corridor
3 20 42 4F Central Staircase Front
3 20 43 Doorway 426
3 20 44 Doorway 432
3 20 45 Doorway 438
3 20 46 4F West Power Distribution Room
3 20 47 Doorway 441
3 20 48 4F Outside Linen Room
3 20 49 Room 439
3 20 50 4F Air Conditioning Machine Room
3 20 51 4F West Linen Room
3 20 52 Room 437
3 20 53 Room 435
3 20 54 Living Room 433
3 20 55 Bedroom 433
3 20 56 Room 431
3 20 57 Room 429
3 20 58 Room 427
3 20 59 Bedroom 425
3 20 60 Living Room 425 West
3 20 61 Living Room 425 East
3 20 62 Room 423
3 20 63 Room 422
3 20 64 Room 422 East Side
3 20 65 4F Meeting Room 4#
3 20 66 Outside Meeting Room 4
3 20 67 4F Meeting Room 3#
3 20 68 Outside Meeting Room 2
3 20 69 4F Meeting Room 2#
3 20 70 Room 421 West Side
3 20 71 Room 421
3 20 72 Room 420
3 20 73 Living Room 415 West
3 20 74 Living Room 415 East
3 20 75 Bedroom 415
3 20 76 Room 413
3 20 77 Room 411
3 20 78 Room 409
3 20 79 Bedroom 407
3 20 80 Living Room 407
3 20 81 Room 405
3 20 82 Room 403
3 20 83 4F East Linen Room
3 20 84 4F Air Conditioning Machine Room
3 20 85 Room 401
3 20 86 Room 405 Doorway
3 20 87 Doorway 417
3 20 88 Doorway 421
3 20 89 Doorway 422
3 20 90 Doorway 428
3 20 91 Doorway 435
3 20 92 4F West Elevator Front
3 20 93 Doorway 433
3 20 94 Doorway 425
3 20 95 4F Central Staircase Entrance
3 20 96 4F Restroom Entrance
3 20 97 Doorway 415
3 20 98 Doorway 407
3 20 99 Doorway 401
3 20 100 4F Signal Valve
3 20 101 4F Water Flow
3 20 102 4F Disinfection Room
3 21 1 Room 544
3 21 2 Room 543
3 21 3 Room 542
3 21 4 Room 540
3 21 5 Room 538
3 21 6 Room 536
3 21 7 Room 534
3 21 8 Room 532
3 21 9 Room 530
3 21 10 Room 528
3 21 11 Room 526
3 21 12 5F Outside Duty Room
3 21 13 5F West Duty Room
3 21 14 5F West Power Distribution Room
3 21 15 5F Elevator Lobby
3 21 16 5F Meeting Room 1#
3 21 17 5F Meeting Room 1#
3 21 18 5F Meeting Room 2#
3 21 19 5F Meeting Room 2#
3 21 20 5F East Duty Room
3 21 21 5F East Duty Room
3 21 22 Room 520
3 21 23 Room 519
3 21 24 Room 518
3 21 25 Room 516
3 21 26 Room 514
3 21 27 Room 512
3 21 28 Room 510
3 21 29 Room 508
3 21 30 5F East Power Distribution Room
3 21 31 Room 506
3 21 32 Room 504
3 21 33 Room 502
3 21 34 Doorway 504
3 21 35 Doorway 508
3 21 36 Doorway 514
3 21 37 Doorway 519
3 21 38 5F Outside Restroom
3 21 39 5F Central Corridor
3 21 40 5F Central Corridor
3 21 41 5F Central Corridor
3 21 42 5F Central Staircase Entrance
3 21 43 Doorway 528
3 21 44 Doorway 534
3 21 45 Doorway 540
3 21 46 5F West Power Distribution Room
3 21 47 Doorway 543
3 21 48 5F Outside Linen Room
3 21 49 Room 541
3 21 50 5F Air Conditioning Machine Room
3 21 51 5F West Linen Room
3 21 52 Room 539
3 21 53 Room 537
3 21 54 Living Room 535
3 21 55 Bedroom 535
3 21 56 Room 533
3 21 57 Room 531
3 21 58 Room 529
3 21 59 Room 527
3 21 60 Living Room 525
3 21 61 Bedroom 525
3 21 62 Room 524
3 21 63 Room 523
3 18 129 2F West Forced Cutoff
3 18 131 2F Broadcast
3 21 64 Room 523 East Side
3 21 65 5F Meeting Room 5#
3 21 66 Outside Meeting Room 5
3 21 67 5F Meeting Room 4#
3 21 68 Outside Meeting Room 4
3 21 69 5F Meeting Room 3#
3 21 70 Room 522 West Side
3 21 71 Room 522
3 21 72 Room 521
3 21 73 Bedroom 517
3 21 74 Living Room 517
3 21 75 Room 515
3 21 76 Room 513
3 21 77 Room 511
3 21 78 Room 509
3 21 79 Room 507
3 21 80 Living Room 505
3 21 81 Bedroom 505
3 21 82 Room 503
3 21 83 5F East Linen Room
3 21 84 5F Air Conditioning Machine Room
3 21 85 Room 501
3 21 86 5F Disinfection Room
3 21 87 Doorway 505
3 21 88 Doorway 518
3 21 89 Doorway 522
3 21 90 Doorway 523
3 21 91 Doorway 530
3 21 92 Doorway 537
3 21 93 Doorway 541
3 21 94 Doorway 535
3 21 95 Doorway 529
3 21 96 5F Central Staircase Entrance
3 21 97 5F Outside Restroom
3 21 98 Doorway 517
3 21 99 Doorway 507
3 21 100 Doorway 501
3 21 101 5F Signal Valve
3 21 102 5F Water Flow
3 22 1 Room 638
3 22 2 Room 637
3 22 3 Room 636
3 22 4 Room 634
3 22 5 Room 632
3 22 6 Room 630
3 22 7 Room 628
3 22 8 Room 626
3 22 9 Room 624
3 22 10 Room 622
3 22 11 Room 620
3 22 12 6F Duty Room Entrance
3 22 13 6F West Duty Room
3 22 14 6F Power Distribution Room
3 22 15 6F Central Elevator Front
3 22 16 6F Meeting Room 1#
3 22 17 6F Meeting Room 1#
3 22 18 6F Meeting Room 1#
3 22 19 6F Meeting Room 1#
3 22 20 6F East Duty Room
3 22 21 6F East Duty Room
3 22 22 Room 619
3 22 23 Room 618
3 22 24 Room 617
3 22 25 Room 616
3 22 26 Room 614
3 22 27 Room 612
3 22 28 Room 610
3 22 29 Room 608
3 22 30 6F East Power Distribution Room
3 22 31 Room 606
3 22 32 Room 604
3 22 33 Room 602
3 22 34 Doorway 604
3 22 35 Doorway 608
3 22 36 Doorway 614
3 22 37 Doorway 618
3 22 38 6F Outside Restroom
3 22 39 6F Central Corridor
3 22 40 6F Central Corridor
3 22 41 6F Central Corridor
3 22 42 6F Central Staircase Entrance
3 22 43 Doorway 622
3 22 44 Doorway 628
3 22 45 Doorway 634
3 22 46 6F West Power Distribution Room
3 22 47 Doorway 637
3 22 48 6F Outside Linen Room
3 22 49 Room 635
3 22 50 6F Air Conditioning Machine Room
3 22 51 6F West Linen Room
3 22 52 Room 633
3 22 53 Room 631
3 22 54 Living Room 629
3 22 55 Bedroom 629
3 22 56 Room 627
3 22 57 Room 625
3 22 58 Room 623
3 22 59 Room 621
3 22 60 Living Room 621
3 22 61 Living Room 621
3 22 62 6F Meeting Room 2#
3 22 63 6F Meeting Room 2#
3 19 1 Room 344
3 19 2 Room 343
3 19 4 Room 340
3 19 5 Room 338
3 19 6 Room 336
3 19 7 Room 334
3 19 8 Room 332
3 19 9 Room 330
3 19 10 Room 328
3 19 12 3F Outside Duty Room
3 19 13 3F West Duty Room
3 19 14 3F West Power Distribution Room
3 19 15 3F Elevator Lobby
3 19 16 3F Meeting Room 1#
3 19 18 3F Meeting Room 2#
3 19 19 3F Meeting Room 2#
3 19 20 3F East Duty Room
3 19 21 3F East Duty Room
3 19 23 Room 319
3 19 24 Room 318
3 19 25 Room 316
3 19 26 Room 314
3 19 27 Room 312
3 19 28 Room 310
3 19 29 Room 308
3 19 30 3F East Power Distribution Room
3 19 31 Room 306
3 19 32 Room 304
3 19 33 Room 302
3 19 34 Doorway 304
3 19 36 Doorway 314
3 19 37 Doorway 319
3 19 38 3F Outside Restroom
3 19 39 3F Middle Section Corridor
3 19 41 3F Middle Section Corridor
3 19 42 3F Central Staircase Entrance
3 19 43 Doorway 328
3 19 44 Doorway 334
3 19 45 Doorway 340
3 19 46 3F West Power Distribution Room
3 19 47 Doorway 343
3 19 48 3F Outside Linen Room
3 19 49 Room 341
3 19 50 3F Air Conditioning Machine Room
3 19 51 3F West Linen Room
3 19 52 Room 339
3 19 53 Room 337
3 19 54 Living Room 335
3 19 55 Bedroom 335
3 19 56 Room 333
3 19 57 Room 331
3 19 58 Room 329
3 19 59 Room 327
3 19 60 Living Room 325
3 19 61 Bedroom 325
3 19 62 Room 324
3 19 63 Room 323
3 22 64 6F Meeting Room 2#
3 22 65 6F Meeting Room 2#
3 22 66 6F Meeting Room 2#
3 22 67 6F Meeting Room 2#
3 22 68 6F Meeting Room 2#
3 22 69 6F Meeting Room 2#
3 22 70 6F Meeting Room 2#
3 22 71 6F Meeting Room 2#
3 22 72 6F Meeting Room 2#
3 22 73 6F Meeting Room 2#
3 22 74 6F Meeting Room 2#
3 22 75 6F VIP Room
3 22 76 6F Air Conditioning Machine Room
3 22 77 Bedroom 615
3 22 78 Living Room 615
3 22 79 Living Room 615
3 22 80 Room 613
3 22 81 Room 611
3 22 82 Room 609
3 22 83 Room 607
3 22 84 Living Room 607
3 22 85 Room 605
3 22 86 Room 603
3 22 87 6F East Linen Room
3 22 88 6F Air Conditioning Machine Room
3 22 89 Room 601
3 22 90 6F Disinfection Room
3 22 91 Doorway 631
3 22 92 Doorway 624
3 22 93 6F Central Staircase
3 22 94 6F Outside VIP Room
3 22 95 Doorway 617
3 22 96 Doorway 605
3 22 97 Doorway 601
3 22 98 Doorway 607
3 22 99 Doorway 615
3 22 100 6F Outside Restroom
3 22 101 6F Central Staircase Entrance
3 22 102 Doorway 621
3 22 103 Doorway 629
3 22 104 Doorway 635
3 22 105 6F Signal Valve
3 22 106 6F Water Flow
3 22 107 East Elevator Machine Room
3 22 108 East Fresh Air Machine Room
3 22 109 Central Elevator Machine Room
3 22 110 Central Elevator Machine Room
3 22 111 Middle Section Roof
3 22 112 West Fresh Air Machine Room
3 22 113 West Elevator Machine Room
3 22 114 Roof Pressure Stabilizing Pump
3 19 64 3F Meeting Room 5#
3 19 65 3F Meeting Room 5#
3 19 66 3F Meeting Room 5#
3 19 67 3F Meeting Room 4#
3 19 68 3F Meeting Room 4#
3 19 69 3F Meeting Room 4#
3 19 70 3F Meeting Room 3#
3 19 71 3F Meeting Room 3#
3 19 72 3F Meeting Room 3#
3 19 73 Room 322
3 19 74 Room 321
3 19 75 Bedroom 317
3 19 76 Living Room 317
3 19 77 Room 315
3 19 78 Room 313
3 19 79 Room 311
3 19 80 Room 309
3 19 81 Bedroom 307
3 19 82 Living Room 307
3 19 83 Room 305
3 19 84 Room 303
3 19 85 3F East Linen Room
3 19 86 3F Air Conditioning Machine Room
3 19 87 Room 301
3 19 88 3F Disinfection Room
3 19 89 Doorway 337
3 19 90 Doorway 330
3 19 91 Doorway 323
3 19 92 Doorway 322
3 19 93 Doorway 318
3 19 94 Doorway 305
3 19 95 Doorway 301
3 19 96 Doorway 307
3 19 97 Doorway 317
3 19 98 3F Restroom Doorway
3 19 99 3F Central Staircase Entrance
3 19 100 Doorway 327
3 19 101 Doorway 335
3 19 102 Doorway 341
3 19 103 3F Signal Valve
3 19 104 3F Water Flow
3 19 129 3F Broadcast
3 19 130 3F East Forced Cutoff
3 19 131 3F West Forced Cutoff
3 23 1 Dining 1F Low-Voltage Room
3 23 2 Dining 1F Escalator West
3 23 3 Dining 1F Escalator East
3 23 4 Dining 1F Escalator East
3 23 5 Dining 1F Escalator East
3 23 6 Dining 1F Air Conditioning Room
3 23 7 Restaurant Private Room 1
3 23 8 Restaurant Private Room 2
3 23 9 Restaurant Private Room 2
3 23 10 Restaurant Central Secondary Lobby
3 23 11 Restaurant Private Room 3
3 23 12 Restaurant West Service Room
3 23 13 Restaurant Private Room 4
3 23 14 Restaurant Private Room 5
3 23 15 Restaurant East Service Room
3 23 16 Restaurant Private Room 6
3 23 17 Restaurant East Secondary Lobby
3 23 18 Dining 1F Office
3 23 19 Private Room 5 Doorway
3 23 20 Private Room 3 Doorway
3 23 21 Private Room 1 Doorway
3 23 22 Restaurant Escalator North
3 23 23 Restaurant Escalator North
3 23 24 Restaurant Escalator North
3 23 25 Restaurant Main Lobby South
3 23 26 Restaurant Main Lobby South
3 23 27 Restaurant Main Lobby North
3 23 28 Restaurant Main Lobby North
3 23 29 Buffet Restaurant Southwest
3 23 30 Buffet Restaurant Southwest
3 23 31 Buffet Restaurant Central South
3 23 32 Buffet Restaurant Central South
3 23 33 Buffet Restaurant Central South
3 23 34 Buffet Restaurant Southeast
3 23 35 Buffet Restaurant Southeast
3 23 36 Private Room 7
3 23 37 1F Outside Office
3 23 38 1F Power Distribution Room
3 23 39 Buffet Restaurant Northeast
3 23 40 Buffet Restaurant Northeast
3 23 41 Buffet Restaurant Northeast
3 23 42 Buffet Restaurant Central North
3 23 43 Buffet Restaurant Central North
3 23 44 Buffet Restaurant Central North
3 23 45 Buffet Restaurant Northwest
3 23 46 Buffet Restaurant Northwest
3 23 47 1F Kitchen Staircase Entrance
3 23 48 1F Kitchen Staircase Entrance
3 23 49 1F Elevator Front
3 23 50 1F Elevator Hall
3 23 51 1F Elevator Hall
3 23 52 1F Elevator East
3 23 53 1F Operation Room
3 23 54 1F Operation Room
3 23 55 1F Operation Room
3 23 56 1F Operation Room
3 23 57 1F Operation Room
3 23 58 1F Operation Room
3 23 59 1F East Outside Restroom
3 23 60 1F Escalator East
3 23 61 1F Restaurant Northwest
3 23 62 1F Restaurant Central North
3 23 63 1F Outside Private Room 5
3 23 64 1F East Doorway
3 23 65 1F Cup Washing Area
3 23 66 1F Meal Preparation Room
3 23 67 1F Kitchen
3 23 68 1F Elevator West
3 23 69 1F Elevator Hall
3 23 70 1F West Outside Restroom
3 23 71 1F Escalator East
3 23 72 1F Central Secondary Lobby
3 23 73 1F Restaurant North
3 23 74 1F East Secondary Lobby
3 20 129 4F West Forced Cutoff
3 20 130 4F East Forced Cutoff
3 20 131 4F Broadcast
3 21 129 5F West Forced Cutoff
3 21 130 5F East Forced Cutoff
3 21 131 5F Broadcast
3 22 129 6F West Forced Cutoff
3 22 130 6F East Forced Cutoff
3 22 131 6F Broadcast
3 22 132 West Elevator
3 22 133 Central A Elevator
3 22 134 Central B Elevator
3 22 135 Central C Elevator
3 22 136 Central D Elevator
3 22 137 East Elevator
3 23 129 Dining 1F West Rolling Shutter
3 23 130 Dining 1F Central Rolling Shutter
3 23 131 Dining 1F East Rolling Shutter
3 23 132 Dining 1F East Rolling Shutter
3 23 133 Restaurant Forced Cutoff
3 23 134 Restaurant Forced Cutoff
3 23 135 Restaurant Forced Cutoff
3 23 136 Restaurant Forced Cutoff
3 23 137 Restaurant Forced Cutoff
3 23 138 Restaurant Broadcast
3 24 1 Dining 2F Low-Voltage Room
3 24 2 Dining 2F Escalator Up
3 24 3 Dining 2F Escalator West
3 24 4 Thousand-Person Banquet Hall
3 24 5 Thousand-Person Banquet Hall
3 24 6 Thousand-Person Banquet Hall
3 24 7 Thousand-Person Banquet Hall
3 24 8 Thousand-Person Banquet Hall
3 24 9 Thousand-Person Banquet Hall
3 24 10 Thousand-Person Banquet Hall
3 24 11 Audio Control Room
3 24 12 Dining 2F West Staircase Entrance
3 24 13 Dining 2F Air Conditioning Room
3 24 14 Dining 2F Air Conditioning Room
3 24 15 Thousand-Person Banquet Hall
3 24 16 Thousand-Person Banquet Hall
3 24 17 Thousand-Person Banquet Hall
3 24 18 Thousand-Person Banquet Hall
3 24 19 Thousand-Person Banquet Hall
3 24 20 Thousand-Person Banquet Hall
3 24 21 Thousand-Person Banquet Hall
3 24 22 Thousand-Person Banquet Hall
3 24 23 Restaurant 2F Front Hall
3 24 24 Restaurant 2F Front Hall
3 24 25 Restaurant 2F Front Hall
3 24 26 Restaurant 2F Front Hall
3 24 27 Thousand-Person Banquet Hall
3 24 28 Thousand-Person Banquet Hall
3 24 29 Thousand-Person Banquet Hall
3 24 30 Thousand-Person Banquet Hall
3 24 31 Thousand-Person Banquet Hall
3 24 32 Thousand-Person Banquet Hall
3 24 33 Thousand-Person Banquet Hall
3 24 34 VIP Seating
3 24 35 2F East Outside Restroom
3 24 36 Thousand-Person Banquet Hall
3 24 37 Power Distribution Room
3 24 38 Thousand-Person Banquet Hall
3 24 39 Thousand-Person Banquet Hall
3 24 40 Thousand-Person Banquet Hall
3 24 41 Thousand-Person Banquet Hall
3 24 42 Thousand-Person Banquet Hall
3 24 43 Thousand-Person Banquet Hall
3 24 44 Thousand-Person Banquet Hall
3 24 45 2F Kitchen Staircase Entrance
3 24 46 2F Kitchen Staircase Entrance
3 24 47 2F Elevator Hall
3 24 48 2F Elevator Hall
3 24 49 2F Elevator Hall
3 24 50 2F Elevator East
3 24 51 2F Elevator East
3 24 52 2F Cold Dish Room
3 24 53 2F Elevator East
3 24 54 2F Cold Dish Room
3 24 55 2F Operation Room
3 24 56 2F Operation Room
3 24 57 2F Operation Room
3 24 58 2F Operation Room
3 24 59 2F Operation Room
3 24 60 2F Operation Room
3 24 61 2F Operation Room
3 24 62 2F Operation Room
3 24 63 2F West Outside Restroom
3 24 64 2F Banquet Hall North
3 24 65 2F Banquet Hall North
3 24 66 2F Banquet Hall North
3 24 67 2F East Staircase Entrance
3 24 68 2F Banquet Hall South
3 24 69 2F Banquet Hall South
3 24 70 2F Escalator North
3 24 71 2F Escalator North
3 24 72 2F West Outside Restroom
3 24 73 2F Kitchen Staircase Entrance
3 24 74 2F Banquet Hall North
3 24 75 2F Banquet Hall South
3 24 76 2F East Staircase Entrance
3 24 77 2F East Outside Restroom
3 24 129 Restaurant Elevator
3 24 130 Restaurant Elevator
3 24 131 Restaurant Broadcast
12 43 1 Building 12 Area B Room 570
12 43 2 Building 12 Area B Room 569
12 43 3 Building 12 Area B Room 568
12 43 4 Building 12 Room 567 Smoke Detector
12 43 5 Building 12 Room 566 Smoke Detector
12 44 1 Area B 6F Room 665
12 44 2 Area B 6F Room 663
12 44 3 Area B 6F Room 662
12 44 4 Area B 6F Room 661
12 44 5 Area B 6F Room 660
12 44 6 Area B 6F Room 659
12 44 7 Area B 6F Room 658
12 44 8 Area B 6F Room 657
12 44 9 Area B 6F Room 656
12 44 10 Area B 6F Room 656
12 44 11 Area B 6F Room 655
12 44 12 Area B 6F Room 653
12 44 13 Area B 6F Room 652
12 44 14 Area B 6F Room 652
12 44 15 Area B 6F Room 651
12 44 16 Area B 6F Room 650
12 44 17 Area B 6F Room 639
12 44 18 Area B 6F Room 639
12 44 19 Area B 6F Workroom
12 44 21 Area B 6F Disinfection Room
12 44 22 Area B 6F High/Low-Voltage Room
2 66 1 Tennis Hall 01ATPY1No. 1 Smoke Exhaust Make-up Fan
2 66 2 Tennis Hall 01ATPY1No. 2 Smoke Exhaust Make-up Fan
2 66 3 Tennis Hall 01ATPY1No. 3 Smoke Exhaust Make-up Fan
2 66 4 Tennis Hall 01ATPY2 Smoke Exhaust Exhaust Fan
2 66 5 Tennis Hall 2ATPY1-4 Smoke Exhaust Exhaust Fan
2 66 6 Tennis Hall 2ATPY5-6 Smoke Exhaust Exhaust Fan
2 66 7 Tennis Hall Fire Pump
2 66 8 Tennis Hall Sprinkler Pump
4 7 100 Room 201
4 7 101 Room 207
4 7 15 1F Room 107
4 7 59 1F Room 107
4 7 60 1F Room 101
15 1 135 Building 15 Basement 1F Forced Cutoff
12 66 1 Sprinkler Pump
12 66 2 Fire Pump
12 66 3 Building 12 Area A North Supply Fan
12 66 4 Building 12 Area A South Smoke Exhaust Fan
12 66 5 Area 12C Smoke Exhaust Fan
12 66 6 Building 12 Area B North Supply Fan
12 66 7 Building 12 Area B Central Supply Fan
12 66 8 Building 12 Area B Central Smoke Exhaust Fan
12 67 1 Building 12 Area B South Smoke Exhaust Fan
12 67 2 Building 12 Area B South Supply Fan 1
12 67 3 Building 12 Area B South Supply Fan 2
12 67 4 Building 12 Area A 2F East Smoke Exhaust Fan
12 67 5 Building 12 Area A2 2F West Smoke Exhaust Fan
12 67 6 Building 12 Area A2 1F Smoke Exhaust Fan
12 67 7 Building 12 Area A2 3F Supply Fan
12 67 8 Building 12 Area A2 3F Smoke Exhaust Fan 5
12 68 1 Building 12 Area A2 3F Smoke Exhaust Fan 2
12 68 2 Building 12 Area A2 3F Four Seasons Hall Smoke Exhaust Fan 2
12 68 3 Building 12 Area A2 3F Four Seasons Hall Smoke Exhaust Fan 3
12 68 4 Building 12 Area A2 3F Passage Hall Smoke Exhaust Fan
12 68 5 Building 12 Area A2 3F Four Seasons Hall Smoke Exhaust Fan 1
12 68 6 Building 12 Area A2 3F Meeting Room Air Conditioning Machine Room
12 68 7 Building 12 Area A2 3F Smoke Exhaust Fan 3
12 68 8 Building 12 Area A2 3F Smoke Exhaust Fan 1
12 16 70 Building 12 Area B Manual Call Point Outside 433
12 16 71 Building 12 Area B Manual Call Point Outside Door 532
12 16 72 Building 12 Area B Manual Call Point Outside 452
12 16 75 Building 12 Area B 6FManual Call Point Outside 629
12 16 10 Building 12 Area B Bedroom 466 Smoke Detector
12 6 192 Four Seasons Hotel
12 6 193 Four Seasons Hotel
12 6 194 Four Seasons Hotel
12 6 195 Four Seasons Hotel Kitchen Area Main Distribution Box Power Cutoff
12 6 196 Four Seasons Hotel 1F North Aisle Elevator Emergency Landing
12 6 197 Four Seasons Hotel 2F Elevator Entrance Elevator Emergency Landing
12 6 198 Four Seasons Hotel 1F Low-Voltage Center Emergency Lighting
12 6 199 Four Seasons Hotel 1F Open Kitchen Area Outside Electrical Shaft Power Cutoff
12 6 200 Four Seasons Hotel 1F Low-Voltage Center Broadcast Module