# Backups

## Overview
The Backups page lists all storage/backup services on the account. It uses the shared ServiceListTable component to display backup services in a consistent tabular format with links to individual backup details.

## URL
`/backups`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list of backup services with columns: ID, Server Name, Cost, Username, Status, Package
- Status-based row styling
- Click-through links to individual backup detail pages (`/backups/:id`)
- "Order Now" button to order new backup services (`/backups/order`)
- Username column links to the backup detail view

## Usage
1. View all your backup services in the table.
2. Click a username or ID to view the backup details.
3. Click "Order Now" to purchase a new backup service.

## Related Pages
- [[Client-Home]]
- [[Servers]]
- [[VPS]]
