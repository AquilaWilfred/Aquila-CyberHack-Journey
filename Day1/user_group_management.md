# Aquila CyberHack Journey ⚡
## 👤 User & Group Management
> 👥 In Linux, user and group management ensures proper access control and system organization. By creating, modifying, and assigning users and groups, administrators define who can interact with files, processes, and services. These commands are essential for maintaining both security and collaboration.

| Command | What It Does | Example |
|---------|--------------|---------|
| `whoami` | Show current username | `whoami` |
| `id` | Show user ID, group ID, and groups | `id` |
| `su username` | Switch to another user | `su root` |
| `sudo command` | Run command as root | `sudo apt update` |
| `sudo -i` | Open a root shell | `sudo -i` |
| `passwd` | Change your password | `passwd` |
| `passwd username` | Change another user's password (as root) | `sudo passwd john` |
| `adduser username` | Add a new user interactively | `sudo adduser bob` |
| `userdel username` | Delete a user | `sudo userdel bob` |
| `usermod -aG group user` | Add user to a group | `sudo usermod -aG sudo kali` |
| `groups` | Show groups the current user belongs to | `groups` |
| `groupadd groupname` | Create a new group | `sudo groupadd developers` |
| `groupdel groupname` | Delete a group | `sudo groupdel developers` |
| `chgrp group file` | Change group ownership of a file | `chgrp developers app.py` |
| `getent passwd` | List all system users | `getent passwd` |
| `getent group` | List all groups | `getent group` |
| `cat /etc/passwd` | List all system users | `cat /etc/passwd` |
| `cat /etc/shadow` | List hashed passwords (root only) | `sudo cat /etc/shadow` |

---

<div align="left">⬅️ <a href="permissions_ownership.md">Permissions & Ownership</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="process_management.md">Process Management</a> ➡️</div>

---
