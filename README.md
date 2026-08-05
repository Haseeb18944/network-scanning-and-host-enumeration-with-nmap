# Network Scanning and Host Enumeration with Nmap

## Project Overview

This project demonstrates network reconnaissance and host enumeration using **Nmap** against **Metasploitable 2** in a controlled lab environment. The objective is to identify active hosts, enumerate services, detect the operating system, and identify known vulnerabilities using Nmap and its NSE scripts.

---

## Objectives

- Perform Host Discovery
- Perform TCP Port Scanning
- Detect Running Services and Versions
- Identify Target Operating System
- Execute Nmap NSE Scripts
- Identify Known Vulnerabilities
- Document Security Findings

---

## Lab Environment

| Component | Details |
|-----------|---------|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization | VMware |
| Network Mode | NAT |

---

## Tools Used

- Kali Linux
- Nmap
- Metasploitable 2
- VMware Workstation

---

## Scans Performed

| Scan | Purpose |
|------|---------|
| Host Discovery (`-sn`) | Check if target is online |
| Basic Port Scan | Discover open TCP ports |
| Service Version Detection (`-sV`) | Identify service versions |
| OS Detection (`-O`) | Detect operating system |
| Default NSE Scripts (`-sC`) | Gather additional service information |
| Vulnerability Scan (`--script vuln`) | Identify known vulnerabilities |

---

## Key Findings

- Anonymous FTP Login Enabled
- vsFTPd 2.3.4 Detected
- Apache Tomcat Detected
- Multiple Legacy Services
- MySQL and PostgreSQL Running
- Multiple Known Vulnerabilities Identified

---

## Project Structure

```
network-scanning-and-host-enumeration-with-nmap/
│── README.md
│── CHANGELOG.md
│── LICENSE
│── commands.md
│── reports/
│   └── findings.md
│── scan-results/
│── screenshots/
```

---

## Screenshots

Project screenshots are available in the **screenshots/** directory.

---

## Disclaimer

This project was performed only against **Metasploitable 2**, an intentionally vulnerable machine, in a controlled lab environment for educational purposes. No unauthorized systems were scanned or tested.
