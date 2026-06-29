# Aquila CyberHack Journey ⚡
## ⚙️ Process Management
> ⚙️ In Linux, process management is about monitoring, controlling, and optimizing the programs running on your system. From viewing active processes to adjusting their priorities or terminating them, these commands give you direct control over system performance and stability.

| Command | What It Does | Example |
|---------|--------------|---------|
| `ps` | Show processes for current shell | `ps` |
| `ps aux` | Show all running processes | `ps aux` |
| `pstree` | Show processes in a tree hierarchy | `pstree` |
| `top` | Live process viewer (press `q` to quit) | `top` |
| `htop` | Enhanced live process viewer (install if needed) | `htop` |
| `uptime` | Show system uptime and load averages | `uptime` |
| `kill PID` | Kill a process by PID | `kill 1234` |
| `kill -9 PID` | Force kill a process | `kill -9 1234` |
| `killall name` | Kill all processes by name | `killall firefox` |
| `pkill name` | Kill processes matching a name pattern | `pkill python` |
| `pgrep name` | Get PID of a process by name | `pgrep ssh` |
| `nice -n value command` | Start process with priority | `nice -n 10 nano` |
| `renice priority -p PID` | Change priority of a running process | `renice 5 -p 1234` |
| `jobs` | List background jobs | `jobs` |
| `bg` | Resume a paused job in the background | `bg %1` |
| `fg` | Bring a background job to foreground | `fg %1` |
| `command &` | Run a command in the background | `nmap -sV 10.0.0.1 &` |
| `Ctrl + C` | Interrupt/kill current foreground process | — |
| `Ctrl + Z` | Pause/suspend current process | — |
| `systemctl status service` | Check service status | `systemctl status ssh` |
| `systemctl restart service` | Restart a service | `sudo systemctl restart apache2` |
| `service service action` | Legacy service management | `sudo service ssh restart` |
| `dmesg` | Show kernel messages | `dmesg | tail` |
| `strace -p PID` | Trace system calls of a process | `strace -p 1234` |
| `lsof -p PID` | List open files by process | `lsof -p 1234` |

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="user_group_management.md">User & Group Management</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="networking_commands.md">Networking Commands</a> ➡️</div>

---
