# Basic-firewall-configuration-with-ufw
Basic firewall configuration using UFW to manage and secure network traffic in Linux systems.

##  Overview
This project demonstrates how to configure a basic firewall using UFW (Uncomplicated Firewall). UFW is a simple and user-friendly tool used to manage firewall rules in Linux systems.

The project includes essential commands to allow, deny, and manage network traffic to improve system security.

##  Tools Used
- UFW (Uncomplicated Firewall)
- Linux (Ubuntu/Kali)
- Terminal / Command Line

##  What is UFW?
UFW (Uncomplicated Firewall) is a frontend for managing iptables firewall rules. It helps users:
- Control incoming and outgoing traffic
- Secure systems from unauthorized access
- Easily manage firewall rules using simple commands

##  Installation

Update system packages:
```bash
sudo apt update

Install UFW:
 sudo apt install ufw

# Basic Commands
1. Check UFW Status
 sudo ufw status
2. Enable UFW
 sudo ufw enable
3. Disable UFW
 sudo ufw disable

# Allow and Deny Rules
Allow SSH (Port 22)
 sudo ufw allow 22
Allow HTTP (Port 80)
 sudo ufw allow 80
Allow HTTPS (Port 443)
 sudo ufw allow 443
Deny a Port
 sudo ufw deny 23

# Advanced Rules
Allow Specific IP Address
 sudo ufw allow from 192.168.1.100
Deny Specific IP Address
 sudo ufw deny from 192.168.1.100
Allow Specific Port for an IP
 sudo ufw allow from 192.168.1.100 to any port 22

# Reload UFW
 sudo ufw reload

# Check Detailed Status
 sudo ufw status verbose

# Important Notes
Always allow SSH before enabling UFW to avoid getting locked out.
Use firewall rules responsibly.
Do not block essential services.

# Conclusion
This project provides a basic understanding of configuring a firewall using UFW. It is useful for beginners in cybersecurity and system administration.
