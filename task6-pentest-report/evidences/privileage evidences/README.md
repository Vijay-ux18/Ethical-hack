# Task 5: Metasploitable 2 Recon, Exploitation & Privilege Escalation

Attack chain against Metasploitable 2 (192.168.56.101) from Kali (192.168.56.102) on an isolated VirtualBox host-only network. Three services exploited, unprivileged foothold escalated to root, every step paired with a control.

## Lab Build
    Kali: Adapter 1 NAT, Adapter 2 host-only vboxnet0 -> 192.168.56.102
    Metasploitable 2: Adapter 1 host-only vboxnet0 -> 192.168.56.101

![Victim login](evidence/01-victim-login.png)
![Reachability](evidence/02-reachability.png)

## Reconnaissance
Full TCP sweep then targeted banner grab. Triage excluded 22, 80, 3306, 5432, 5900, 8180 to keep the chain focused.

![Full scan](evidence/03-nmap-full.png)
![Targeted version scan](evidence/04-nmap-targeted.png)
![CVE mapping](evidence/06-cve-mapping.png)

## Findings

| Port | Service | Version | CVE | Severity |
|---|---|---|---|---|
| 21/tcp | vsftpd | 2.3.4 | CVE-2011-2523 | Critical (root) |
| 139/445 | Samba | 3.0.20-Debian | CVE-2007-2447 | Critical (root) |
| 3632/tcp | distccd | 1.x | CVE-2004-2687 | High (daemon) |
| 1524/tcp | ingreslock | - | - | High (bind root shell) |
| 6667/tcp | UnrealIRCd | 3.2.8.1 | CVE-2010-2075 | Critical (root) |

## Exploitation

### 1. vsftpd 2.3.4 backdoor (CVE-2011-2523)
Backdoored distributed tarball; `:)` in the username spawns a root listener on 6200. Module spawned it and `getuid` returned root.

![Root via backdoor](evidence/05-vsftpd-root.png)

### 2. Samba usermap_script (CVE-2007-2447)
Shell metacharacters in the username map script field execute as the Samba daemon, which runs as root.

![Root via Samba](evidence/07-samba-root.png)

### 3. distcc unauthenticated exec (CVE-2004-2687)
Deliberately unprivileged so escalation is genuine, not inherited.

![daemon shell](evidence/08-distcc-daemon.png)

## Enumeration
Kernel 2.6.24-16-server, msfadmin present, /etc/shadow unreadable as daemon, /usr/bin/sudo SUID.

![Enumeration](evidence/09-enum.png)

## Privilege Escalation

### Credential reuse
Default msfadmin:msfadmin and the account is in sudoers with (ALL) ALL.

![sudo -l](evidence/10-sudo-l.png)
![Root proof](evidence/11-root-proof.png)

### SUID review
/usr/bin/sudo requires a password, /bin/ping yields no shell, /usr/lib/pt_chown gives no exec.

## Defence Mapping

| Attack step | Prevention | Detection |
|---|---|---|
| vsftpd 2.3.4 | Verify upstream GPG/checksums, SFTP over FTP, close 21 | IDS signature on `USER .*:\)`, alert on 6200 |
| Samba usermap_script | Patch Samba, disable username map script, SMB signing, block 139/445 | SMB anomaly rules, file-integrity monitoring |
| distcc | `--allow` and bind 127.0.0.1, firewall 3632, dedicated user | Egress filter on 3632, execve auditing |
| Credential reuse | Unique passwords, disable defaults, SSH keys, MFA | Failed-login alerting, auth log review |
| SUID surface | Annual audit, drop the bit, /tmp noexec,nosuid | FIM on SUID binaries |

**If I had only one control:** patch management plus network segmentation. All three entry points were unpatched and network-exposed.

Controls applied in the lab:
![iptables](evidence/12-defence-iptables.png)
![SUID reduced](evidence/13-defence-suid.png)
![auth log detection](evidence/14-defence-detection.png)

## Cleanup
Shells exited, victim powered off.
![Cleanup](evidence/15-cleanup.png)

## References
- CVE-2011-2523 - https://nvd.nist.gov/vuln/detail/CVE-2011-2523
- CVE-2007-2447 - https://nvd.nist.gov/vuln/detail/CVE-2007-2447
- CVE-2004-2687 - https://nvd.nist.gov/vuln/detail/CVE-2004-2687
- GTFOBins - https://gtfobins.github.io/
