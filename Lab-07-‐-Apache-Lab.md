
# Lab Steps for Apache
1. Sign in as champuser
2. Add a user: sudo adduser username
3. Set a password for the user: sudo adduser username
4. Add user to the wheel: sudo usermod -aG wheel username
5. Logout and sign back in as the new user
6. Type sudo nmtui into the terminal
7. Set a hostname, configure an IP, set a DNS server, and add the domain. 
8. Add an A record for your new server in AD DNS
9. Type sudo -i
10. Navigate to cd /etc/ssh/sshd_config.d and into 01-permitrootlogin.conf with nano
11. Change PermitRootLogin to no
12. Restart sshd: systemctl restart sshd
13. **Add http and https as services to firewall:** sudo firewall-cmd --add-service=http --add-service=https --permanent
14. Double check: firewall-cmd --list-all
15. Update system: sudo dnf update -y
16. Install httpd: sudo dnf install httpd -y

