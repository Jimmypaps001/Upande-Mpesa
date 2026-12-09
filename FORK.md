# Upande Mpesa — what this fork carries

A fork of [navariltd/frappe-mpsa-payments](https://github.com/navariltd/frappe-mpsa-payments)
(Navari Limited, AGPL v3). The app name stays `frappe_mpsa_payments`, so a site switching to
this fork keeps every M-Pesa Settings, Payment Gateway, C2B register, Express request and B2C
disbursement it already has. Only the title people see changes.

Track upstream with:

    git fetch upstream
    git rebase upstream/version-16      # or merge, if you prefer

## Changes not yet upstream

| Commit | What it fixes |
|---|---|
| `576f154` | The B2C result callback fed the request status `"Paid"` into the Integration Request `status` field, whose options are Queued/Authorized/Completed/Cancelled/Failed. The resulting ValidationError landed *after* `req.save()`, so every successful payment rolled back — the request, the reference row and the parent disbursement all reverted, while failures (which never hit that line) survived. Still present upstream at `connectors/mpesa/b2c_connector.py:142`. |
| `b80ea87` | B2C post-processing raised when the disbursement request had no back-link, instead of skipping the row. |
| — | `validate_party_type` refused anything but Employee or Supplier. It now accepts any value with a `Party Type` record, which is what ERPNext itself uses to decide a valid party. A site paying task workers or harvesters has that record and an `account_type` to go with it. |
| — | The B2C disbursement's Connections panel did not show the Expense Claim it pays. |
| — | `create_payment_gateway_account` left `company` unset on the Payment Gateway Account, which made the record unsaveable (TypeError) on a multi-company site. |

## Known issue carried over

The Connections entry for Expense Claim uses `parent_doctype = "Expense Claim"` with
`table_fieldname = "references"`. It works at runtime, but `validate_links_table_fieldnames`
re-validates it whenever a Custom Field is saved on B2C Payment Disbursement, so Customize Form
throws on that doctype. `frappe.flags.in_migrate` skips the validator, so a deploy is unaffected.
Not yet resolved.
