# Aquila CyberHack Journey ⚡

## 🐉 Kali-Specific Tips
> 🐉 Kali Linux is tailored for penetration testing and security auditing. These tips cover service management, tool locations, and quick references for commonly used frameworks and scanners.

### Service Management (systemd)

| Command | What It Does |
|---------|--------------|
| `sudo systemctl start ssh` | Start the SSH service |
| `sudo systemctl stop ssh` | Stop the SSH service |
| `sudo systemctl enable ssh` | Enable SSH on boot |
| `sudo systemctl status ssh` | Check SSH service status |
| `sudo service apache2 start` | Start Apache web server |
| `sudo service postgresql start` | Start PostgreSQL (used by Metasploit) |
| `service --status-all` | List all services and their status |

### Common Tool Locations

| Tool | Location |
|------|----------|
| Wordlists | `/usr/share/wordlists/` |
| Rockyou wordlist | `/usr/share/wordlists/rockyou.txt.gz` |
| Nmap scripts | `/usr/share/nmap/scripts/` |
| Metasploit | `msfconsole` |
| Burp Suite | `burpsuite` |
| Wireshark | `wireshark` |
| Nikto | `nikto -h <target>` |
| SQLmap | `sqlmap -u <url>` |
| Hydra | `hydra` |
| John the Ripper | `john` |
| Hashcat | `hashcat` |
| Aircrack-ng | `aircrack-ng` |
| Social Engineering Toolkit | `setoolkit` |
| Searchsploit | `searchsploit` |

### Metasploit Quick Start

```bash
sudo msfdb init       # Initialize the database
msfconsole            # Launch Metasploit
msf6> search <term>   # Search for modules
msf6> use <module>    # Use a module
msf6> info            # Show module info
msf6> show options    # Show required options
msf6> set RHOSTS <IP> # Set target IP
msf6> run             # Execute
```

### Network Scanning Quick Reference

```bash
# Basic ping sweep (find live hosts)
nmap -sn 192.168.1.0/24

# Quick port scan
nmap -F 192.168.1.1

# Full port scan
nmap -p- 192.168.1.1

# Service version detection
nmap -sV -p 22,80,443 192.168.1.1

# OS detection + scripts + traceroute
nmap -A 192.168.1.1

# Save output to file
nmap -sV 192.168.1.1 -oN scan_results.txt
```

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="environment_shell.md">Environment & Shell</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="kali_briefs.md">Recap</a> ➡️</div>

---