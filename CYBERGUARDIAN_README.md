# CyberGuardian Suite 🛡️
## Advanced Security Operations & Threat Intelligence Platform

**Mission Status:** `Active Development` | **Version:** `0.1.0-alpha`

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg)]()
[![Issues](https://img.shields.io/github/issues/umer675/cyberguardian-suite)](https://github.com/umer675/cyberguardian-suite/issues)
[![Forks](https://img.shields.io/github/forks/umer675/cyberguardian-suite)](https://github.com/umer675/cyberguardian-suite/network/members)
[![Stars](https://img.shields.io/github/stars/umer675/cyberguardian-suite)](https://github.com/umer675/cyberguardian-suite/stargazers)

---

### TABLE OF CONTENTS

1. [Overview](#overview)
2. [Core Modules](#core-modules)
   - [AuraVis: Facial Recognition & Alert System](#auravis-facial-recognition--alert-system-)
   - [NetSpectre: Network Audit & Protocol Analysis](#netspectre-network-audit--protocol-analysis-)
   - [NexusHub: Web Presence & Dissemination](#nexushub-web-presence--dissemination-)
3. [Technology Stack](#technology-stack-)
4. [Installation & Setup](#installation--setup-)
5. [Usage](#usage-)
6. [Project Roadmap](#project-roadmap-)
7. [License](#license-)
8. [Contact](#contact-)

---

### OVERVIEW

**CyberGuardian Suite** is an integrated cybersecurity platform developed as a final project for the Higher Degree in Computer Science (DAW) at Institut Puig Castellar, Barcelona.

The suite provides multi-layered security capabilities including real-time biometric identification, network vulnerability auditing, and protocol analysis. Built entirely in Python on Linux, it combines computer vision, network scanning, and reporting tools into a unified security operations framework.

---

### CORE MODULES

#### AuraVis: Facial Recognition & Alert System 👁️🔊

- **Objective:** Real-time personnel identification and unauthorized access deterrence.
- **Functionality:**
  - Computer vision algorithms for facial detection and recognition against a registered database.
  - Identifies authorized personnel and flags unknown or restricted individuals.
  - Audible Warning System (AWS) that triggers customizable sound alerts on specific events.
  - Logs all access attempts and alerts for forensic analysis.
- **Status:** `In Development`

#### NetSpectre: Network Audit & Protocol Analysis 📡🔬

- **Objective:** Identify and assess vulnerabilities within network infrastructure.
- **Functionality:**
  - **WiFi Auditing:** Scans wireless networks for weak security configurations (WEP, WPA/WPA2), rogue access points, and common vulnerabilities.
  - **NFS Scanning:** Checks for misconfigurations, improperly exported shares, and weak permissions.
  - **Samba (SMB/CIFS) Scanning:** Assesses shares for anonymous access, weak authentication, and insecure protocol versions.
  - Generates detailed reports with findings and recommended remediation steps.
- **Status:** `Alpha Testing`

#### NexusHub: Web Presence & Documentation 🌐📢

- **Objective:** Central point for project documentation and technical reference.
- **Functionality:**
  - Project documentation hub with user guides and technical specifications.
  - API references for module integration.
- **Status:** `Planning`

---

### TECHNOLOGY STACK 💻

| Area | Tools |
|------|-------|
| Core Language | Python 3.x |
| Computer Vision | OpenCV, Dlib, TensorFlow/Keras |
| Audio Alerts | PyAudio, Sounddevice |
| Network Scanning | Scapy, Nmap (python-nmap) |
| Protocol Analysis | Paramiko (SSH), Impacket (SMB) |
| Database | PostgreSQL / SQLite |
| Operating System | Linux (Ubuntu/Debian) |

---

### INSTALLATION & SETUP ⚙️

**Prerequisites:**
- Python 3.8+
- Pip & Virtualenv
- Git
- Linux OS (Ubuntu/Debian recommended)

**Clone the repository:**
```bash
git clone https://github.com/umer675/cyberguardian-suite.git
cd cyberguardian-suite
```

**Create and activate virtual environment:**
```bash
python -m venv venv
source venv/bin/activate
```

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Configuration:**
```bash
cp config.example.yaml config.yaml
# Edit config.yaml with your settings
```

---

### USAGE ▶️

**Run AuraVis Facial Recognition:**
```bash
python modules/auravis/main.py --config config.yaml --camera 0
```

**Start a NetSpectre WiFi Audit:**
```bash
sudo python modules/netspectre/wifi_audit.py --interface wlan0mon --output report.json
```

**Scan for NFS/Samba vulnerabilities:**
```bash
python modules/netspectre/protocol_scan.py --target 192.168.1.0/24 --protocols nfs,samba
```

---

### PROJECT ROADMAP 🗺️

| Phase | Goal | Status |
|-------|------|--------|
| Q3 2025 | Complete Alpha testing for NetSpectre | ✅ Done |
| Q4 2025 | Beta release of AuraVis and NetSpectre | 🔄 In Progress |
| Q1 2026 | Integration API between modules | ⏳ Planned |
| Future | AI-driven threat prediction, SIEM integration | ⏳ Planned |

---

### LICENSE 📄

This project is licensed under the MIT License.

---

### CONTACT 📬

**Umer Farooq** — IT Support Specialist & Data Analyst  
Barcelona, Spain  
📧 umermughal786435@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/umer-mughal-a047762b0)  
🐙 [GitHub](https://github.com/umer675)
