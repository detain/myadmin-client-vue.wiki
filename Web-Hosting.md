# Web Hosting

## Overview
The Web Hosting page lists all shared web hosting services on the account. It provides access to website management including control panel login, backups, migration tools, and DNS configuration.

## URL
`/websites`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: ID, Hostname, Cost, Status, Package, Comments
- Hostname column links to the website detail page
- Status-based row styling
- "Order Now" button to order new web hosting (`/websites/order`)
- Detail pages support sub-views: login (control panel), buy IP, download backups, migration, reverse DNS, welcome email, cancel, invoices

## Usage
1. View all your web hosting services in the table.
2. Click a hostname to view hosting details and management options.
3. Click "Order Now" to purchase a new web hosting package.

## Related Pages
- [[Client-Home]]
- [[Domains]]
- [[SSL-Certificates]]
- [[Mail]]
