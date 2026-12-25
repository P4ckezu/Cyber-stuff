# Operating Systems: Introduction

**Date:** 2026/12/24

## Objective
Teach the very basics of what an OS is and why we need so many of them.

## Learned
- What CLI meant.

## Notes
- **System Privilege Layers:**
  - **Kernel Space** — The privileged, locked-down core of the OS. This is where the kernel runs. It has unrestricted access to the CPU, memory, storage, and all hardware components.
  - **User Space** — Applications in the user space are deliberately prevented from accessing hardware directly. Whenever they need to open or save a file, play a sound, or connect to Wi-Fi they must make a system call and request that the kernel act on their behalf.
- **OS Security:**
  - **Authentication** — Verifies who you are through login passwords.
  - **Permissions** — Controls exactly what each user and app is allowed to read, write or execute.
  - **Isolation** — Keeps every process in its own protected box (kernel/user space separation)
  - **System Protection** — Safeguards critical system files and settings from unauthorized changes
- **GUI (Graphical User Interface)** — The visual part of the OS, windows, icons, and menus, that lets you interact through clicking and tapping.
- **CLI (Command Line Interface)** — Far more precision and speed compared to graphical interface if the user knows that they're doing. A terminal view where you send messages to the computer through syntax.

## Link
https://tryhackme.com/room/operatingsystemsintroduction
