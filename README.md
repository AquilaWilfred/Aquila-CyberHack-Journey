# Aquila CyberHack Journey ⚡

Welcome to my personal hacking codex — a structured diary of my journey into cybersecurity, ethical hacking, networking and Kali Linux mastery.  
This repo is both a **journal** and a **knowledge base**, documenting daily progress, tools, and reflections.

---

## 📖 Overview
- Daily folders (`Day1/`, `Day2/`, etc.) contain notes, commands, scripts, and reflections.
- Each day builds on the last, creating a chronological hacking journey.
- Markdown files are used for portability, version control, and easy export to PDF.

---

## 🚀 Introduction
The **Aquila CyberHack Journey** is my path to becoming a skilled hacker.  
Here I record:
- Practical exercises in Kali Linux
- Networking fundamentals
- Ethical hacking techniques
- Scripts, configs, and experiments

This repo is **public** and version‑controlled to ensure authenticity and growth tracking.

---

## 📑 Table of Contents 📋

---

1. [Day1 — Linux Reference](#daily-journal)
   - 1.1    [The Linux Filesystem](Day1/linux_filesystem.md)
   - 1.2    [Navigation Commands](Day1/navigation_commads.md)
   - 1.3    [File & Directory Management](Day1/file_dir_management.md)
   - 1.4    [Viewing & Editing Files](Day1/viewing_editing_files.md)
   - 1.5    [Permissions & Ownership](Day1/permissions_ownership.md)
   - 1.6    [User & Group Management](Day1/user_group_management.md)
   - 1.7    [Process Management](Day1/process_management.md)
   - 1.8    [Networking Commands](Day1/networking_commands.md)
   - 1.9    [Package Management (APT)](Day1/package_management_apt.md)
   - 1.10   [System Information](Day1/system_information.md)
   - 1.11   [Archiving & Compression](Day1/achiving_compression.md)
   - 1.12   [Searching & Filtering](Day1/searching_filtering.md)
   - 1.13   [Piping & Redirection](Day1/piping_redirection.md)
   - 1.14   [Environment & Shell](Day1/environment_shell.md)
   - 1.15   [Kali-Specific Tips](Day1/kali_specific_tips.md)

2. [Day2 —](#linux-reference)
   - 2.1  [The Linux Filesystem](#the-linux-filesystem)
   - 2.2  [Navigation Commands](#navigation-commands) 

3. [My Journal Entries](#my-journal-entries)
   - 3.1 [Entry Template](#entry-template)
   - 3.2 [Entry 1 — Getting Started](#entry-1--getting-started)
  

## 🛠️ Requirements
To follow along or replicate my journey, you’ll need:

- **Kali Linux**  
  - Pre‑installed tools for penetration testing and security research.  
  - Download: [https://www.kali.org/get-kali/](https://www.kali.org/get-kali/)

- **Visual Studio Code**  
  - Lightweight IDE for editing Markdown and managing Git.  
  - Install via apt or download from [https://code.visualstudio.com](https://code.visualstudio.com).

- **Git**  
  - Already included in Kali. Used to sync notes with GitHub.  
  - Configure with your username/email and connect via SSH keys.

---

## 🖥️ Installing VS Code on Kali Linux

To replicate my setup, here’s how I installed **Visual Studio Code** in Kali.  
These commands can be copied and run directly in the terminal:

1. **Update your system**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. **Install dependencies**
   ```bash
   sudo apt install software-properties-common apt-transport-https wget -y
   ```

3. **Add Microsoft’s GPG key**
   ```bash
   wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
   sudo install -o root -g root -m 644 packages.microsoft.gpg /usr/share/keyrings/
   ```

4. **Add VS Code repository**
   ```bash
   sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
   ```

5. **Install VS Code**
   ```bash
   sudo apt update
   sudo apt install code -y
   ```

---

## 🚀 Launch VS Code
- Start it from terminal:
  ```bash
  code
  ```
- Or open your hacking journal repo directly:
  ```bash
  code ~/Aquila-CyberHack-Journey
  ```

---

## 📦 Recommended Extensions
- **Markdown All in One** → auto TOC, shortcuts, preview  
- **GitLens** → visualize commits and history  
- **Markdown PDF** → export notes to PDF directly  
- **Material Icon Theme** → stylish folder/file icons  

---

## 🔐 Setup Instructions
1. Clone the repo:
   ```bash
   git clone git@github.com:AquilaWilfred/Aquila-CyberHack-Journey.git
   ```
2. Open in VS Code:
   ```bash
   code Aquila-CyberHack-Journey
   ```
3. Explore daily folders and notes.

---

## 📄 Export to PDF
When ready, compile notes into a single PDF with TOC using **Pandoc**:
```bash
pandoc README.md Day*/notes.md -o Aquila-CyberHack-Journey.pdf --toc
```

---

⚡ This is the beginning of the **Aquila CyberHack Journey** — a living record of skills, experiments, and growth in cybersecurity.


---