# Network Scanning and Host Enumeration with Nmap

## Author
Haseeb ur Rehman

## Objective
This project demonstrates network reconnaissance and host enumeration using Nmap in a controlled lab environment.

## Tools Used
- Kali Linux
- Nmap
- Metasploitable 2
- VMware

## Lab Environment
Attacker: Kali Linux
Target: Metasploitable 2
Network: NAT

# Network Scanning and Host Enumeration with Nmap

## Project Overview

This project demonstrates network reconnaissance, service enumeration, operating system detection, and vulnerability identification using Nmap in a controlled lab environment.

## Objectives

- Perform host discovery
- Identify open TCP ports
- Detect running services and versions
- Identify the target operating system
- Execute Nmap NSE scripts
- Identify known vulnerabilities
- Document security findings

## Lab Environment

| Component | Details |
|----------|---------|
| Attacker | Kali Linux |
| Target | Metasploitable 2 |
| Hypervisor | VMware |
| Network | NAT |

## Tools

- Kali Linux
- Nmap
- VMware
- Metasploitable 2

## Scans Performed

- Host Discovery
- Basic Port Scan
- Service Version Detection
- OS Detection
- Default NSE Scripts
- Vulnerability Scan

## Key Findings

- Anonymous FTP Login Enabled
- vsFTPd 2.3.4 Detected
- Multiple Legacy Services
- Apache Tomcat Detected
- MySQL & PostgreSQL Running
- Multiple Known Vulnerabilities

## Project Structure

```
Nmap-Host-Enumeration/
│── README.md
│── commands.md
│── report/
│── screenshot/
└── scan-result/
```

## Disclaimer

This project was conducted only against Metasploitable 2, an intentionally vulnerable machine, in a controlled lab environment.
