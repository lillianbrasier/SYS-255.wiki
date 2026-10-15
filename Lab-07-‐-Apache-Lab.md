# **Important concepts** 
1. **Linux Domain Join:** The process of connecting a Linux server to a domain. 
2. **php:** open-source, free, scripting language for a server. Used to develop web pages. 
3. **httpd:** runs on a web server and can process HTTP/HTTPS requests.

# **Steps for deliverable 8 & 9**
1. **Linux Domain Join steps:** 23-24
2. **Apache installation steps:** 15-18
3. **Firewall configuration steps:** 13-14

# **Lab Steps for Apache lab**
1. Sign in as champuser
2. **Add a user:** sudo adduser username
3. **Set a password for the user:** sudo adduser username
4. **Add user to the wheel:** sudo usermod -aG wheel username
5. Logout and sign back in as the new user
6. Type sudo nmtui into the terminal
7. Set a hostname, configure an IP, set a DNS server, and add the domain. 
8. Add an A record for your new server in AD DNS
9. Type sudo -i
10. Navigate to cd /etc/ssh/sshd_config.d and into 01-permitrootlogin.conf with nano
11. Change PermitRootLogin to no
12. **Restart sshd:** systemctl restart sshd
13. **Add http and https as services to firewall:** sudo firewall-cmd --add-service=http --add-service=https --permanent
14. **Double check:** firewall-cmd --list-all
15. **Update system:** sudo dnf update -y
16. **Install httpd:** sudo dnf install httpd -y
17. **Start httpd:** sudo systemctl start httpd
18. **Enable httpd:** sudo systemctl enable httpd
19. On wsk VM navigate to http://apache-server-hostname
20. **Add a new file to webpage:** sudo nano /var/www/html/index.html
21. Restart httpd: sudo systemctl restart httpd
22. **Add a php file:** sudo nano /var/www/html/index.php
23. **Install realmd:** sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd
24. **Join the AD domain:** Sudo realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL

