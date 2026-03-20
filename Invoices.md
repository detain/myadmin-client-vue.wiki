# Invoices

## Overview
The Invoices page displays a paginated, sortable, and filterable list of all invoices on the account. It supports viewing individual invoice details inline, exporting to Excel or PDF, and includes payment status indicators with visual icons.

## URL
- `/invoices` - Invoice list view
- `/invoices/:id` - Individual invoice detail view

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Filterable list** - Filter by month, year, or free-text search
- **Sortable columns** - Click column headers to sort by ID, date, service, description, amount, paid status, payment type, payment description, or paid date
- **Pagination** - Configurable page size (10, 25, 50, 100, 500)
- **Invoice detail view** - Click an invoice ID to view the full invoice rendered inline
- **Payment status icons** - Visual checkmark/X icons for paid/unpaid status
- **Payment method icons** - Different icons for credit card, PayPal, prepay, and other payment methods
- **Export options** - Export to Excel or download as PDF
- **PDF links** - Per-invoice PDF download links
- **Service links** - Each invoice links to the associated service detail page

## Usage
1. Use the month/year dropdowns and search field to narrow results.
2. Click column headers to sort the table.
3. Click an invoice ID to view its details.
4. Use the PDF icon to download individual invoices.
5. Use the export buttons to download the full invoice list.

## Related Pages
- [[PrePays]]
- [[Client-Home]]
