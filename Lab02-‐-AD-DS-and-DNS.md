# Important concepts
* **DNS**: Doman Name System. Is used to resolve domain names to IP addresses.
* **Active Directory**: A directory service that can be managed and changed in real time. 
* **Server Manager**: A management tool that allows people to configure, monitor, and manage both local and remote servers.
* **Forest**: Holds all domains, users, computers, and security settings.
* **Domain Controller**: Holds a copy of the AD database.
* **Domain Administrator**: Have power over everything within an AD domain.
* **Local Administrator**: Have power over everything within a singular installed OS.

# How to add ADDS
- To add Active Directory Domain Services start by selecting _manage_ in the top right corner of Server Manager before selected _Add Roles and Features_

<img width="325" height="217" alt="image" src="https://github.com/user-attachments/assets/67d8c449-56f0-4d24-bbbf-eb7c0ea2fd49" />

<br><br>

- Once you get to the _Server Roles_ section make sure to select _Active Directory Domain Services_

<img width="672" height="472" alt="image" src="https://github.com/user-attachments/assets/fc5de51f-3598-439c-8344-d0c86221882b" />

<br><br>

- Choose the restart destination server option, and select yes on the confirmation dialog.

# How to promote a server to a domain controller

- Select the warning sign in the top right corner of the _Server Manager_. Select _Promote this server to a domain controller._

<img width="456" height="426" alt="image" src="https://github.com/user-attachments/assets/73bcada5-a123-4814-96ef-ce349029c67e" />

<br><br>

- Select _Add a new forest_ and set up your root domain name.

<br><br>

- Enter a DSRM password.

<br><br>

- Let the computer reboot if needed.


### Adding a DNS record

- Type DNS in the search bar to open DNS Manager. 

<br><br>

- From the DNS Manager, select New Host (A or AAAA name)

<img width="572" height="402" alt="image" src="https://github.com/user-attachments/assets/3cbeeceb-f714-4e35-b1d9-e75ec953605b" />

<br><br>

- Set up the Host, FQDN, and IP address. Select Create associated pointer (PTR) record. 

<img width="702" height="410" alt="image" src="https://github.com/user-attachments/assets/8d79fd1a-1e54-4c7b-847b-118cd7088889" />

<br><br>

- Set up a reverse primary lookup by selecting the New Zone option after right clicking Reverse Lookup Zone

- Type in the network ID and create it. After ensure that all A records have the Update associated pointer (PTR) record selected.

# Creating New Users

- Select the Active Directory Users and Computers option from the menu

<img width="976" height="535" alt="image" src="https://github.com/user-attachments/assets/e072520a-2530-4ee0-8f13-9f354cd61139" />

<br><br>

- Create a new user

<img width="940" height="667" alt="image" src="https://github.com/user-attachments/assets/19b20732-4e86-493c-9bcb-218288275cde" />

- If the user needs administrative permissions right click the user and select Add to a group...

<img width="422" height="540" alt="image" src="https://github.com/user-attachments/assets/088ce95e-ba67-4156-92b0-e6efa4fa4849" />

- Type in the name of the group: Domain Admins

# Adding wks01 to the domain

- Start by opening up the IPv4 network configurations for the wks01 VM. Change the DNS server to the IP address of the Active Directory VM.  

- Head to control panel > System and Security > System > Advanced System Settings.

- Select _Change_ on _Computer Name_.

- At the bottom select _Domain_ and type in the name.

- Enter the domain name and password


 # Troubleshooting

- I still couldn't access resources on the web browser on my wks01 VM even after successfully creating my ADDS environment. I had to disable DNSSEC in my pfsense web configurator.  





