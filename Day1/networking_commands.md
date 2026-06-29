# Aquila CyberHack Journey ⚡
## 🌐 Networking Commands
> 🌐 Networking commands in Linux allow you to explore connectivity, diagnose issues, and interact with remote systems. From simple pings to advanced packet captures, these tools form the backbone of system administration and ethical hacking.

| Command | What It Does | Example |
|---------|--------------|---------|
| `ifconfig` | Show/configure network interfaces (legacy) | `ifconfig` |
| `ip a` | Show all network interfaces and IPs (modern) | `ip a` |
| `ip link` | Show/manage network interfaces | `ip link` |
| `ip addr` | Show IP addresses | `ip addr` |
| `ip r` | Show routing table | `ip r` |
| `ip route add` | Add a new route | `sudo ip route add 10.0.0.0/24 via 192.168.1.1` |
| `ping host` | Test connectivity to a host | `ping google.com` |
| `ping -c 4 host` | Ping exactly 4 times | `ping -c 4 8.8.8.8` |
| `ping6 host` | Ping an IPv6 host | `ping6 ipv6.google.com` |
| `traceroute host` | Trace the path packets take to a host | `traceroute 8.8.8.8` |
| `netstat -tuln` | Show open ports and listening services | `netstat -tuln` |
| `ss -tuln` | Modern replacement for netstat | `ss -tuln` |
| `nmap host` | Scan a host for open ports | `nmap 192.168.1.1` |
| `nmap -sV host` | Scan with service/version detection | `nmap -sV 192.168.1.1` |
| `nmap -A host` | Aggressive scan (OS, scripts, traceroute) | `nmap -A 10.0.0.1` |
| `nc host port` | Test connectivity to a port | `nc 192.168.1.1 22` |
| `nc -l port` | Open a listening port | `nc -l 4444` |
| `telnet host port` | Legacy connectivity test | `telnet google.com 80` |
| `curl url` | Fetch a URL's content | `curl https://example.com` |
| `wget url` | Download a file from a URL | `wget https://example.com/file.zip` |
| `rsync src dest` | Sync files/directories over SSH | `rsync -avz /data user@host:/backup` |
| `dig domain` | DNS lookup | `dig google.com` |
| `dig +trace domain` | Trace DNS resolution path | `dig +trace google.com` |
| `nslookup domain` | Another DNS lookup tool | `nslookup google.com` |
| `whois domain` | WHOIS lookup for domain info | `whois google.com` |
| `host domain` | Simple DNS lookup | `host example.com` |
| `arp -a` | Show ARP table (IP-to-MAC mapping) | `arp -a` |
| `ethtool iface` | Show/change Ethernet settings | `ethtool eth0` |
| `iwconfig` | Show wireless network interfaces | `iwconfig` |
| `nmcli` | Manage NetworkManager connections | `nmcli dev status` |
| `tcpdump` | Capture network packets | `sudo tcpdump -i eth0` |
| `wireshark` | GUI packet analyzer | `wireshark` |
| `ssh user@host` | Connect to a remote host via SSH | `ssh kali@192.168.1.10` |
| `scp file user@host:/path` | Securely copy files over SSH | `scp file.txt kali@10.0.0.5:/tmp/` |

---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="process_management.md">Process Management</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="package_management_apt.md">Package Management (APT)</a> ➡️</div>

---
