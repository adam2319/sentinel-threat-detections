# Microsoft Sentinel – Threat Detection Rules (KQL)

This repository contains **Microsoft Sentinel (KQL – Kusto Query Language)** analytics rules for monitoring security events on endpoints. 

## Detection Rules

| # | Rule Name | MITRE ATT&CK | File |
| :--- | :--- | :--- | :--- |
| 1 | SSH Public Key Rotation / Multiple Keys Used on Same Account | T1098.004 (SSH Authorized Keys) | `rules/01-ssh-key-rotation-anomaly.kql` |
| 2 | Failed Privilege Escalation Attempts via Sudo (CVE-2019-14287) | T1548.003 (Sudo and Sudo Caching) | `rules/02-sudo-privilege-escalation-attempts.kql` |
| 3 | Non-Interactive Crontab Overwrite (`crontab -`) | T1053.003 (Cron) | `rules/03-non-interactive-crontab-overwrite.kql` |
| 4 | AF_ALG Crypto Socket & binfmt_misc Automount (`linpeas.sh`) | T1082 (System Information Discovery) | `rules/04-linpeas-crypto-socket-binfmt.kql` |
| 5 | Aggressive Port Scan Detection via Kernel SYN-Flood Warnings | T1046 (Network Service Discovery) | `rules/05-aggressive-nmap-syn-flood.kql` |
| 6 | Critical File Tampering & Permission Changes (`/etc/shadow`, `/etc/crontab`, `backup.sh`) | T1098 (Account Manipulation) / T1053.003 (Cron) | `rules/06-critical-file-tampering-auditd.kql` |
| 7 | Anonymous FTP Login & Sensitive File Access Attempts (`vsftpd`) | T1078 (Valid Accounts) / T1190 (Exploit Public-Facing Application) | `rules/07-anonymous-ftp-login-attempts.kql` |
| 8 | Unauthorized PHP Execution / Upload Attempts in `studentphoto/` | T1505.003 (Web Shell) | `rules/08-studentphoto-php-upload-attempt.kql` |
| 9 | Unauthorized `/phpmyadmin/` Access Attempts | T1552.001 (Credentials In Files) | `rules/09-unauthorized-phpmyadmin-access.kql` |
| 10 | Root SSH Login Attempts & Fail2Ban Blocks | T1110 (Brute Force) / T1021.004 (SSH) | `rules/10-ssh-root-attempts-fail2ban.kql` |
