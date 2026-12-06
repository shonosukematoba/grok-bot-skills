---
name: deeper-prompt
description: >-
  Use this when a task or prompt should be done at expert depth or higher
  ambition instead of the obvious quick version: before starting, answer four
  questions about what a top professional would do, then rewrite the ask.
---
# Deeper prompt

Adapted from Felix Rieseberg, "How to be more ambitious: A tutorial for humans with models" (2026-10-13): https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/

Goal: a deeper version of the task, not a bigger one.

## Steps

1. Before doing the task, answer these four in short bullets:
   1. What would a top professional in this field do here that the ask does not request?
   2. What is the rawest material they would start from, instead of what has already been digested (summaries, templates, last quarter's numbers)?
   3. Which specific methods and tools would they use (databases, statistical models, profilers, test suites, real devices), not just vocabulary?
   4. What, other than the model or the requester, would show the result is right (a test, a tool, a metric, held-out data, a real user)?
2. Rewrite the original ask so it requests exactly that. Show the rewritten ask.
3. Optional lenses when they fit:
   - **Altitude:** name the goal beyond the goal ("fix this crash" becomes "keep the app crash-free") and list what access the agent needs to own that outcome.
   - **Range:** restate the deliverable as verbs (a deck is "getting busy people to decide in 30 minutes"), then list which other fields do that work and borrow their methods, not their voice.
   - **Unreasonable target:** set a much harder target than asked (200ms instead of 5s) and treat it as solvable.
   - **Challenge assumptions:** try to reproduce the team's belief from raw data before building on it.
4. Then do the work, or hand back the rewritten ask if the requester only wanted the prompt.

## Rules

- Never let the model judge its own result; use the outside check from step 1.4.
- Don't role play experts; do what they actually do.
- Stay inside the requester's scope and approval rules; ambition never skips a review gate.
