# Bandit — Level 20 → 21

**Date:** 2026/12/12  
**Status:** Complete

## Objective
Use the SetUID binary to make a connection to localhost on a specified port, read a line of text from the connection, and transmit the password for the next level.

## Commands used
```
Terminal 1:
ssh -p 2220 bandit20@bandit.labs.overthewire.org .
ls -la - Lists files in long form.
nc -l -p 5000 - Starts netcat in listening mode on port 5000.

Terminal 2:
ssh -p 2220 bandit20@bandit.labs.overthewire.org .
./suconnect 5000 - Runs the setuid binary suconnect on port 5000 and i had to sent over the last levels password.
  Last password.
```

## Thought process
So i have an idea on what to do. I gotta send it to localhost so i'll open a connection using nc and specify a port.  
So now i have one terminal listening. I opened another one and connected to bandit20 again. Now i can use the setuid binary given to me called suconnect.  
I ran it and had to give it the old password for bandit 20. Then it said something like "correct!" and gave me the password for the next level.

## Link
https://overthewire.org/wargames/bandit/bandit21.html
