---
name: bot-share-security-check
description: >-
  Use before exporting or publicly sharing a bot template. Scrub secrets, PII,
  and private company detail.
---
# Bot share security check

Run before any public or team template share.

1. No secrets, tokens, passwords, private links, or personal emails.
2. No customer names, unreleased plans, or metrics that should not leave the account.
3. Generalize people to roles. Keep the job text.
4. Skills and routines in the pack must be the scrubbed prose, not live files with ids.
5. If anything fails, block the share and list what to strip. Do not publish around a fail.
