# Carina Esparza | Cybersecurity Portfolio

📍 San Antonio, TX | 🔗 [LinkedIn](https://www.linkedin.com/in/carina-esparza-199994316) | 🏆 [NCL Scouting Report](https://cyberskyline.com/report/3E4VCHMB6NRW) | 🦊 [GitLab](https://gitlab.com/carinaonigiri) | ✉️ carinaonigiri@gmail.com

## 🛡️ About Me

Cybersecurity student with 8+ years of operational experience in healthcare compliance, risk management, and precise documentation, transitioning into hands-on technical defense. Bilingual (English/Spanish), detail-oriented, and focused on SOC Analysis, Threat Detection, and Governance, Risk & Compliance (GRC).

- 🎯 **Target Roles:** SOC Analyst (Tier 1) | GRC Analyst | Information Security Associate
- 🛠️ **Leadership & Practice:** NCL Team Captain, NightHAX (Fall 2026) | Club Captain, NightHAX (Spring 2027) | Home SOC Lab | CTF Competitions (NCL, DEADFACE, HTB)
- 🎓 **Education:** A.A.S. in Cyber Defense, Northeast Lakeview College (Expected Dec 2027, 3.7 GPA) | Phi Theta Kappa | CIMA-LSAMP Scholar

## 🧰 Technical Skills & Tools

| Category | Tools & Competencies |
|---|---|
| SIEM, Detection & Monitoring | Wazuh, Suricata (IDS), Elastic / Kibana (KQL), Sysmon, Windows Event Logs (4624, 4625, 4698, 7045), Alert Tuning, Wireshark, tshark, tcpdump, .pcap Analysis, Log Triage |
| Digital Forensics & Analysis | FTK Imager, .E01 Disk Image Triage, YARA, SQLite Forensics, ExifTool, CyberChef, Hashcat, John the Ripper, Regex String Carving |
| Networking & Infrastructure | Cisco IOS & Packet Tracer, Routing & Switching (EIGRP, RIP), VLANs, Subnetting, TCP/IP, DNS, Port Mirroring, OpenWrt, WireGuard, SSH, Nmap, SMB |
| Operating Systems & Virtualization | Linux (Ubuntu, Kali, CLI, Bash, systemd), Windows (PowerShell, WinRE, NTFS, Group Policy, Active Directory Basics), KVM / libvirt, VirtualBox |
| Scripting & Governance | Python, SQL (MySQL), NIST CSF, NIST SP 800-63B-4, MITRE ATT&CK, HIPAA Compliance, RBAC, Defense-in-Depth |
| Platforms & Competitions | TryHackMe, Hack The Box, LetsDefend, National Cyber League (NCL), DEADFACE CTF |

## 🚀 Featured Projects & Lab Work

### 1. Home Cybersecurity Lab: Wazuh + Suricata SIEM

**Objective:** Build an end-to-end passive network monitoring and SIEM lab on repurposed hardware to practice log ingestion, custom detection writing, and false-positive alert tuning.

**Environment:** Ubuntu 26.04.1 LTS, KVM/libvirt (Ubuntu Server 24.04 VM), Wazuh 4.14.9, Suricata 8.0.3, GL.iNet Beryl AX (OpenWrt), TP-Link TL-SG108E Switch, TP-Link UE300 Capture Adapter.

**Key Actions:**
- Isolated lab traffic on a dedicated 192.168.8.0/24 subnet and configured switch port mirroring (port 1 → port 8) to feed a passive, IP-less capture adapter in promiscuous mode (capture-iface.service with GRO/LRO offloading disabled).
- Deployed Wazuh 4.14.9 all-in-one in a KVM VM with a static DHCP reservation (192.168.122.43) and enrolled the host agent to forward Suricata eve.json alerts over 1514/tcp.
- Configured Suricata 8.0.3 (af-packet mode) with 53,484 enabled Emerging Threats Open rules, wrote a custom HTTP User-Agent rule (SID 1000001), persisted it in update.yaml, and verified end-to-end alerting in Wazuh (rule 86601).
- Investigated 981 noisy "SURICATA Ethertype unknown" alerts (SID 2200121, Ethertype 0x8899 Realtek broadcasts), suppressed the rule via disable.conf, and confirmed custom detection remained active.

📄 [Read Full Lab Build & Troubleshooting Write-Up](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/wazuh-suricata-home-lab.md)

### 2. National Cyber League (NCL) Fall 2026 — Individual & Team Games

**Objective:** Compete in the NCL Fall 2026 season, a national performance-based cybersecurity competition, as an individual competitor and as NightHAX Team Captain.

**Results:**
- **Individual Game:** Platinum Badge — 1,269th / 5,961 (79th percentile, Standard Student Bracket), 90.4% accuracy
- **Top Categories:** Enumeration & Exploitation (91st percentile), Web Application Exploitation (85th), Forensics (85th)
- **Team Game:** Team Captain, NightHAX — Platinum Badge (61st percentile overall); organized the roster and tracked category coverage across team members

**Tools Used:** Kali Linux, Wireshark, tshark, YARA, sqlite3, Nmap, John the Ripper, Hashcat, CyberChef, Python, Bash (grep/awk)

🏆 [View Verified NCL Scouting Report](https://cyberskyline.com/report/3E4VCHMB6NRW)

> *Per NCL Rules of Conduct, challenge solutions are not published online.*

### 3. Digital Forensics & Artifact Extraction (HTB Holmes CTF 2026)

**Objective:** Conduct forensic triage on a 13.9 GB .E01 disk image to trace VPN configurations, parse raw database artifacts, and extract compromised credentials.

**Environment:** FTK Imager, PowerShell CLI, Regular Expressions (regex), Windows File System (NTFS).

**Key Actions:**
- Mounted and navigated a 13.9 GB .E01 forensic image; isolated user activity profiles and staging notes (todo.txt).
- Extracted OpenVPN telemetry (spur.log) to uncover external server IPs, assigned tunnel addresses, and certificate CNs.
- Scripted a custom PowerShell string-carving routine to parse unindexed SQLite application databases (Logs.db).
- Recovered a compromised account's username (spurio9@murknet.htb) and cleartext password through forensic text-pattern reconstruction.

📄 [Read Full Forensic Investigation Report](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/ctf-reichenbach-forensics.md)

### 4. Conduct Unbecoming (DEADFACE CTF 2026)

**Objective:** Investigate a breached university document using steganography analysis, metadata inspection, and custom Python grid-decoding to extract a printer tracking code (MIC) and recover the flag.

**Environment:** Kali Linux, ExifTool, Aperi'Solve, Python.

**Key Actions:**
- Validated file integrity and inspected image metadata, identifying 4:4:4 chroma subsampling configured for preservation of fine details.
- Examined the document for machine identification codes (MIC) and isolated the faint dot grid in the bottom-right corner.
- Used custom Python parsing on an enhanced blue-channel crop to decode the 8x13 dot matrix into ASCII characters.
- Recovered the printer asset ID and successfully submitted the flag (deadface{NVU-PRINT-17}).

📄 [Read Full Investigation Write-Up](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/ctf-deadface-conduct-unbecoming.md)

### 5. DNS Resolution Failure — Incident Report (Google Cybersecurity Certificate Activity)

**Objective:** Analyze a tcpdump log from a simulated incident where customers could not reach a website, identify the failing protocol, and write an incident report.

**Environment:** tcpdump log analysis (course-provided scenario).

**Key Actions:**
- Identified ICMP "port unreachable" (type 3, code 3) replies from the DNS server (203.0.113.2) to UDP/53 A-record queries.
- Traced the failed lookup by its DNS query ID (35084) to link the request to the error.
- Ranked 3 root-cause hypotheses (service outage, firewall/ACL block, DoS) and wrote containment and escalation recommendations.

📄 [Read Full Incident Report](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/incident-report-dns-triage.md)

### 6. Defense-in-Depth Security Recommendations for IOTBN Inc. (GRC — Course Project)

**Objective:** Design a practical, low-cost, 7-layer security architecture and implementation checklist for a 15-employee business deploying Windows 11 Pro workstations with no in-house IT team.

**Frameworks & Controls:** NIST SP 800-63B-4, CISA Small Business Guidance, Group Policy / Microsoft Intune, AppLocker, BitLocker, 3-2-1 Backup Strategy.

**Key Actions:**
- Developed layered controls across Physical Security, Access & Authentication (12+ char passphrases + MFA + least privilege), OS Hardening (GPO inactivity locks, USB blocking, SMBv1 disabled), and Application Allow-Listing (AppLocker audit-to-enforce rollout).
- Specified network and data protections including WPA2/WPA3-Personal, VPN with MFA, BitLocker with Entra ID key escrow, and quarterly restore testing.
- Delivered an executive-ready governance checklist mapping each control to an owner and review cadence.

📄 [Read Full Defense-in-Depth Report](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/defense-in-depth-iotbn-inc.md)

### 7. Windows Boot Troubleshooting Knowledge Base (Course Project)

**Objective:** Document diagnosis and recovery procedures for two common Windows startup failures ("No Boot Device Found" and BSOD at startup) in a structured, step-by-step knowledge base format.

**Environment:** Windows Recovery Environment (WinRE), Command Prompt, BIOS/UEFI.

**Key Actions:**
- Mapped symptoms to root causes, including drive detection, boot order/mode mismatches, corrupted BCD, bad drivers, and faulty updates.
- Documented separate repair paths for UEFI/GPT (diskpart, bcdboot) and Legacy BIOS/MBR (bootrec) systems.
- Wrote a BSOD recovery sequence using Safe Mode, driver rollback, update removal, and offline chkdsk / sfc scans.

📄 [Read the Full Troubleshooting Guide](https://github.com/crodriguez946/cybersecurity-portfolio/blob/main/reports/windows-boot-troubleshooting-guide.md)

## 🏆 Certifications, Badges & Affiliations

- **Certifications:** Google Cybersecurity Certificate | TryHackMe Pre-Security (SEC0) | Cisco CCST Networking (In Progress)
- **Badges:** Anthropic AI Fluency for Students | Anthropic AI Fluency: Framework & Foundations (2026)
- **NCL Fall 2026:** Individual Platinum (79th percentile) | Team Platinum as Captain (61st percentile)
- **Affiliations:** NightHAX Cybersecurity Club | DEF CON SATX | Phi Theta Kappa Honor Society
