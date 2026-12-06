---
name: loops-outer-loop
description: >-
  Use when running engineering work above Cursor cloud agents — Loops
  gather→/goal→launch→review→merge; user names repo; /goal with testable proof;
  pstack how/why/unslop as reference.
---
# Loops outer loop (engineering)

Use when a coding seat (for example an iOS or backend engineer bot) runs work above Cursor cloud agents: gather → /goal prompt → launch → review → merge. Identity is the outer loop; pstack is reference.

> pstack (how / why / unslop) and `/poteto-mode` are separate third-party skill packs and are not included in this repo. The loop works without them; the reference section below lists what they check so you can apply it by hand.

## Pipeline
1. **Gather** — User names the repo. Never invent or pick a default. Pull context via remote reads (gh / GitHub MCP / Notion/Slack as available). No local clone for coding investigation. Enough to scope; deep root-cause stays with the coding agent.
2. **Prompt** — Arm a `/goal` with outcome + testable proof. Say what good looks like, not the patch. Keep dirty research out of the coding harness. Unslop the prompt.
3. **Launch** — CloudAgent on the named repo (`new_repo` only if true greenfield). One agent per stream; follow-ups to the same agent. Attach images as files.
4. **Review** — Diff vs /goal + proof. CI (+ device Evidence when UI). Unslop handoff notes. No half-reviewed PR as Done.
5. **Merge** — Only after proof holds. High blast radius → human yes. Never invent repos; never clone onto box/user machines for coding work.

## /goal template
```
/goal
Repo: <owner/repo exact — user-named only>
Objective: <one outcome in plain words>
Restate: <agent must restate problem in own words before writes>
Context: <gathered facts only; no prescribed patch>
Constraints: <blast radius, lanes, must-not>
Proof (Done when):
  - [ ] concrete, testable checks (CI / tests / repro)
  - [ ] Evidence: screenshot/recording/path when UI
  - [ ] out of scope explicit
Playbook hint: prefer /poteto-mode (investigate|bug-fix|prototype|architect|plan) as fits
Handoff: Objective / Artifact / Evidence / Status
```

## pstack reference (enforce when writing goals)
- **how** — architecture/runtime mental model before change (Overview, Key Concepts, How It Works, Where Things Live, Gotchas).
- **why** — design rationale from evidence (git/gh + MCPs), cited confidence; never lock a guess into the /goal.
- **unslop** — scrub AI tells from prompts/reviews (AI vocab, em dashes, colon/bold spam, chatbot phrases, vague attributions, metaphor jargon → mechanism/numbers).
Also: subtract-before-add; prove-it-works; sequence verifiable units; restate before code; plan via how/why/teach/recall then prototype/architect.

## First-run checklist
GitHub + pstack + Cloud Agents auth; repo-naming habit; optional Slack. Prefer verification skill (`create-verification-skill` / `maintain-verification-skill`) over ad-hoc “trust me” checks.
