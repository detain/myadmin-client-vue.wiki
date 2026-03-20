# Change Password

## Overview
The Change Password page allows authenticated users to update their account password. It provides a simple form with fields for current password, new password, and password confirmation.

## URL
`/account/pass`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- Current password field
- New password field
- Confirm password field
- Collapsible card interface
- Form validation via Yup schema
- Submits password change via POST to the account API

## Usage
1. Enter your current password.
2. Enter and confirm your new password.
3. Click "Update Password" to save the change.

## Related Pages
- [[Contact-Info]]
- [[Client-Home]]
