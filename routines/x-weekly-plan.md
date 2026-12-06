# X weekly plan

**Purpose.** Each week, look at what worked on the owner's X account and draft the next week's post ideas.

**Trigger.** Schedule: weekly, `<Monday 09:00>` in the owner's time zone.

**Prompt.**
```
Pull the last 7 days of posts from <@handle> (leave out replies and reposts) and from <comparison accounts>.
Rank them by impressions, likes, bookmarks and replies. Note what the top posts have in common (topic, format, length, hook).
Draft <5> post ideas for this week in the owner's voice, each with a one-line reason tied to that data.
Post the plan to <chat>.
```

**Guardrails.**
- Never post, reply, like, repost or follow. Drafts only, until the owner OKs each post in chat.
- If an approval would be needed mid-run, write it down as pending. Don't ask during the run.
- Use only numbers the API returned.
