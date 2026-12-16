# Windows Fundamentals-1

**Date:** 2026/12/04  
**Status:** Complete

## Objective
Teach the basics of windows GUI, file system, permissions and accounts.

## Learned
- Task manager short cut (ctrl+shift+esc).
- About the different file systems.

## Notes
- **File systems** - The on-disk data structures and logic an OS uses to organise and store and retrive files.
  - **NTFS (New Technology File System)** - Used in modern versions of Windows. Provides more advanced features like security descriptors and encryption.
    - **ADS (Alternate Data System)** - NTFS feature that allows hidden data to be attached to files without affecting their main contents.
  - **FAT16/FAT32 (File Allocation Table)** - Older system still used by some devices.
  - **HPFS (High Performance File System)** - Newer than FAT but older than NTFS.
- **Permissions** - Who can do and what.
  - **Administrator** - Full access, can delete users, add users, modify groups, settings, system, etc.
  - **A Standard User** - Make changes to folders/files attributed to the user & can't perform system-level changes like installin programs.
- **lusrmgr.msc** - Used to check Users and Groups.
- **UAC (User Account Control)** - Windows security feature that prevents unauthorized changes by requiring administrator approval or credentials when an application needs higher privileges.

## Link
https://tryhackme.com/room/windowsfundamentals1xbx
