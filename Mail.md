# Mail

## Overview
The Mail page lists all email hosting services on the account. It provides access to individual mail service management including delivery rules, statistics, and email deliverability tools.

## URL
`/mail`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: ID, Cost, Username, Status, Package
- Username column links to the mail service detail page
- Status-based row styling
- "Order Now" button to order new mail services (`/mail/order`)
- Detail pages support sub-views: welcome email, cancel, invoices, alerts, delist, deny rules, blocks, send, advanced send, rules, stats, log, email deliverability
- Individual rule editing via `/mail/:id/deny_rules/:ruleId` and `/mail/:id/rules/:ruleId`

## Usage
1. View all your email hosting services in the table.
2. Click a username to view the mail service details and management options.
3. Click "Order Now" to purchase a new email hosting service.

## Related Pages
- [[Client-Home]]
- [[Domains]]
- [[Web-Hosting]]
