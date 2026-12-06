# Skills backup

**Purpose.** Keep a versioned copy of the bot's skills in a private Git repo, so edits can be compared and rolled back.

**Trigger.** Schedule: weekly, `<Sunday 22:00>`. Pause it rather than delete it when it isn't needed.

**Prompt.**
```
Copy every SKILL.md (and its supporting files) from <skills directory> into <private repo>, one folder per skill.
Run a secret scanner (for example gitleaks). If it finds anything, stop and report the file and line. Don't commit.
If nothing changed since the last backup, make no commit and send nothing.
Otherwise commit with a message listing the added, changed and removed skills, and push to <private repo>.
```

**Guardrails.**
- The backup repo stays private. Publishing anything is a separate, human-approved step.
- Stop on any secret-scan finding.
- Quiet when nothing changed.
