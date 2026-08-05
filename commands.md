# Commands Used

## Host Discovery

Command:
nmap -sn <Target-IP>

Purpose:
Checks whether the target host is online without performing a port scan.


Expected Output:
Host is up

Explanation:
The scan verifies whether the target system is online before performing any port scanning.

## Service Version Detection

Command:
nmap -sV <Target-IP>

Purpose:
Identifies the version of services running on open ports.

## Operating System Detection

Command:
sudo nmap -O <Target-IP>

Purpose:
Attempts to identify the target operating system using TCP/IP fingerprinting.

## Default NSE Scripts

Command:
sudo nmap -sC <Target-IP>

Purpose:
Runs Nmap's default NSE scripts to gather additional information about services.
