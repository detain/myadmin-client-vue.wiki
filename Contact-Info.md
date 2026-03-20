# Contact Info

## Overview
The Contact Info page allows users to view and edit their personal information, contact details, and account preferences. It displays the user's Gravatar, account ID, and provides a comprehensive form for updating all profile fields.

## URL
`/account/info`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Profile display** - Gravatar image, account name, and account ID
- **Personal information fields** - Name, company, GSTIN (for Indian accounts), address (two lines), city, state, country, zip code, phone number
- **Locale settings** - Language/locale selector with auto-detect option, currency selector, timezone selector
- **Country dropdown** - Dynamically loaded country list
- **Notification preferences**:
  - Disable password resets
  - Disable invoice email reminders
  - Disable server invoice reminders
  - Disable reinstall capability
- **Alternate email addresses** - Separate emails for invoice notifications and abuse notifications
- Locale change applies immediately to the interface language

## Usage
1. Review your current information displayed on the page.
2. Edit any fields that need updating.
3. Adjust notification preferences using the checkboxes.
4. Click "Update Info" to save changes.

## Related Pages
- [[Change-Password]]
- [[Client-Home]]
