# SOC Analyst Foundations

A practical learning portfolio documenting my progression toward a Security Operations Center (SOC) Analyst role. This repository contains structured notes, hands-on exercises, troubleshooting records, and supporting evidence from my foundational cybersecurity studies.

## About

I am building practical skills in defensive security, networking, Linux, virtualized lab environments, and security monitoring. The work is organized by task so that each stage has a clear objective, scope, and outcome.

## Completed Learning Tasks

| Task | Focus | Key topics | Status |
|---|---|---|---|
| [01. SOC Fundamentals](01-soc-fundamentals/README.md) | Cybersecurity introduction and SOC operations | CIA triad, threat/vulnerability/risk, SOC purpose, analyst tiers, Red Team vs Blue Team | Completed |
| [02. Networking for Defenders](02-networking-for-defenders/README.md) | Networking concepts used in defensive security | OSI model, protocols, common ports, DNS resolution, normal vs suspicious traffic | Completed |
| [03. Kali Linux VM Recovery](03-virtualization-and-lab-setup/README.md) | VirtualBox troubleshooting and recovery of an existing Kali Linux VM | Virtual machine configuration corruption, host disk-space exhaustion, recovery using the backup configuration file, storage cleanup, preventive measures | Completed |
| [04. Linux Basics and Log Analysis](04-logs-and-analysis/README.md) | Linux command-line fundamentals and log analysis | `/var/log`, `syslog`, authentication logs, `grep`, `tail`, successful and failed SSH events | Completed |
| [05. Windows Logs & Event Viewer](05-windows-logs-event-viewer/README.md) | Windows Security log investigation | Event Viewer, Event IDs 4624 and 4625, custom views, authentication event details | Completed |
| [06. Understanding Logs and Log Analysis](06-understanding-logs-and-log-analysis/README.md) | Log sources, Apache access-log analysis, suspicious activity, and baselines | Log types, Apache fields, SQL injection indicators, HTTP status codes, baseline analysis | Completed |
| [07. Malware Types and Common Attacks](07-malware-types-and-common-attacks/README.md) | Malware and attack detection | Malware families, phishing, DoS/DDoS, brute force, ransomware, detection indicators | Completed (sixth malware type pending) |
| [08. Cyber Kill Chain and MITRE ATT&CK](08-cyber-kill-chain-and-mitre-attack/README.md) | Adversary behavior and attack frameworks | Seven kill chain stages, ATT&CK tactics, T1110, SolarWinds case study | Completed |
| [09. Network Traffic Analysis](09-network-traffic-analysis/README.md) | Wireshark and packet inspection | HTTP, TCP, TLS, ARP, display filters, suspicious traffic indicators | Completed (some filter and credential examples not evidenced) |
| [10. Introduction to SIEM](10-introduction-to-siem/README.md) | SIEM concepts and Wazuh Cloud exploration | Log collection, correlation, alerting, dashboards, TryHackMe practice | Partially complete (dashboard/log ingestion and room completion proof pending) |

| [11. SIEM Log Ingestion and Searches](11-siem-log-ingestion-and-searches/README.md) | SIEM Log Ingestion and Searches | Log ingestion and SPL | Completed (10/10) |
| [12. SIEM Dashboards and Alerts](12-siem-dashboards-and-alerts/README.md) | SIEM Dashboards and Alerts | Visualization and detection rules | Completed (9/10) |
| [13. Phishing Email Analysis](13-phishing-email-analysis/README.md) | Phishing Email Analysis | Email headers and attachments | Completed (8/10) |
| [14. Threat Intelligence and IOCs](14-threat-intelligence-and-iocs/README.md) | Threat Intelligence and IOCs | IOC enrichment and reputation | Completed (10/10) |
| [16. Incident Response Process](16-incident-response-process/README.md) | Incident Response Process | Containment and escalation | Completed (10/10) |
| [17. Hands-on SOC Investigation](17-hands-on-soc-investigation/README.md) | Hands-on SOC Investigation | Alert triage and case closure | Completed (9/10) |
| [18. Capstone Incident Investigation](18-capstone-incident-investigation/README.md) | Capstone Incident Investigation | Phishing, Sysmon and ATT&CK | Completed (10/10) |

## Repository Structure

```text
SOC-analyst-Foundation/
├── README.md
├── 01-soc-fundamentals/
│   └── README.md
├── 02-networking-for-defenders/
│   └── README.md
├── 03-virtualization-and-lab-setup/
│   └── README.md
├── 04-logs-and-analysis/
│   └── README.md
├── 05-windows-logs-event-viewer/
│   └── README.md
├── 06-understanding-logs-and-log-analysis/
│   └── README.md
├── 07-malware-types-and-common-attacks/
│   └── README.md
├── 08-cyber-kill-chain-and-mitre-attack/
│   └── README.md
├── 09-network-traffic-analysis/
│   └── README.md
├── 10-introduction-to-siem/
│   └── README.md
├── 11-siem-log-ingestion-and-searches/
│   └── README.md
├── 12-siem-dashboards-and-alerts/
│   └── README.md
├── 13-phishing-email-analysis/
│   └── README.md
├── 14-threat-intelligence-and-iocs/
│   └── README.md
├── 16-incident-response-process/
│   └── README.md
├── 17-hands-on-soc-investigation/
│   └── README.md
└── 18-capstone-incident-investigation/
    └── README.md
```

Supporting task reports and evidence are organized in their corresponding folders.

## Tools and Platforms Used

- TryHackMe (including SOC Simulator)
- Splunk and SPL
- Thunderbird
- VirusTotal, ThreatFox, Feodo Tracker, SSL Blacklist and Cisco Talos
- Sysmon and MITRE ATT&CK
- Oracle VirtualBox
- Kali Linux
- Windows Event Viewer
- Windows Command Prompt and PowerShell
- Wazuh Cloud (console exploration; functioning SIEM not yet verified)
- WHOIS and DNS lookup utilities
- Linux shell utilities: `ls`, `cd`, `cat`, `tail`, `grep`, and `journalctl`

## Completed Work

- Studied the CIA triad and the concepts of threat, vulnerability, and risk.
- Documented the purpose of a Security Operations Center and the responsibilities of L1, L2, and L3 analysts.
- Compared Red Team and Blue Team roles.
- Studied the OSI model, common network protocols and ports, DNS resolution, and examples of normal and suspicious traffic.
- Investigated and recovered an inaccessible Kali Linux virtual machine after host disk-space exhaustion caused its primary VirtualBox configuration file to become empty.
- Documented the root cause, recovery steps, storage cleanup, and preventive measures.
- Practiced Linux navigation and log inspection, reviewed common Linux log locations, and filtered successful and failed authentication events in sample SSH-style logs using `grep`.
- Practiced Windows Event Viewer navigation, created custom views for authentication Event IDs, and reviewed the fields recorded in a failed-logon investigation.
- Practiced Windows investigation and logrotate configuration review on TryHackMe, documented common log sources, analyzed Apache access-log fields, identified SQL-injection indicators, and explained baseline-based anomaly detection.

- Studied SIEM ingestion, event correlation, alerting and dashboards; recorded TryHackMe SIEM practice and access to the Wazuh Cloud console, with operational log ingestion pending verification.

## Scope and Responsible Use

All practical security learning is conducted in authorized training environments and systems I own or have permission to test. No real-world system is targeted without explicit authorization.

## Disclaimer

This repository is a learning portfolio. It is not a claim of professional SOC experience or production incident-response experience. The documentation reflects the work completed in the recorded exercises.
