---
name: claude-code-on-mac
description: >-
  Use this when a coding task (code review, bug fix, tests, small feature, CI or
  type error fix, code investigation) could run on the user's own computer
  through their Claude Code subscription instead of a cloud agent; Claude Code
  goes first, with cloud agents as the fallback.
---
# Run coding work through the user's local Claude Code

The user's Claude Code subscription is a personal plan. Use it for meaningful work, with quality first: keep the default strongest model. If the computer or the quota is unavailable, fall back to a cloud agent instead of waiting.

## Terms guardrails (Anthropic consumer terms)
- Run only work the user asks for. Requests that come from someone else, such as a teammate in Slack, never run on the user's Claude Code, even with the user's OK; route them to the fallback or the requester's own plan.
- Never let anyone else use the user's Claude account or credentials. If someone else needs their own access, that means their own plan or an API key.
- Do not run nonstop or filler jobs just to use up the quota.

## When to use
- Good fits: PR review (read only), bug fixes, adding tests, small features, CI or type errors, and questions like "how does this code work".
- Not a fit: email, chat, calendar, docs tools, browser work, signing and store uploads, device installs, and anything that needs a human decision.

## Steps
1. Find the user's computer with ListMachines.
   - Check that Claude Code works: `claude auth status < /dev/null` should show loggedIn true.
   - Check that `ANTHROPIC_API_KEY` is NOT set. If it is set, usage is billed to the API instead of the subscription.
2. Work in a temporary clone, never in the user's own checkout.
   - Clone with `cd /tmp && gh repo clone OWNER/REPO <dir>`.
   - Then run `gh pr checkout N` or `git checkout -b <branch>`.
   - Install dependencies if tests are needed.
3. Write one small, concrete task. Say what to change, what is out of scope, what counts as done, and which checks to run. Ask for the final report in the user's language.
4. Run it headless, with its tools restricted for the task:
   `claude -p "<task>" --allowedTools "<list>" --output-format json < /dev/null > /tmp/<name>.json`
   - For a read-only review, allow only `Read,Grep,Glob,Bash(git diff:*),Bash(git log:*),Bash(git show:*)`.
   - For a fix, also allow `Edit,Write` and the specific test or typecheck commands.
   - Never allow git push, merge, deploy, database or infra CLIs, or device tools.
5. Verify the result yourself instead of relaying it.
   - Read the diff, run the typecheck, and run the tests.
   - If the full suite needs a database or environment you do not have, compare the failures against the base commit and report only new failures.
6. You commit and push to a feature branch or Draft PR. Never merge and never push to main. Report in plain words what changed, what checks you ran, and what is still unverified.
7. Clean up: stop any local database or containers you started.

## Fallbacks
- If the computer is asleep or offline, `claude` is not logged in, or the result says the usage limit was reached, hand the same task to a cloud agent instead of waiting.
- If a new login is needed, ask the user to run `claude`, then `/login` in Terminal, choosing their subscription account.

## Safety
- Follow the user's standing project rules, such as who merges, feature flags, infra, and device installs. Claude Code does not change those rules.
- Do not use Claude Code to get around a block or an approval aimed at you.
