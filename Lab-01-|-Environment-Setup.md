## **Setting up a middleman (firewall/router)**
- **Purpose:** acts as a middleman between a WAN and a LAN. This in turn allows each of us to have our own separate networks and avoids issues of duplicate IP addresses between students.
- **Structure:** This firewall/router has multiple interfaces, each with its own unique IP. From the LAN and WAN's prospective, these are default gateways. The firewall/router needs a designated route for the IP’s of both the LAN and WAN. This way, when it receives traffic from either end it will know where to route it. In a real world scenario the configured WAN interface of each student's firewall/router would most likely get plugged into a switch which is then plugged into the holder of another IP that is acting as the WAN.


## **Configuring the hardware**
- **Network Devices in Proxmox:** Proxmox allows its users to handle all resources, including the hardware, virtually. When setting up a firewall/router, two network cables are needed in order for the packets to actually transfer. This can be done in the hardware section of a designated VM. The network devices that can be configured are just called 'network devices' in proxmox. You add or select an existing network device and change the designated setting to your liking: Bridge, Model, VLAN Tag, Mac Address, Firewall (yes/no). 
<img width="424" height="332" alt="image" src="https://github.com/user-attachments/assets/87207a88-4fa8-4136-80aa-a589f207a153" />

<br><br>
**MAC address of my WAN:** BC:24:11:89:0D:26

**MAC address of my LAN:** BC:24:11:0D:33:7C

## **Configuring the WAN/LAN inside our VM**
- The VM won't know where to route our WAN/LAN traffic unless we configure it to do so. At startup our firewall/router has either missing or default network configurations for the cables we added on the hardware side. 

### Step 1: Assigning Interfaces
- The corresponding numeric value on the hardware side (net0, net1) needs to match the configurations we assign for our LAN/WAN. For example, if we selected the WAN for net0 as our bridge then we need to ensure the configurations we set on net0 inside the VM match to create a proper route for our WAN cable. 

**1. Startup:**
    - When the VM first starts up you will be asked to enter the name of the WAN and LAN. In this lab, the WAN and LAN were em0 and em1. Every OS has a different set of names it will use (e.g. Linux uses eth0). 

<img width="648" height="267" alt="image" src="https://github.com/user-attachments/assets/9406c190-d58d-463a-b5ec-60a65af6d6fa" />
<br><br>

**-  Reassigning Network interfaces:**

