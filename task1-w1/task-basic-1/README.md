# Home Hacking Lab Setup

A safe, isolated ethical hacking lab built with **VirtualBox**, **Kali Linux**, and **Metasploitable 2 (including DVWA)** on a **Host-Only network (`vboxnet0`)** with no internet or home LAN access.

## Objectives
- Configure an isolated virtual network (`192.168.56.0/24`) using VirtualBox Host-Only Adapter.
- Deploy **Kali Linux** as the attacker machine and **Metasploitable 2 (DVWA)** as the intentionally vulnerable target.
- Verify internal lab connectivity while confirming no external internet access.
- Document **Rules of Engagement**, **unauthorized access laws**, and **25 essential Linux commands**.

## Network Architecture Diagram

    +-----------------------------------------------------------------------+
    |                       Host Machine (Ubuntu 26.04)                     |
    |                                                                       |
    |   +---------------------------------------------------------------+   |
    |   |        VirtualBox Host-Only Network: vboxnet0                 |   |
    |   |        Subnet: 192.168.56.0/24  |  Gateway: 192.168.56.1      |   |
    |   |        [NO INTERNET ACCESS  |  NO HOME LAN ACCESS]            |   |
    |   +-------------------------------+-------------------------------+   |
    |                 |                                 |                   |
    |                 v                                 v                   |
    |   +---------------------------+     +-----------------------------+   |
    |   |   Kali Linux (Attacker)   |     | Metasploitable 2 (Target)   |   |
    |   |   IP: 192.168.56.102      | --> | IP: 192.168.56.101          |   |
    |   |   Adapter: Host-only      |     | Services: FTP, SSH, DVWA    |   |
    |   +---------------------------+     +-----------------------------+   |
    +-----------------------------------------------------------------------+

## Lab Setup Steps

### 1. Create Isolated Host-Only Network (`vboxnet0`)
On the Ubuntu host terminal:

    sudo modprobe vboxdrv
    VBoxManage hostonlyif create
    VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0

*(Note: Secure Boot validation was disabled via MOK management to allow loading the VirtualBox `vboxdrv` kernel module.)*

### 2. Configure Virtual Machines
- **Kali Linux (`kali-linux-2026.3-virtualbox-amd64`)**
  - Network -> Adapter 1: **Host-only Adapter**, Name: **`vboxnet0`**
  - Assigned IP: `192.168.56.102`
- **Metasploitable 2**
  - OS: Linux / Ubuntu (64-bit), RAM: 1024 MB, Existing Disk: `Metasploitable.vmdk`
  - Network -> Adapter 1: **Host-only Adapter**, Name: **`vboxnet0`**
  - Assigned IP: `192.168.56.101`

### 3. Verification Results
- **Kali IP Check:** `ip a` confirmed `eth0` assigned `192.168.56.102/24`.
- **Metasploitable 2 IP Check:** `ifconfig` confirmed `eth0` assigned `192.168.56.101/24`.
- **Target Reachability & Scan:** `ping -c 4 192.168.56.101` and `nmap -sV 192.168.56.101` confirmed connectivity and enumerated open services.
- **Internet Isolation Test:** `ping -c 4 8.8.8.8` returned `Network is unreachable`, confirming isolation from the public internet.
- **DVWA Access:** Accessed DVWA from Kali's Firefox browser at `http://192.168.56.101/dvwa/`.

## Screenshots
- [01 - Kali Host-Only Network Settings](screenshots/01-kali-host-only-network.jpg)
- [02 - Metasploitable 2 Network Settings](screenshots/02-metasploitable-network-settings.jpg)
- [03 - Kali IP Address (`ip a`)](screenshots/03-kali-ip-address.png)
- [04 - Metasploitable 2 IP Address (`ifconfig`)](screenshots/04-metasploitable-ip-address.png)
- [05 - Kali Ping & Nmap Scan of Metasploitable 2](screenshots/05-kali-scan-metasploitable.png)
- [06 - Isolation Proof (`ping 8.8.8.8` Unreachable)](screenshots/06-isolation-ping-failed.png)
- [07 - DVWA Access from Kali](screenshots/07-dvwa-access-from-kali.png)

## Additional Documentation
- [Ethics, Rules of Engagement & Cyber Laws](ETHICS_AND_RULES.md)
- [25 Essential Linux Commands](LINUX_25_COMMANDS.md)
