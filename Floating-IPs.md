# Floating IPs

## Overview
The Floating IPs page lists all floating IP address services on the account. Floating IPs can be dynamically reassigned between servers and are useful for high-availability setups.

## URL
`/floating_ips`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: ID, Cost, Username, Status, Package
- Username column links to the floating IP detail page
- Status-based row styling
- "Order Now" button to purchase new floating IPs (`/floating_ips/order`)
- Detail pages support sub-views: welcome email, cancel, invoices, change IP

## Usage
1. View all your floating IP services in the table.
2. Click a username to view the floating IP details and management options.
3. Click "Order Now" to purchase a new floating IP.

## Related Pages
- [[Client-Home]]
- [[Servers]]
- [[VPS]]
