# 📦 Linux Package Management Using APT
Linux Administration Laboratory — Experiment 09

A practical Linux administration exercise exploring software package management through APT, including repository updates, software installation, package searching, version upgrades, and package removal.

## 🔎 Experiment Overview

Linux provides package management tools that simplify the installation and maintenance of software.

This experiment uses **APT (Advanced Package Tool)**, a package management utility commonly used in Ubuntu and Debian-based Linux distributions.

| Area | Activities |
|---|---|
| 🔄 Repository Management | Refreshing package information and upgrading installed software |
| 📥 Software Installation | Installing individual and multiple packages |
| 🔍 Package Discovery | Searching for available software |
| 🗑️ Software Removal | Removing packages and cleaning unused dependencies |

These operations demonstrate how software can be managed efficiently through Linux command-line utilities.

## 🎯 Aim

To understand and perform software installation, package searching, system updates, package removal, and dependency cleanup using the APT package manager in Linux.

## 🧩 Package Management Workflow

```text
     PACKAGE REPOSITORY
            |
            v
       apt update
            |
            v
      Search Packages
            |
            v
      Install Software
            |
            v
      Verify Installation
            |
            v
      Upgrade Packages
            |
            v
      Remove Unwanted Software
            |
            v
      Clean Dependencies
```

---

## ⚙️ Part A — Repository and System Updates

### 1. Refresh Package Information

**Command**
```bash
sudo apt update
```

**Purpose**

Retrieves the latest package information from configured software repositories.

**Key Concept**

This command updates the local package index. It does not itself upgrade installed applications.

### 2. Upgrade Installed Packages

**Command**
```bash
sudo apt upgrade
```

**Purpose**

Upgrades installed packages to newer available versions based on the updated repository information.

**Key Concept**

Package upgrades help maintain software functionality, security, and compatibility.

---

## 📥 Part B — Installing Software Packages

### 3. Install HTOP

**Command**
```bash
sudo apt install htop
```

**Purpose**

Installs HTOP, an interactive command-line utility for monitoring running processes and system resource usage.

**Verify Installation**
```bash
htop
```

**Exit**

Press:

```text
q
```

**What HTOP Displays**

- Running processes
- CPU usage
- Memory utilization
- Process identifiers
- System activity

### 4. Install VLC Media Player

**Command**
```bash
sudo apt install vlc
```

**Purpose**

Installs VLC, a multimedia application used for playing audio and video files.

**Verify Installation**
```bash
vlc --version
```

This command displays the installed VLC version information, if available.

### 5. Install Multiple Packages Together

**Command**
```bash
sudo apt install gcc make
```

**Purpose**

Installs GCC and Make through a single APT command.

**Verify Installation**
```bash
gcc --version
make --version
```

**Key Concept**

APT supports installing multiple packages in one command, reducing the need to execute separate installation commands.

---

## 🔍 Part C — Searching Available Packages

### 6. Search for Python-Related Packages

**Command**
```bash
apt search python
```

**Purpose**

Searches the configured package repositories for packages related to Python.

**Information Displayed**

- Package names
- Package descriptions
- Available package information

This command helps identify software available for installation through APT.

---

## 🗑️ Part D — Removing Software Packages

### 7. Remove Vim Text Editor

**Command**
```bash
sudo apt remove vim
```

**Purpose**

Uninstalls the Vim text editor while generally retaining its system-wide configuration files.

**Key Concept**

The `remove` operation deletes the installed package but does not perform the same configuration cleanup as `purge`.

### 8. Completely Remove VLC

**Command**
```bash
sudo apt purge vlc
```

**Purpose**

Removes the VLC package along with its system-wide package configuration files.

### 9. Clean Up Unused Dependencies

**Command**
```bash
sudo apt autoremove
```

**Purpose**

Removes automatically installed dependencies that are no longer required by installed packages.

**Key Concept**

The `autoremove` command helps clean unnecessary packages and free disk space.

---

## 🧰 APT Command Reference

