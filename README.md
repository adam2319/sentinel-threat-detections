# Microsoft Sentinel – Linux Threat Detection Rules (KQL)

This repository contains **Microsoft Sentinel (KQL – Kusto Query Language)** analytics rules for monitoring security events on Linux endpoints. All queries are built for the standard `Syslog` table ingested via the Azure Monitor Agent (AMA) or the legacy OMS Agent.

## Detection Rules

| # | Rule Name | MITRE ATT&CK | File |
| :--- | :--- | :--- | :--- |
| 1 | SSH Public Key Rotation / Multiple Keys Used on Same Account | T1098.004 (SSH Authorized Keys) | `rules/01-ssh-key-rotation-anomaly.kql` |
| 2 | Failed Privilege Escalation Attempts via Sudo (`CVE-2019-14287`) | T1548.003 (Sudo and Sudo Caching) | `rules/02-sudo-privilege-escalation-attempts.kql` |
| 3 | Non-Interactive Crontab Overwrite (`crontab -`) | T1053.003 (Cron) | `rules/03-non-interactive-crontab-overwrite.kql` |
| 4 | AF_ALG Crypto Socket & `binfmt_misc` Automount (`linpeas.sh`) | T1082 (System Information Discovery) | `rules/04-linpeas-crypto-socket-binfmt.kql` |
| 5 | Aggressive Port Scan Detection via Kernel SYN-Flood Warnings | T1046 (Network Service Discovery) | `rules/05-aggressive-nmap-syn-flood.kql` |

