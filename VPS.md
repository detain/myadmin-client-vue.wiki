# VPS (Virtual Private Servers)

## Overview
The VPS page lists all virtual private server services on the account. VPS instances offer dedicated resources with full root access and extensive management capabilities.

## URL
`/vps`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: ID, Server Name, Cost, Hostname, IP Address, Status, Package, Comments
- Hostname column links to the VPS detail page
- Status-based row styling
- "Order Now" button to order new VPS instances (`/vps/order`)
- Detail pages support extensive sub-views: backup, backups, block SMTP, buy IP, buy HD space, cancel, change hostname, change root password, change timezone, change Webuzo password, disable/enable quota, disable CD, eject CD, insert CD, invoices, reinstall OS, reset password, restart, restore, reverse DNS, setup VNC, slices, start, stop, traffic usage, view desktop

## Usage
1. View all your VPS instances in the table.
2. Click a hostname to view VPS details and management options.
3. Click "Order Now" to order a new VPS.

## Related Pages
- [[Client-Home]]
- [[Servers]]
- [[Quick-Servers]]
- [[Backups]]
- [[Floating-IPs]]
