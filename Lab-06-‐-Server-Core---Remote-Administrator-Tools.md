
# Configure FS server
1. Change network device to LAN adapter in hardware
2. Add A record in AD
3. Type in the administrator password
4. Create a new account by selecting _3) Add local administrator_ 
5.  After creation, type 12 to log off and then log back in as your new local admin
6. Type 2 to change the hostname of the computer
7. Type 8 to change network settings and then 1 to select the LAN adapter
8. Change network settings
9. Once done, select 1 and type D to enter the domain
10. Restart computer if need be

# Configure FS server as File Service Manager
1. In AD click _Manage_ and _Add Roles and Features_
2. Change the settings below:

<img width="757" height="636" alt="image" src="https://github.com/user-attachments/assets/96a4ba85-4942-49ea-bad3-0276e6598d3d" />

<br><br>
3. After completion, right click on _All Servers_ and select _Add Server_:

<img width="742" height="496" alt="image" src="https://github.com/user-attachments/assets/2c02d4f9-b578-4596-bd0b-103409e5a56d" />

<br><br>
4. Search 'fs' and select the FS server:

<img width="660" height="550" alt="image" src="https://github.com/user-attachments/assets/25ffe50c-21b0-4aa7-a066-e837aab1cb60" />

<br><br>
5. Create the following OU strcuture:

<img width="765" height="592" alt="image" src="https://github.com/user-attachments/assets/48455cf1-ab27-49bb-b446-7ca3bb128718" />

<br><br>
6. On AD02, use the Add Roles and Features option on FS01:

<img width="975" height="582" alt="image" src="https://github.com/user-attachments/assets/240f1135-bca2-462e-88cc-d8d5479bc921" />

<br><br>
7. Select the following:

<img width="780" height="660" alt="image" src="https://github.com/user-attachments/assets/3f765055-8717-4b76-94f9-9ad563a16442" />

<br><br>
8. Run the following command in the FS server: netsh advfirewall firhewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
9. Optional: On AD02, Connect to FS01 using File Server Resource Manager:

<img width="1082" height="592" alt="image" src="https://github.com/user-attachments/assets/fd0148b8-3a6a-49bc-ab68-0bd1f7449a79" />

<br><br>
10. Optional: Create a new share on FS:

<img width="1132" height="662" alt="image" src="https://github.com/user-attachments/assets/f8418b8c-6efc-4a5d-9b35-0395abcc10d0" />

<br><br>
11. Optional: Choose the SMB Quick Share option.
12: Optional: Choose the fs01 server, and leave the Select by volume options alone.
13. Create a share named Sales, & take note of the Local and Remote paths to the share:

<img width="1000" height="657" alt="image" src="https://github.com/user-attachments/assets/8706a232-2ad0-45b4-8dc3-00082b5f71bc" />

<br><br>
14. Next & Finish the remaining Configure Share Settings.
15. You can assign custom permissions here:

<img width="966" height="657" alt="image" src="https://github.com/user-attachments/assets/61ac00d6-dd64-4e63-8a1d-9af31d834d18" />











