# Register

## Overview
The Register page provides a standalone account registration form. This is a legacy registration page separate from the integrated signup mode on the Login page. It collects basic user information and creates a new account.

## URL
`/register`

## Authentication
No authentication required. This is a public page.

## Features
- First name and last name fields
- Username and password fields with validation
- Password minimum length enforcement (6 characters)
- reCAPTCHA integration for bot protection
- Form validation via VeeValidate and Yup schema
- Success alert and redirect to login after registration

## Usage
1. Fill in your first name, last name, desired username, and password.
2. Complete the CAPTCHA challenge.
3. Click "Register" to create the account.
4. On success, you are redirected to the login page with a success notification.

## Related Pages
- [[Login]]
