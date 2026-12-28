<h1 align="center">Hi, I'm Ayman Ahmed 👋</h1>
<p align="center"><strong>IT Specialist · Infrastructure Automation · Network Security</strong><br>
Cairo, Egypt · <a href="https://www.linkedin.com/in/aymanahmedali/">LinkedIn</a> · <a href="https://github.com/AymanAhmedAli/IT-Infrastructure-and-Security-Writeups">Technical write-ups</a></p>

## About Me

I’m an IT Specialist with 4+ years of experience in systems administration and network operations. I work with Windows Server, Active Directory, Linux and FortiGate, and use PowerShell and Python to automate deployment checks and account administration.

I like troubleshooting problems where the first sign of success hides a missed step. A laptop boots over the network, but did it join the domain? A log reaches the pipeline, but did it reach the right output?

I turn these questions into hands-on labs. My write-up series pairs Arabic guides with English walkthroughs. I’m also developing my penetration testing skills, with a focus on internal networks, Active Directory and web applications.

## Two labs you can run locally

| Lab | What you’ll investigate |
| --- | --- |
| [Where did the logs go?](https://github.com/AymanAhmedAli/IT-Infrastructure-and-Security-Writeups/tree/main/01-logstash-field-conflict) | Trace a Logstash field collision, separate routing from JSON parsing and test a malformed event. Includes an Arabic PDF and three sample inputs. |
| [Windows deployment readiness](https://github.com/AymanAhmedAli/powershell-scripts/tree/main/WDS) | Use PowerShell to spot the missing sixth test in five recorded runs. The independent lab uses synthetic data, and the offline report runs without a WDS server or domain. |

### 🛠️ Tech Stack
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat)
![Metasploit](https://img.shields.io/badge/Metasploit-E34F26?style=flat)
![Windows](https://img.shields.io/badge/Windows_Server-0078D6?style=flat&logo=windows&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat&logo=cisco&logoColor=white)
![FortiGate](https://img.shields.io/badge/FortiGate-EE3124?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic_Stack-005571?style=flat&logo=elastic&logoColor=white)
![Hashcat](https://img.shields.io/badge/Hashcat-FF0000?style=flat&logoColor=white)
![John](https://img.shields.io/badge/John_the_Ripper-333333?style=flat&logoColor=white)

---

### Security lab results
| Lab | Tools | Result |
|-----|-------|--------|
| AD Dashboard — Auth & Session Security | PowerShell/Pode + JS | 12+ bugs found & fixed ✅ |
| AD Security Hardening | PowerShell + GPO | 13/14 Fixed ✅ |
| Metasploitable2 — vsftpd 2.3.4 (CVE-2011-2523) | Metasploit | Root shell ✅ |
| Metasploitable2 — Bindshell port 1524 | Netcat | Root shell ✅ |
| Metasploitable2 — Samba (CVE-2007-2447) | Metasploit | Root shell ✅ |
| Metasploitable2 — MySQL No Password | mysql CLI | DB access ✅ |
| Metasploitable2 — UnrealIRCd (CVE-2010-2075) | Metasploit | Root shell ✅ |
| TryHackMe — Blue (EternalBlue MS17-010) | Metasploit | SYSTEM ✅ |
| Password Cracking — /etc/shadow, MD5, SHA-1 | John + Hashcat + crunch | 9 hashes cracked ✅ |

---

### 📝 Security Writeups
- 🔍 [vsftpd 2.3.4 Analysis](https://github.com/AymanAhmedAli/Security-notes/blob/main/pentesting/vsftpd_writeup.md) — CVE-2011-2523
- 🌐 [Networking Security Notes](https://github.com/AymanAhmedAli/Security-notes/blob/main/networking/networking_notes.md)
- 📡 [CCNA Security Notes](https://github.com/AymanAhmedAli/Security-notes/blob/main/ccna/ccna_security_notes.md)
---

### 📂 Projects
- 🔥 [fortigate-elastic-siem](https://github.com/AymanAhmedAli/fortigate-elastic-siem) — Multi-source SIEM (FortiGate + AD + Elastic Stack) with two validated detection rules: Vertical Port Scan (MITRE T1046, 911 unique ports vs. 20-port threshold) and Brute Force Authentication (MITRE T1110, two-tier severity design).
- 🔐 [ad-operations-dashboard](https://github.com/AymanAhmedAli/ad-operations-dashboard) — AD-integrated IT ops dashboard with authentication, RBAC, and audit logging. Diagnosed and fixed a cross-origin session cookie bug via reverse proxy architecture.
- 🖥️ [glpi-asset-management](https://github.com/AymanAhmedAli/glpi-asset-management) — End-to-end IT Asset Management implementation
- 🔷 [powershell-scripts](https://github.com/AymanAhmedAli/powershell-scripts) — AD security auditing and IT automation scripts (17 scripts, 13/14 findings resolved with evidence)
- 🔑 [security-notes/password-cracking](https://github.com/AymanAhmedAli/Security-notes/tree/main/password-cracking) — Password cracking labs with John, Hashcat rules & mask attacks
- 🐍 [python-tools](https://github.com/AymanAhmedAli/python-tools) — Python Recon & Pentesting Tools (port scanner, subdomain enum, hash identifier)
- 🔧 [bash-scripts](https://github.com/AymanAhmedAli/bash-scripts) — Pentesting & Sysadmin Bash Tools
- 📒 [security-notes](https://github.com/AymanAhmedAli/Security-notes) — Networking, Pentesting & CCNA Notes
---

### Hands-on training

- **TryHackMe** · Platinum rank. Completed 58 rooms in 2026, including 20 Linux rooms. Longest streak of 33 days.
- **Hack The Box** · Completed four machines across Linux and Windows — Meow, Fawn, Dancing and Redeemer.
- **HTB Academy** · Completed seven modules, including the three in the *Cracking into Hack the Box* learning path.
- **INE** · eJPT practical training in progress.
- **Cisco Networking Academy** · Completed the three-course CCNA curriculum.
- **Microsoft SC-300** · Completed independent study of identity and access administration.

### 📫 Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/aymanahmedali/)

