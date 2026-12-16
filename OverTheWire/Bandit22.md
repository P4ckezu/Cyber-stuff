# Bandit — Level 21 → 22

**Date:** 2026/12/13  
**Status:** Complete

## Objective
Find the cron configuration file in /etc/cron.d/ and identify the command being executed at regular intervals.

## Commands used
```
cd /etc/cron.d - Changes directory to the /etc/cron.d .
ls -la - Lists all contents in long form.
cat cronjob_bandit22 - Reads the file.
cd /usr/bin - Changes to the /usr/bin directory.
cat cronjob_bandit22.sh - Reads the file.
cd /tmp/<Characters> - Changes directory to /tmp/<Characters>,
cat /tmp/<Characters> - Reads the file
```

## Thought process
So i know something about cron already so i'll just get to work.  
I used cd to get into the cron configuration directory so cron.d . I used ls -la to check all the files inside the directory.  
A file called cronjob_bandit22 was inside so i used cat to check its contents. Then i checked the directory it redirected me to so /usr/bin.  
Now i used cat on the file cronjob_bandit22.sh which then gave me another clue /tmp/\<Characters\> and i used cat on that file and got the password.

## Link
https://overthewire.org/wargames/bandit/bandit22.html
