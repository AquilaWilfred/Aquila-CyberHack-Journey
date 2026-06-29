# Aquila CyberHack Journey ⚡

## 🗜️ Archiving & Compression
> 🗜️ Archiving and compression commands in Linux allow you to package files together and reduce their size for storage or transfer. From simple `.zip` archives to advanced formats like `.xz` and `.7z`, these tools are essential for backups, distribution, and efficient file management.

### tar — Tape Archive

| Command | What It Does |
|---------|--------------|
| `tar -cvf archive.tar dir/` | Create a tar archive |
| `tar -xvf archive.tar` | Extract a tar archive |
| `tar -czvf archive.tar.gz dir/` | Create a gzipped tar archive |
| `tar -xzvf archive.tar.gz` | Extract a gzipped tar archive |
| `tar -cjvf archive.tar.bz2 dir/` | Create a bzip2 tar archive |
| `tar -xjvf archive.tar.bz2` | Extract a bzip2 archive |
| `tar -tvf archive.tar` | List contents without extracting |
| `tar --exclude=dir/file` | Exclude files from archive |
| `tar --wildcards -xvf archive.tar '*.txt'` | Extract only matching files |

**Flags:** `c` = create, `x` = extract, `v` = verbose, `f` = file, `z` = gzip, `j` = bzip2

### zip / unzip / gzip

| Command | What It Does |
|---------|--------------|
| `zip archive.zip file1 file2` | Create a zip archive |
| `zip -r archive.zip dir/` | Zip a directory |
| `unzip archive.zip` | Extract a zip archive |
| `gzip filename` | Compress a file (creates `.gz`) |
| `gunzip filename.gz` | Decompress a `.gz` file |
| `zcat file.gz` | View contents of a `.gz` file |

### Other Compression Tools

| Command | What It Does |
|---------|--------------|
| `bzip2 file` | Compress a file to `.bz2` |
| `bunzip2 file.bz2` | Decompress a `.bz2` file |
| `xz file` | Compress a file to `.xz` |
| `unxz file.xz` | Decompress a `.xz` file |
| `7z a archive.7z files` | Create a `.7z` archive |
| `7z x archive.7z` | Extract a `.7z` archive |
| `rar a archive.rar files` | Create a `.rar` archive |
| `unrar x archive.rar` | Extract a `.rar` archive |

---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="system_information.md">System Information</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="searching_filtering.md">Searching & Filtering</a> ➡️</div>

---
