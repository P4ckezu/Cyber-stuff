# Bandit — Level 26 → 27

**Date:** 2026/12/27

## Objective
Use the setuid binary inside bandit26 to get the password

## Commands used
```
ls -la - Lists directory contents.
./bandit27-do cat /etc/bandit_pass/bandit27 - Runs cat as bandit27 (setuid binary), reading the password file my own user can't access.
```

## Thought process
I had the bandit26 terminal open still from the last one and the text told me its inside there somewhere so i used ls -la and there was a bandit27-do file.
The bandit27-do was a setuid binary owned by bandit27 so i could run commands with it as bandit27 so i checked the passwords and got it.

## Link
https://overthewire.org/wargames/bandit/bandit26.html
