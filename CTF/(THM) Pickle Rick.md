# Pickle Rick

**Date:** 2026/12/16  
**Status:** Complete

## Objective
Exploit a Rick and Morty themed website to find three secret ingredients hidden across the machine. (Flags/answers left out on purpose, just the method.)

## Solution

Scan for open ports. -sV finds service versions, -sC runs basic scripts. Only SSH (22) and HTTP (80) were open:

```
nmap -sV -sC <IP>
```

SSH gave me "Permission denied (publickey)", so the box only takes a key i don't have. The website was the way in. Fetch the raw page source to see HTML comments the browser hides. A username was hidden in one:

```
curl http://<IP>
```

The page looked empty, so brute-force hidden files and pages. -x php also tries a .php ending on each word. This found robots.txt (one weird string in it, which was the password) and login.php:

```
gobuster dir -u http://<IP> -w <wordlist> -x php
```

Logging in gave me a command panel that runs shell commands straight on the machine, so basically a terminal in the browser. A long Base64 string in the page source decoded layer by layer to "rabbit hole", so a troll:

```
base64 -d
```

List the files in the current folder. The first ingredient was here:

```
ls
```

cat was disabled on purpose, so read the file with another reader:

```
less <file>
```

clue.txt said to look around the filesystem. Personal files live in /home, so list the users:

```
ls /home
```

The second ingredient was in rick's folder. The file name has a space, so the path goes in quotes:

```
less "/home/rick/second ingredients"
```

The last one was in /root, which a normal user can't read. Check what i'm allowed to run as root. It was everything with no password (big misconfig):

```
sudo -l
```

Read the admin-only folder as root to get the third ingredient:

```
sudo ls /root
sudo less /root/<file>
```

## Learned
- You find hidden files by enumerating, not guessing.
- A command box is a shell so treat web input as runnable.
- If one command is blocked (cat), another does the same job (less).
- sudo -l is the first thing to check once you're in.
- Don't waste time on rabbit holes.

## Link
https://tryhackme.com/room/picklerick
