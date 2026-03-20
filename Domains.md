# Domains

## Overview
The Domains page lists all registered domain names on the account. It displays domain details in a table format and provides access to individual domain management pages for DNS, contacts, nameservers, WHOIS, and more.

## URL
`/domains`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Tabular list of domains with columns: Service ID, Domain Name, Expiration Date, Cost, Billing Status
- Domain name column links to the domain detail page
- Status-based row styling
- "Order Now" button to register or transfer domains (`/domains/order`)
- Detail pages support sub-views: welcome email, cancel, invoices, contact, nameservers, renew, WHOIS, DNSSEC, transfer

## Usage
1. View all your domain registrations in the table.
2. Click a domain name to access its management page.
3. Click "Order Now" to register a new domain or initiate a transfer.

## Related Pages
- [[Client-Home]]
- [[Web-Hosting]]
- [[SSL-Certificates]]
