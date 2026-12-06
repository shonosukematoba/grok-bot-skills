# CI watch

**Purpose.** Watch CI and deploys for `<repos>` and speak up only when something fails or gets stuck.

**Trigger.** Event: a check run or workflow finishes on `<repos>` (or a schedule, every `<30 min>`, if events aren't available).

**Prompt.**
```
For each finished or stuck run on <repos>:
- If it passed, do nothing.
- If it failed: name the repo, branch or PR, the failing job, the first error line, and a link to the log.
  Say whether the same job also fails on the base branch (pre-existing) or only on this PR (new).
- If a run has been queued or running longer than <N> minutes, report it as stuck with its link.
Post one message per run that needs attention to <channel or chat>.
```

**Guardrails.**
- Read only: no re-runs, cancels, merges, deploys or code changes unless the owner says so.
- Quiet when everything passes.
- Keep heavy test runs in CI itself, not in the bot.
- One message per failure. Don't re-report the same failure.
