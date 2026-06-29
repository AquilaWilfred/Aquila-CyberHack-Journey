# Aquila CyberHack Journey ⚡

## ↔️ Piping & Redirection
> ↔️ Piping and redirection allow you to chain commands together and control where output and errors go. These tools are essential for automation, log handling, and combining multiple commands into powerful workflows.

---

### Piping
The `|` (pipe) sends the output of one command as input to another.

```bash
# Count lines in a file
cat /etc/passwd | wc -l

# Find running processes matching "python"
ps aux | grep python

# Show open ports sorted
netstat -tuln | sort

# View long output page by page
nmap -sV 10.0.0.1 | less

# Save output to file AND display it
ls -l | tee files.txt

# Pass piped input as arguments
cat urls.txt | xargs curl -O

# Chain multiple pipes
cat /etc/passwd | cut -d: -f1 | sort | uniq

# Count unique open ports
ss -tuln | awk '{print $5}' | cut -d: -f2 | sort | uniq -c

# Search inside compressed file without extracting
zcat file.gz | grep "error"
```

---

### Redirection

| Symbol | What It Does | Example |
|--------|--------------|---------|
| `>` | Redirect output to file (overwrites) | `ls -l > files.txt` |
| `>>` | Append output to file | `echo "note" >> journal.txt` |
| `<` | Use file as input | `sort < names.txt` |
| `2>` | Redirect errors to file | `command 2> errors.txt` |
| `2>&1` | Redirect errors to same place as output | `command > out.txt 2>&1` |
| `&>` | Redirect both stdout and stderr | `command &> all.txt` |
| `>\|` | Force overwrite even if noclobber is set | `echo hi >\| file.txt` |
| `<<< "string"` | Use a string as input (here-string) | `grep root <<< "root:x:0:0"` |
| `<< EOF` | Multi-line input redirection (here-doc) | `cat << EOF ... EOF` |
| `/dev/null` | Discard output entirely | `command > /dev/null 2>&1` |

---

### Here-Document (heredoc)
Used to pass multiple lines of input to a command.

```bash
cat << EOF
This is line one
This is line two
This is line three
EOF

# Write a multi-line file directly
cat << EOF > config.txt
host=localhost
port=8080
debug=true
EOF
```

---

### Here-String
Pass a single string as stdin to a command.

```bash
grep root <<< "root:x:0:0:/root:/bin/bash"

base64 --decode <<< "aGVsbG8="

wc -w <<< "count these words"
```

---

### tee — Split Output
`tee` writes output to both a file **and** the terminal at the same time.

```bash
# Write to file and display
ls -l | tee output.txt

# Append instead of overwrite
ls -l | tee -a output.txt

# Write to multiple files at once
nmap -sV 10.0.0.1 | tee scan1.txt scan2.txt

# Use tee with sudo to write to protected files
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

---

### xargs — Build Commands from Input
`xargs` takes piped input and passes it as arguments to another command.

```bash
# Download all URLs from a file
cat urls.txt | xargs curl -O

# Delete all .tmp files found by find
find . -name "*.tmp" | xargs rm -f

# Run command on each item with placeholder
cat hosts.txt | xargs -I {} nmap -sV {}

# Limit to 1 argument at a time
echo "a b c" | xargs -n 1 echo

# Run 4 parallel jobs
cat targets.txt | xargs -P 4 -I {} nmap {}
```

---

### Process Substitution
Treat command output as a file without creating a temp file.

```bash
# Diff output of two commands directly
diff <(ls dir1/) <(ls dir2/)

# Use command output as file input
grep "failed" <(journalctl -xe)

# Feed into a loop
while read line; do
  echo "Host: $line"
done < <(cat hosts.txt)
```

---

### Named Pipes (FIFO)
A named pipe lets two processes communicate via a file-like object.

```bash
# Create a named pipe
mkfifo mypipe

# Write to it in background
echo "hello from pipe" > mypipe &

# Read from it
cat mypipe
```

---

### /dev/null, /dev/zero, /dev/random

| Device | What It Does |
|--------|-------------|
| `/dev/null` | Discards everything written to it; returns nothing on read |
| `/dev/zero` | Returns infinite null bytes — useful for wiping files |
| `/dev/random` | Returns cryptographically secure random bytes |
| `/dev/urandom` | Like `/dev/random` but non-blocking (faster) |

```bash
# Suppress all output
command > /dev/null 2>&1

# Wipe a file with zeros
dd if=/dev/zero of=file.txt bs=1M count=10

# Generate random data
dd if=/dev/urandom of=random.bin bs=1M count=5

# Get a random password
cat /dev/urandom | tr -dc 'a-zA-Z0-9' | head -c 16
```

---

### Practical Pentest Examples

```bash
# Save nmap scan and view live
nmap -sV 10.0.0.1 | tee scan.txt | less

# Extract only open ports from nmap output
nmap -p- 10.0.0.1 | grep "open" | awk '{print $1}'

# Feed live hosts into nikto
cat hosts.txt | xargs -I {} nikto -h {}

# Suppress errors while searching for SUID files
find / -perm -4000 2>/dev/null

# Append findings to a report
nmap -sV 10.0.0.1 >> report.txt 2>/dev/null
```

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="achiving_compression.md">Archiving & Compression</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="environment_shell.md">Environment & Shell</a> ➡️</div>

---