# Windows Fundamentals-2

**Date:** 2026/12/14  
**Status:** Complete

## Objective
Teach about the systems different configuartions, tools and troubleshooting.

## Learned
- A lot about the system like all the notes i took.

## Notes
- **MSConfig** - Used for advanced troubleshooting, with the main purpose is to help diagnose startup issues.
- **compmgmt (Computer Management)** - Different tools to use.
  - System Tools:
    - **Task Scheduler** - View and create tasks to automate actions at a specific time.
    - **Event Viewer** - Shows what has been going on with the device lately.
    - **Shared Folders** - Shows shared folders and people connected to them.
    - **Performance** - Useful for troubleshooting performance issues.
    - **Device manager** - View and configure the hardware, such as disabling any hardware attached to the computer.
  - Storage:
    - **Disk management** - Disk Management is a system utility in Windows that enables you to perform advanced storage tasks. Such as:
      - Set up a new drive, extend a partition, shrink a partition, and assign or change a drive letter (ex. E:).
  - Services and Applications:
    - **Services** - Shows all the running services and info about them
- **msinfo32** - Information about your computer and displays a comprehensive view of your hardware, system components, and software environment.
  - **System Summary** - Displayes general techincal specifications for the computer, such as processor brand and model. Divided into 3 sections:
    - **Hardware Resources** - View low-level device assignments, Conflicts/Sharing, DMA, Forced Hardware, I/O, IRQs, and Memory.
    - Components: Specific information about the hardware devices installed on the computer.
    - Software Environment: Information about software baked into the operating system and software you have installed.
- **resmon (Resource Monitor)** - Mostly to perform advanced troubleshooting. Divides into 4 categories CPU, memory, disk, and network.
- **Command prompt** - Terminal used by commands to navigate and interact with the machine.
  - **ipconfig** - Network address settings for the computer.
  - **/?** - Basically the "man" command for windows used like this: ipconfig /? .
  - **netstat** - Displays protocol statistics and current TCP/IP network connections.
  - **help** - Sometimes the /? command does not work and you have to put help at the end or between or somewhere.
- **regedit (Registry editor)** - A central hierarchical database used to store information necessary to configure the system for one or more users, applications, and hardware devices.

## Link
https://tryhackme.com/room/windowsfundamentals2x0x
