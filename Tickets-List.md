# Tickets List

## Overview
The Tickets List page displays all support tickets for the account. It features a sidebar with search, period filtering, and status-based quick filters alongside the main ticket table with pagination.

## URL
`/tickets`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Ticket search** - Search across all tickets by keyword with inline results panel
- **Period filter** - Filter tickets by age: last 30 days, 90 days, 1 year, 5 years, or all time
- **Status quick filters** - Sidebar buttons to filter by Open, On Hold, Closed, In Progress with ticket counts per status
- **Ticket table** - Displays status icon, attachment indicator, subject (linked to detail), last replier, and relative time since last activity
- **Pagination** - Navigate between pages of ticket results
- **Status icons** - Color-coded icons: green (Open), yellow (On Hold), red (Closed), gray (In Progress)
- **New Ticket link** - Quick access to create a new ticket from the sidebar

## Usage
1. Use the sidebar search to find specific tickets by keyword.
2. Adjust the period dropdown to control the date range.
3. Click a status filter to show only tickets with that status.
4. Click a ticket subject to view the full ticket conversation.
5. Click "New Ticket" in the sidebar to create a new support request.

## Related Pages
- [[New-Ticket]]
- [[Client-Home]]
