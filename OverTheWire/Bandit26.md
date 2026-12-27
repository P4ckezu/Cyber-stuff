# Bandit — Level 25 → 26

**Date:** 2026/12/22

## Objective
Use the key feature of the command more to your advantage.

## Commands used
```
ls - Lists files in the home directory, spotted bandit26.sshkey.
cat /etc/passwd - Shows every account and its login shell, bandit26's was set to /usr/bin/showtext instead of bash.
cat /usr/bin/showtext - Reads that script, it runs "more ~/text.txt" then exits.
ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220 - Logs in with the key (done with a tiny window + huge font so more can't fit the file and stops instead of quitting).
v - Pressed inside the --More-- prompt, opens the file in the vi editor.
:set shell=/bin/bash - In vi, sets which shell vi should launch.
:shell - In vi, drops into that shell, now i have a real bash prompt as bandit26.
cat /etc/bandit_pass/bandit26 - Reads the password for the next level.
```

## Thought process
So i didn't really know what to do so i just read through the commands i didn't know. I saw a sshkey so i copied it to my own home directory and tried to run it.
I got in but it threw me out instantly i went to check the login shell thing from /etc/passwd and found some file being executed once i log in.
I went to check what the file was and i found that its running in more which is a file reading command that shows file contents inside terminal and allows you to move down yourself.
So i made my terminal small and adjusted my font size so that it would not be able to print out everything. I tried logging in again and this time it didn't kick me out.
I opened vim editor and opened my own shell in bash using :set shell=/bin/bash; :shell and it worked i had a shell open and i found the password for the next level.
Also vi opens by pressing e at the --More-- part.

## Link
https://overthewire.org/wargames/bandit/bandit26.html
