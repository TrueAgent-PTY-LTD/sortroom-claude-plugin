# Accounting system

1. `list_connections`. If nothing is connected, ask: Xero, QuickBooks or both? QuickBooks is for Australian companies in Australian dollars only, and connects one company at a time.
2. Screen step: page `connect_accounting` (Companies). The button is **Connect to Xero** or **Connect to QuickBooks**. The person signs in with a Xero user who can authorise apps and ticks every organisation that should receive bills.
3. After the sign-in, the same screen asks which organisations to bring in and which company each goes to. The admin chooses there. Declining one disconnects SortRoom from it. Then `list_connections` again to see what is in.
4. For each organisation, `get_tax_mapping`, then `set_tax_mapping` for **GST**, **GST free** and **Exempt**. Suggest the organisation's usual rates (for Xero, "GST on Expenses", "GST Free Expenses" and "BAS Excluded" or "Input Taxed") and let the admin confirm. Bills cannot post until all three are set.
5. `get_posting_settings`, explain the four choices in one line each (bill status, bill lines, line description, planned payment date), recommend the defaults, and `set_posting_settings` only if they want a change.
6. If the admin added an account or tax rate in Xero or QuickBooks during setup, `refresh_org` so it can be chosen at once.
