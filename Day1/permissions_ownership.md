# Aquila CyberHack Journey ⚡
## 🔒 Permissions & Ownership

> 🔒 In Linux, permissions and ownership form the backbone of security and access control. Every file and directory has an owner, a group, and a set of permissions that define who can read, write, or execute it. By managing these attributes, the system ensures that users only interact with the resources they are allowed to. Commands like `chmod`, `chown`, and `ls -l` give you the power to inspect and modify these rules, making permissions and ownership essential skills for protecting data and maintaining a secure environment.

---

### Understanding Permissions

```
-rwxr-xr--  1  kali  kali  4096  Jun 1  file.sh
 |||||||||||
 |└──┬──┘└──┬──┘└──┬──┘
 |   │      │      └── Others: r-- (read only)
 |   │      └───────── Group:  r-x (read & execute)
 |   └──────────────── Owner:  rwx (read, write, execute)
 └──────────────────── Type: - = file, d = dir, l = link
```

| Permission | Letter | Numeric |
|------------|--------|---------|
| Read       | `r`    | 4       |
| Write      | `w`    | 2       |
| Execute    | `x`    | 1       |
| None       | `-`    | 0       |

Common combos: `rwx` = 7, `rw-` = 6, `r-x` = 5, `r--` = 4, `---` = 0

---

### ls -l — Reading Permission Output
First create the file to check as follows
```bash
cd ~/Aquila-CyberHack-Journey
touch file.sh
```

```bash
ls -l file.sh
# -rw-rw-r-- 1 aquila aquila 0 Jun 29 19:13 file.sh
```

| Column | Meaning |
|--------|---------|
| `-rwxr-xr--` | File type + permissions (10 characters) |
| `1` | Number of hard links |
| `aquila` (1st) | Owner (user) |
| `aquila` (2nd) | Group |
| `0` | File size in bytes |
| `Jun 29 19:13` | Last modified date |
| `file.sh` | File name |

---

### chmod — Change Mode (Permissions)

#### Numeric (Octal) Mode

| Command | What It Does |
|---------|-------------|
| `chmod 777 file` | Everyone: rwx (⚠️ avoid — very insecure) |
| `chmod 755 file` | Owner: rwx, Group: r-x, Others: r-x |
| `chmod 644 file` | Owner: rw-, Group: r--, Others: r-- |
| `chmod 600 file` | Owner: rw-, no access for others (good for private keys) |
| `chmod 400 file` | Owner: read only (great for SSH keys) |
| `chmod 000 file` | No permissions for anyone |

#### Symbolic Mode

| Command | What It Does |
|---------|-------------|
| `chmod +x file` | Add execute for everyone |
| `chmod -x file` | Remove execute for everyone |
| `chmod u+x file` | Add execute for owner only |
| `chmod g+w file` | Add write for group |
| `chmod o-r file` | Remove read from others |
| `chmod a+r file` | Add read for all (user, group, others) |
| `chmod u=rwx,g=rx,o=r file` | Set exact permissions in one command |
| `chmod -R 755 dir/` | Apply permissions recursively to directory |

> **Tip:** `u` = user/owner, `g` = group, `o` = others, `a` = all three

---

### chown — Change Owner

| Command | What It Does | Example |
|---------|-------------|---------|
| `chown user file` | Change owner | `chown kali notes.txt` |
| `chown user:group file` | Change owner and group | `chown kali:kali notes.txt` |
| `chown :group file` | Change group only (via chown) | `chown :devs app.py` |
| `chown -R user dir/` | Change owner recursively | `chown -R kali /var/www/` |
| `chown --reference=ref file` | Copy ownership from another file | `chown --reference=ref.txt target.txt` |

---

### chgrp — Change Group

| Command | What It Does | Example |
|---------|-------------|---------|
| `chgrp group file` | Change group ownership | `chgrp developers app.py` |
| `chgrp -R group dir/` | Change group recursively | `chgrp -R www-data /var/www/` |

---

### Special Permission Bits

