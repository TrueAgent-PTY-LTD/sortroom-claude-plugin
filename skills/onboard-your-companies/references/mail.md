# Invoices arriving

Ask the admin how they want invoices to reach SortRoom, and offer both ways. Let them choose; do not pick for them.

- **Connect an existing inbox:** SortRoom reads the Microsoft 365 (Outlook) or Gmail inbox suppliers already send to. Screen step, page `add_microsoft_mailbox` or `add_google_mailbox`. A dedicated account is best: intake stops when a person's password changes. The person signs in; the setup window then asks which addresses to read and from which date.
- **Forward to a SortRoom intake address:** `add_intake_address` makes one (up to five per business). Give the admin the address and tell them to forward supplier mail to it, or give it to suppliers. Nothing to sign in to.

They can use both.

Then:

1. `list_mailboxes` and `get_address_map`. For each address, ask which company or companies it is for and set it with `map_address`. An address can stay unmapped: SortRoom then works out the company from each invoice.
2. Outlook: offer the processed folder and email labels with `list_mailbox_folders` and `set_mailbox_options`. Recommend labels on.
3. A mailbox starts off. Before it goes live, remind the admin to turn their old tool's feed off in the same sitting, so nothing is entered twice. When they say it is off, switch it live with `set_mailbox_options` mode live. For a Microsoft 365 or Gmail mailbox, the setup window's **Switch to Live** does the same, if they are still in it.
