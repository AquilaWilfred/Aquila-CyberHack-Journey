# Aquila CyberHack Journey ⚡
## 👁️ Viewing & Editing Files
> ✍️ In Linux, viewing and editing files is at the heart of working with the system. Whether you’re inspecting configuration files, checking logs, or writing scripts, you need reliable tools to read and modify text. Commands like `cat`, `less`, and `head` let you quickly view file contents, while editors such as `nano`, `vim`, and `code` (VS Code) provide powerful environments for making changes. Mastering these tools ensures you can not only see what’s inside your files but also shape them to control how your system behaves.


### Viewing

| Command | What It Does | Example |
|---------|-------------|---------|
| `cat filename` | Print entire file to terminal | `cat /etc/passwd` |
| `less filename` | Scroll through a file (press `q` to quit) | `less /var/log/syslog` |
| `more filename` | Like less but only scrolls forward | `more config.txt` |
| `head filename` | Show first 10 lines of a file | `head /etc/passwd` |
| `head -n 20 file` | Show first 20 lines | `head -n 20 log.txt` |
| `tail filename` | Show last 10 lines of a file | `tail /var/log/auth.log` |
| `tail -f filename` | Follow a file in real-time (great for logs) | `tail -f /var/log/syslog` |
| `wc -l filename` | Count lines in a file | `wc -l wordlist.txt` |
| `file filename` | Detect the type of a file | `file binary_file` |

### Text Editors

| Tool | How to Open | Notes |
|------|-------------|-------|
| `nano` | `nano filename` | Beginner-friendly, shortcuts shown at bottom |
| `vi` / `vim` | `vim filename` | Powerful; press `i` to insert, `:wq` to save & quit, `:q!` to quit without saving |
| `gedit` | `gedit filename` | GUI text editor (if desktop is available) |

---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="file_dir_management.md">File & Directory Management</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="permissions_ownership.md">Permissions & Ownership</a> ➡️</div>

---