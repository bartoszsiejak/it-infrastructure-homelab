# Troubleshooting

[← Back To Home](../README.md)

## Tickets
1. [User cannot access shared drive](./tickets/user-cannot-access-shared-drive.md)


<!-- ## Overview

This document describes a troubleshooting scenario from my small office home lab.  
The goal is to document the issue, investigation process, root cause, resolution, and verification steps.

## List of tickets

# Ticket: User cannot access shared drive

## Problem

User reports that the S: drive is missing after login.

## Environment

- Client: Windows 11 domain-joined VM
- Server: Windows Server 2022
- Domain: siejak.local
- Share: \\WINSERV-01\Shared

## Symptoms

- User logs in successfully
- S: drive does not appear in File Explorer
- Other users can access the share

## Troubleshooting Steps

1. Confirmed user is in the correct AD security group
2. Ran `gpupdate /force`
3. Ran `gpresult /r`
4. Checked GPO scope and security filtering
5. Verified share permissions
6. Verified NTFS permissions

## Root Cause

User was not a member of the correct security group.

## Resolution

Added user to the required group and refreshed Kerberos/session by logging out and back in.

## Verification

Confirmed mapped drive appeared and user could create/read files. -->

