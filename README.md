# 🔍 Recon-ng OSINT Lab
### Cybersecurity Reconnaissance & Threat Intelligence Simulation

![OSINT](https://img.shields.io/badge/Type-OSINT-blue)
![Tool](https://img.shields.io/badge/Tool-Recon--ng-black)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-informational)
![Focus](https://img.shields.io/badge/Focus-Threat%20Intelligence-purple)
![Skill](https://img.shields.io/badge/Skill-Reconnaissance-orange)
![Security+](https://img.shields.io/badge/Certification-Security%2B-red)
![CySA+](https://img.shields.io/badge/Certification-CySA%2B-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Role](https://img.shields.io/badge/Target-SOC%20Analyst-blueviolet)
![Blue Team](https://img.shields.io/badge/Focus-Blue%20Team-0A66C2)
![Threat Intel](https://img.shields.io/badge/Skill-Threat%20Intel-6f42c1)
![Repo Size](https://img.shields.io/github/repo-size/BecomingCyber/recon-ng-osint-lab)
![Last Commit](https://img.shields.io/github/last-commit/BecomingCyber/recon-ng-osint-lab)
![Stars](https://img.shields.io/github/stars/BecomingCyber/recon-ng-osint-lab?style=social)

## 📌 Overview

This lab demonstrates how to use Recon-ng, an open-source intelligence (OSINT) framework, to gather information about a target domain and generate a structured intelligence report.

This project simulates real-world reconnaissance techniques used in:
- Security Operations Centers (SOC)
- Threat intelligence teams
- Penetration testing engagements

## 🧠 What Is Recon-ng?

Recon-ng is a modular reconnaissance framework used to collect open-source intelligence (OSINT) about a target.

It enables analysts to gather:
- 🌐 Domain data
- 📧 Email addresses
- 🌍 IP information
- 🧾 Metadata from public sources

📌 It automates intelligence gathering in a structured and scalable way.

## 🎯 Why This Matters in Cybersecurity

Reconnaissance is the first phase of the Cyber Kill Chain.

Security professionals use these techniques to:
- Investigate suspicious domains
- Track threat actors
- Perform pre-engagement intelligence gathering
- Identify exposed assets

🔐 Security+ objective alignment:
- Vulnerability management
- Intelligence gathering
- Attack surface discovery

## ⚙️ Lab Environment

| Component | Details         |
| --------- | --------------- |
| OS        | Kali Linux (VM) |
| Tool      | Recon-ng        |
| Access    | Root            |
| Target    | kali.org        |

## 🚀 Step-by-Step Walkthrough

### Step 1: Launch Recon-ng

```bash
recon-ng
```

![Step 1 - Recon-ng Start](screenshots/step1-recon-start.png)

### Step 2: Create a Workspace

```bash
workspaces add kali
workspaces list
```

![Step 2 - Workspace Created](screenshots/step2-workspace.png)

### Step 3: Add Target Domain

```bash
add domains kali.org
```

![Step 3 - Domain Added](screenshots/step3-domain-added.png)

### Step 4: Search Available Modules

```bash
search report
```

![Step 4 - Module Search](screenshots/step4-module-search.png)

### Step 5: Load HTML Reporting Module

```bash
use reporting/html
set CREATOR ucertify
set CUSTOMER ucian
set FILENAME /root/Documents/recon_reports.html
```

![Step 5 - Report Config](screenshots/step5-report-config.png)

### Step 6: Generate Report

```bash
run
```

![Step 6 - Report Run](screenshots/step6-report-run.png)

## 📄 Generated Report

The final report is saved as:

```bash
/root/Documents/recon_reports.html
```

![Final Report](screenshots/final-report.png)

## 🧪 Commands Used (Quick Reference)

```bash
recon-ng
workspaces add kali
workspaces list
add domains kali.org
search report
use reporting/html
set CREATOR ucertify
set CUSTOMER ucian
set FILENAME /root/Documents/recon_reports.html
run
```

---

📄 **Full command breakdown with notes:**  
👉 [commands-used.md](notes/commands-used.md)

## 🛡️ Real-World Application

This lab demonstrates skills used by:

### 🔍 SOC Analysts
- Investigate suspicious domains
- Gather threat intelligence

### 🧠 Threat Intelligence Analysts
- Build profiles on domains and infrastructure

### 💻 Penetration Testers
- Perform reconnaissance before exploitation

### 🧪 Digital Forensics Analysts
- Trace attacker infrastructure during investigations

## ⚠️ Ethical Use

This lab is for educational purposes only.

All reconnaissance activities should only be performed on:
- Authorized systems
- Lab environments
- Targets you have permission to test

📌 Key takeaways:
- OSINT is a critical first step in cybersecurity investigations
- Recon-ng automates structured intelligence gathering
- Reporting modules help convert raw data into actionable insights
- These skills directly apply to SOC, threat intel, and pentesting roles

## 🚀 Author

Mozella L. McCoy-Flowers  
Cybersecurity | Digital Forensics | Threat Intelligence
