# Important terms
1. **DHCP:** Stands for Dynamic Host Configuration Protocol and handles dynamically assigning a host an IP address
2. **config file:** plain text file that stores settings for a computer program, operating system, or hardware device.
3. **DHCP lease:** temporary assignment of an IP address
4. **DHCP scope:** A pool of IP addresses the DHCP server can assign.

# Important commands
1. Ipconfig /release
2. Ipconfig /renew

# DHCP digging (deliverable 5)
**DHCP information request:**
* **Definition:** When a client has a static/manual IP address but still requires additonal configurations it can issue a DHCPInform packet.
* **Layer:** 3
* **Server Response:** Skips DORA steps and instantly replies with a unicast DHCP ACK containing the requested network attributes. 
* **Wireshark Filter:** dhcp.option.dhcp == 8

**DHCP Relay Agent Info:**

* **Definition:** A DHCP Relay Agent intercepts a client's broadcasted DHCP Discover packet and forwards the said packet to a server in a different subnet. It appends Option 82 which tells the server exactly where the client is physically plugged in.
* **Layer:** 3
* **Relay agent IP address:** Field changes from all 0's to the IP address of the switch or router interface receiving the original request. 
* **Wireshark Filter:** dhcp.option.82

**DHCP Options:** 

* **Definition:** Provides a device with network configurations through trailing data fields that get appended to BOOTP/DHCP payload.
* **Option 53:** Tells Wireshark what packet actually is
* **Option 1:** Defines the local network segment (subnet mask)
* **Option 3:** Tells the client the IP address of its local Default Gateway
* **Option 12:** Sent by the client in Discover or Request packet to identify itself to the network.
* **Wireshark Filter:** dhcp.option.type





# Steps on how to set up DHCP server

1. **Install dhcp server:** sudo dnf install -y dhcp-server
2. **Log into root:** sudo -i
3. **Copy config file:** cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
4. **Open dhcpd.conf in text editor:** nano /etc/dhcp/dhcpd.conf
5. **Configure the DHCP server:**

<img width="692" height="301" alt="image" src="https://github.com/user-attachments/assets/2951ebeb-a981-4230-ac15-f29908fd75a2" />

<br><br>

6. **Start dhcpd:** systemctl start dhcpd
7. **enable dhcpd on reboot:** systemctl enable dhcpd
8. **Configure dhcp on firewall:** firewall-cmd --add-service=dhco --permanent
9. **Reload firewall:** firewall-cmd --reload
10. **Check for succession:** firewall-cmd --list-all
11. Go to windows server and change to DHCP in TCP/IPv4 properties
12. **Open cmd and release IP:** ipconfig /release
13. **Get new IP from DHCP server:** ipconfig /renew
