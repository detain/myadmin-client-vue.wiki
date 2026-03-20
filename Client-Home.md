# Client Home (Dashboard)

## Overview
The Client Home page is the main dashboard displayed after login. It provides a high-level overview of the customer's account including welcome information, prepaid balance, unpaid invoices, recent support tickets, active services across all modules, and an affiliate referral link.

## URL
`/`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Welcome card** - Displays the user's name, last login date/time, and last login IP address
- **Prepaid balance card** - Shows remaining prepaid balance with a link to manage prepays
- **Invoices summary card** - Shows count of unpaid invoices and total amount due, with a "Pay Now" link
- **Call-in PIN display** - Shows the account's support call-in PIN for phone verification
- **Recent tickets table** - Lists recent support tickets with ID, subject, last replier, status, and edit link
- **Services overview** - Cards for each active service module (VPS, domains, servers, etc.) showing service count and individual service links with "Order Now" buttons
- **Affiliate referral section** - Displays the user's affiliate URL with copy-to-clipboard and social media sharing buttons (Facebook, Twitter, LinkedIn, Pinterest)

## Usage
After logging in, this page loads automatically. Use it to get a quick overview of your account status. Click on any service card to navigate to that service's list page, or click individual service links to view details. Use the "Pay Now" button to pay outstanding invoices.

## Related Pages
- [[Invoices]]
- [[PrePays]]
- [[Tickets-List]]
- [[Contact-Info]]
