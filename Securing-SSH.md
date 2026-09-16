# Securing SSH
1. cd /etc/ssh/sshd_config.d/
2. nano 01-permitrootlogin.conf
3. Change PermitRootLogin to no
4. systemctl restart sshd

# DHCP failed login logs

**/var/log/btmp:**
* binary log file
* Only record failed login attempts
* Needs last -f /var/log/btmp to view its contents
* Entrys are minimal

**journalctl -u sshd**
* Pulls from the systemd journal
* Captures everything sshd itself decides to log
* More information per line
* plain text

