[← Back To Tickets](../README.md)

# Ticket: User cannot access shared drive

## Problem

User reports that the `S:` drive is missing after login and they cannot access the shared folder manually.

## Environment

| Item | Details |
|---|---|
| Client | Windows 11 domain-joined VM |
| Server | Windows Server 2022 |
| Domain | `siejak.local` |
| User | `anna.kowalska` |
| Share | `\\WINSERV-01\Shared` |
| Expected mapped drive | `S:` |

## Symptoms

- User logs into Windows successfully
- `S:` drive does not appear in File Explorer
- User cannot access `\\WINSERV-01\Shared`
- Other users can access the same shared drive

## Troubleshooting Steps

1. Ran `gpupdate /force`
2. Ran `gpresult /r /USER jan.kowalski`
3. Confirmed that user has the appropriate GPO assigned.
4. Checked whether the user is located in the appropriate OU.

## Root Cause

The user account was located in the wrong Active Directory OU. Because the drive mapping GPO was linked to the End Users OU, the GPO did not apply to this user.

## Resolution

Added user to the appropriate OU and refreshed Group Policy settings on the computer. Verified access to the share drive afterward.

## Verification

Confirmed mapped drive appeared and user could create/read files.