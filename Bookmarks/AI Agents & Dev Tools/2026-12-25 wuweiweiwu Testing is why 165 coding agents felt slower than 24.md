---
source: x
author: @wuweiweiwu
date: 2026-12-25
url: https://x.com/wuweiweiwu/status/2136522361851511266
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Testing is why 165 coding agents felt slower than 24

Wei Wu (@wuweiweiwu) argues that "testing is the biggest reason why 165 coding agents feel slower than 24". Every agent runs CI to check its own work, then again after each fix, then once more to be safe. He says Garry Tan's example had 538 fewer test runs.

His proposal is to pull end-to-end testing out of the agents:
- agents write the code and open PRs
- one separate tester runs every PR's branch in parallel and clicks through what changed
- each agent gets back what broke and how to fix it

He says they built Mo at Momentic to be that tester. This is a product pitch, so treat the performance claim as coming from the vendor.

The quoted post is from Garry Tan (@garrytan), Dec 24: "Slow is smooth and smooth is fast." He ran 165 coding agent threads one day and 24 the next, and GBrain merged about the same amount (87 vs 86 changes over the same 17 hours) with 69% fewer test runs (237 vs 775). His setup: a hard cap of 10 active threads; whoever writes a change lands it, with no handoffs; if more than 10 finished changes are waiting, nobody starts a new one; a runaway swarm detector (coming to gstack); shorter instructions (27KB down to 6KB); deleting skills that don't earn their cost; extra AI review only for harm you can't undo; and cheaper models for small fixes and routine work. "More agents felt fast. Fewer agents shipped the same, with less churn, and much cheaper."

**Why it matters:** Evidence that adding more parallel agents can add churn and repeated test runs without shipping more, and a concrete pattern: cap concurrency, avoid handoffs, and centralize verification.

**What to try:** Check how often your firstmate agents rerun full test suites, and consider a cap on active agents plus one shared verification step instead of each agent testing repeatedly.

[Open post](https://x.com/wuweiweiwu/status/2136522361851511266)
