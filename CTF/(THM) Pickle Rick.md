# Pickle Rick

**Date:** 2026/12/16  
**Status:** Complete

## Objective
Exploit a Rick and Morty themed website to find three secret ingredients hidden  
across the machine. (Flags/answers left out on purpose, just the method.)

## Commands used
```
nmap -sV -sC <IP> - Scans for open ports, -sV finds service versions, -sC runs basic scripts.
curl http://<IP> - Fetches the raw page source so i can see HTML comments the browser hides.
gobuster dir -u http://<IP> -w <wordlist> -x php - Brute-forces hidden files/pages, -x php also tries a .php ending on each word.
ls - Lists files in the current folder.
less <file> - Reads a file (used because cat was disabled).
ls /home - Lists the users on the machine.
less "/home/rick/second ingredients" - Reads a file whose name has a space so the path is in quotes.
sudo -l - Shows which commands im allowed to run as root.
sudo ls /root / sudo less /root/<file> - Runs commands as root to read the admin-only folder.
base64 -d - Decodes Base64 text (used on a rabbit-hole string).
```

## Thought process
SSH gave me "Permission denied (publickey)" so that was a dead end, the box only  
takes a key i don't have. So the website was the way in. I curled the page and  
found a username hidden in an HTML comment. The page itself looked empty, so i  
used gobuster to find files that aren't linked anywhere. That turned up  
robots.txt which had one weird string in it, which turned out to be the password,  
and login.php .

Logging in gave me a command panel, which i first thought was some HTML thing but  
it actually runs shell commands straight on the machine, so basically a terminal  
in the browser. There was a long Base64 string in the page source, i peeled it  
layer by layer with base64 -d but it just decoded to "rabbit hole", so a troll.  
Good lesson to not waste time on traps.

First ingredient i found with ls and read with less, cat was disabled on purpose  
so i used another reader. clue.txt told me to look around the filesystem.  
Personal files live in /home, so i checked rick's folder and found the second  
ingredient, the file name had a space so i had to quote the path. The last one  
was in /root which a normal user can't read, so i checked sudo -l and saw i could  
run anything as root with no password (big misconfig). sudo got me the third one.  
Done.

## Takeaways
- You find hidden files by enumerating, not guessing.
- A command box is a shell so treat web input as runnable.
- If one command is blocked (cat), another does the same job (less).
- sudo -l is the first thing to check once you're in.

## Link
https://tryhackme.com/room/picklerick
