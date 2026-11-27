# Windows Attack Detection Lab — Wazuh, Sysmon, Suricata

**Lab project** — lab practice, not production experience.

![Windows Attack Detection Lab](../windows-attack-detection.svg)

## What I did

- Built an isolated home lab with **3 machines** in VMware: an Ubuntu Wazuh server, Kali Linux, and a Metasploitable 2 target.
- Generated **3 common attacks** in the lab as safe test activity — failed logins, brute-force attempts and PowerShell execution — via lab attack vectors.
- Investigated endpoint telemetry from **2 sources** in Wazuh: Windows Event IDs and Sysmon data, monitoring for suspicious processes.
- Correlated findings to MITRE ATT&CK techniques and documented detection observations.

## Tools

Wazuh · Sysmon · Suricata · VMware Workstation · Kali Linux · Metasploitable 2 · MITRE ATT&CK

[← Back to portfolio](https://dsouzaglen.github.io/Glen_portfolio/)
