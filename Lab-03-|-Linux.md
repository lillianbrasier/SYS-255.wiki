# Important commands
- **systemctl start {service}:** starts a service in the background
- **systemctl stop {service}:** stops a service that's running
- **shutdown now:** shuts down the server
- **ip a:** outputs all networks interfaces and their corresponding ip addresses
- **cd:** changed the directory you're currently in.
- **pwd:** prints the current path of your directory
- 

# Getting started

1. Start by swapping the network device to your LAN interface.
2. Type _nmtui_ into the terminal
3. Click enter on _Edit a connection_
4. Select your LAN interface and rename it if nessacary.
5. Navigate to _IPV4 CONFIGURATION_ and click enter on _Automatic_
6. Click enter on _Manual_ and than click _Show_ over to the right
7. Enter your computers IP configuration (don't forget to add the DNS server).
8. Select _OK_ then _Back_
9. Navigate to _Set System Hostname_ and input your hostname
10. Add an A record for your new VM's IP address in your Active Directory VM. 
