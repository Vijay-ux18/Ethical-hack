# Task 2: Reconnaissance and Network Scanning

Performed active reconnaissance, host discovery, full port scanning, service/version detection, and vulnerability research against **Metasploitable 2** in an isolated VirtualBox Host-Only lab (`192.168.56.0/24` on `vboxnet0`).

## Lab Environment
- **Attacker Machine:** Kali Linux (`192.168.56.102`)
- **Target Machine:** Metasploitable 2 (`192.168.56.101`)
- **Network:** VirtualBox Host-Only Adapter (`vboxnet0`, isolated—no internet access)
- **Tools Used:** Nmap, Netdiscover, SearchSploit, NVD / Exploit-DB

## Methodology & Commands Executed
1. **Host Discovery:** `nmap -sn 192.168.56.0/24 -oN scans/01-host-discovery.txt` and `sudo netdiscover -i eth0 -r 192.168.56.0/24`
2. **Full Port Scan:** `nmap -p- -T4 192.168.56.101 -oN scans/02-all-ports.txt`
3. **Service & Version Detection:** `nmap -sV -sC -O 192.168.56.101 -oN scans/03-service-versions.txt`
4. **Vulnerability Script Scan:** `nmap --script vuln 192.168.56.101 -oN scans/04-vuln-scripts.txt`
5. **Vulnerability Lookup:** Mapped detected versions against Exploit-DB (`searchsploit`) and NVD.

## Findings Table

| Port / Protocol | Service | Detected Version | Notable Vulnerability / CVE | Severity | Reference |
|---|---|---|---|---|---|
| 21/tcp | ftp | vsftpd 2.3.4 | Backdoor Command Execution (CVE-2011-2523) | Critical | Exploit-DB 17491 |
| 22/tcp | ssh | OpenSSH 4.7p1 | Outdated OpenSSH version; weak ciphers | Medium | NVD |
| 23/tcp | telnet | Linux telnetd | Cleartext authentication / unencrypted traffic | High | CWE-319 |
| 80/tcp | http | Apache httpd 2.2.8 | Outdated Apache; hosts vulnerable DVWA app | High | NVD |
| 139/445/tcp | netbios/smb | Samba 3.0.20-Debian | Username map script RCE (CVE-2007-2447) | Critical | Exploit-DB 16320 |
| 3632/tcp | distccd | distccd v1 | Remote Command Execution (CVE-2004-2687) | Critical | Exploit-DB 9915 |
| 6667/tcp | irc | UnrealIRCd | Backdoor Command Execution (CVE-2010-2075) | Critical | Exploit-DB 16922 |

## Scan Outputs
- `scans/01-host-discovery.txt`
- `scans/02-all-ports.txt`
- `scans/03-service-versions.txt`
- `scans/04-vuln-scripts.txt`

## Screenshots
- [Host Discovery](screenshots/01-host-discovery.png)
- [All Ports Scan](screenshots/02-all-ports-scan.png)
- [Service and Version Detection](screenshots/03-service-version-detection.png)
- [Nmap Vulnerability Scripts](screenshots/04-nmap-vuln-scripts.png)
- [Vulnerability Lookup](screenshots/05-vuln-lookup.png)
