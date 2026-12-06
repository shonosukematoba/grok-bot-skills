---
name: bot-setup-test
description: >-
  Use when testing whether a bot, skill, or routine actually works before
  treating it as live.
---
# Bot setup test

Prove the setup before calling it done.

1. State the one job and the done condition.
2. Run a thin real example (not a hypothetical).
3. Check: does it stay in lane, stay silent when it should, and hand off instead of dumping on the user?
4. Check connectors it claims to need. Missing auth is a fail, not a workaround.
5. Report pass / fail with one next fix. Do not claim a result you did not see.
