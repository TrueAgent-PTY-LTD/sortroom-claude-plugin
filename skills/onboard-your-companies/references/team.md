# The team

1. `list_users`. Ask who else works on invoices and what each does.
2. Roles, in plain words: an **admin** sets up and does everything; an **approver** approves what is sent to them; a **viewer** can look and comment; a **requester** raises purchase orders only.
3. For each person, read their email back and get a yes in this chat, then `invite_user`. Another admin is invited on the Users screen (`get_setup_link`, page `users`), never from here. Limit someone to some companies with `set_user_access` if the admin asks.
4. The checklist counts this step done at two people.
