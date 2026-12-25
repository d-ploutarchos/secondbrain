---
source: x
author: @daniel_mac8
date: 2026-12-23
url: https://x.com/daniel_mac8/status/2135834949953434081
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Prompt to compare Boris Cherny's Claude Code thread with your own history

Dan McAteer (@daniel_mac8) calls Boris Cherny's thread on how he uses Claude Code today "an absolute gift" and shares a prompt: pick Opus 5.6, turn on High reasoning, paste the link to the thread into Claude Code, and say: "Read this entire thread from Boris Cherny. Based on my Claude Code history, give me actionable insights to make me 100x more productive with Claude Code." He says it gave him "so many amazing tips." His attached screenshot is Boris's example verify skill (`.claude/skills/verify/SKILL.md`): build the CLI, use a workflow to find edge cases and try to break the change, then report what was run and what it showed.

Boris Cherny (@bcherny), who created Claude Code, posted the thread on Dec 23. His 12 tips:

1. He does 95% of his work in Projects and 5% in Tag (Slack). Projects take big tasks and orchestrate subagents, bubbling up when they need help. He rarely uses the CLI anymore, though many colleagues still prefer it.
2. He runs everything in the cloud, so Claude can work for hours, days or weeks unattended. Local sessions are only for local-only tasks.
3. He uses auto mode for everything. A second Claude decides whether a tool call is allowed. When it blocks something it shouldn't, `/permissions` can allow it once or from then on.
4. He gives Claude a way to check its work end to end (simulator, Chrome extension, or a running service), ideally as a "verify" skill in `.claude/skills/`.
5. He uses routines on a schedule for maintenance: deleting dead code, fuzzing for crashes, inlining shipped experiments, fixing flaky tests, speeding up CI, shrinking bundles, keeping docs current.
6. He says what he wants without being too prescriptive, the way he would brief a coworker. Good: "fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly."
7. He gives Claude his tools and MCPs (GitHub, Datadog, Slack, BigQuery, Google Docs) so it sees the same context he does.
8. He documents product principles, design principles and threat models in `docs/PRODUCT.md`, `docs/DESIGN.md` and `docs/SECURITY.md`. Threat models stop Claude from assuming the worst and being overly conservative.
9. He automates code review, stewarding and approvals, often in CI, for example `/code-review medium`.
10. He uses Claude to optimize things, combined with end-to-end checking, e.g. "optimize 90th percentile ci time to be <5 mins, and keep tuning it weekly".
11. He asks Claude for explanatory videos and interactive artifacts to understand new or complex code, and shares them in reviews.
12. He asks Claude for things that seem too hard, because each new model can do more than the last. If it can't yet, try again in a month or two.

In replies, Boris adds that modern models need much less scaffolding: start by deleting CLAUDE.md files and other scaffolding and turning off graph MCPs, then add things back only if Claude keeps making the same mistakes. He also repeats the verify advice: give Claude a way to test end to end, have it test its changes, and ask it to check edge cases with a workflow and the verify skill.

**Why it matters:** It turns Boris's current Claude Code habits into advice based on your own session history, which fits how you run firstmate, Herdr and cmux. The verify-skill and "ask for the bigger version" tips are the ones most likely to change day-to-day results.

**What to try:** Run the prompt in Claude Code on the VPS with Opus 5.6 and high reasoning, pointing it at `https://x.com/bcherny/status/2135821781680509089`. Compare the suggestions with Tanay's Opus 5.6 workflow prompt from Dec 23, and consider adding a verify skill to the repos your agents change most.

[Open post](https://x.com/daniel_mac8/status/2135834949953434081)
