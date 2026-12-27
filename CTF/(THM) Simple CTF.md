# Simple CTF

NOT DONE YET
**Date:** 2026/12/27  

## Objective
Enumerate a web server to find a vulnerable CMS and the exploit that works against it. (Only halfway through the room, exploit and flags are next time.)

## Solution

Used nmap, two services running under port 1000 and SSH on a higher port. The homepage was just the default Apache page, so i ran gobuster to find hidden folders.
robots.txt and server-status were distractions, but /simple runs CMS Made Simple, and the version 2.2.8 was shown on the site.
With the software and version i ran searchsploit and found CMS Made Simple 2.2.10 SQL Injection. Since 2.2.8 is below 2.2.10 it makes it vulnerable. I opened the exploit using searchsploit to read it and grab the CVE before running anything.

```
nmap -sV <IP> - Scans for open ports and service versions.
gobuster dir -u http://<IP> -w <wordlist> - Brute forces hidden files/folders the site doesn't link to.
searchsploit "CMS Made Simple" - Searches a local copy of Exploit-DB for known exploits matching the software.
searchsploit -x php/webapps/46635.py - Opens the exploit file so i can read what it does and find the CVE.
```

## Learned
- The default Apache page usually means nothing, the real app is in a hidden folder.
- Once you know the software and its version, searchsploit tells you if a known exploit exists.
- Read an exploit before running it so you know what it actually does.

## Link
https://tryhackme.com/room/easyctf
