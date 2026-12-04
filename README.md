# Cybersecurity notes

My personal cheat sheets from CTF practice and the PortSwigger Web Security Academy.
I use them as a quick reference during labs. For legal labs, CTFs and systems you are allowed to test only.

## PortSwigger Web Security Academy
- [`portswigger/server-side-vulnerabilities.md`](portswigger/server-side-vulnerabilities.md): my notes on the 14 labs of the "Server-side vulnerabilities" path: path traversal, access control, authentication, SSRF, file upload, OS command injection, SQL injection. Screenshots in [`portswigger/images/`](portswigger/images/).

## Active Directory
- [`active-directory/active-directory.md`](active-directory/active-directory.md): AD enumeration (whoami, ldapsearch, rpcclient, crackmapexec), Kerberoasting.

## Web
- [`web/web-attacks.md`](web/web-attacks.md): XSS, LFI, SSTI (Jinja2), JWT, SSRF, IDOR.

## Privilege escalation
- [`privilege-escalation/privilege-escalation.md`](privilege-escalation/privilege-escalation.md): Linux (sudo, SUID, capabilities, cron, PATH hijacking, kernel) and Windows (privileges, AlwaysInstallElevated).

## Post-exploitation
- [`post-exploitation/post-exploitation.md`](post-exploitation/post-exploitation.md): shell upgrades, file transfers, backgrounding shells.

## Forensics
- [`forensics/forensics.md`](forensics/forensics.md): binwalk, foremost, exiftool, steganography, Volatility.
- [`forensics/file-exploration.md`](forensics/file-exploration.md): file inspection, archives, binwalk, steganography tools.

## Tools
- [`tools/tools-syntax.md`](tools/tools-syntax.md): nmap, masscan, ffuf, gobuster, nikto, sqlmap, hydra, hash cracking.
- [`tools/offensive-quick-reference.md`](tools/offensive-quick-reference.md): short version: scanning, web enumeration, privilege escalation.
- [`tools/bash-automation.md`](tools/bash-automation.md): wordlist loops, a simple port-scan loop, parallel requests with xargs, grep over files.
- [`tools/linux-tricks.md`](tools/linux-tricks.md): small Linux one-liners.

## Misc
- [`misc/misc-techniques.md`](misc/misc-techniques.md): Java deserialization (ysoserial), race conditions, upload bypass, interactive shell.
