# Aquila CyberHack Journey ⚡

## 🔍 Searching & Filtering
> 🔍 Searching and filtering commands in Linux help you locate files, scan contents, and process text efficiently. From simple filename lookups to advanced regex searches, these tools are essential for system auditing, log analysis, and data handling.

### find — Search for Files

| Command | What It Does |
|---------|--------------|
| `find / -name "passwd"` | Find files named "passwd" anywhere |
| `find . -name "*.txt"` | Find all `.txt` files in current dir |
| `find / -type f -name "*.conf"` | Find config files |
| `find / -perm -4000` | Find SUID files (privilege escalation check) |
| `find / -user root -writable` | Find root-owned writable files |
| `find . -mtime -7` | Files modified in the last 7 days |
| `find . -size +10M` | Files larger than 10MB |

### grep — Search Inside Files

| Command | What It Does |
|---------|--------------|
| `grep "pattern" file` | Search for pattern in a file |
| `grep -i "pattern" file` | Case-insensitive search |
| `grep -r "pattern" dir/` | Recursive search in directory |
| `grep -n "pattern" file` | Show line numbers |
| `grep -v "pattern" file` | Show lines NOT matching pattern |
| `grep -l "pattern" dir/*` | List files that contain the pattern |
| `grep -E "pat1\|pat2" file` | Match multiple patterns (extended regex) |
| `egrep "pattern" file` | Extended regex search |
| `fgrep "string" file` | Fixed string search (no regex) |
| `rg "pattern" dir/` | Fast recursive search with ripgrep |

### Other Search Tools

| Command | What It Does |
|---------|--------------|
| `locate filename` | Fast file search using database | 
| `updatedb` | Update the locate database |
| `which command` | Find the path of an executable | 
| `whereis command` | Find binary, source, and man pages |
| `type command` | Show how a command would be interpreted |
| `strings file` | Extract readable text from binaries |
| `less file` + `/pattern` | Search inside paged output |
| `head file` | Show first 10 lines |
| `tail file` | Show last 10 lines |
| `sort file` | Sort lines alphabetically |
| `uniq file` | Remove duplicate lines |
| `wc file` | Count lines, words, characters |
| `cut -d: -f1 /etc/passwd` | Extract specific columns |
| `awk '{print $1}' file` | Print first column |
| `sed 's/foo/bar/g' file` | Replace text in stream |

---
<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="achiving_compression.md">Archiving & Compression</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="piping_redirection.md">Piping & Redirection</a> ➡️</div>

---
