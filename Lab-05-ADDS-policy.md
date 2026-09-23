# Important commands
* gpupdate /force
* gpresult /scope computer /r

# Steps to complete the lab
1. Open up Active Directory Users and Computers by clicking 'tools' in the top right corner in server manager
2. Right click your domain then select 'new' and 'Organizational Unit'
<img width="601" height="435" alt="image" src="https://github.com/user-attachments/assets/ba3632fb-5a46-4076-b86e-154c4d405133" />

3. Create 3 more sub organizational units inside the main one
4. Create 3 users inside the Accounts OU: Alice, Bob, and Charlie
5. Drag WKS01 from the yourname.local\Computers Folder to the SYS255\Computers OU.
6. Within the SYS255\Groups OU, add a global security group called custom-desktop with users Alice and Bob as members.
7. Create a group policy by clicking tools and Group Policy Management in the top right corner of Server Manager
8. Select the SYS255 OU and create a new group policy object (GPO) called sys255-desktop
<img width="632" height="327" alt="image" src="https://github.com/user-attachments/assets/2e86d0f6-02c2-4fb0-93b6-463a6327bfcd" />

9. Click on the created group policy
10. Add the custom-desktop group created earlier to the Security Filter
11. Remove Authenticated Users from the Security Filter.  
12. Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)
<img width="530" height="675" alt="image" src="https://github.com/user-attachments/assets/52082862-84e3-4b72-bdb9-c2c357ed9888" />
13. Right click on the object sys255-desktop and select Edit.
14. You can change desktop policies here:
<img width="862" height="416" alt="image" src="https://github.com/user-attachments/assets/abdd4d2d-10f4-4c3c-a316-ab8171031b1f" />

15. You can change security policies here:
<img width="817" height="457" alt="image" src="https://github.com/user-attachments/assets/01a92a55-b7ca-46be-bdab-6f1f9bfffa9e" />

