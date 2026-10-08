# Lab’s topics
1. **Group Policy Object (GPO):** A collection of configuration settings, security rules, etc
2. **File Server Resource Manager:** A Windows Server role that helps control what kind of files are stored on a network and how much space users can consume. 
3. **RSAT:** Tools that lets people like IT admins manage Window Server roles and features from a local Windows computer directly. This in tern eliminates the need to physically log into thar said windows device or use remote desktop to change settings. According to Microsoft Learn some features include Active Directory, DNS Server, DHCP Server, and Group Policy Management.
4. **OU Structure:** A hierarchical structure that is used for management over groups, users, computers, etc. 
5. **Alice & Bob:** They were created in 1978 by Ron Rivest, Adi Shamir, and Leonard Adleman. They were on their foundational paper on RSA public key cryptography. 

#  Group Policy Map Drive
1. Open the Group Policy Management Console (gpmc.msc)
2. Right click the Organizational Unit containing users and select Create a GPO in this domain
3. Name the GPO
4. Right click on the new GPO and select Edit
5. Navigate to: User Configuration > Preferences > Windows Settings > Drive Maps
6. Right click Drive Maps, select New, and choose Mapped Drive
7. Under the General tab change Action to Update, Location to desired location, Check Reconnect, and choose a drive letter.
8. Click the Common tab
9. Check the box for Item-level targeting and click the Targeting... button
10. In the Targeting Editor window click New Item and select Security Group
11. Next to the Group field type the group name and click OK.
12. Use gpupdate /force on Windows VM
13. Do net use S: /delete
14. Do net use S: \\FS01-lillian\Sales
15. gpupdate /force again

# Lab Steps

Github link: https://github.com/lillianbrasier/SYS-255/wiki/Lab-06-%E2%80%90-Server-Core---Remote-Administrator-Tools 