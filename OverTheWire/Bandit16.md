# Bandit — Level 15 → 16

**Date:** 2026/11/29  
**Status:** Complete

## Objective
To retrieve the password by submitting the password of the current level to localhost on port 30001 using SSL or TLP.

## Commands used
```
man <command> - Opens the manual for the given command.
ncat --ssl localhost 30001 - Establishes an encryped connection between the client and the server.
OTHER COMMAND
openssl s_client -quiet -connect localhost:30001 - Establishes an encrypted TLS connection between the client and the server while hiding handshake details.
```

## Thought process
Didn't really know what to do at first once again, so i read through all the commands.  
I read about ncat and i found an option using SSL like the level wanted me to, so i tested it and it worked.  
I read that the command establishes a connection between the server using secure socket layer to encrypt the communication or something.  
After i was done i kept reading and found a lot more info and found another way to do this using openssl.

## Link
https://overthewire.org/wargames/bandit/bandit16.html
