
<h1 align="center">Active Directory Administration Lab</h1>

<p align="center">
  <img width="658" height="330" alt="image" src="images/AD_LAB_PIC.jpg" />
</p>  

## Project Overview

A hands-on home lab built with Oracle VirtualBox and Windows Server 2022 to practice deploying and administering an Active Directory domain.

The lab begins with a Windows Server domain controller and will expand to include a Windows client joined to the domain. The administration guide documents common help desk and systems administration tasks using Active Directory Users and Computers and Group Policy.

## Objectives

- Install and configure Windows Server 2022.
- Deploy Active Directory Domain Services (AD DS) and DNS.
- Create and validate a private Active Directory domain.
- Join a Windows client to the domain.
- Practice user, group, and organizational unit (OU) administration.
- Configure and verify Group Policy settings.
- Document procedures with screenshots and validation results.

## Lab configuration

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox 7.2 |
| Domain controller | Windows Server 2022 Standard Evaluation (Desktop Experience) |
| Server name | `AD-DC01` |
| Domain | `adlab.test` |
| NetBIOS domain | `ADLAB` |
| Domain controller / DNS IP | `192.168.1.10` |
| Default gateway | `192.168.1.1` |
| Client machine | Windows 11 Pro (planned) |  

The domain controller is connected to the lab network behind the pfSense gateway.  

## Requirements

- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Windows Server 2022 Standard Evaluation (Desktop Experience)](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022)
- [Windows 11 Pro installation media](https://www.microsoft.com/en-us/software-download/windows11) for the domain client
- Sufficient host resources to run the virtual machines
  - 8GB of ram
  - 100GB of disk space
- A virtual network that allows the client to communicate with the domain controller

## Documentation

### 1. [Lab Setup Guide](./docs/lab-setup-guide.md)

Covers initial preparation, installation, configuration, and deployment of Windows Server/Active Directory

### 2. [Active Directory Administration Tasks](./docs/active-directory-tasks.md)

A practical reference for common administration activities such as:  
- Creating and managing user accounts
- Password resets
- Account unlocks
- Logon hours
- Groups
- OUs
- GPOs
  
Procedures are marked as exercises to complete and document as the lab progresses.

## Project status

- [x] Windows Server 2022 installed
- [x] Server renamed to `AD-DC01`
- [x] Static IPv4 configuration applied
- [x] AD DS role installed
- [x] New forest `adlab.test` created
- [x] DNS and domain-controller health checks completed
- [ ] Windows 11 Pro client VM configured
- [ ] Client joined to `adlab.test`
- [ ] Administration exercises completed and documented

## Notes

This is a personal learning lab. IP addresses, domain names, and account names are for the isolated lab environment. Do not reuse lab credentials in production environments.
