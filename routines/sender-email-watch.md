# Sender email watch

**Purpose.** Tell the owner when a new email arrives from a sender they care about, with a one-line summary.

**Trigger.** Schedule: daily, `<09:00>` (or more often if needed).

**Prompt.**
```
Search <mailbox> for emails from <sender or domain> received since the last run.
For each one, send one line in <language>: subject, one-sentence summary, any action or deadline, and a link.
If there are none, send nothing.
```

**Guardrails.**
- Read only. Don't reply, archive, label or delete.
- Quiet when nothing new arrived.
- Never paste codes, passwords or reset links into chat. Just say that one arrived.
