# Quick Servers (Rapid Deploy Servers)

## Overview
The Quick Servers page lists all rapid deploy dedicated server services on the account. These are pre-configured dedicated servers that can be provisioned quickly.

## URL
`/qs`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: Service ID, Server Name, Cost, Hostname, Billing Status, Comments
- Hostname column links to the server detail page
- Status-based row styling
- "Order Now" button to order new quick servers (`/qs/order`)
- Detail pages support extensive sub-views: backup, backups, restore, start, stop, restart, invoices, cancel, reinstall OS, reverse DNS, traffic usage, setup VNC, slices, buy IP, reset password, view desktop, change timezone, insert CD, eject CD

## Usage
1. View all your rapid deploy servers in the table.
2. Click a hostname to view the server details and management options.
3. Click "Order Now" to order a new rapid deploy server.

## Related Pages
- [[Client-Home]]
- [[Servers]]
- [[VPS]]
