<https://zhuanlan.zhihu.com/p/2046190448725833269>
## **System Overview**
## **1.1 System Introduction**
[DCS Environmental Monitoring and Management System](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=DCS%E7%8E%AF%E4%BF%9D%E7%9B%91%E6%8E%A7%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F&zhida_source=entity)It is an integrated online DCS Data Acquisition and monitoring management platform for water environment, coating waste gas, and printing waste gas in production workshops. The system is composed of[Real-timeData Visualization](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E5%AE%9E%E6%97%B6%E6%95%B0%E6%8D%AE%E5%8F%AF%E8%A7%86%E5%8C%96&zhida_source=entity)Historical data storage and query, organizational structure management[Account hierarchical permission control](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E8%B4%A6%E5%8F%B7%E5%88%86%E7%BA%A7%E6%9D%83%E9%99%90%E7%AE%A1%E6%8E%A7&zhida_source=entity)Composed of four core functions,Real-timecollects wastewater quality, organic waste gas, and operating parameters of incineration equipment in the factory area, meeting the needs of online environmental monitoring, environmental ledger traceability, and internal personnel grading control.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3c/3c96454af174443e.jpg)
## **1.2 Accessing the environment**
Access address:[http://39.164.129.5:10001/](https://link.zhihu.com/?target=http%3A//39.164.129.5%3A10001/)Recommend using Chrome and Edge browsers for access;
Shortcut key: F11 Full Screen/Exit Full Screen View Page Content.
## **1.3 Account Permission Division**
**[Super Administrator](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E8%B6%85%E7%BA%A7%E7%AE%A1%E7%90%86%E5%91%98&zhida_source=entity)（admin）：**Having full system functional permissions, able to configure users, roles, departments, menus, basic dictionaries, and view large screens and historical data in full;
**Environmental Protection Specialist:**Assign the en\_custom role by the administrator, only possessing[data dashboard](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%A4%A7%E5%B1%8F&zhida_source=entity)View and historical data query permissions, no backend configuration permissions;
**[ordinary character](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E6%99%AE%E9%80%9A%E8%A7%92%E8%89%B2&zhida_source=entity)（common）：**Assign menu permissions as needed, limited to browsing specified pages only.
## **2 System login and homepage basic functions**
## **2.1 Login Operation**
Browser address bar input[http://39.164.129.5:10001/](https://link.zhihu.com/?target=http%3A//39.164.129.5%3A10001/)Jump to the independent login page of the system
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/869ac018bd8ad214.jpg)
Enter the account and corresponding password, and select 'Remember Password' to save local account information;
Click to log in, successfully verify and redirect to the system homepage; Login failure troubleshooting: Account error, password error, account status disabled (marked in red).
## **2.2 Homepage Function Layout**
Left fixed menu bar: Aggregate the two primary function entrances of "Data Big Screen" and "System Management". All business and configuration functions of the system can be accessed from the left menu;
Home main area: System workbench, displaying basic statistical information of the system;
Top right corner of the page: Display the nickname of the currently logged in user, controlled by the 'User Nickname' field filled in when adding a new user.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c7/c7c7be1572f7cc2b.jpg)
## **3 Data Big Screen Module (Core Business Function)**
Entrance: From the left menu bar to the data big screen, enter the DCS cockpit visualization page. The top horizontal label bar displays categories: Home, Water Environment, 1 # Coating Waste Gas, 2 # Coating Waste Gas, 1 # Coating, 2 # Coating, etc.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/80/80e9a7fa8f513393.jpg)
## **3.1 Functional Description of Each Sub item**
### **3.1.1** **Water Environment Page**
Function: Online Real-time monitoring of wastewater discharge indicators in the factory area, to[Time series curve chart](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E6%97%B6%E5%BA%8F%E6%9B%B2%E7%BA%BF%E5%9B%BE&zhida_source=entity)Display data collected hourly throughout the day. Monitoring items: flow meter water volume[COD](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=COD&zhida_source=entity)Concentration, NH3-N ammonia nitrogen content, water pH value, water temperature; Interactive function: Click on any curve data point, and a pop-up window will pop up to retrieve the historical monitoring data of that point; Data is archived and stored on an hourly basis.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e7/e72aadef5c0d6762.jpg)
### **3.1.2** **1 # Coating Waste Gas Page**
Function: Online monitoring of pollutant emissions and flue gas operating parameters from the 1 # coating process. Monitoring items: dry/wet basis methane, total hydrocarbons[Non-Methane Total Hydrocarbons (NMTHC)](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E9%9D%9E%E7%94%B2%E7%83%B7%E6%80%BB%E7%83%83&zhida_source=entity)Standard flow rate, operating flow rate, flue gas temperature, flue gas pressure, and flue gas flow rate; Interaction: Click on the chart point to view historical operating condition data.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/c8/c8ddcb6af1b839aa.jpg)
### **3.1.3** **2 # Coating Page**
Function: Monitoring[RCO incineration](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=RCO%E7%84%9A%E7%83%A7&zhida_source=entity)+The operating status and process parameters of the complete exhaust gas treatment equipment for concentrated rotary wheels. Monitoring content: multi-stage combustion chamber temperature, combustion chamber pressure, adsorption/desorption/combustion assistance/blowing/exhaust/waste gas fan frequency and start stop status, LEL concentration, KTO inlet and outlet pressure difference, concentration wheel temperature, pipeline pressure/temperature, production line operating speed, combustion chamber valve opening and closing status.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/f6/f68e03232ceb79cf.jpg)
### **3.1.4** **2 # coating exhaust gas, 1 # printing, 2 # printing exhaust gas page**
The function is the same as that of 1 # coating exhaust gas, and online monitoring of the corresponding production line exhaust gas Real-time is carried out separately.
## **3.2 Historical Data Query Function**
All charts on the full screen support single point retrieval of historical data;
Default query cycle: Last 30 days (1 month);
Custom time filtering: supports manual selection of start and end dates. The system limits the maximum query span to 3 months, and queries cannot be made after the deadline to prevent database overload.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6c/6c1743fc7a68c524.jpg)
## **4. Detailed rules for the full functionality of the system management module**
Entrance: Left menu bar → System Management, with sub functions such as User Management, Role Management, Department Management, Menu Management, Dictionary Management, Parameter Settings, etc. Only admin administrators have full operational permissions.
## **4.1 User Management (Account)[full lifecycle Management](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E5%85%A8%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E7%AE%A1%E7%90%86&zhida_source=entity)）**
Function positioning: Maintain all login accounts in the system, control account activation/deactivation, configure departments and roles, and export user accounts. Status rule: List blue=normally enabled for login, red=disabled for locking unable to log in.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e4/e477edc4c20816d0.jpg)
### **4.1.1 New User**
Click the 'Add' button on the page to bring up a new form pop-up window;
Required fields: User name (login account), User nickname (displayed name in the upper right corner), Department affiliation, Binding role;
Password rule: The system automatically fills in the default password 123456 and initializes it uniformly in the background; Mobile phone number, email address, gender, position, and remarks are optional;
Select account status (normal/disabled), click OK to save and make it effective.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/64/6405542f2fd6af45.jpg)
### **4.1.2 Modifying Users**
Two modification methods: ① Modify on the right side of a single line; ② After selecting the checkbox, batch modify at the top; Basic information and account activation status can be modified.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/be/bef2f9b4bc838e81.jpg)
### **4.1.3 Delete User**
Single line deletion/batch selection for deletion, permanent deletion of accounts after double confirmation in the pop-up window; Before deletion, user information can be backed up through the export function.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/7f/7f7f01b51244ab46.jpg)
### **4.1.4 Reset Password**
Click on the list 【 More 】 → Reset Password, enter the new password in the pop-up window, and overwrite the original password with one click.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/8e/8e3f5a00e19ca80d.jpg)
### **4.1.5 Assign Roles**
Click More → Assign Roles and check the submission of the corresponding role permissions to change the account permissions.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3f/3f0983d4986afbf5.jpg)
### **4.1.6 Export Function**
Click on 'Export' to export all user information in Excel with just one click.
## **4.2 Role Management (Permission Control Core)**
Function positioning: By binding menu permissions with roles, batch control of access scope for users with the same role can be achieved; There are three types of roles preset in the system: 1. Super administrator (admin): permission character admin, the highest system permission; two[Environmental Protection Specialist](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=2&q=%E7%8E%AF%E4%BF%9D%E4%B8%93%E5%91%98&zhida_source=entity)(en\_custom): Permission character en\_custom, dedicated role for large screen viewing; 3. Common role: The permission character 'common' allows for custom permission roles.
### **4.2.1 Add new roles**
Click to add a role, fill in the role name, unique and unique English permission characters, sort, enable status, check menu permissions, and save; The built-in admin and en\_custom roles prohibit modifying names and permission characters.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e6/e62fb46fd9effbd3.jpg)
### **4.2.2 Modifying Roles**
Only custom added roles can modify parameters, and the system has built-in fixed role key configuration locks.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/4a/4a2a381ecbf5d231.jpg)
### **4.2.3 Delete Role**
The system intercepts and deletes the role of the bound user, and the user authorization needs to be cancelled before deletion can be made; Support single selection and batch deletion.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/e0/e055286d4073a7f3.jpg)
### **4.2.4 Allocation of Users**
[Character List](https://zhida.zhihu.com/search?content_id=276280572&content_type=Article&match_order=1&q=%E8%A7%92%E8%89%B2%E5%88%97%E8%A1%A8&zhida_source=entity)→ Assign Users → Add Users, Check Users to Complete Binding; Users who have already been bound can have their authorization revoked and unbound.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/32/323f57c424b564f5.jpg)
**4.2.5 Exporting Roles**
Export Excel role ledger information.
Addendum: The system data permission function has not been developed, and there is no need to operate the corresponding menu.
## **4.3 Department Management (Tree Organizational Structure)**
Function positioning: Build enterprise organizational structure, bind departments for personnel classification management, and display pages in a hierarchical tree structure. 1. Add department: Add at the top (select superior), add on the right side of the list (default current row as superior department);
2. Modify/Delete: Select the corresponding department to perform the operation;
3. Expand/Collapse: The top button can expand/collapse the entire department tree with just one click.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/46/46818cc0460a7d64.jpg)
**4.4 Menu Management**
Function: Configure the menu bar directory on the left side of the system; Permission restriction: Only admin super administrators can add, modify, and delete menus, and other accounts do not have operational permissions.
## **4.5 Dictionary Management**
Function: Storage system dropdown options, basic configuration fields; Control requirements: All operators without manufacturer authorization are strictly prohibited from adding, modifying, or deleting dictionary data.
## **5. General public functions of the system**
Search&Reset: The full list page supports multi criteria keyword search, reset with one click to clear filter conditions;
Paging: The system defaults to displaying 10 pieces of data per page and supports switching page numbers;
Export: Both user and role modules are equipped with export buttons, which enable the landing of Excel reports.
## **6 System Security Management Standards and Operating Prohibitions**
## **6.1 Account Security**
The admin administrator password is rotated regularly and is strictly prohibited from being leaked to the public; Ordinary users must change their default password when logging in for the first time;
On the day of employee resignation, the administrator shall promptly disable or delete the corresponding account.
## **6.2 Data specifications**
The single query cycle for historical data is ≤ 3 months, and it is prohibited to perform ultra wide span searches that may cause system lag.
## **6.3 Configuration Prohibition**
Non admin accounts are prohibited from operating menus and dictionary management;
The system's built-in admin and environmental specialist roles are prohibited from deletion.
## **7 Supplementary Provisions**
Synchronize manual version updates after system function upgrade;
All operations in the document are based on the current deployment system page.