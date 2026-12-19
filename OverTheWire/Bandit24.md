# Bandit — Level 23 → 24

**Date:** 2026/12/19

## Objective
Cron program runs at regular intervals. Look in /etc/cron.d/ for the configuration and see what command is being executed.
Also you have to create a shell script.

## Commands used
```
mkdir -p /tmp/<Whatever> - Makes a temporary directory.
chmod 777 /tmp/<Whatever> - Gives the folder max permissions for everyone.
cd /tmp/<Whatever> - Changes directory to the temporary directory.
nano pass.sh - Makes a pass.sh file.
  cat /etc/bandit_pass/bandit24 > /tmp/<Whatever>/<Whatever2>    - This is the code inside pass.sh
  chmod 666 /tmp/<Whatever>/<Whatever2>                          - This is the code inside pass.sh
chmod +x pass.sh - Gives execution permission to the file.
cp pass.sh /var/spool/bandit24/foo/ - Copies the script over to the directory cron affects.
cat /tmp/<Whatever>/<Whatever2>
```

## Thought process
Since the start of this level is basically the same as the last 2 i know what to do for now.
I used cd /etc/cron.d and cat cronjob_bandit24. Executes at reboot. Well i just read the .sh file and it seems to be bash and quite a lot of it.
I read through it, so basically it modifies the directory called foo and everytime something enters it it runs the file as bandit24 and deletes it after a minute.
So i just had to create a file with a script inside that sends the password for the next level to me. I made the file the script all that inside my temporary directory.
I gave the directory full permissions and copied the file over to foo directory where it then executed the file as bandit24 and sent the password back to me.

## Link
https://overthewire.org/wargames/bandit/bandit24.html
