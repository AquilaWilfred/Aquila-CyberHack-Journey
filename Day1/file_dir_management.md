# Aquila CyberHack Journey ⚡
## 📁 File & Directory Management

> 📂 In Linux, file and directory management is the foundation of system organization. Every task — from creating new files, moving them across directories, editing their contents, or removing them when no longer needed — relies on a set of powerful commands. Mastering these commands not only helps you keep your environment clean and efficient, but also gives you precise control over how data is stored, accessed, and secured. Think of them as the tools that shape the structure of your digital workspace.


### Creating

| Command | What It Does | Example |
|---------|-------------|---------|
| `touch filename` | Create an empty file (or update its timestamp) | `touch notes.txt` |
| `mkdir dirname` | Create a new directory | `mkdir recon` |
| `mkdir -p a/b/c` | Create nested directories (parents included) | `mkdir -p projects/htb/boxes` |

### Copying & Moving

| Command | What It Does | Example |
|---------|-------------|---------|
| `cp source dest` | Copy a file | `cp notes.txt backup.txt` |
| `cp -r src/ dest/` | Copy a directory recursively | `cp -r recon/ recon_backup/` |
| `mv source dest` | Move or rename a file/directory | `mv old.txt new.txt` |

### Deleting

| Command | What It Does | Example |
|---------|-------------|---------|
| `rm filename` | Remove a file | `rm old.txt` |
| `rm -r dirname` | Remove a directory and its contents | `rm -r temp/` |
| `rm -rf dirname` | Force remove without prompts (⚠️ use carefully) | `rm -rf /tmp/junk/` |
| `rmdir dirname` | Remove an empty directory only | `rmdir empty_folder` |

### Linking

| Command | What It Does | Example |
|---------|-------------|---------|
| `ln -s target link` | Create a symbolic (soft) link | `ln -s /usr/bin/python3 python` |
| `ln target link` | Create a hard link | `ln file.txt hardlink.txt` |

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="navigation_commands.md">Navigation Commands</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="viewing_editing_files.md">Viewing & Editing Files</a> ➡️</div>

---