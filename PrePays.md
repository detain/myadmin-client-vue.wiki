# PrePays

## Overview
The PrePays page manages prepaid account balances. Users can view existing prepaid funds, see their usage history, add new prepaid amounts, and configure automatic invoice payment from prepaid balances.

## URL
`/prepays`

## Authentication
Required. Unauthenticated users are redirected to `/login`.

## Features
- **Prepaid balance cards** - Each prepay shows its ID, associated module, remaining balance, and auto-use setting
- **History log** - Expandable history for each prepay showing date, description, and amount used
- **Add new prepay** - Modal form to create a new prepaid balance with module selection, amount in USD, and automatic use toggle
- **Delete prepay** - Confirmation dialog (SweetAlert2) before deleting a prepay and its history
- **Pagination** - Navigate between pages of prepay records
- **Module filtering** - Prepays can be tied to specific service modules or apply to all

## Usage
1. View your existing prepaid balances and their remaining amounts.
2. Click the expand button on a prepay card to view its usage history.
3. Click "Add New Prepay" to open the modal and create a new prepaid balance.
4. Select a module (or "All"), enter an amount, choose whether to auto-apply to invoices, and submit.
5. After submission, you are redirected to the cart to complete payment.

## Related Pages
- [[Invoices]]
- [[Client-Home]]