| Command | Main Function |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install <package>` | Install software |
| `sudo apt remove <package>` | Remove installed software |
| `sudo apt purge <package>` | Remove software and its package configuration |
| `sudo apt autoremove` | Remove unused dependencies |
| `apt search <package>` | Search available packages |
| `apt list --installed` | Display installed packages |

## 📊 Experiment at a Glance

| Category | Commands Practiced | Main Skill |
|---|---|---|
| Repository Updates | `apt update` | Package index maintenance |
| System Upgrades | `apt upgrade` | Software maintenance |
| Package Installation | `apt install htop` | Utility installation |
| Multimedia Installation | `apt install vlc` | Application management |
| Multiple Installations | `apt install gcc make` | Batch package installation |
| Package Searching | `apt search python` | Software discovery |
| Package Removal | `apt remove vim` | Application removal |
| Complete Removal | `apt purge vlc` | Configuration cleanup |
| Dependency Cleanup | `apt autoremove` | Unused package removal |

## 🔄 Software Installation and Removal Sequence

```text
       REFRESH REPOSITORY
               |
               v
        SEARCH PACKAGE
               |
               v
        INSTALL PACKAGE
               |
               v
       VERIFY INSTALLATION
               |
               v
       UPGRADE SOFTWARE
               |
               v
       REMOVE UNWANTED APP
               |
               v
       CLEAN UNUSED PACKAGES
```

## 🧠 Concepts Practiced

- Linux package management
- APT package manager
- Software repositories
- Package index updates
- System package upgrades
- Individual package installation
- Multiple package installation
- Package searching
- Software removal
- Package configuration cleanup
- Dependency management

## 💻 Laboratory Environment

| Component | Used For |
|---|---|
| Ubuntu / Debian Linux | Operating system |
| APT | Package management |
| Bash Shell | Command execution |
| Terminal | Running administrative commands |
| Sudo | Administrative privileges |
| Internet Connection | Accessing online repositories |

## 🎓 Learning Outcomes

After completing this experiment, I gained practical experience in:

- Understanding the purpose of Linux package management.
- Refreshing package information using APT.
- Upgrading installed software packages.
- Installing utilities such as HTOP and VLC.
- Installing multiple packages in a single command.
- Searching software repositories for Python packages.
- Removing applications using the APT package manager.
- Completely removing packages and their configuration files.
- Cleaning unused dependencies from the system.
- Understanding the importance of package management in Linux administration.

## 🛠️ Practical Applications

APT package management is useful in:

- Linux system administration
- Software installation and maintenance
- Server configuration
- Development environment setup
- DevOps workflows
- Dependency management
- System updates and maintenance

## 📝 Quick Revision

```text
apt update       → Refresh package information
apt upgrade      → Upgrade installed packages
apt install      → Install software
apt search       → Search available packages
apt remove       → Remove installed software
apt purge        → Remove software configuration
apt autoremove   → Clean unused dependencies
apt list --installed → View installed packages
```

## ⚠️ Important Notes

- APT is primarily used in Debian-based distributions such as Ubuntu.
- Administrative operations generally require `sudo`.
- `apt update` refreshes repository information, whereas `apt upgrade` installs available updates.
- `remove` and `purge` have different configuration cleanup behavior.
- Review the packages proposed for removal before confirming an `autoremove` operation.

## ✅ Result

Successfully performed Linux software package management operations using APT, including refreshing repository information, upgrading installed packages, installing individual and multiple applications, searching available software, removing packages, and cleaning unused dependencies.

The experiment provided practical knowledge of software installation and maintenance in Ubuntu/Debian-based Linux environments.

## 🌟 Skills Gained

📦 Package Management  
🔄 Repository Maintenance  
📥 Software Installation  
🔍 Package Discovery  
⬆️ System Upgrades  
🗑️ Software Removal  
🧹 Dependency Cleanup  
🐧 Linux Administration

---

### 👩‍💻 Academic Information

**Course:** Linux Administration & Shell Programming Laboratory  
**Experiment:** 09 — Install and Uninstall Packages Using Package Management Commands in Linux  
**Program:** B.E. Computer Science and Engineering  
**Institution:** Mepco Schlenk Engineering College

*Install software. Maintain packages. Keep Linux updated.*
