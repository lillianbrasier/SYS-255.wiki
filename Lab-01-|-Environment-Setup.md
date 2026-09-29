# **Important concepts**
1. **Default Gateway:** How devices know where to send traffic to other networks, or the internet. 
2. **Hostname:** a unique name that defines a device on a network. 
3. **DNS**: stands for domain name system and is in charge of resolving domain names to IP addresses. DNS goes through a process where a recursive resolver will ask a bunch of servers if it knows the IP for a requested domain. These servers are as follows: root hint server, TLS server, authoritative name server. 

# **Setting up a middleman (firewall/router)**
- **Purpose:** acts as a middleman between a WAN and a LAN. This in turn allows each of us to have our own separate networks and avoids issues of duplicate IP addresses between students.
- **Structure:** This firewall/router has multiple interfaces, each with its own unique IP. From the LAN and WAN's prospective, these are default gateways. The firewall/router needs a designated route for the IP’s of both the LAN and WAN. This way, when it receives traffic from either end it will know where to route it. In a real world scenario the configured WAN interface of each student's firewall/router would most likely get plugged into a switch which is then plugged into the holder of another IP that is acting as the WAN.

# **Configuring the hardware**
- **Network Devices in Proxmox:** Proxmox allows its users to handle all resources, including the hardware, virtually. When setting up a firewall/router, two network cables are needed in order for the packets to actually transfer. This can be done in the hardware section of a designated VM. The network devices that can be configured are just called 'network devices' in proxmox. You add or select an existing network device and change the designated setting to your liking: Bridge, Model, VLAN Tag, Mac Address, Firewall (yes/no). 
<img width="424" height="332" alt="image" src="https://github.com/user-attachments/assets/87207a88-4fa8-4136-80aa-a589f207a153" />

<br><br>
**MAC address of my WAN:** BC:24:11:89:0D:26

**MAC address of my LAN:** BC:24:11:0D:33:7C

# **Configuring the WAN/LAN inside our VM**
- The VM won't know where to route our WAN/LAN traffic unless we configure it to do so. At startup our firewall/router has either missing or default network configurations for the cables we added on the hardware side. 

## Step 1 WAN IP: Assigning Interfaces
- The corresponding numeric value on the hardware side (net0, net1) needs to match the configurations we assign for our LAN/WAN. For example, if we selected the WAN for net0 as our bridge then we need to ensure the configurations we set on net0 inside the VM match to create a proper route for our WAN cable. 

### **Startup Prompt:**
- When the VM first starts up you will be asked to enter the name of the WAN and LAN. In this lab, the WAN and LAN were em0 and em1. Every OS has a different set of names it will use (e.g. Linux uses eth0). 

<img width="648" height="267" alt="image" src="https://github.com/user-attachments/assets/9406c190-d58d-463a-b5ec-60a65af6d6fa" />
<br><br>

### **Assigning Network Interfaces Manually:**
- Start by selecting option 1, assign interfaces:

<img width="760" height="327" alt="image" src="https://github.com/user-attachments/assets/30063a92-8296-42bd-b62c-4d530c3f2b3d" />
<br><br>

- You will be prompted to configure a VLAN. After, you will be able to enter the names of the WAN and LAN as shown under **Startup Prompt**.

## Step 2 WAN IP: Setting up interface IP addresses

- **Select option 2:** this will allow us the ability to change the default IP addresses of our WAN and LAN.

<img width="402" height="286" alt="image" src="https://github.com/user-attachments/assets/26df5efe-cac8-4bdc-83e0-8e297a72137f" />

<br><br>

- **Configuring our WAN with our WAN IP:** start by selecting option 1, our WAN. Next, type 'n' to avoid DHCP taking over and assigning its own IP. Now, type in the IP of your WAN. Be sure to include the subnet at the end of the IP. 

<img width="699" height="198" alt="image" src="https://github.com/user-attachments/assets/a6a81151-e9e3-43c3-a140-6862e6edeccc" />

<br><br>

- **Ipv4 upstream gateway:** This is what our firewall/router's WAN will connect to next to route data. 

<img width="692" height="113" alt="image" src="https://github.com/user-attachments/assets/e1679423-3b64-4b4f-bf6a-688d19cdb1e4" />

<br><br>

- **Ipv6:** When prompted to use IPv6 just select no to DHCP and 'enter' to bypass configuring a Ipv6 address for your WAN. 

<img width="645" height="102" alt="image" src="https://github.com/user-attachments/assets/33e44a30-ac5a-4932-8756-48305f667be8" />

<br><br>

- **DHCP, HTTP, and webConfigurator:** Select no when prompted to enable any of these.

<img width="837" height="88" alt="image" src="https://github.com/user-attachments/assets/2aeba099-a7dc-4955-af54-0db17ff43df6" />

<br><br>

## **Step 1 LAN IP: configuring the IP of the LAN**

- **Confuring the LAN IP:** start by selecting option 2. Next, make sure you don't enable DHCP. Now, type in your LAN IP and subnet mask.

<img width="705" height="272" alt="image" src="https://github.com/user-attachments/assets/6fe3617d-3d19-4758-acc5-5df02453f31a" />

<br><br>

- **Last step:** Don't enable or configure any other options you're prompted with.

# **Windows Client - wks01**
- We need to adjust our proxmox configurations so that we're actually on the LAN segment we just created. We will do this on our wks01 VM. We can do this is the hardware section.

<img width="737" height="223" alt="image" src="https://github.com/user-attachments/assets/9cd5a4c0-9b45-4349-8e2c-5df2df48e338" />

<br><br>

- Power on your VM. Its a windows environment so open file explorer, select 'This PC' and then 'properties'. 

<img width="682" height="446" alt="image" src="https://github.com/user-attachments/assets/79ec81eb-13e4-45aa-973a-80e784b6501b" />

<br><br>

- Select 'rename this PC' and type wks01-yourfirstname.

<img width="450" height="303" alt="image" src="https://github.com/user-attachments/assets/fdac6ca3-7707-4394-9464-919121ac1847" />

<br><br>

- Now, create your own user account and configure the proper TCP/IP settings

<img width="400" height="475" alt="image" src="https://github.com/user-attachments/assets/dc00698b-e99a-4610-82ee-b593721ffcdd" />

<br><br>

- Navigate to the default gateway IP. We want to adjust our firewall/router setting to allow network connection. 

<img width="572" height="365" alt="image" src="https://github.com/user-attachments/assets/9e17d8b1-22d7-4531-a7a5-3ca08753c2bc" />

<br><br>

- Now, you can change the setting to allow traffic from private IP's which allows access to the internet. 
1. Interfaces
2. Click on WAN
3. Scroll down to the Reserved Networks section
4. Uncheck Block private networks and loopback addresses



