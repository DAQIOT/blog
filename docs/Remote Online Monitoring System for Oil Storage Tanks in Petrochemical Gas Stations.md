<https://zhuanlan.zhihu.com/p/2064704444688766430>
as[IoTData Acquisition](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=%E7%89%A9%E8%81%94%E7%BD%91%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86&zhida_source=entity)Daq iot, a professional provider ofsolutionand editor ofShanghai DAQ-IoT, would like to introduce the following content and sincerely welcome everyone to discuss and exchange ideas.
As a professional provider of IoT data collection solutions,shanghai daq-iot technology *Co*.*, Ltd*., the data acquisitionand IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
## [Oil tank monitoring system](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=%E6%B2%B9%E7%BD%90%E7%9B%91%E6%8E%A7%E7%B3%BB%E7%BB%9F&zhida_source=entity) - Operation manual
| project | Explanation |
| --- | --- |
| Document version | V1.0 |
| Default Access Address | [http://www.daq-iot.com:11029/public/login.html](https://link.zhihu.com/?target=http%3A//www.daq-iot.com%3A11029/public/login.html) |
| Default Administrator | Username admin (password subject to on-site configuration, commonly used in demo environments as admin123) |
1. **Documentation Guide**  
   Suitable for on-site O&M personnel, on duty personnel, and system administrators.  
   **Description of Role Permissions**
| role | Ability Summary |
| --- | --- |
| admin | All functions: device, configuration, alarm, history, user Firmware OTA、 data maintenance |
| operator | Equipment maintenance, monitoring of large screens, configuring thresholds, OTA tasks, etc. (excluding user/data maintenance) |
| viewer | Read only view of devices and monitoring data |
1. **Start service and access portal**  
   **2.1 Login System**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/37/372564806a086829.jpg)
Image: Login page  
**Operating steps**  
Open the login page with the title 'Oil Tank Monitoring'.  
Enter the account (such as admin) in the "Username" field.  
Enter the corresponding password in 'Password'.  
Click on blue **Log in** Button.  
After successful login, enter the "Oil Tank Device Management" page.  
***Hint:** If prompted as unauthorized or jumping back to the login page, please check if the service has been started, if the account password is correct, and if the browser has disabled cookies.*
1. **Device Management (Area Overview)**  
   Default login upon login **Oil tank Device Management** Page, press **district** Manage oil tank equipment.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c9/c9a98952dbe3f8d7.jpg)
Image: Device Management Overview  
**3.1 Interface Description**
| region | Explanation |
| --- | --- |
| Top Navigation | Skin switching, data maintenance Firmware OTA、 User, alarm, history[SSE](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=SSE&zhida_source=entity) Connection status, current user, logout |
| Area screening | All/Guangdong/Jinan labels, with numbers indicating the number of tanks in the area |
| Area panel | Display the number of cans, online and offline; Below is the grid of canister cards |
| Can card | Can name, equipment number, online/offline status; Hovering can display monitoring/editing/deletion |
top **SSE connected**(Green) indicates that the push channel between the browser and the server Real-time is normal.  
**3.2 Filtering by Region**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/a4/a4c399e9739b1ec0.jpg)
Image: Filtering by Region  
Click **all** View all cans.   
Click **Guangdong** / **Jinan** Wait for the label, only display the devices in that area.   
The panel title displays the current area name and online/offline statistics.  
**3.3 New Equipment**  
Click the top right corner **Newly added equipment**(requires admin/operator).   
Fill in:  
 - **Machine Code: DeviceCode**(Required, unique)   
 - **Device ID: DeviceNo**（[MQTT](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=MQTT&zhida_source=entity) Number in the theme)   
 - **Device Name**(Tank name, such as "Tank 1")   
 - **district**(such as "Jinan" and "Guangdong")   
 -Version, IP (optional)   
Click **save**。  
**3.4 Editing Equipment**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/50f1d3afa9d46783.jpg)
Image: Editing equipment  
Move the mouse over the can card and click **edit**。   
Modify fields such as name and area in the 'Edit Device' dialog box.   
Click **save**。   
After successful saving, a prompt will appear at the bottom of the interface, such as:
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/60/602a0be436d69cd2.jpg)
Image: Save and MQTT send prompt  
*'Saved and sent to device via MQTT' indicates that the platform has saved and attempted to synchronize device information to the on-site device. If MQTT delivery fails, please check the device number, online status, and broker.*  
**3.5 Enter the monitoring screen**  
**double-click** Can card, or hover and click **monitoring**。   
Open the "Tank Farm Intelligence" browser[monitoring system](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=%E7%9B%91%E6%B5%8B%E7%B3%BB%E7%BB%9F&zhida_source=entity)Large screen (tankscreen. html).
1. **Monitoring screen (intelligent monitoring system for tank area)**  
   **4.1 Interface without Real-time data**  
   When the device is offline or has not yet reported data, the large screen will prompt "insufficient data", and the liquid level and output will be displayed as -.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0e/0ea7ebd26ef96060.jpg)