| Bit | Name | Numeric | Symbol | Effect |
|-----|------|---------|--------|--------|
| Setuid | SUID | 4000 | `s` on owner execute | File runs with **owner's** privileges |
| Setgid | SGID | 2000 | `s` on group execute | File runs with **group's** privileges; dirs inherit group |
| Sticky | Sticky bit | 1000 | `t` on others execute | Only file **owner** can delete in shared dirs (e.g. `/tmp`) |

```bash
# Set SUID
chmod u+s file          # symbolic
chmod 4755 file         # numeric

# Set SGID
chmod g+s dir/          # symbolic
chmod 2755 dir/         # numeric

# Set sticky bit
chmod +t /tmp           # symbolic
chmod 1777 /tmp         # numeric
```

**Spotting special bits with ls -l:**
```
-rwsr-xr-x   ← SUID set  (s in owner execute position)
-rwxr-sr-x   ← SGID set  (s in group execute position)
drwxrwxrwt   ← Sticky    (t in others execute position)
-rwSr--r--   ← SUID set but NO execute (capital S = warning)
```

> ⚠️ **Security Note:** SUID files are a common **privilege escalation** vector. Always check for them:
> ```bash
> find / -perm -4000 -type f 2>/dev/null   # Find all SUID files
> find / -perm -2000 -type f 2>/dev/null   # Find all SGID files
> ```

---

### umask — Default Permission Mask

`umask` subtracts from the default permissions assigned to new files and directories.

| Default | Type | umask `022` result |
|---------|------|--------------------|
| `666` | Files | `644` (rw-r--r--) |
| `777` | Directories | `755` (rwxr-xr-x) |

```bash
umask          # Show current umask
umask 022      # Set umask (common secure default)
umask 077      # Strict — owner only, no group/others access
```

---

### Access Control Lists (ACLs)

ACLs let you set permissions for **specific users or groups** beyond the standard owner/group/others model.

| Command | What It Does | Example |
|---------|-------------|---------|
| `getfacl file` | View ACL entries for a file | `getfacl notes.txt` |
| `setfacl -m u:user:rwx file` | Give a specific user permissions | `setfacl -m u:bob:rw notes.txt` |
| `setfacl -m g:group:rx file` | Give a specific group permissions | `setfacl -m g:devs:rx app.py` |
| `setfacl -x u:user file` | Remove a user's ACL entry | `setfacl -x u:bob notes.txt` |
| `setfacl -b file` | Remove all ACL entries | `setfacl -b notes.txt` |
| `setfacl -R -m u:user:rwx dir/` | Apply ACL recursively | `setfacl -R -m u:bob:rx /var/www/` |

---

### Extra Tools & Reference

| Command | What It Does | Example |
|---------|--------------|---------|
| `id` | Show current user and group IDs | `id` |
| `groups user` | Show groups a user belongs to | `groups kali` |
| `stat file` | Detailed file info including permissions in octal | `stat notes.txt` |
| `ls -la` | List all files with permissions (including hidden) | `ls -la /etc` |
| `ls -ld dir/` | Show directory's own permissions (not its contents) | `ls -ld /tmp` |
| `namei -l /path` | Show permissions of every component in a path | `namei -l /var/www/html` |

---

### Quick Reference — Common Permission Patterns

| Octal | Symbolic | Typical Use |
|-------|----------|-------------|
| `400` | `r--------` | SSH private keys |
| `600` | `rw-------` | Config files with secrets |
| `644` | `rw-r--r--` | Regular files, web content |
| `664` | `rw-rw-r--` | Shared project files |
| `700` | `rwx------` | Private scripts |
| `755` | `rwxr-xr-x` | Executables, public dirs |
| `777` | `rwxrwxrwx` | ⚠️ Avoid — insecure |
| `1777` | `rwxrwxrwt` | `/tmp` — shared + sticky |
| `4755` | `rwsr-xr-x` | SUID executables (e.g. `passwd`) |


---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="viewing_editing_files.md">Viewing & Editing Files</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="user_group_management.md">User & Group Management</a> ➡️</div>

---