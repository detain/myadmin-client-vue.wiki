# Login

## Overview
The Login page handles user authentication for the application. It supports both sign-in for existing users and sign-up for new accounts, toggling between modes based on the URL path. It also includes OAuth login, two-factor authentication, CAPTCHA verification, and a forgot-password flow.

## URL
- `/login` - Sign in mode
- `/signup` - Sign up mode (same component, toggled view)
- `/logout` - Triggers logout via route guard and redirects to `/login`

## Authentication
No authentication required. This is a public page.

## Features
- Email/username and password login
- Toggle between login and signup modes
- Password visibility toggle
- Password strength validation with real-time feedback (length, uppercase, lowercase, number, special character)
- CAPTCHA integration (hCaptcha/reCAPTCHA) with fallback to email code verification
- Two-factor authentication (2FA) support
- OAuth login (Google, GitHub, etc.) with account linking flow
- Forgot password / password reset flow
- "Remember me" functionality
- Language selector
- Redirect to originally requested URL after login

## Usage
1. Enter your email/username and password, then click "Login".
2. If 2FA is enabled on the account, an additional code field appears.
3. For new accounts, click the signup toggle to switch to registration mode where additional fields (name, company, address, phone) are shown.
4. OAuth buttons allow signing in via third-party providers. If no existing account is linked, the user is prompted to link or create one.
5. The "Forgot Password" link opens an inline form to request a password reset email.

## Related Pages
- [[Register]]
- [[Client-Home]]
- [[Sudo]]
