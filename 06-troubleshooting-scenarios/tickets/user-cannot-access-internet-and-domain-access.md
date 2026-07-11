[← Back To Tickets](../README.md)

# Ticket: New User Cannot Get Internet or Domain Access

## Problem

User reports that he cannot access the internet, the intranet and any company resources. 

## Symptoms

- User can log in.
- User cannot access the internet and any network resources.

## Troubleshooting Steps

1. Checked the network configuration on the client via the `ipconfig` command.
2. Ran `ipconfig /release`.
3. Ran `ipconfig /renew`.
4. Checked the DHCP Server on WINSERV-01.

## Root Cause

The client computer couldn't obtain a valid IPv4 address. An APIPA address was assigned. The cause was that the DHCP Server service was disabled

## Resolution

Re-enabled the DHCP Server service and used `ipconfig /release` and `ipconfig /renew` to obtain a valid configuration.

## Verification

1. Checked whether the DHCP Server service is running on the server. 
2. Checked the client's IPv4 address and access to the internet and network resources. 