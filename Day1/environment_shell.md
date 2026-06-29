# Aquila CyberHack Journey ⚡

## 🐚 Environment & Shell
> 🐚 Environment and shell commands define how your Linux system behaves. By managing variables, shortcuts, and aliases, you can customize your workflow, automate tasks, and make the shell truly yours.

---

### Variables

| Command | What It Does | Example |
|---------|--------------|---------|
| `echo $VAR` | Print the value of a variable | `echo $HOME` |
| `export VAR=value` | Set an environment variable | `export PATH=$PATH:/opt/tool` |
| `env` | List all environment variables | `env` |
| `printenv VAR` | Print a specific env variable | `printenv PATH` |
| `unset VAR` | Remove a variable | `unset MYVAR` |
| `set` | Show all shell variables and functions | `set` |
| `export -p` | List all exported variables | `export -p` |

---

### Useful Environment Variables

| Variable | Contains |
|----------|----------|
| `$HOME` | Your home directory path |
| `$PATH` | Directories searched for commands |
| `$USER` | Current username |
| `$SHELL` | Path to current shell |
| `$PWD` | Current working directory |
| `$TERM` | Terminal type |
| `$?` | Exit status of last command |
| `$$` | PID of current shell |

---

### Shell Shortcuts

| Shortcut | What It Does |
|----------|--------------|
| `Ctrl + C` | Kill current process |
| `Ctrl + Z` | Suspend current process |
| `Ctrl + D` | Exit shell / end of input |
| `Ctrl + L` | Clear the terminal screen |
| `Ctrl + A` | Move cursor to beginning of line |
| `Ctrl + E` | Move cursor to end of line |
| `Ctrl + R` | Reverse search command history |
| `!!` | Repeat last command |
| `!string` | Repeat last command starting with "string" |
| `history` | Show command history |
| `Tab` | Autocomplete file/command names |
| `Tab Tab` | Show all possible completions |

---

### Aliases

```bash
# Create a shortcut for a command
alias ll='ls -la'
alias update='sudo apt update && sudo apt full-upgrade -y'
alias ports='netstat -tuln'

# Add to ~/.bashrc to make permanent
echo "alias ll='ls -la'" >> ~/.bashrc
source ~/.bashrc  # Reload without restarting
```

---

### Shell & Profile Management

| Command | What It Does | Example |
|---------|--------------|---------|
| `bash --version` | Show shell version | `bash --version` |
| `shopt` | Configure shell options | `shopt -s histappend` |
| `source file` | Reload a file into current shell | `source ~/.bashrc` |
| `chsh -s /bin/zsh` | Change default login shell | `chsh -s /bin/zsh` |

**Profile Files:**
- `~/.bashrc` → User shell config
- `~/.profile` → User environment settings
- `/etc/profile` → System-wide environment settings

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="piping_redirection.md">Piping & Redirection</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="kali_specific_tips.md">Kali-Specific Tips</a> ➡️</div>

---