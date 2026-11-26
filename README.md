# mm - MiniMSF

A compact CLI wrapper for authorized penetration testing on Kali Linux.

## ⚠️ Legal Disclaimer

This tool is provided **for authorized security testing and educational purposes only**.
Use it **only** on systems you own or have explicit written permission to test.
The author accepts no liability for misuse.

## Features

- `mm s` — nmap scan (SYN + version + OS detection)
- `mm w` — web scan (whatweb + nikto + gobuster)
- `mm p` — generate payload via msfvenom
- `mm l` — msf multi/handler listener
- `mm v` — preset: vsftpd 2.3.4 (CVE-2011-2523)
- `mm sm` — preset: Samba usermap_script (CVE-2007-2447)
- `mm un` — preset: UnrealIRCd (CVE-2010-2075)
- `mm jr` — preset: Java RMI
- `mm dc` — preset: distcc (CVE-2004-2687)
- `mm pf` — preset: ProFTPD mod_copy (CVE-2015-3306)
- `mm pg` — preset: PostgreSQL
- `mm tc` — preset: Tomcat Manager
- `mm auto` — auto scan + exploit

## Installation

```bash
git clone https://github.com/YOUR-USERNAME/minimsf.git
cd minimsf
chmod +x minimsf.py
sudo ln -s "$(pwd)/minimsf.py" /usr/local/bin/mm