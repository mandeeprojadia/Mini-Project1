# EWB Cybersecurity Mini Project

**Project:** Security Assessment – Reconnaissance, Scanning & Vulnerability Analysis  
**Author:** Mohit  
**Programme:** BCA, Shekhawati Institute  
**Date:** 26 December 2026

## Overview
This repository contains an educational security assessment of a deliberately vulnerable Metasploitable 2 virtual machine using Kali Linux in an isolated VirtualBox host-only network.

## Scope
- Target recorded in evidence: `192.168.56.102` (Metasploitable 2)
- Passive reconnaissance: public WHOIS and Certificate Transparency information for `nmap.org`
- Active scanning and enumeration: only the local Metasploitable 2 lab target
- No production or third-party active testing is represented in this project.

## Methodology and tools
- Nmap: host discovery, TCP port scanning, service/version identification and selected enumeration scripts
- WhatWeb: web technology identification
- Nikto: web server configuration and exposure checks
- WHOIS / Certificate Transparency: passive domain information
- SearchSploit: local vulnerability-reference research

## Main observations
- FTP anonymous login was allowed; vsftpd 2.3.4 was identified.
- The saved FTP backdoor-check output reports CVE-2011-2523 and a test result of `uid=0(root)`. This output is included transparently as collected evidence.
- Samba 3.0.20-Debian was identified; anonymous READ/WRITE access was reported on some shares and SMB message signing was disabled.
- Telnet was exposed on TCP/23.
- Apache 2.2.8 and PHP 5.2.4 were identified; Nikto reported directory indexing and an exposed `phpinfo()` page.
- TCP/1524 was identified by service detection as a Metasploitable root-shell service.

See `Report/Final_Report.pdf` for the detailed findings, limitations and remediation plan.

## Repository structure
- `Report/` – final assessment report
- `Screenshots/` – screenshots S1 to S6
- `Outputs/` – saved text outputs from reconnaissance and scanning

## Safety notice
Metasploitable 2 is intentionally vulnerable. Keep it isolated in a host-only lab network. Do not expose it to the internet or scan systems without explicit authorization. Do not publish passwords, private keys, API tokens or personal credentials.

## Evidence caveats
Open ports alone do not prove vulnerabilities. Findings are based on the included scan output and are qualified in the report. Some checks did not establish exploitability; these limitations are documented rather than assumed away.
