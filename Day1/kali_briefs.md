# 🐉 Kali Linux basics
# Aquila CyberHack Journey ⚡
### Linux Basics, Commands & Reference Guide

> **Legal Reminder:** Only test systems you own or have explicit written permission to access. Unauthorized use is illegal.

---

## 📔 My Journal Entries
 
Use this section to track your progress, notes, and takeaways.
 
---

### Entry Template
 
```
Date: ____________________
Topic: ___________________
Lab / Machine: ___________
 
What I learned:
-
 
Commands I used:
-
 
Issues I ran into:
-
 
How I solved them:
-
 
Notes for next time:
-
```
 
---

### Entry 1 — Getting Started
 
**Date:** 29 June 2026  
**Topic:** Linux Basics & Networking Commands  
**Lab / Machine:** Kali Linux (physical machine)
 
**What I learned:**
- Navigating files and directories (`ls`, `cd`, `pwd`).  
- Viewing and editing files (`cat`, `less`, `nano`).  
- Permissions and ownership basics (`chmod`, `chown`, `ls -l`).  
- User and group management (`whoami`, `id`, `adduser`, `groups`).  
- Process management (`ps`, `top`, `kill`, `jobs`, `fg`, `bg`).  
- Networking fundamentals (`ping`, `traceroute`, `ss`, `nmap`).  
- Package management with `apt` and `dpkg`.  
- System information commands (`uname`, `df`, `free`, `lscpu`).  
- Archiving & compression (`tar`, `zip`, `gzip`).  
- Searching & filtering (`find`, `grep`, `locate`).  
- Piping & redirection (`|`, `>`, `>>`, `tee`, `xargs`).  
- Environment & shell basics (variables, aliases, `.bashrc`).  
- Kali-specific tips (service management, tool locations, Metasploit, Nmap).  

**Commands I used:**
- `ls -la`, `cd /etc`, `pwd`  
- `cat /etc/passwd`, `nano notes.md`  
- `chmod 644 file.txt`, `chown kali:kali file.txt`  
- `whoami`, `id`, `groups`  
- `ps aux`, `top`, `kill -9 PID`  
- `ping -c 4 8.8.8.8`, `traceroute google.com`, `nmap -sV localhost`  
- `sudo apt update && sudo apt upgrade`  
- `uname -a`, `df -h`, `free -h`  
- `tar -czvf backup.tar.gz ~/Documents`  
- `find / -name "*.conf"`, `grep -i "root" /etc/passwd`  
- `cat /etc/passwd | wc -l`, `ls -l | tee files.txt`  
- `export PATH=$PATH:/opt/tools`, `alias ll='ls -la'`  
- `sudo systemctl start ssh`, `msfconsole`  

**Issues I ran into:**
- Forgot to use `sudo` for some commands.  
- Confused between `netstat` and `ss`.  
- Accidentally overwrote a file with `>` instead of appending with `>>`.  

**How I solved them:**
- Re-ran commands with `sudo`.  
- Practiced `ss -tuln` as modern replacement for `netstat`.  
- Learned to double-check redirection operators before running.  

**Notes for next time:**
- Explore more advanced `nmap` options (scripts, OS detection).  
- Practice `awk` and `sed` for filtering text.  
- Document commands daily in Markdown with screenshots.  
- Begin Day 2 with deeper focus on **network reconnaissance**.  

---

### Entry 2 — Reconnaissance (Planned)

**Date:** 30 June 2026  
**Topic:** Network Reconnaissance & Scanning  
**Lab / Machine:** Kali Linux (physical machine)

**What I plan to learn:**
- Advanced `nmap` scanning (service detection, OS fingerprinting).  
- Banner grabbing with `nc` and `curl`.  
- Using `searchsploit` to find vulnerabilities.  
- Practicing ping sweeps and subnet scanning.  

**Notes for next time:**
- Save all scan outputs into files for documentation.  
- Compare results between `nmap -F`, `nmap -p-`, and `nmap -A`.  
- Begin exploring Metasploit auxiliary modules for recon.  

---

*(Add more entries as you go)*

---

## 📚 Resources & References
 
| Resource | URL |
|----------|-----|
| Kali Linux Docs | https://www.kali.org/docs/ |
| TryHackMe | https://tryhackme.com |
| HackTheBox | https://hackthebox.com |
| OverTheWire (Wargames) | https://overthewire.org |
| GTFOBins (Linux Privesc) | https://gtfobins.github.io |
| ExplainShell | https://explainshell.com |
| Linux Man Pages | https://man7.org/linux/man-pages/ |
| PentestMonkey Cheatsheets | https://pentestmonkey.net |
 
---
*Happy hacking — legally and ethically! 🐉*

---
```
╔══════════════════════════════════════════════════════════════╗
║                                                              ║
║              ✦  E N D   O F   D A Y   1  ✦                   ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```