# Weekly usage reminder

**Purpose.** Tell the owner how much of the weekly usage allowance is left, a few times before it resets, so it gets used instead of expiring.

**Trigger.** Schedule: a few fixed times before the weekly reset, e.g. `<24h>`, `<18h>`, `<5h>` and `<1h>` before `<reset day and time>`.

**Prompt.**
```
Check the current plan usage: percent used, percent left, and the exact reset time.
If the reset time is not the one this routine was set up for, send nothing and note that the schedule needs updating.
Otherwise send one line in <language>: "<N>% left, resets in <H>h (<reset time>)."
If a lot is left, add one or two queued tasks from <backlog> that would use it well.
```

**Guardrails.**
- Never suggest turning on pay-as-you-go or extra usage.
- Report only numbers you read from the usage page. No estimates.
- Quiet when the reset time has shifted.
