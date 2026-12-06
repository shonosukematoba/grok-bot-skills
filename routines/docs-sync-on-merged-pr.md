# Docs sync on merged PR

**Purpose.** Keep a living architecture doc in step with the code: after every merged PR, update the parts of the doc that PR changed.

**Trigger.** Event: a pull request is merged into the default branch of `<repos>`.

**Prompt.**
```
Read the merged PR: title, description, and the diff of changed files.
Find the sections of <architecture doc> that describe those files, endpoints, screens or data models.
Update only those sections so they match the code after the merge. Add a dated one-line change note with the PR link.
If the PR changes nothing the doc describes, make no edit.
If the doc and the code disagree in a way you can't resolve from the diff, leave the doc as is and flag it.
```

**Guardrails.**
- Edit the doc only. Never touch the repo.
- Quiet when the PR doesn't affect the doc.
- The code is the source of truth. Never write what the code doesn't show.
