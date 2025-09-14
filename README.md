<p align="center">
  <img src="assets/logo.png" alt="Linux System Update Script Logo" width="120" height="120">
</p>

# Linux System Update Script 🚀

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/vikram2327/linux-system-update-script?color=blue&label=release)](https://github.com/vikram2327/linux-system-update-script/releases)
[![Made with Bash](https://img.shields.io/badge/Made%20with-Bash-4EAA25.svg)](https://www.gnu.org/software/bash/)
[![Maintainer](https://img.shields.io/badge/Maintainer-Vikram-blue)](https://github.com/vikram2327)

**Keep your Debian/Ubuntu system updated, clean, and secure with one Bash script.**

A lightweight, automated, and customizable **system maintenance tool** for Linux.  
Perform updates, upgrades, cleanup, and health checks with:  
✅ Logs  
✅ Summaries  
✅ Color-coded output  
✅ Built-in log rotation  

---

## 🔍 About This Project

This project provides a **Linux system update automation script** built with pure **Bash**.  
It is designed for **Debian and Ubuntu** systems and helps administrators and developers:  

- Automate **system updates** (`apt-get update`)  
- Run **safe upgrades** (`apt-get upgrade` and `dist-upgrade`)  
- Perform **system cleanup** (`autoremove`, `autoclean`, `clean`)  
- Generate **logs and reports** for every maintenance run  

It’s ideal for:  
- 🖥️ **System administrators** managing Linux servers  
- ⚡ **DevOps engineers** automating maintenance workflows  
- 💻 **Developers** who want a reliable **Ubuntu/Debian update script**  
- 🛠️ Anyone who needs a **secure, fast, and lightweight Bash maintenance tool**  

---

## 🌟 Features

- 🔄 **One-command system updates** (`--full`)  
- 🖥️ **System information summary** (OS, kernel, memory, disk)  
- 🩺 **Package health check** (`apt-get check`)  
- 🎨 **Color-coded output** with verbose/quiet modes  
- 📝 **Per-run logs** stored in `/var/log/update-system/`  
- 🔄 **Log rotation** (keeps last 10 runs)  
- 📊 **Summary report** (packages upgraded, warnings, errors)  
- ⚡ **Lightweight & fast** (pure Bash, no dependencies)  

---

## 🚀 Quick Start

### 1️⃣ Clone the repo
```bash
git clone https://github.com/vikram2327/linux-system-update-script.git
cd linux-system-update-script
````

### 2️⃣ Make the script executable

```bash
chmod +x update-system.sh
```

### 3️⃣ Run it

```bash
sudo ./update-system.sh --full --verbose
```

---

## ⚙️ Usage

```bash
Usage: ./update-system.sh [OPTIONS]

Options:
  --update         Refresh package index
  --upgrade        Upgrade installed packages
  --dist-upgrade   Perform full upgrade (kernel, dependencies)
  --cleanup        Remove old/unused packages and cache
  --system-info    Show system info summary
  --check          Check for broken dependencies
  --full           Run all steps (info, check, update, upgrade, dist-upgrade, cleanup)
  --verbose        Show full command output in terminal
  --quiet          Only log to file (default)
```

---

## 📂 Logs & Reports

* Logs are stored per run in:

  ```
  /var/log/update-system/update-system-YYYY-MM-DD-HH-MM-SS.log
  ```
* Log rotation keeps the **last 10 logs** only.
* Example summary report at the end:

  ```
  ===== Summary Report =====
  Packages Upgraded : 12
  Warnings          : 0
  Errors            : 0
  Run completed successfully with no errors.
  ```

---

## 📸 Example Output

✅ Example verbose run:

<p align="center">
  <img src="assets/example-output.png" alt="Linux System Update Script Example Output" width="900">
</p>

---

## 📦 Roadmap

* [ ] Add `--reboot-if-needed` flag
* [ ] Add email/Slack notification support
* [ ] Add cron/systemd integration guide
* [ ] Add Docker container support

---

## 🤝 Contributing

Contributions are welcome! 🎉
Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

* Fork the repo
* Create a feature branch (`git checkout -b feature-new`)
* Commit your changes
* Open a Pull Request

We also follow a [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 🧑‍💻 Maintainer

**Vikram** – [@vikram2327](https://github.com/vikram2327)
Individual developer passionate about Linux automation and system care.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2025 [Vikram](https://github.com/vikram2327)

