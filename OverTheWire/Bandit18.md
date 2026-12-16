# Bandit — Level 17 → 18

**Date:** 2026/12/03  
**Status:** Complete

## Objective
Find the password for the next level in passwords.new. It is the only line that differs between passwords.old and passwords.new.

## Commands used
```
ls -la - Lists directory contents in long form.
cat <file> - Read file.
man <command> - Opens manual for given command.
diff passwords.old passwords.new - Shows the lines that differ between the two files.
grep -n <line that diff command gave> passwords.new - Finds the line number and the line that had been changed between these two.
                                                      Used this to make sure i knew which password was in the old one and the new one.
```

## Thought process
So first of all i knew what all the commands did except diff so i read about it. Now i know exactly what to do.  
I used diff to find out which lines changed it told me that the lines 42 were changed in both of the files so i knew that was correct.  
I used grep to figure out which password was the new one and the old one. And that was it.

## Link
https://overthewire.org/wargames/bandit/bandit18.html
