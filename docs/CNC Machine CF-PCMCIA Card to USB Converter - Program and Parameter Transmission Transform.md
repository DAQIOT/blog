<https://zhuanlan.zhihu.com/p/2104175843580891457>
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/2a/2a7efdf22a867e96.jpg)
## Preface
Thank you for choosing the DAQ developed and produced by Shanghai DAQ-IoT Network Technology Co., Ltd-[PCMCIA](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=PCMCIA&zhida_source=entity)-USB type CNC machine tool CF/ [PCMCIA card](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=PCMCIA+%E5%8D%A1&zhida_source=entity)USB converter (hereinafter referred to as "this converter"). This converter converts the existing components on the machine tool [CF card](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=CF+%E5%8D%A1&zhida_source=entity)The slot is converted to a standard USB interface in situ, which means that it can only rely on CF cards for a long time [RS-232 serial port](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=RS-232+%E4%B8%B2%E5%8F%A3&zhida_source=entity)Old machine tools that transfer programs can directly use ordinary USB drives to read and write machining programs, system parameters, and [PMC](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=PMC&zhida_source=entity) data
This manual is written forDevice Managementpersonnel, machine tool maintenance personnel, and on-site operators. It follows the actual operation sequence of "confirmation before modification - installation - power on recognition - machine tool side operation - later maintenance", and provides a comparison of system selection, USB specifications, backup and recovery methods, and common alarm handling methods. All menu names and button paths related to the internal CNC system shall be subject to the system's own manual. This manual only describes the purpose of operation and the basis for judgment.
---
## 1 Product Overview
### 1.1 Background of Renovation
Using machining centers, CNC lathes, and other tools that have been in use for over ten years[Engraving and milling machine](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=%E9%9B%95%E9%93%A3%E6%9C%BA&zhida_source=entity)They are generally stuck in the same link: the system panel only has one CF card (PCMCIA) slot, neither USB nor Ethernet ports. The processing program can either be transmitted slowly through the RS-232 serial port, or written into the CF card on the computer and then inserted into the machine tool for reading; Once the CF card is lost, damaged, or the card slot contacts are worn and poorly contacted, the machine tool will enter a state of "program cannot be transmitted".
The mechanical accuracy and rigidity of such machine tools are often still good, and the real bottleneck lies in the data interface. The cost of replacing the entire machine is high and the production downtime is long; Installing Ethernet or upgrading the system involves system options, parameters, and ladder diagrams, which carries high risks and costs. A more practical approach is to retain the original card slot and operating habits, and only replace the "card" with a "USB flash drive" - this is exactly the transformation idea of this converter.
### 1.2 Product Introduction
DAQ-PCMCIA USB is a CF/PCMCIA card slot to USB converter developed byShanghai DAQ-IoTTechnology Co., Ltd. for the transformation of old CNC machine tool data interfaces. It is also known as CF card to USB card sleeve in the industry. Its appearance is consistent with a standard PCMCIA Type II memory card, which can be directly inserted into the original CF card slot of the machine tool. The front end of the card body leads out a standard USB A female port, and the operator can insert a USB flash drive on it to use it.
For the CNC system, it is still a "memory card" that occupies the original memory card channel, and the system does not need to recognize new devices or install drivers; For operators, the objects of insertion and removal have changed from delicate and expensive industrial CF cards to ordinary USB drives that can be bought everywhere. After the renovation, all the original operation methods such as program reading, parameter backup, and DNC online processing on the machine tool were retained, but the media was replaced.
According to the original card slot form of the machine tool, the product is divided into two installation forms: card type and card slot type. The card type is directly inserted into the original card slot, suitable for models with intact card slots and can be directly plugged in and unplugged from the panel; Card slot type replaces the original card slot module with a ribbon cable, suitable for models where the card slot module is detachable, the card slot is damaged, or the USB port needs to be led to the inside of the electrical cabinet. The two forms present the same storage medium for the system.
### 1.3 Comparison before and after renovation
Table 1 takes a vertical machining center equipped with CF card slots as an example and lists the main differences before and after the transformation. The transformation does not involve mechanical or electrical main circuits or system software, only changes the medium for program and data transfer.
Table 1 Comparison before and after renovation
| comparison items | Before renovation (CF card direct transmission) | After renovation (converter+USB flash drive) |
| --- | --- | --- |
| Program carrier | Industrial CF cards, with capacities ranging from 128 MB to 1 GB, have been gradually discontinued | A regular USB flash drive, 4-8 GB, can meet the needs of the vast majority of program libraries |
| Program transfer method | Write a card with a card reader on the computer, then unplug and insert the card into the machine tool | Insert the USB flash drive directly into the machine panel side, or copy it onto the computer and insert it back in |
| Parameters and PMC backup | Need to remove cards, find card readers, and backup often not in a timely manner | Simply plug in a USB flash drive for output, and multiple historical versions can be saved by date |
| Card slots and contacts | Every time the program is changed, the card is plugged and unplugged, and the card slot and card body contacts continue to wear out | The converter remains in the card slot for a long time, and the plugging and unplugging action is transferred to the USB port |
| Spare parts cost | Industrial grade CF cards have high prices and unstable channels | USB flash drive has low cost and can be replaced immediately after damage |
| System modifications | — | Do not modify system software, add system options, or modify I/O wiring |
| Shutdown risk | Card or slot failure means program cannot be transferred | Keep the original card and converter dual channels, can be rolled back at any time |
### 1.4 Applicable CNC systems and card slots
This converter is suitable for CNC systems that use CF cards or PCMCIA cards as program and parameter storage media. The common corresponding relationships are shown in Table 2, and the actual selection should be based on the original slot shape of the machine tool.
Table 2 Common Adaptation Systems and Card Slot Forms
| CNC system | Original card slot form | Adaptation form |
| --- | --- | --- |
| [FANUC 0i-C series](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=FANUC+0i-C+%E7%B3%BB%E5%88%97&zhida_source=entity)（0iC、16iB、18iB、21iB） | CF card slot (C card slot) | Card style (C-type) |
| FANUC 0i-D, 0i-F series | CF card slot (D card slot) | Card style (D-type) |
| FANUC 31i-A/B、32i-A/B | CF card slot (D card slot) | Card style (D-type) |
| [Mitsubishi M70](https://zhida.zhihu.com/search?content_id=287382733&content_type=Article&match_order=1&q=%E4%B8%89%E8%8F%B1+M70&zhida_source=entity)、M700 | CF card slot (X5 card slot) | Card type (X5 type) |
| The card slot module is detachable, the card slot has poor contact, or needs to be led out from the inside of the electrical cabinet | In situ card slot module | Card slot type (replacing the original card slot module with a ribbon cable) |
| Models that require Ethernet transmission | CF card slot | Card type+Ethernet module (optional) |
The same system series may have differences in slot numbers, pin definitions, and software versions due to different production years. Before selecting, three pieces of information should be checked: system model and software version (viewed and photographed on the system version screen), original card slot shape and pin count, and available space inside the electrical cabinet. When the information is incomplete, please provide the above photos to our technical support for confirmation before placing an order to avoid on-site recurrence caused by mismatched card types.
### 1.5 Model Description
The model DAQ-PCMCIA USB consists of three segments: DAQ is the product code of our company; PCMCIA indicates that the device is connected to a 16 bit PC card (PCMCIA/CF) slot; USB means providing a USB host interface for external use. When placing an order, label the compatible card type after the model number, such as DAQ-PCMCIA USB (C type) corresponding to FANUC C card slot, DAQ-PCMCIA USB (X5 type) corresponding to Mitsubishi M70/M700 card slot; If not marked, supply according to the general card style.
## 2 Main functional features
### 2.1 In situ replacement, without changing the machine tool wiring and system parameters
The converter is inserted into the original card slot and powered by the card slot, without occupying the RS-232 port of the machine tool, without adding external power, and without changing the wiring of the electrical cabinet. The system still sees a storage card, so there is no need to enable Ethernet options, modify I/O parameters, or refill the system. The modification can be completed within a shutdown window.
### 2.2 The system still recognizes according to the storage card, and the operating habits remain unchanged
The program reading, parameter output, DNC operation and other operations still follow the original memory card channel, and the menu structure and button sequence remain the same as before the transformation. The operator only needs to change "insert CF card" to "insert USB flash drive", without retraining, and there will be no misoperation due to interface changes.
### 2.3 Replacing CF cards with USB drives improves capacity and availability
Industrial CF cards have small capacity, high price, unstable supply, and repeated insertion and removal can easily cause contact wear and data failure. After the renovation, a regular USB flash drive is used, which has enough capacity to accommodate the entire machine's program library and years of parameter backups. If damaged, it can be replaced on-site without waiting for spare parts.
### 2.4 Support for reading, returning, and batch archiving of processing programs
The operator can directly read the program from the USB flash drive into the memory and run it on the machine side, or output the program from the machine memory to the USB flash drive for archiving. For workshops with multiple varieties and small batches, all programs of a part family can be placed in different directories on the same USB flash drive, and called according to the program number during replacement, reducing manual input on site.
### 2.5 Support parameter, PMC ladder diagram, and tool data backup and recovery
System parameters, PMC ladder diagram, pitch error compensation, tool compensation, and workpiece coordinate system data can all be output to a USB drive through the storage card channel for storage. Making a complete backup before repairing, replacing parts, or replacing system batteries can significantly shorten the recovery time after a failure; Write back to the same path when recovery is required, and verify the axis parameters and compensation values.
### 2.6 Supports DNC online processing, breaking through memory capacity limitations
For systems with limited memory capacity that cannot accommodate large mold programs, they can be read and processed directly from a USB flash drive in DNC (remote) mode without being limited by memory capacity. After the transformation, there is no longer a need for dedicated DNC computers and serial cables, and the USB flash drive itself is the program source.
### 2.7 Metal encapsulation and bayonet reinforcement to adapt to workshop environment
The card body adopts a metal shielding shell and an engineering plastic end cover. The plug-in end is processed according to the original card standard size, and the insertion and extraction force and positioning are consistent with the original card; The shell can prevent chips, oil mist, and dust from entering directly, reducing poor contact caused by workshop environment. The front-end USB port has been reinforced to withstand repeated daily plugging and unplugging.
### 2.8 No drive, no configuration required
The converter internally completes Protocol and electrical conversion, and does not appear as a peripheral device that needs to be driven for the machine tool host, nor does it appear as a data acquisition device that requires software installation for the computer. Plug and play, no need to install drivers, configure IP, or rewrite system files on site.
## 3 Technical specifications and parameters
### 3.1 Structural Parameters
Table 3 Structural Parameters
| parameter name | Parameter value |
| --- | --- |
| Product model | DAQ-PCMCIA-USB |
| Overall dimensions | 85.6 mm × 54.0 mm × 5.0 mm (compliant with PCMCIA Type II standard) |
| Thickness of USB interface area | About 10mm (locally thickened, located at the front end of the card body) |
| Total weight | About 30g |
| Shell material | Metal shielding shell+engineering plastic end cap |
| Plug in end | 68 pin PCMCIA plug end, gold-plated contacts |
| external interface | 1 USB A female port (USB 2.0 high-speed) |
| indicator light | 1 power indicator light, 1 read-write indicator light |
| fixation method | After inserting into the card slot, it is fixed by the card slot spring clip; Optional 20 cm flexible extension cord |
### 3.2 Electrical Parameters
Table 4 Electrical Parameters
| parameter name | Parameter value |
| --- | --- |
| power supply method | Powered by the machine card slot, no external power supply required |
| Card slot voltage | 3.3 V / 5.0 V， Automatically adapt according to card slot specifications |
| Converter body power consumption | ≤ 0.5 W |
| USB port output current | ≤ 200 mA (limited by the available current in the machine tool slot) |
| Protection function | Overcurrent protection, short circuit protection, ESD protection, power on soft start |
| Power failure characteristics | Immediately stop USB power supply after card slot power failure to avoid interruption of USB drive writing and generation of bad files |
### 3.3 Storage medium requirements
The converter is only responsible for interface conversion, and whether it can be correctly recognized by the system largely depends on the USB drive itself. On site, USB drives should be selected according to the requirements in the table. Media that does not meet the requirements, even if recognized by the computer, often report errors when read on the machine side.
Table 5 USB flash drive specification requirements
| project | Requirement | Explanation |
| --- | --- | --- |
| Interface type | USB 2.0， Compatible with USB 3.0 for downward operation | Does not support USB 3.1/3.2 dedicated Protocol disks and Type-C dedicated disks |
| Suggested capacity | 4-8 GB; early system recommendations ≤ 2 GB | Excessive capacity may result in slow recognition or only partial recognition of space |
| partitioned table | MBR single partition | Not supporting GPT partitioning, not supporting multi partition USB drives |
| file system | FAT16 or FAT32 | Does not support exFAT and NTFS; Old system priority FAT16 |
| Power consumption | Low power consumption, no backlight, no vibration motor | The disk with LED light strip, fingerprint recognition, and encryption chip has high power consumption and is prone to disk dropping |
| special function | No encryption, no write protection switch, no installation driver required | The encrypted disk and the disk that requires program execution cannot be accessed on the machine side |
| not supported | USB portable hard drive USB Hub、 Cascade card reader, mobile OTG drive | Both the power supply and Protocol do not meet the machine tool slot conditions |
| Recommended practice | Dedicated for special machines, one machine, one disc, with machine number labels affixed | Avoid virus transmission and file overwriting caused by mixing |
### 3.4 Environment and Protection
Table 6 Environmental Parameters
| parameter name | Parameter value |
| --- | --- |
| working temperature | 0 ℃ ～ +55 ℃ |
| Storage temperature | -20 ℃ ～ +70 ℃ |
| Relative humidity | ≤ 90 % RH， No condensation |
| Protective properties | Metal enclosed shell, blocking direct entry of chips and oil mist; Not capable of waterproof immersion |
| Anti vibration | Adapting to the conventional vibration environment of the machine tool, the plug-in end is compressed by a slot spring |
| Electromagnetic Compatibility | Metal shielding shell grounding, interface end ESD protection, suitable for workshop frequency converters and servo drive environments |
### 3.5 Capacity and File Constraints
Early CNC systems had limited addressing capabilities for memory cards, and even when inserting large capacity USB drives, they may only recognize a portion of them or report errors during read and write processes. On site, three constraints should be followed: single partition capacity should be controlled within the recognizable range of the system, and older systems such as 0i-C are recommended to not exceed 1 GB; file names should use 8.3 short name format (main name should not exceed 8 characters, extension should not exceed 3 characters, such as O1023. NC), using only letters, numbers, and underline; It is recommended that the number of files in a single directory should not exceed 100, and when there are many programs, they should be stored in separate directories according to part families.
## 4 Structure and Interface Description
### 4.1 Structural composition
68 pin insertion end: located at the rear end of the card body, with gold-plated contacts, inserted into the machine card slot and compressed by a spring, with dimensions consistent with industrial CF cards;
Metal card body: The shielding shell serves as both a heat dissipation and pressure resistance structure, with a silk screen model on the surface, compatible card type, and insertion direction arrow;
USB A female port: located at the front end of the card body, used for inserting a USB flash drive; Partial batches are led out with a 20 cm flexible extension line, and the actual product shall prevail;
Power indicator light: indicates whether the card slot is powered on;
Read/write indicator light: indicates whether the USB flash drive is being accessed;
End cap and buckle: The engineering plastic end cap fixes the USB port and circuit board, and after inserting into the card slot, it is flush with the panel.
### 4.2 Indicator light description
Table 7: Status Description of Indicator Lights
| indicator light | state | meaning |
| --- | --- | --- |
| Power indicator light | Always on | The card slot is powered on and the converter is working properly |
| Power indicator light | extinguish | The machine tool has been powered off or the converter is not plugged in properly |
| Read and write indicator light | flicker | The system is reading or writing to the USB flash drive. It is strictly prohibited to unplug or power off the drive at this time |
| Read and write indicator light | Always on without flashing | The USB drive has been identified but access is blocked, mostly due to file system or partition mismatch |
| Read and write indicator light | Fast flashing and extinguishing | The enumeration process when inserting a USB flash drive is a normal phenomenon |
### 4.3 Interface Relationship
The converter has only two external connection points: the rear end is inserted into the CF card slot of the machine tool to obtain 3.3 V/5 V power supply and memory card bus; Connect the front-end USB A female port to a USB flash drive. The converter internally completes the Protocol conversion between PCMCIA/CF and USB mass storage, without participating in program parsing or caching program content. Therefore, it does not have additional functions such as power outage continuation and file comparison. All read and write results are subject to the system display.
## 5. Renovation, Installation, and Acceptance
The transformation operation follows the principle of "non-stop production and rollback": the original CF card must be archived, and if the transformation fails, it can be restored to its original state within one minute. The following steps are applicable for card type installation. For card slot type installation, the original card slot module needs to be disassembled and assembled according to the optional instructions. Before disassembly and assembly, it must be confirmed by maintenance personnel familiar with the electrical cabinet structure of the model.
### 5.1 Preparation before renovation
Use a computer card reader to fully backup the original CF card contents, and name and archive them according to the "machine number+date";
Record the system model, software version, servo and spindle parameters, and take photos to capture the system version image;
Confirm the shutdown window of the machine tool and the power-off method of the electrical cabinet, and implement anti-static measures;
Prepare a USB drive that meets the requirements of Table 5, formatted as MBR single partition, FAT16/FAT32, empty or containing only the program to be transferred;
Check if the converter card type is consistent with the machine card slot, and inspect the appearance of the card body and USB port for any damage.
### 5.2 Shutdown, power outage, and anti-static measures
Stop machining, exit the program, turn off the spindle and cooling according to the machine operating procedures, cut off the main power supply of the electrical cabinet, wait for all panel indicator lights to turn off and hold for more than 1 minute, confirm that the card slot is not electrified before operation. Before coming into contact with the converter and USB flash drive, discharge static electricity from the human body. During the dry season in the workshop, wear an anti-static wristband or discharge on a grounded metal piece.
### 5.3 Remove the original CF card and keep it on file
Press the card slot eject mechanism or use your fingers to smoothly extract the original CF card, and check whether the files in the card are consistent with the backup in 5.1. The original card label should indicate the machine number and removal date, and be stored in an anti-static bag along with the machine data. It should not be discarded casually - it is both a data backup and a means of returning in case of renovation failure.
### 5.4 Inserting Converter
Insert the converter into the original card slot in the direction of the arrow on the card body silk screen, smoothly push it in until it is in place, and the end face of the card body is flush with the panel. Do not insert diagonally or use tools to press during insertion to avoid damaging the 68 pin contact. After insertion, gently pull back to confirm that it has been locked by the slot spring and will not come out due to machine vibration.
### 5.5 Connecting USB flash drive
Insert the USB flash drive into the front USB port of the converter, paying attention to the opening and closing of the cabinet door and the space of the operation panel: when the USB flash drive is exposed too long or interferes with the door panel, use the optional 20 cm flexible extension cable to fix the USB flash drive at the wiring position on the inside of the cabinet. USB drives cannot be transferred through USB hubs, card readers, or multi in one adapters.
### 5.6 Power on and channel confirmation
After closing and powering on, enter the input/output channel settings after the system starts normally, and confirm that the input device is a memory card channel. The FANUC system generally sets the channel as the memory card channel (usually 4) in the I/O CHANNEL item of the setting screen (OFFSET/SETTING → SETTING), and the specific value and menu name are subject to the system manual; Mitsubishi System selects the input/output device as a memory card in the file management or memory card screen. The modification itself does not modify this parameter. If the original system has been using the CF card normally before, there is usually no need to reset it.
### 5.7 Identification Verification and Acceptance
After powering on, confirm that the USB flash drive and its files can be seen on the memory card screen, and then verify each item according to Table 8. After all have passed, fill in the renovation record, paste the renovation label, and deliver it to the operator for use. When any item fails, first investigate according to Chapter 8; If the issue cannot be resolved, restore the original CF card, keep the machine in a production ready state, and then contact technical support.
Table 8 Renovation Acceptance Checklist
| Serial number | Acceptance items | acceptance criteria |
| --- | --- | --- |
| 1 | Power-On Self-Test | The system starts normally without any alarms related to storage cards |
| 2 | Media identification | The storage card screen shows the USB flash drive, and the capacity display is normal |
| 3 | File List | The program file name and size are consistent with the computer side |
| 4 | Program reading in | Choose one program to read into memory, no format or check alarm |
| 5 | Program trial run | Empty running or graphical simulation trajectory correct, no alarms |
| 6 | Parameter backup | Parameters and PMC data can be output to a USB drive with complete files |
| 7 | Power off and restart | Can still recognize the same USB drive after powering on again |
| 8 | Insertion stability | 10 consecutive insertions and removals, each time can be recognized normally |
## 6 Machine Side Operating Instructions
### 6.1 Processing program input
Enter the program screen in EDIT mode, select the input device as the storage card, browse the program files on the USB drive, select and execute the read operation. Before reading, check whether the program number corresponds to the file content, and after reading, check whether the program length and end are complete; For parts containing macro programs and subroutines, it should also be confirmed that the subroutines have been read in or stored in memory to avoid reporting "subroutine not found" halfway through the run.
### 6.2 Program Feedback and Batch Archiving
When outputting programs from machine memory to a USB drive, name them according to "part number+process+date" to avoid repeatedly overwriting files with the same name. It is recommended to archive once a week, and archive once after the activation, program modification, and trial cutting are qualified; Archive files are kept on the computer or server at the same time, and the USB flash drive is only used as a temporary medium. When archiving in bulk, pay attention to the maximum number and capacity of files in a single directory. If exceeded, store them in separate directories according to the part family.
### 6.3 System Parameters and PMC Data Backup
Output parameters, PMC ladder diagram, pitch error compensation, etc. to the storage card on the SYSTEM screen, and check the file size against the output completion prompt displayed by the system after output. When restoring, first keep a copy of the current parameters on the USB drive, then write it to the historical backup. After writing is complete, power off and restart, and check the axis parameters, servo parameters, and compensation values item by item; When the system version is inconsistent, it is not allowed to directly apply the parameter files of other machine tools.
### 6.4 Tool data and workpiece coordinate system
Tool compensation, tool library data, workpiece coordinate system, and macro variables are volatile data, and should be separately output and backed up before changing shifts, activities, or long-term shutdowns. Before replacing the system battery or repairing the motherboard, the above backup must be completed first, otherwise data loss after battery failure can only rely on backup recovery.
### 6.5 DNC online processing
For mold programs that exceed memory capacity, read and process them from a USB flash drive in DNC or remote mode. During the operation of DNC, the USB flash drive must be kept inserted and the machine tool must not be powered off. Any poor contact will cause feed interruption and workpiece scrap; When the program is large, it is recommended to run it empty for verification first, and turn off unnecessary screen switching and data output operations during processing.
### 6.6 USB Disk File Management Specification
The file name should use the 8.3 short name, the main name should not exceed 8 characters, and Chinese characters, spaces, and special symbols should not be used;
The extension is uniformly recognized by the system NC (or without extension as required by the system);
Files are placed in the root directory or first level subdirectories of the USB drive, and do not store programs to be read in deep directories;
One machine, one disk, dedicated for special use. Before insertion, check for viruses on the computer to prevent system programs from being infected;
Clean up expired programs and temporary files once a month, and retain archived versions from the past three months;
When the USB drive experiences slow read and write speeds, frequent disk drops, or file damage, it should be immediately stopped and replaced without repeated attempts on the machine tool.
## 7 Troubleshooting
On site abnormalities are investigated in the order of "media first, then converter, and then system settings": first, replace a confirmed usable USB flash drive for verification, then check the converter plug and contact, and finally verify the system channel and file format. If it cannot be restored after investigation, please restore the original CF card and maintain production, and contact our technical support. Please do not disassemble it yourself.
Table 9 Common faults and troubleshooting methods
| phenomenon | Possible reasons | Processing method |
| --- | --- | --- |
| After powering on, the system still prompts that the storage card has not been inserted | The converter is not plugged in properly; Oxidation of card slot contacts; The card type does not match the card slot | Reconnect to the correct position after power failure; Clean the plug terminal contacts; Check if the system model matches the card type |
| The USB flash drive cannot be seen on the storage card screen | The USB partition is GPT or multi partition; The file system is exFAT/NTFS | Change to MBR single partition, FAT16/FAT32 and retry; Replace the USB flash drive that complies with Table 5 |
| Can see USB flash drive but empty file list | The file is located in a deep directory; The file name contains Chinese or is too long | Move the program to the root directory or first level subdirectories; Change to 8.3 short name and retry |
| Program read alarm (format or verification error) | The program contains characters that are not supported by the system; The file is too large; The extension does not match | Save in ASCII format with the extension changed to NC; Large program splitting or switching to DNC |
| The program reads normally but cannot run | The program number is inconsistent with the main program call; Subroutines or macro variables are missing | Verify the program number and its calling relationship; Complete subroutines, macro programs, and workpiece coordinate systems |
| Parameter backup output failed | Insufficient remaining space on the USB drive; Turn on the protection switch; The power consumption of the USB flash drive is too high | Clean up space and remove write protection; Switch to low-power, small capacity USB flash drive |
| Sometimes there is no recognition, and the disk drops repeatedly | Poor contact of USB port; The extension cable is too long; The power consumption of the USB flash drive is relatively high | Direct insertion converter; Extension cable not exceeding 20 cm; replace with low-power USB drive |
| Suddenly interrupted reading from the disc | Machine tool power outage, USB flash drive knocked off, card slot power supply fluctuation | It is strictly prohibited to remove the disc during reading and writing; Check the power supply of the card slot and the fixation of the USB flash drive; Verify file integrity after recovery |
| After replacing the USB drive, the system does not recognize it | The new drive is encrypted, comes with fingerprints, or requires driver installation | Switch to a regular USB drive without encryption or drive |
| Ethernet optional does not work | IP not configured or system not enabled corresponding options | Configure network parameters according to the optional instructions and confirm that the system has enabled the corresponding options |