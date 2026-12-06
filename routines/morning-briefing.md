# Morning briefing

**Purpose.** One short message each morning with only what changed since yesterday and what needs the owner today.

**Trigger.** Schedule: daily, `<08:30>` in the owner's time zone.

**Prompt.**
```
Read <inbox>, <calendar> and <task or project tracker> for changes since the last run.
Write one short message in <language>:
1. Decide today: at most 3 items that need the owner, each with the one choice to make.
2. Today's calendar: times, who, and anything to prepare.
3. Changed since yesterday: done, newly blocked, new requests. One line each.
Leave out anything unchanged. If nothing changed and nothing needs a decision, send nothing.
```

**Guardrails.**
- Read only. Replies and messages are drafts for the owner to send.
- Quiet when nothing changed. No "all clear" message.
- Every item links to its source (email, event, ticket).
- One decision per item. Don't repeat a question already asked.
