# Licenses

## Overview
The Licenses page lists all software license services on the account. This includes control panel licenses (cPanel, DirectAdmin, Plesk), web server licenses (LiteSpeed), and other software licenses (CloudLinux, Softaculous).

## URL
`/licenses`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: Service ID, Hostname, IP Address, Package Name, Cost, Billing Status, Invoice Paid, Invoice Date
- Hostname and IP address columns link to the license detail page
- Status-based row styling
- "Order Now" button to purchase new licenses (`/licenses/order`)
- Order page supports category filtering: DirectAdmin, Softaculous, Parallels, cPanel, LiteSpeed, CloudLinux
- Detail pages support sub-views: welcome email, cancel, invoices, change IP, change OS

## Usage
1. View all your software licenses in the table.
2. Click a hostname or IP to view license details and management options.
3. Click "Order Now" to purchase a new license, optionally pre-filtered by category.

## Related Pages
- [[Client-Home]]
- [[Servers]]
- [[VPS]]
- [[Web-Hosting]]
