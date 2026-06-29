# Aquila CyberHack Journey ⚡

The Linux filesystem is organized as a single inverted tree structure, starting at the **root directory /**. Every file, directory, device, and process is represented as part of this hierarchy.

## 📂 The Linux Filesystem

Linux uses a single unified directory tree starting from `/` (root).
| Directory | Purpose |
|-----------|---------|
| `/` | Root of the entire filesystem — starting point of everything |
| `/home` | User home directories (e.g., `/home/kali`) |
| `/root` | Home directory for the root superuser |
| `/etc` | System configuration files (network, services, users) |
| `/bin` | Essential user binaries (e.g., `ls`, `cp`, `mv`) |
| `/sbin` | System binaries (administrative commands for root) |
| `/usr` | User programs, libraries, and documentation |
| `/var` | Variable data — logs, caches, databases, mail |
| `/tmp` | Temporary files (often cleared on reboot) |
| `/opt` | Optional/third-party software packages |
| `/proc` | Virtual filesystem — live kernel and process info |
| `/dev` | Device files (disks, USBs, terminals, pseudo-devices) |
| `/mnt` | Temporary mount point for external filesystems |
| `/media` | Auto-mount point for removable drives (USB, CD/DVD) |
| `/lib`, `/lib32`, `/lib64` | Shared libraries needed by binaries (different architectures) |
| `/boot` | Bootloader files and kernel images (`vmlinuz`, `initrd.img`) |
| `/lost+found` | Recovered files after filesystem errors (per partition) |
| `/run` | Runtime data (PID files, sockets, system state) |
| `/srv` | Data for services (e.g., web, FTP) |
| `/sys` | Virtual filesystem exposing kernel/device info |
| `initrd.img`, `vmlinuz` | Kernel/initramfs images used during boot |


---
<figure>
  <img src="../Pictures/filesystem.png" alt="Linux Filesystem Screenshot">
  <figcaption>Figure 1: Output of `ls -a /` showing the Linux root filesystem.</figcaption>
</figure>

---
<!-- <div align="left">⬅️ <a href="linux_filesystem.md">Linux Filesystem</a></div> -->
<div align="center">🏠 <a href="../README.md">Home</a></div>
<div align="right"><a href="navigation_commands.md">Navigation Commands</a> ➡️</div>
