# InterServer MyAdmin Client

## Overview

The InterServer MyAdmin Client is a Vue 3 single-page application that serves as the customer-facing portal for InterServer's hosting and infrastructure services. It allows customers to manage their hosting products, view and pay invoices, open support tickets, and configure account settings.

## Table of Contents

### Authentication
- [[Login]] - Sign in and sign up
- [[Register]] - Account registration (legacy)
- [[Sudo]] - Admin session impersonation

### Dashboard
- [[Client-Home]] - Main dashboard with service overview

### Account Management
- [[Contact-Info]] - Edit personal and contact information
- [[Change-Password]] - Update account password

### Billing
- [[Invoices]] - View and manage invoices
- [[PrePays]] - Prepaid account balance management

### Services
- [[Backups]] - Storage/backup services list
- [[Domains]] - Domain name registrations
- [[Floating-IPs]] - Floating IP addresses
- [[Licenses]] - Software licenses (cPanel, DirectAdmin, etc.)
- [[Mail]] - Email hosting services
- [[Quick-Servers]] - Rapid deploy dedicated servers
- [[Scrub-IPs]] - DDoS scrub IP services
- [[Servers]] - Dedicated servers
- [[SSL-Certificates]] - SSL certificate management
- [[VPS]] - Virtual private servers
- [[Web-Hosting]] - Shared web hosting

### Support
- [[Tickets-List]] - View and search support tickets
- [[New-Ticket]] - Create a new support ticket

## Getting Started

1. Navigate to the application URL.
2. Log in with your InterServer account credentials at `/login`, or create a new account via `/signup`.
3. After authentication, you are redirected to the dashboard at `/` which shows an overview of all your active services, recent tickets, and billing summary.
4. Use the sidebar navigation to access specific service areas, billing, account settings, or support.

## Architecture Overview

| Layer | Technology |
|-------|-----------|
| Framework | Vue 3 (Composition API with `<script setup>`) |
| State Management | Pinia |
| Routing | Vue Router 4 (HTML5 history mode) |
| Internationalization | vue-i18n (lazy-loaded per-route namespaces) |
| Form Validation | VeeValidate + Yup |
| HTTP Client | Custom `fetchWrapper` utility |
| UI Framework | AdminLTE 3 / Bootstrap 4 |
| Alerts/Modals | SweetAlert2 |

### Route Guards

All routes except `/login`, `/signup`, `/register`, `/sudo`, and `/logout` require authentication. The router's `beforeEach` guard checks the auth store for a valid session and redirects unauthenticated users to `/login`. Each route declares i18n namespace metadata so translation files are loaded before the view renders.

### Service List Pattern

Most service pages (Backups, Domains, VPS, etc.) follow a consistent pattern using the shared `ServiceListTable` component. Each list view defines column definitions, fetches data from the API, and renders a table with status indicators and links to individual service detail pages.
