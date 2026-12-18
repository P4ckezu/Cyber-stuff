# Bandit — Level 22 → 23

**Date:** 2026/12/18

## Objective
Cron program runs at regular intervals. Look in /etc/cron.d/ for the configuration and see what command is being executed.

## Commands used
```
cd /etc/cron.d - Changes directory to cron.d .
ls -la - Lists contents in long form.
cat cronjob_bandit23 - Reads the cron configuration.
cat /usr/bin/cronjon_bandit23.sh - Reads the cron commands.
echo Hello | md5sum - Pipes hello into md5sum and makes it a 32 character long hash thing with a "-" at the end. Just a test.
echo I am user bandit23 | md5sum - Gives me the hash of the given sentence.
cat /tmp/<The hash from above> - Reads the file.
```

## Thought process
So first of all the start is similar to the last one so i went to /etc/cron.d and read the cronjob_bandit23.
I saw that the program starts when the machine is rebooted so it should have happened already so i checked the given path where the .sh file was.
I read the command that was given to the program and for like 15 minutes tried to understand it.
I understood that the program had variables and it was using md5sum to make the string given to it a 32 character hash and moves it to /tmp.
So i typed the same command out myself and copied the hash it gave me and read the file and got the password.

## Link
https://overthewire.org/wargames/bandit/bandit23.html
