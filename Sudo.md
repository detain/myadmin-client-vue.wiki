# Sudo

## Overview
The Sudo page enables administrator session impersonation. When an admin navigates to this page with a valid session ID parameter, it authenticates the session and redirects the admin into the target customer's account view. This is used for administrative support purposes.

## URL
`/sudo/:sessionid` - where `:sessionid` is the impersonation session token

## Authentication
No standard authentication required (the session ID in the URL serves as the authentication token). This is listed as a public route but requires a valid admin-generated session ID to function.

## Features
- Accepts a session ID via URL parameter
- Calls the auth store's `sudo()` method to establish the impersonated session
- Displays a "Redirecting..." message while processing

## Usage
An administrator generates a sudo session link and navigates to `/sudo/<session-id>`. The page automatically authenticates and redirects to the customer's dashboard.

## Related Pages
- [[Login]]
- [[Client-Home]]
