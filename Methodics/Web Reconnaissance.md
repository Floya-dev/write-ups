# Port Scanning
**All ports scan**
```bash
nmap -p- -T4 <IP>
```
## Explanation
`nmap` = [Utility for network discovery and security auditing](https://archlinux.org/packages/extra/x86_64/nmap/)
`-p-` = Performs a port scan for all 65,535 TCP ports
`-T4` = Timing template (scan go fast)
**Service scan**
```bash
nmap -sC -sV <IP>
```
## Explanation
`nmap` = [Utility for network discovery and security auditing](https://archlinux.org/packages/extra/x86_64/nmap/)
`-sC` = Equivalent to `--script=default`
`-sV` = Probe open ports to determine service/version info
## Expectation
`80` = http
`443` = https
## Out of scope
For [TryHackMe](https://tryhackme.com/), if not explicitly mentioned in description, port `22` (ssh) is out of scope. This port used for maintenance and access from the creators. 
# Web Enumeration
Access `http://<IP>:[other ports]`
Curl headers `curl -I <IP>`
View page source `Ctrl + U`, check HTML/CSS/JS comments, `robots.txt`, `sitemap.xml`
Find hidden directories `gobuster dir -u http://<IP> -w <WORDLIST>`
## Explanation
Headers can expose server details, or custom flags
Developer comments in code can reveal endpoints, API keys or debug flags
Checking `robots.txt` and `sitemap.xml` are disallowed for bots, direct access can provide flags or extra portals
# Tech Fingerprinting
```bash
nmap -sV --script=http-enum,banner <IP>
```
## Explanation
Find server types, frameworks or libraries
`nmap` = [Utility for network discovery and security auditing](https://archlinux.org/packages/extra/x86_64/nmap/)
`-sV` = Probe open ports to determine service/version info
`--script=http-enum,banner` = Uses `http-enum` and `banner` scripts for scanning technologies and services