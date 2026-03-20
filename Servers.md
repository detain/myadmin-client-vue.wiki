# Servers

## Overview
The Servers page lists all dedicated server services on the account. It provides access to server management features including bandwidth monitoring, IPMI, and reverse DNS configuration.

## URL
`/servers`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: ID, Client, Hostname, Status
- Hostname column links to the server detail page
- Status-based row styling
- "Order Now" button with options for standard and dedicated server orders (`/servers/order` and `/servers/order_dedicated`)
- Detail pages support sub-views: welcome email, cancel, invoices, bandwidth graph, IPMI live, reverse DNS

## Usage
1. View all your dedicated servers in the table.
2. Click a hostname to view server details and management options.
3. Click "Order Now" to order a new dedicated server.

## Related Pages
- [[Client-Home]]
- [[Quick-Servers]]
- [[VPS]]
- [[Backups]]
