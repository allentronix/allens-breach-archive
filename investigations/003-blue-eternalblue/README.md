# EternalBlue (MS17-010)

## Overview

EternalBlue is a Windows vulnerability exploit that targets the Server Message Block version 1 (SMBv1) protocol.

**What is SMB?**

SMB (Server Message Block) is a network protocol used by Windows computers to share files, folders and printers over a network. It allows computers to communicate and access shared resources.

EternalBlue takes advantage of weaknesses in Microsoft's SMBv1 implementation to achieve remote code execution on vulnerable systems.

Microsoft addressed the vulnerability through the MS17-010 security update released in March 2017.

EternalBlue became widely known in April 2017 following its public disclosure. It gained even more attention in May 2017 when it was used in the WannaCry ransomware outbreak. Attackers exploited vulnerable Windows systems to spread the ransomware across networks, encrypt files and demand ransom payments from affected organisations worldwide.

## My Practical Experience

I explored EternalBlue through the **Blue room on TryHackMe**, using Nmap and the Metasploit Framework.

My approach involved:

1. Used **Nmap** to scan the target and identify open ports and running services.
2. Identified the SMB service and researched potential vulnerabilities affecting it.
3. Discovered the MS17-010 vulnerability associated with EternalBlue.
4. Used **Metasploit** to check whether the target was vulnerable.
5. Selected the EternalBlue exploit module and configured a Windows x64 reverse TCP payload.
6. Successfully exploited the vulnerable lab machine and obtained a command shell.

## Key Takeaway

This exercise helped me understand how network scanning, vulnerability research and exploitation fit together during a security assessment.

It also highlighted the importance of timely security updates, disabling outdated protocols such as SMBv1 and properly securing network services.

## References

- [Microsoft MS17-010 Security Bulletin](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)
- [TryHackMe – Blue Room](https://tryhackme.com/room/blue)
- [Microsoft – WannaCry Ransomware](https://www.microsoft.com/en-us/security/blog/2017/05/12/wannacrypt-ransomware-worm-targets-out-of-date-systems/)

---

**Tools:** Nmap, Metasploit Framework
