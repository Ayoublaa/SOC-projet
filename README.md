Cybersecurity Portfolio — SOC Projects

Hands-on Security Operations Center (SOC) Projects
Authors: Ayoub Laafar & Kaoutar Menacera
Academic Year: 2025–2026
Field: Cybersecurity Engineering — EMSI Marrakech

⸻

About This Repository

This repository showcases two practical cybersecurity projects focused on Security Operations Center (SOC) operations, security monitoring, incident investigation, threat intelligence, and incident response.

The projects were developed in controlled laboratory environments using open-source cybersecurity tools.

Projects

1. SOC & SOAR Lab — Wazuh, Suricata and Shuffle

Objective: Build a centralized security monitoring and alerting environment with automated incident enrichment.

Technologies:

* Wazuh SIEM
* Suricata IDS
* Sysmon
* Shuffle SOAR
* AbuseIPDB
* MITRE ATT&CK
* VMware Workstation
* Docker

Lab architecture:

* Wazuh Server — 192.168.100.10
* Ubuntu Agent — 192.168.100.20
* Windows 11 Agent — 192.168.100.30
* Kali Linux — 192.168.100.132

Key implementations:

* Centralized monitoring of Windows and Linux endpoints.
* Network intrusion detection with Suricata.
* Windows event monitoring with Sysmon.
* Detection experiments involving SSH brute force, Nmap scanning, suspicious PowerShell execution, Netcat reverse shell activity, and SMB authentication attempts.
* Wazuh webhook integration with Shuffle.
* IP reputation enrichment using AbuseIPDB.
* Email notification workflow for security alerts.

Results: Five controlled scenarios generated observable security alerts. The SOAR workflow demonstrated automated alert enrichment and email notification.

View the complete project report

⸻

2. SOC Incident Management Lab — TheHive & Cortex

Objective: Deploy an incident management and analysis platform and demonstrate a complete incident investigation workflow.

Technologies:

* TheHive 4.1.24
* Cortex 3.1.7
* Elasticsearch 7.17.9
* Docker Compose
* WSL2 Ubuntu
* MITRE ATT&CK

Key implementations:

* Deployment of Elasticsearch, Cortex, and TheHive using Docker.
* Cortex organization and user configuration.
* TheHive organization and SOC analyst configuration.
* Integration between TheHive and Cortex.
* Activation of FileInfo and MISPWarningLists analyzers.
* Creation and investigation of a simulated Emotet malware incident.
* IOC documentation: IP address, file hash, and domain.
* MITRE ATT&CK technique mapping.
* Incident tasks, investigation logs, and case closure.

Incident investigation scenario:

A simulated phishing campaign leads to an Emotet malware infection. The analyst investigates the indicators of compromise, documents the findings, and records containment and remediation actions.

MITRE ATT&CK techniques documented:

* T1566 — Phishing
* T1486 — Data Encrypted for Impact

Important lab note: Cortex analyzer jobs were successfully submitted, but external analysis encountered internet connectivity limitations in the laboratory environment.

View the project presentation

⸻

Skills Demonstrated

* SIEM deployment and security monitoring
* Security event analysis
* Network intrusion detection
* Endpoint monitoring
* IOC investigation and threat intelligence
* Incident management and documentation
* SOAR workflow integration
* MITRE ATT&CK mapping
* Docker-based deployment
* Linux and Windows security administration

Repository Structure

Cybersecurity-Portfolio/
│
├── README.md
│
├── SOC-Wazuh-SOAR/
│   └── Projet_SOC_SOAR.pdf
│
└── SOC-TheHive-Cortex/
    └── SOC_Lab_Complet.pptx

Disclaimer

All experiments and attack simulations were conducted in controlled laboratory environments for educational and defensive cybersecurity purposes.

⸻

Ayoub Laafar & Kaoutar Menacera
Cybersecurity Engineering Students — EMSI Marrakech