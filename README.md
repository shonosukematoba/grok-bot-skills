# grok-bot-skills

Skills I use to run a small team of AI bots that build and ship software.

Two founders are building an iOS app (SwiftUI plus a backend) with a team of 20+ Grok Bots: an engineering lead that splits the work, iOS and backend engineer bots, a bot that builds and collects proof on a real Mac, QA that watches CI, a designer and a critic, and a prototyping bot. Cloud coding agents open Draft PRs. Humans review and merge.

These are the skills that came out of that work and are not tied to our product. Each one is a plain `SKILL.md`, so it should also work in other agents that read the same format.

## Skills

### Bot org: designing and running a team of bots
| Skill | What it does |
|---|---|
| [bot-vs-skill-vs-routine](skills/bot-org/bot-vs-skill-vs-routine/SKILL.md) | Decide whether a bottleneck should be a bot, a skill, a routine, simple automation, a human, or nothing. |
| [bot-system-design](skills/bot-org/bot-system-design/SKILL.md) | Design the smallest bot org that matches how the company actually works. |
| [bot-org-audit](skills/bot-org/bot-org-audit/SKILL.md) | Audit a live roster for overlap, unused seats and outcomes that never land. |
| [bot-governance](skills/bot-org/bot-governance/SKILL.md) | Rules for who may create, change or share bots, and which actions stay with the human. |
| [bot-setup-test](skills/bot-org/bot-setup-test/SKILL.md) | Prove a bot, skill or routine works on a real example before calling it live. |
| [bot-share-security-check](skills/bot-org/bot-share-security-check/SKILL.md) | Scrub secrets, personal data and private detail before sharing a bot or template. |

### Engineering
| Skill | What it does |
|---|---|
| [pr-added-path-overlap](skills/engineering/pr-added-path-overlap/SKILL.md) | Find files that two open PRs both add (silent add/add conflicts) before spending time on builds. Includes a bash + gh script. |
| [ios-mac-proof-pack](skills/engineering/ios-mac-proof-pack/SKILL.md) | Turn an iOS PR into reviewer-ready evidence from a real Mac: build, tests, screenshots in light/dark/large text, recordings. |
| [loops-outer-loop](skills/engineering/loops-outer-loop/SKILL.md) | Run coding work above cloud agents: gather, write a `/goal` with testable proof, launch, review, merge. |
| [claude-code-on-mac](skills/engineering/claude-code-on-mac/SKILL.md) | Send a coding task to the user's local Claude Code first, with tool limits and a cloud-agent fallback. |

### Design
| Skill | What it does |
|---|---|
| [figma-autolayout-flatten](skills/design/figma-autolayout-flatten/SKILL.md) | Build Figma auto layout the way CSS works: one relationship per frame, no spacer nodes. |

### Writing and thinking
| Skill | What it does |
|---|---|
| [deeper-prompt](skills/writing/deeper-prompt/SKILL.md) | Before starting, ask what a top professional would do, then rewrite the request at that depth. |
| [plain-english-pitch-copy](skills/writing/plain-english-pitch-copy/SKILL.md) | Make English pitch copy plain and native-sounding, with no jargon or AI tells. |

## Install

Copy a skill folder into your agent's skills directory, e.g. `cp -r skills/engineering/pr-added-path-overlap <your-skills-dir>/`. On Grok Bot you can also paste a `SKILL.md` into a chat and ask the bot to save it as a skill.

## Notes

- Skills that send, spend, merge or delete always stop for a human yes. Keep it that way when you adapt them.
- Bot names in the text are roles (engineering lead, QA, designer). Rename them to match your own team.

## Credits and license

Credits for adapted ideas are in [CREDITS.md](CREDITS.md). MIT, see [LICENSE](LICENSE).
