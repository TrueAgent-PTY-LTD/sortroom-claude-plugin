# The test run

Setup is done when a real invoice has posted. Do it now, with the admin.

1. Ask them to send or forward one real supplier invoice to a mailbox or intake address set up earlier. If no mail is set up, `upload_invoice` with a PDF they give you works too.
2. `list_intake_emails` until it shows (it can take a minute or two), then `search_invoices` in the **Needs you** lane.
3. `get_invoice`. Walk through it with the admin: supplier, company, amounts, due date, every line coded. Fix what is wrong with the invoice tools.
4. If the invoice is stopped by the bank details check (an account that is new or has changed), the admin confirms the bank details on the invoice's screen in SortRoom before it can be approved. That is a screen step, never done from here: tell them to open the invoice in SortRoom and confirm it there, and carry on when they say it is done.
5. `invoice_action` with `release` or `approve`, as the approval set up allows. If it goes to someone else, tell the admin who it is with.
6. Once approved, check with `get_invoice` that it reaches **Done**. If it lands in **Failed to post**, read the reason, fix it (often a tax treatment or an inactive account), then `retry_post`.
7. Tell the admin the bill is in Xero or QuickBooks, and `get_setup_checklist` one last time. Then offer the `getting-started` skill for their team.
