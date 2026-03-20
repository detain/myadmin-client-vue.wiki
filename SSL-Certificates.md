# SSL Certificates

## Overview
The SSL Certificates page lists all SSL certificate services on the account. It provides access to certificate management including approver email configuration and certificate reissuance.

## URL
`/ssl`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list with columns: Service ID, SSL Hostname, Company, Package, Billing Status
- Hostname column links to the SSL certificate detail page
- Status-based row styling
- "Order Now" button to purchase new SSL certificates (`/ssl/order`)
- Detail pages support sub-views: welcome email, cancel, invoices, change approver email, resend approver email

## Usage
1. View all your SSL certificates in the table.
2. Click a hostname to view certificate details and management options.
3. Click "Order Now" to purchase a new SSL certificate.

## Related Pages
- [[Client-Home]]
- [[Domains]]
- [[Web-Hosting]]
