# Aquila CyberHack Journey ⚡

## 📦 Package Management (APT)
> 📦 In Kali (Debian-based), package management ensures your system stays updated, secure, and equipped with the tools you need. The `apt` system provides simple commands for installing, upgrading, and removing software, while `dpkg` handles lower-level package operations. Mastering these commands is essential for maintaining a clean and efficient hacking lab.

| Command | What It Does |
|---------|--------------|
| `sudo apt update` | Refresh the list of available packages |
| `sudo apt upgrade` | Upgrade all installed packages |
| `sudo apt full-upgrade` | Full upgrade (may remove/add packages) |
| `sudo apt install <pkg>` | Install a package |
| `sudo apt remove <pkg>` | Remove a package (keeps config files) |
| `sudo apt purge <pkg>` | Remove package and its config files |
| `sudo apt autoremove` | Remove unused dependency packages |
| `apt search <term>` | Search for a package |
| `apt show <pkg>` | Show details about a package |
| `apt list --installed` | List all installed packages |
| `apt-get install <pkg>` | Legacy install command |
| `apt-cache search <term>` | Search package metadata |
| `apt-mark hold <pkg>` | Prevent a package from upgrading |
| `apt-mark unhold <pkg>` | Allow package upgrades again |
| `apt-file search <file>` | Find which package provides a file |
| `dpkg -i file.deb` | Install a local `.deb` file |
| `dpkg -r <pkg>` | Remove a package (dpkg level) |
| `dpkg -l` | List all installed packages (dpkg level) |
| `dpkg -L <pkg>` | List files installed by a package |
| `dpkg -S <file>` | Find which package owns a file |
| `snap install <pkg>` | Install a snap package |
| `flatpak install <pkg>` | Install a flatpak package |

### Kali Tool Metapackages

| Package | Contents |
|---------|----------|
| `kali-linux-default` | Core tools (~600MB) |
| `kali-linux-large` | Extended toolset (~9GB) |
| `kali-linux-everything` | All available tools (~20GB) |
| `kali-tools-web` | Web application testing tools |
| `kali-tools-wireless` | Wireless attack tools |
| `kali-tools-forensics` | Digital forensics tools |
| `kali-tools-exploitation` | Exploitation frameworks |

---

<!-- <figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure> -->

<!-- --- -->

<div align="left">⬅️ <a href="networking_commands.md">Networking Commands</a></div>
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="system_information.md">System Information</a> ➡️</div>

---
