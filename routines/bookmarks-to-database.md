# Bookmarks to database

**Purpose.** Turn new bookmarks in chosen folders into rows in a research database, so saved posts don't get lost.

**Trigger.** Schedule: daily, `<08:00>`.

**Prompt.**
```
Read the bookmark folders <folder names> for items added since the last run.
For each new item, add one row to <database>: title or first line, author, link, date saved, folder, and a one-sentence note on why it matters for <topic>.
Skip items already in the database (match on link).
If there are no new items, make no changes and send nothing.
```

**Guardrails.**
- Read the bookmarks only. Never remove, like or repost.
- No duplicates. Match on the link.
- Quiet when nothing is new.