Image: Monitoring screen (insufficient data)  
**4.2 Interface with Real-time data**  
After the equipment is reported online, the left side displays the stratified liquid level and temperature pressure production, and the right side displays the detailed table and production curve.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4a/4a35e5f2fc1c7dbd.jpg)
Image:[monitoring dashboard](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=5&q=%E7%9B%91%E6%8E%A7%E5%A4%A7%E5%B1%8F&zhida_source=entity)(There is data available)
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d8/d8d344480643903c.jpg)
Image: Monitoring screen data details  
**Common information on the left side (tank view)**  
Can name (such as tank 3)   
High/Medium/Low Temperature (℃)   
**Total liquid height/oil layer/emulsion layer/water layer**（m）   
Moisture content, volume (m ³), mass (t)   
**Right side (tank data)**
| block | Content |
| --- | --- |
| Equipment dropdown menu | Switch the currently monitored tank |
| Collect numerical values | Manually trigger/refresh the collection display (depending on the site Protocol) |
| Liquid level condition | Total liquid height, void height, thickness and proportion of each layer, oil-water interface, etc |
| Other data | Production calculation, temperature, tank pressure VOCs、[H₂S](https://zhida.zhihu.com/search?content_id=279841951&content_type=Article&match_order=1&q=H%E2%82%82S&zhida_source=entity) wait |
| Total reservoir production curve | Formula: Total reservoir production=π R ² hp (1-water content) |
**Common buttons at the bottom**
| button | effect |
| --- | --- |
| Configure storage tanks | Enter tank parameter configuration such as layering/calibration |
| Configure threshold | Entering the total high liquid level VOCs、 Pressure and other alarm thresholds |
| Oil reservoir production calculation | Production related parameters/views |
| historical data | Open historical curve query |
| Historical alarms | Open the alarm page to view current/historical alarms |
**4.3 Switching Oil Tanks**  
Select another tank from the "Device" dropdown menu in the upper right corner of the large screen (such as switching from tank 1 to tank 3), and the page data will refresh with the selected device.
1. **Oil tank configuration (layering, threshold, production capacity)**  
   Click from the large screen **Configuring storage tanks/configuring thresholds**, or open tankconfig.html.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/42/425ba2373921f749.jpg)
Image: Oil Tank Configuration Page  
The page is divided into three sections, and after modification, you need to click the corresponding save button:  
**5.1 Layered/Calibration Configuration**
| Parameter examples | meaning |
| --- | --- |
| Tank height, base height | Geometric height (m) |
| Gas/oil/water tight intersection | Layered judgment related threshold |
| Oil/Emulsification/Water Coefficient | Layered calculation coefficient |
| Zero point, full degree | Calibration parameters; You can select 'Simultaneously issue zero saturation' and send via MQTT |
Click **Save Configuration**。  
**5.2 Alarm threshold**
| parameter | meaning |
| --- | --- |
| Total high liquid level alarm | Total liquid height exceeding threshold (m) |
| VOCs alarm | VOCs concentration threshold |
| Pressure Alarm | Pressure threshold (kPa) |
Click **Save threshold**。  
**5.3 Production Parameters**
| parameter | meaning |
| --- | --- |
| radius | Can radius R (m) |
| Oil density/emulsion density | Density for production calculation |
| Oil coefficient/emulsification coefficient/correction coefficient | Production adjustment |
Click **Save production**。  
*only **operator / admin** Editable; The viewer is read-only.*
1. **Alarm Query**  
   From the top bar of Device Management **alert**, or large screen **Historical alarms** get into.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/d6/d63f2f9363d42a0e.jpg)
Image: Alarm Page
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/dc/dc674e38e0cfee41.jpg)
Image: Alarm filtering query  
**Operating steps**  
**equipment**Select the tank (such as "Tank No. 3").   
**Alarm Type**Select 'All' or a specific type.   
Settings **Start/End** Time.   
Click **refresh**。   
View on the left **Current Alarms**View on the right side **Alarm History**(Type, Name, Value, Threshold, Time).  
When there are no alarms, display 'No alarms/No history'.
1. **historical curve**  
   From the top bar of Device Management **history**, or large screen **historical data** Enter the 'Oil Tank History Curve' page:  
   Select equipment and time range.   
   View historical trends (charts) of liquid level, temperature, gas, etc.   
   Can be used for accident tracing and comparison with shift reports.
2. **Top Other Management Functions (Administrator)**  
   Top bar of Device Management page (full entrance visible to admin):
| menu | Explanation |
| --- | --- |
| skin | Switch industrial control skins (deep space night vision/twilight cabin/standard industrial control/daylight table/strong light high contrast) |
| data maintenance | Historical retention days, backup cycle, immediate backup/cleanup, CSV report export (admin only) |
| Firmware OTA | Firmware library, upgrade tasks, and progress records |
| user | Add/Edit/Delete Users and Roles |
| Alarm/History | See previous text |
1. **Recommended daily operating procedures**  
   According to the order of the demonstration video, it is recommended to follow the following closed-loop operation on site:  
    → Browser login  
    → Device Management Check online status by region  
    → Edit/verify the tank name and area and save  
    → Double click to enter the monitoring screen  
    Check the liquid level stratification and temperature pressure after obtaining data  
    → Configure storage tanks/thresholds/production capacity (for the first time or during changes)  
    → Alarm page inspection of current alarms and history  
    → (Administrator) Regular data maintenance, backup, and export
2. **Frequently Asked Questions (FAQ)**
| phenomenon | Handling suggestions |
| --- | --- |
| Unable to open login page | Confirm that the service is running; Check ports and firewalls |
| SSE not connected | Refresh the page; Check if the service exits abnormally; View log directory logs |
| The large screen displays' insufficient data ' | The device is offline or has not yet reported MQTT; Check the equipment number Broker、 Theme |
| Save prompt MQTT delivery failed | The device needs to be online and the device number is correct; Check MQTT configuration |
| No 'User/Data Maintenance' menu | The current account is not admin |
| Alarm/history is empty | There is indeed no record within the time range, or no alarm/historical sampling has been generated yet |