# Aquila CyberHack Journey ⚡

> Linux uses navigation commands to explore, move, and manage the filesystem efficiently.
## 🧭 Navigation Commands


| Command | What It Does | Example |
|---------|--------------|---------|
| `pwd` | Print Working Directory — shows where you are | `pwd` → `/home/kali` |
| `ls` | List files and folders | `ls` |
| `ls -l` | Long listing — shows permissions, size, owner, date | `ls -l` |
| `ls -la` | Long listing including hidden files (starting with `.`) | `ls -la` |
| `ls -lh` | Long listing with human-readable file sizes | `ls -lh` |
| `ls -R` | Recursive listing — shows subdirectories too | `ls -R /etc` |
| `ls -t` | Sort by modification time | `ls -lt` |
| `ls -S` | Sort by file size | `ls -lS` |
| `cd` | Change Directory | `cd /etc` |
| `cd ..` | Go up one directory level | `cd ..` |
| `cd ~` | Go to your **home** directory | `cd ~` |
| `cd /` | Go to your **root** directory | `cd /` |
| `cd -` | Go back to the previous directory | `cd -` |
| `tree` | Visual directory tree (install if missing) | `tree /etc` |
| `find` | Search for files/directories | `find /etc -name passwd` |
| `locate` | Quickly find files using database (run `updatedb` first) | `locate hosts` |
| `stat` | Show detailed info about a file | `stat /etc/passwd` |
| `file` | Identify file type | `file /bin/ls` |
| `du` | Show disk usage of files/directories | `du -sh /var/log` |
| `df -h` | Show filesystem disk space usage in human readable form | `df -h` |

---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="linux_filesystem.md">Linux Filesystem</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="file_dir_management.md">File & Directory Management</a> ➡️</div>

---
