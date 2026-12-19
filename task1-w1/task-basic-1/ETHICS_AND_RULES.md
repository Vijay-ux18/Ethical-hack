# Ethics, Rules of Engagement & Cyber Laws

## 1. Core Golden Rule
**Only test systems you explicitly own or have written authorization to test.** Unauthorized scanning, exploitation, or data access is illegal regardless of intent.

## 2. Rules of Engagement (RoE) for This Lab
- **Strict Scope:** Testing is strictly restricted to the isolated virtual network (`192.168.56.0/24` on `vboxnet0`).
- **No External Traffic:** No Bridged or NAT adapters are attached during testing to prevent accidental scanning of home Wi-Fi or public internet targets.
- **No Real Credentials or Data:** Only intentionally vulnerable training targets (Metasploitable 2, DVWA, TryHackMe) are used.
- **Responsible Documentation:** All findings, screenshots, and commands are documented for educational and defensive learning purposes only.

## 3. Laws on Unauthorized Access

### India — Information Technology Act, 2000 (IT Act)
- **Section 43:** Penalty and compensation for unauthorized access, downloading/copying data, introducing viruses, or causing denial of service (DoS) to a computer system.
- **Section 66:** Criminalizes dishonest or fraudulent computer-related offenses under Section 43 (imprisonment up to 3 years, fine, or both).
- **Section 66B–66F:** Covers receiving stolen computer resources, identity theft, cheating by personation, privacy violations, and cyber terrorism.

### International Reference Laws
- **United States — Computer Fraud and Abuse Act (CFAA, 18 U.S.C. § 1030):** Prohibits unauthorized access or exceeding authorized access to protected computers.
- **United Kingdom — Computer Misuse Act 1990:** Criminalizes unauthorized access to computer material, access with intent to commit further offenses, and unauthorized modification.

## 4. Responsible Disclosure Principles
If a vulnerability is discovered outside a lab on a real system:
1. Stop testing immediately—do not extract or modify data.
2. Document the issue clearly with minimal proof of concept.
3. Report it privately to the system owner or via an authorized Bug Bounty / Vulnerability Disclosure Program (VDP).
