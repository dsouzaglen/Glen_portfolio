![Glen Jude Dsouza — animated SOC alert flow from Splunk and Wazuh through triage to an incident report](./soc-banner.svg)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=22&amp;pause=1000&amp;color=00E676&amp;center=true&amp;vCenter=true&amp;width=800&amp;lines=SOC+Analyst+(L1);SIEM+Monitoring;Alert+Triage;Incident+Response;Splunk+%E2%80%A2+Wazuh+%E2%80%A2+Sentinel+(lab)" alt="Typing: SOC Analyst (L1), SIEM Monitoring, Alert Triage, Incident Response" />
</p>

<p align="center">
  <a href="https://dsouzaglen.github.io/Glen_portfolio/"><img src="https://img.shields.io/badge/Portfolio-263B62?style=for-the-badge" alt="View my portfolio" /></a>
  <a href="https://linkedin.com/in/glen-jude-dsouza-24b968255"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="Connect on LinkedIn" /></a>
  <a href="mailto:dglen3265@gmail.com"><img src="https://img.shields.io/badge/Email-B33A32?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Glen" /></a>
</p>

![Animated SOC divider](./soc-divider.svg)

## About me

I'm Glen, a SOC Analyst (L1) fresher from Mangaluru. I learn by building SOC labs and documenting how I investigate alerts — SIEM monitoring in Splunk and Wazuh, alert triage, Windows event-log and Sysmon analysis, and phishing IOC enrichment.

I hold a **BCA (2021–2024)** from St. Aloysius (Deemed to be University), Mangaluru, **CEH v13** (EC-Council, 2025), and completed **WsCube Tech SOC Analyst Training (6-week)** in Oct 2026. I'm open to **SOC Analyst (L1)** roles in Bengaluru, Mumbai, Pune, Hyderabad and remote, including rotational / 24×7 shifts.

> Every project here is **lab practice**, not production experience. Every number comes from the lab dataset or from counting my own lab work. Nothing is invented.

![SOC terminal — Splunk counts Windows logons, a failed logon is flagged, verdict escalated to L2](./soc-terminal.svg)

![Animated SOC divider](./soc-divider.svg)

## SOC highlights

| Work | Result |
| --- | --- |
| BOTS v3 dashboard | Monitored **2,083,056 events** in the Splunk BOTS v3 practice dataset. |
| Windows logon triage | Counted **46,469** Windows Security events — **427** successful logons (4624) and **3** failed logons (4625). |
| Sourcetype analysis | Found syslog as the top sourcetype at **283,976 events**, in a **4-panel** practice SOC dashboard. |
| Alert investigation | Triaged lab alerts across **2 SIEM platforms** (Splunk and Wazuh) with **2 log sources** and **4-part** incident reports. |
| Attack detection lab | Built an isolated **3-machine** VMware lab (Ubuntu Wazuh, Kali, Metasploitable 2) and generated **3 common lab attacks**. |
| Phishing triage | Inspected **4 artifact types**, checked **SPF / DKIM / DMARC**, and enriched IOCs with **2 sources** (VirusTotal and AbuseIPDB). |

## Tech stack

![Splunk](https://img.shields.io/badge/Splunk-0078D4?logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-00A0E3)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4)
![Sysmon](https://img.shields.io/badge/Sysmon-334155)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-334155)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![VMware](https://img.shields.io/badge/VMware-607D8B)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C63A2B)
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF)

![Animated SOC divider](./soc-divider.svg)

<details>
<summary>More tools I work with</summary>

- **SIEM and detection** · Elastic / Kibana, KQL (lab practice), IDS / IPS concepts, detection rules, dashboards
- **Triage and threat intel** · MITRE ATT&CK, IOC analysis and enrichment, phishing analysis, AbuseIPDB, email header analysis
- **Networking and systems** · TCP/IP, DNS, DHCP, HTTP / HTTPS, tcpdump, Nmap, Windows Server, Ubuntu, Kali Linux, VirtualBox
- **Development** · Streamlit, JSON, VS Code, Git, GitHub, NIST CSF, ISO 27001, OWASP Top 10, Shuffle SOAR (study)

</details>

## Project portfolio

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dsouzaglen.github.io/Glen_portfolio/"><img src="./projects/splunk-bots-v3/dashboard-frame.svg" width="100%" alt="SOC Monitoring Dashboard — Splunk, BOTS v3, 2,083,056 events, 4-panel dashboard" /></a><br />
      <strong>SOC Monitoring Dashboard</strong> — Splunk · BOTS v3 · 2,083,056 events · <a href="https://dsouzaglen.github.io/Glen_portfolio/">My portfolio</a>
    </td>
    <td width="50%" valign="top">
      <a href="projects/soc-alert-investigation/"><img src="./projects/soc-alert-investigation.svg" width="100%" alt="SOC Alert Investigation — Splunk and Wazuh, triage across 2 SIEM platforms" /></a><br />
      <strong>SOC Alert Investigation</strong> — Splunk · Wazuh · Incident report · <a href="projects/soc-alert-investigation/">Project notes</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="projects/windows-attack-detection/"><img src="./projects/windows-attack-detection.svg" width="100%" alt="Windows Attack Detection Lab — 3-machine VMware lab, 3 lab attacks mapped to MITRE ATT&CK" /></a><br />
      <strong>Windows Attack Detection Lab</strong> — Wazuh · Sysmon · Suricata · <a href="projects/windows-attack-detection/">Project notes</a>
    </td>
    <td width="50%" valign="top">
      <a href="projects/phishing-triage/"><img src="./projects/phishing-triage.svg" width="100%" alt="Phishing Email Triage — SPF, DKIM, DMARC checks and IOC enrichment with VirusTotal and AbuseIPDB" /></a><br />
      <strong>Phishing Triage</strong> — Python · Streamlit · IOC enrichment · <a href="projects/phishing-triage/">Project notes</a>
    </td>
  </tr>
</table>

[![Visit my portfolio — Glen Jude Dsouza, SOC Analyst (L1)](./visit-portfolio.svg)](https://dsouzaglen.github.io/Glen_portfolio/)

![Animated SOC divider](./soc-divider.svg)

## Education &amp; certification

![Education and certification — CEH v13, BCA 2021–2024, WsCube SOC Training, Hackerschool](./certificates.svg)

| Credential | Issuer | Year |
| --- | --- | --- |
| **CEH v13** — Certified Ethical Hacker | EC-Council | 2025 — [View certificate (PDF)](./certificates/ECC-CEH-ANSI-Certificate.pdf) |
| **BCA** — Bachelor of Computer Applications | St. Aloysius (Deemed to be University), Mangaluru | 2021–2024 |
| **SOC Analyst Training** — 6-week | WsCube Tech | Oct 2026 |
| **Ethical hacking training** | Hackerschool, Bengaluru | 2024–2025 |

![Animated SOC divider](./soc-divider.svg)

<details>
<summary><strong>📊 GitHub activity</strong></summary>

![Glen's GitHub stats](https://github-readme-stats.shion.dev/api?username=dsouzaglen&theme=dark&hide_border=true&include_all_commits=true)

![Glen's contribution streak](https://streak-stats.demolab.com/?user=dsouzaglen&theme=dark&hide_border=true)

![Languages in Glen's public repositories](https://github-readme-stats.shion.dev/api/top-langs/?username=dsouzaglen&theme=dark&hide_border=true&layout=compact)

</details>
