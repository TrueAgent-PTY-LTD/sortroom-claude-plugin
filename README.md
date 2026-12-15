# SortRoom for Claude

SortRoom receives supplier invoices by email, reads and codes them, routes them for approval and
posts approved bills to Xero or QuickBooks Online. This plugin lets Claude do that work with you,
as you, with the same access you have in SortRoom.

## What you need

- A SortRoom account. Claude signs in as you, so it can see and do only what you can.
- AI assistants turned on for your business. They are on unless an admin has turned them off in
  Settings, AI assistants.

## Install

In Claude, find SortRoom in the directory and add it. In Claude Code, run:

```
/plugin install sortroom --marketplace TrueAgent-PTY-LTD/sortroom-claude-plugin
```

## What the plugin includes

**The SortRoom connector.** The plugin connects Claude to SortRoom's server at
`https://app.sortroom.com.au/api/mcp`. The first time you use it, Claude opens SortRoom's sign-in
and then a page that asks you to allow Claude. Nothing works until you sign in and allow it.

**Six skills** that show Claude how to use SortRoom's tools for common jobs:

| Skill | What it does |
| --- | --- |
| `getting-started` | Explains SortRoom for your role and walks you through your first invoice. |
| `onboard-your-companies` | Takes an admin through setup, from connecting Xero or QuickBooks to a first invoice posted. |
| `work-the-queue` | Works through the Needs you lane with an admin, checking and fixing each invoice. |
| `whats-waiting-on-me` | Shows an approver what is waiting for them and helps them approve or send back each one. |
| `set-up-your-tags` | Takes an admin through setting up approval tags, from how they approve today to tags that ask the right people. |
| `fix-whats-stuck` | Finds failed posts, connections that need a reconnect, intake problems and bank details checks. |

## What Claude can change through SortRoom

The connector's tools act as you, with your access in SortRoom. Besides reading, they can:

- **Send:** email a supplier to send an invoice back or to resend missing invoices, email purchase
  orders to suppliers, and email invitations to new team members.
- **Publish:** approving an invoice can post the bill to Xero or QuickBooks Online, and approving a
  purchase order can send it to Xero and the supplier. Claude can also create a supplier's contact
  in Xero.
- **Delete:** move invoices to the bin, delete comments, and remove coding rules, company aliases
  and mailbox addresses.
- **Change access:** invite people as approvers, viewers or requesters, change their role and what
  they can see, and change who approves invoices. Claude can't make anyone an admin, and admins are
  emailed when an assistant changes people or approvers.
- **Pay:** nothing. SortRoom never pays a bill or moves money.

Claude can also change settings, such as how bills post and which addresses mail comes in on. The
tools that are hard to undo are marked as destructive, which Claude uses to decide when to ask you
first.

## What the plugin sends and runs

- It runs no code on your computer. It has no hooks, commands or scripts.
- It talks to one server, `https://app.sortroom.com.au/api/mcp`, run by TrueAgent. Sign-in goes
  through SortRoom's sign-in service, which is hosted on Supabase.
- Claude sends SortRoom the requests it makes on your behalf, such as "list the invoices waiting on
  me". SortRoom answers with your business's data, as your own account would see it.
- SortRoom does not read your Claude conversations, memory or files.

## Turning it off

- You can disconnect Claude in SortRoom, on your Account page. An admin does this in Settings, AI
  assistants, where they can also disconnect anyone's assistant.
- An admin can turn AI assistants off for the whole business in the same place.

## Privacy, terms and support

- Privacy policy: https://www.sortroom.com.au/privacy
- Terms: https://www.sortroom.com.au/terms
- Support: help@sortroom.com.au

## Changing the skills

The skills here are copied from the SortRoom app, where they are also served by the connector.
Changes are made there and copied here when SortRoom releases. Please send suggestions to
help@sortroom.com.au rather than opening a pull request.
