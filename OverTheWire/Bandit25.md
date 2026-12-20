# Bandit — Level 24 → 25

**Date:** 2026/12/20

## Objective
Send the password for bandit24 and a 4 number pincode to the daemon listening on localhost port 30002 to get the password.

## Commands used
```
mkdir /tmp/<Whatever> && cd /tmp/<Whatever> - Makes a temporary directory and enters it if first command works.
for i in $(seq -w 0 9999); do echo "<Bandit24 pass> $i"; done > pass.txt .
  Makes a varible called i which goes from 0-9999 so it raises by 1 everytime it runs.
  -w makes the numbers equal in size so adds zeros to the open spots.
  do starts the loop so echo <Bandit24 pass> $i .
  done ends the loop.
  > redirects the output to a file.
wc -l pass.txt- Normally mean wordcount but with the -l the amount of lines of text.
head pass.txt - Outputs the first 10 lines.
cat pass.txt | nc localhost 30002 - Redirects the cat to netcat on localhost port 30002 and tries the 10000 different password combinations.
```

## Thought process
So i kinda know what to do already so ill make a directory in tmp. Now ill just have to make a command that uses the for command.
In this part i kinda had to check if there was an easy way to get the sequence correct so seq command specifically the -w option to balance out the output with zeros.
Im not really familiar with shell scripting so i had to go with what i knew from python and looking at bandit24 code.
I made a file which has the password and a different pincode written out 10000 different ways. Now ill have to send it over with netcat.
I piped the password file to localhost port 30002. And i got the password.

## Link
https://overthewire.org/wargames/bandit/bandit25.html
