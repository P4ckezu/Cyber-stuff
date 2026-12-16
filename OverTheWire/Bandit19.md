# Bandit — Level 18 → 19

**Date:** 2026/12/03  
**Status:** Complete

## Objective
Get the password from a file called readme in the home directory, but .bashrc has been modified to log you out the moment you get in.

## Commands used
```
ssh -p 2220 bandit18@bandit.labs.overthewire.org cat "readme" - Connects without logging you in and just runs the command through your terminal.
```

## Thought process
So i know exactly what to do. I used ssh but added the cat command at the end so that i dont get logged in but i can still read the readme file.

## Link
https://overthewire.org/wargames/bandit/bandit19.html
