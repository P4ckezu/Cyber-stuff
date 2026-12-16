# Bandit — Level 16 → 17

**Date:** 2026/11/30  
**Status:** Complete

## Objective
Retrieve the credentials by submitting the password of the current level to a port on localhost in the range 310000-32000.

## Commands used
```
man nmap - manual for nmap
nmap -sV -p 31000-32000 localhost - Port scans the given ports on localhost and tries to figure out which protocols they use.
echo "<Password>" | openssl s_client -quiet -connect localhost:31790 - Pipes the current password through the connection to the port 31790.
```

## Thought process
I know that ill have to use nmap since ive used it before but im not sure which options so let me read through.  
So i found quite many that i did try but only one really gave me what i was looking for which was -sV.  
sV tries to figure out what software or protocol is running behind them. So i did the correct thing now i did what i did on the last level.  
So i piped the current levels password using echo to the openssl command and got a private key. I saved the private key on my own VM.  
I exited bandit 16 and used ssh -i bandit17.key bandit17@bandit.labs.overthewire.org and i got in the current bandit ended a bit ago but this is just how i logged into the next one.

## Link
https://overthewire.org/wargames/bandit/bandit17.html
