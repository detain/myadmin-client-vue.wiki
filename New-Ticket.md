# New Ticket

## Overview
The New Ticket page provides a form to create a new support ticket. It includes product selection, description, file attachments, and optional server access credentials for technical support.

## URL
`/tickets/new`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Product selector** - Grouped dropdown of all services/products to associate the ticket with
- **Subject and description fields** - Free-text fields for the issue summary and detailed description
- **File upload** - Attach image files (PNG, JPEG, GIF) which are base64-encoded for submission
- **Server access section** - Optional checkbox to grant InterServer access to your server, with fields for:
  - Root password (stored encrypted)
  - Client IP address (auto-detected)
  - SSH root restriction toggle with sudo user/password/port fields
- **Terms of use modal** - Viewable terms covering backup responsibilities, support levels, and scope of support
- **Form submission** - Creates the ticket via API and redirects to the new ticket's detail page on success

## Usage
1. Select the product/service related to your issue.
2. Enter a descriptive subject line.
3. Provide a detailed description of your issue.
4. Optionally attach an image file.
5. If you need technical support requiring server access, check the "allow access" box and provide credentials.
6. Click "Submit" to create the ticket.

## Related Pages
- [[Tickets-List]]
- [[Client-Home]]
