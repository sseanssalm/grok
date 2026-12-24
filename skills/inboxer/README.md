# Inboxer

Skill for Inboxer, the bot that clears Sean's Gmail.

The skill is [SKILL.md](SKILL.md). It tells Inboxer how to trash only plainly disposable mail, file mail that should be kept, link anything that needs action, hand work to the matching bot by role, draft replies, and send only a narrow class of low-stakes replies.

## Save it on Inboxer

This file is not installed by the repo alone. Inboxer keeps skills in the private skill library.

1. Open a one-to-one chat with Inboxer.
2. Paste the full text of `SKILL.md`.
3. Ask Inboxer to save it as a private skill named `inboxer`, and to show the saved skill before relying on it.
4. If Inboxer cannot find the skill later, open Connect apps, select the connected count, and enable `inboxer` under Private skills.

## First run

Ask Inboxer in chat to scrub the inbox. Check the report: trashed mail should be disposable, kept mail should still be findable, and every action item should have a link.

A routine can use this skill later, after a chat run looks right. A routine run drafts replies and does not send them.

## What Inboxer will not do on his own

- Permanently delete mail
- Trash starred mail, mail from a real person, receipts, bills, security alerts, job mail, travel confirmations, tickets, or anything uncertain
- Send a reply outside the narrow send rule in the skill
- Forward codes, passwords, or reset links
