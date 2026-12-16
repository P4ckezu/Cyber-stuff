# Bandit — Level 19 → 20

**Date:** 2026/12/08  
**Status:** Complete

## Objective
Learn how to use setuid binary in the home directory. The password for this level can be found in /etc/bandit_pass after using the setuid binary.

## Commands used
```
ls -la - Lists files in a long form.
cat bandit20-do - Read the file.
./bandit20-do - Runs the file.
./bandit20-do whoami - Using bandit20-do permissions/credentials to see who i was.
./bandit20-do cat /etc/bandit_pass/bandit20 - Using bandit20 privileges read the file bandit20 inside /etc/banditpass
```

## Thought process
So i didn't know what setuid was so i looked through the materials first, then read the manual page for setuid.  
I didn't really understand everything but i got something so i tried running the bandit20-do file since i was told it would give me a hint afterwards.  
It told me how it kind of worked it gave me an example ./bandit20-do whoami . I knew whoami command and it told me bandit20 so i was basically on bandit20 rights.  
So i used ./bandit20-do cat /etc/bandit_pass/bandit20. That was it.

## Notes
- **Setuid (Set user identity)** - Allows users to run an executable with the file system permissions of the executable's owner or group respectively and to change behaviour in directories.

## Link
https://overthewire.org/wargames/bandit/bandit20.html
