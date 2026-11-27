# Glen Jude Dsouza — SOC Analyst (L1) Portfolio

![SOC](https://img.shields.io/badge/SOC-Analyst%20(L1)-00e676?style=for-the-badge)
![CEH v13](https://img.shields.io/badge/CEH-v13-8ce5d0?style=for-the-badge)
![Splunk](https://img.shields.io/badge/Splunk-BOTS%20v3-0078d4?style=for-the-badge)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-00a0e3?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Open%20to%20SOC%20L1%20roles-brightgreen?style=for-the-badge)

**Live portfolio:** https://dsouzaglen.github.io/Glen_portfolio/

Cybersecurity fresher from Mangaluru, India, preparing for a **SOC Analyst (L1)** role. I learn by building SOC labs and documenting how I investigate alerts — SIEM monitoring, alert triage, incident reporting, Windows event-log and Sysmon analysis, and phishing IOC enrichment.

> **Honest labelling:** every project here is **lab practice**, not production experience. Every number comes from the lab dataset or from counting my own lab work. Nothing is invented.

## 🔗 Links

- 🌐 Portfolio: https://dsouzaglen.github.io/Glen_portfolio/
- 💼 LinkedIn: https://linkedin.com/in/glen-jude-dsouza-24b968255
- 🐙 GitHub: https://github.com/dsouzaglen
- 📄 ATS Resume Checker: https://github.com/dsouzaglen/resume-ats-checker
- 🔐 Password Auditor: https://github.com/dsouzaglen/password-auditor

## 🎓 Education & Training

| | |
|---|---|
| **BCA, 2021–2024** | Bachelor of Computer Applications, St. Aloysius (Deemed to be University), Mangaluru |
| **CEH v13, 2025** | Certified Ethical Hacker, EC-Council |
| **WsCube Tech, Oct 2026** | SOC Analyst Training (6-week) — SOC operations, SIEM configuration, log analysis, alert triage |
| **Hackerschool, Bengaluru, 2024–2025** | Penetration testing, network security, malware analysis, ethical hacking |

## 🛡️ Skills

- **SIEM & Detection:** Splunk (SPL), Wazuh, Microsoft Sentinel (lab), Elastic / Kibana, KQL (lab), Sysmon, Suricata, IDS/IPS concepts, SIEM monitoring, endpoint, EDR (lab), detection rules, dashboards
- **Triage & Threat Intel:** Alert triage, incident response, threat detection, MITRE ATT&CK, IOC analysis & enrichment, phishing analysis, VirusTotal, AbuseIPDB, SPF / DKIM / DMARC
- **Networking & Systems:** TCP/IP, DNS, DHCP, HTTP/HTTPS, Wireshark, tcpdump, Nmap, Windows, Windows Server, Linux, Ubuntu, Kali Linux, VMware Workstation, VirtualBox
- **Scripting & Frameworks:** Python, Bash, PowerShell, SQL, JSON, Streamlit, VS Code, Git & GitHub, NIST CSF, ISO 27001, OWASP Top 10, Cyber Kill Chain, Shuffle SOAR (study)

## 🧪 Lab Projects

### 1. SOC Monitoring Dashboard — Splunk, BOTS v3

![SOC Monitoring Dashboard](projects/splunk-bots-v3/dashboard.png)

A 4-panel practice SOC dashboard on Splunk's historical BOTS v3 practice dataset.

- **2,083,056** events in the botsv3 index
- **46,469** Windows Security events — successful logons (4624): **427**, failed logons (4625): **3**
- Top sourcetype syslog at **283,976** events · Top 10 Windows Event Codes panel

📂 [Case study & dashboard XML](projects/splunk-bots-v3/)

### 2. SOC Alert Investigation and Incident Report — Splunk, Wazuh

![SOC Alert Investigation](projects/soc-alert-investigation.svg)

Triaged lab alerts across **2 SIEM platforms** (Splunk and Wazuh), validating true-positive / false-positive status. Investigated **2 log sources** (Windows Event Logs and Sysmon), correlated events into a timeline, and documented **4-part incident reports** (evidence, findings, containment recommendations, closure rationale), escalating lab cases to L2.

📂 [Project notes](projects/soc-alert-investigation/)

### 3. Windows Attack Detection Lab — Wazuh, Sysmon, Suricata

![Windows Attack Detection Lab](projects/windows-attack-detection.svg)

Isolated **3-machine** home lab in VMware — Ubuntu Wazuh server, Kali Linux, Metasploitable 2 target. Generated **3 common attacks** in the lab as safe test activity (failed logins, brute-force attempts, PowerShell execution) via lab attack vectors, investigated endpoint telemetry, and correlated findings to MITRE ATT&CK.

📂 [Project notes](projects/windows-attack-detection/)

### 4. Phishing Email Triage and IOC Enrichment — Python, Streamlit

![Phishing Email Triage](projects/phishing-triage.svg)

Triaged phishing as an attack vector in sample emails and practice cases, inspecting **4 artifact types** (headers, sender IPs, URLs, attachments). Analysed **3 email authentication results** (SPF, DKIM, DMARC), enriched sample IOCs with **2 threat-intelligence sources** (VirusTotal and AbuseIPDB), and documented triage verdicts with recommended analyst actions.

📂 [Project notes](projects/phishing-triage/)

## 📍 Open To

SOC Analyst (L1) roles in **Bengaluru, Mumbai, Pune, Hyderabad and remote**, including rotational / 24×7 shifts.

## 📬 Contact

- Email: dglen3265@gmail.com
- Phone: +91 93536 31556
- LinkedIn: https://linkedin.com/in/glen-jude-dsouza-24b968255
