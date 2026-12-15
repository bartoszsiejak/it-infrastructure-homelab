# it-infrastructure-homelab

Linux | Windows Server | Proxmox VE | Hyper-V | Networking

## Overview

This repository documents my home lab environment, which I use to develop hands-on IT support, system administration, networking, and virtualization skills.

The lab consists of dedicated hardware running Proxmox VE and Hyper-V, allowing me to build and manage virtual machines, practice troubleshooting scenarios, and gain experience with technologies commonly used in enterprise environments.

## Technologies Used

- Proxmox VE
- Windows Server 2022
  - Active Directory
  - Group Policy
  - DNS
  - DHCP
  - File Server
- Ubuntu Server
  - Web Server

## Repository Structure

| Project | Description |
|----------|-------------|
| [Infrastructure](./01-infrastructure/README.md) | Physical and virtual lab architecture |
| [Proxmox Virtual Environment](./02-proxmoxve/README.md) | Main virtualization host (bare-metal) |
| [Windows Server 2022](./03-windowsserver2022/README.md) | Active Directory, DNS, DHCP, and file services |
| [Hyper-V](./04-hyperv/README.md) | Windows 11 client virtualization and domain testing |
| [Ubuntu Server](./05-ubuntu/README.md) | Linux server joined to Active Directory and Apache intranet |


## Troubleshooting Scenarios

| Ticket | Skills Practiced |
|---|---|
| [User Cannot Access Shared Drive](./06-troubleshooting-scenarios/user-cannot-access-shared-drive.md) | GPO, OU placement, mapped drives |
| [New User Cannot Get Internet or Network Resources Access](./06-troubleshooting-scenarios/dhcp-client-not-getting-ip.md) | DHCP, APIPA, network troubleshooting |


## Skills Demonstrated

- Built a small-office-style network using Proxmox and Hyper-V
- Configured Windows Server 2022 as an Active Directory Domain Controller
- Configured DNS and DHCP services
- Created OUs, security groups, and Group Policy Objects
- Configured file shares, NTFS permissions, and mapped drives
- Joined Windows 11 and Ubuntu systems to the domain
- Troubleshooting infrastructure issues

## Future Improvements

- Add more troubleshooting scenarios
- Add PowerShell support scripts
- Add backup and restore testing
- Add monitoring for servers and services
- Add Microsoft 365 / Entra ID section


| Project | Description |
|----------|-------------|
| [Infrastructure](./01-infrastructure/README.md) | Physical and virtual lab architecture |
| [Proxmox Virtual Environment](./02-proxmoxve/README.md) | Main virtualization host (bare-metal) |
| [Windows Server 2022](./03-windowsserver2022/README.md) | Active Directory, DNS, DHCP, and file services |
| [Hyper-V](./04-hyperv/README.md) | Windows 11 client virtualization and domain testing |
| [Ubuntu Server](./05-ubuntu/README.md) | Linux server joined to Active Directory and Apache intranet |


## Troubleshooting Scenarios

| Ticket | Skills Practiced |
|---|---|
| [User Cannot Access Shared Drive](./06-troubleshooting-scenarios/user-cannot-access-shared-drive.md) | GPO, OU placement, mapped drives |
| [New User Cannot Get Internet or Network Resources Access](./06-troubleshooting-scenarios/dhcp-client-not-getting-ip.md) | DHCP, APIPA, network troubleshooting |


## Skills Demonstrated

- Built a small-office-style network using Proxmox and Hyper-V
- Configured Windows Server 2022 as an Active Directory Domain Controller
- Configured DNS and DHCP services
- Created OUs, security groups, and Group Policy Objects
- Configured file shares, NTFS permissions, and mapped drives
- Joined Windows 11 and Ubuntu systems to the domain
- Documented ticket-style troubleshooting scenarios for common IT Support issues

## Future Improvements

- Add more troubleshooting scenarios
- Add PowerShell support scripts
- Add backup and restore testing
- Add monitoring for servers and services
- Add Microsoft 365 / Entra ID section
