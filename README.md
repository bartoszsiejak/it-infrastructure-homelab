# Small Office Lab

## Overview

This repository documents my home lab environment, which I use to develop hands-on IT support, system administration, networking, and virtualization skills.

The lab consists of dedicated hardware running Proxmox VE and Hyper-V, allowing me to build and manage virtual machines, practice troubleshooting scenarios, and gain experience with technologies commonly used in enterprise environments.

## Technologies

- Proxmox VE
- Windows Server 2022
  - Active Directory
  - Group Policy
  - DNS
  - DHCP
  - File Server
- Ubuntu Server
  - Web Server

## Table of Contents

| Project | Description |
|----------|-------------|
| [Infrastructure](./01-infrastructure/README.md) | Physical and virtual lab architecture |
| [Proxmox Virtual Environment](./02-proxmoxve/README.md) | Bare-metal hypervisor |
| [Windows Server 2022](./03-windowsserver2022/README.md) | Windows Server 2022 Configuration Running AD DS, DNS, DHCP, and File Services |
| [Hyper-V](./04-hyperv/README.md) | Hyper-V running on my personal laptop |
| [Ubuntu Server](./05-ubuntu/README.md) | Proxmox Ubuntu LXC Container Joined to Active Directory |
| [Troubleshooting](./06-troubleshooting-scenarios/README.md) | Troubleshooting of problems in the homelab setup. |

## Skills Demonstrated

- Built a small-office-style network using Proxmox and Hyper-V
- Configured Windows Server 2022 as an Active Directory Domain Controller
- Configured DNS and DHCP services
- Created OUs, security groups, and Group Policy Objects
- Configured file shares, NTFS permissions, and mapped drives
- Joined Windows 11 and Ubuntu systems to the domain