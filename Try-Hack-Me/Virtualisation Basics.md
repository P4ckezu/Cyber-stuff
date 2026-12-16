# Virtualisation Basics

**Date:** 2026/11/08  
**Status:** Complete

## Objective
Teach what virtualisation is and lab machine components.

## Learned
- What virtualisation is.
- That virtual machines can run directly on physical hardware.
- "Virtualisation managing" using a demo made by THM, where i analyzed and created lab machines and analyzed hardware usage.

## Notes
- **Hypervisor** - Acts as a referee between lab machines and allows each virtual computer to behave independently.
- **Virtual computer/lab machine** - Acts as an independent system with it's own operating system, programs, and settings even though they all share the same physical hardware underneath.
- Two types of hypervisors:
  - **Type 1** - Run directly on physical hardware making them efficient. Useful for database servers and data centers.
  - **Type 2** - Run within an existing operating system making them easy to install. Useful for learning and testing.
- **Virtualisation** - A way to run more operating systems on a single phyiscal machine.
- Virtualisation simply:
  - The building = the physical server
  - The apartments = lab machines
  - The tenants = applications or operating systems
  - The building manager = the hypervisor (divides the building safely)

## Link
https://tryhackme.com/room/virtualisationbasics
