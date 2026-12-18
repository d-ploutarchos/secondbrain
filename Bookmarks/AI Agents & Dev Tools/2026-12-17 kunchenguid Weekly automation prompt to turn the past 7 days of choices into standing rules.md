---
source: x
author: @kunchenguid
date: 2026-12-17
url: https://x.com/kunchenguid/status/2133636717689339941
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Weekly automation prompt to turn the past 7 days of choices into standing rules

Kun Chen (@kunchenguid) shares a prompt he runs as a weekly automation:

> "analyze choices i've made in the past 7 days, identify consistent patterns/principles that emerge, and propose deterministic rules or standing directions so i don't need to repeat the same choices moving forward. optimize for precision so every skip would be of high confidence"

He says it feels like "your own RLHF pipeline at home": every time it ran, his agents got better and he freed up more time. It is straightforward in @getinfinitary because every decision there is already a card with full records, but he says it should work in other harnesses too. In replies he adds that it isn't built in because it's opinionated, but you can paste the prompt in and ask for it to run weekly. Asked about removing rules, he distinguishes two kinds: rules that no longer matter (neither good nor bad), and rules that actively hurt agent performance. He runs a daily routine that detects and removes the harmful ones, since evidence is easy to find; for the redundant ones he would hypothesize what may be redundant and A/B test removing it, which needs more volume.

**Why it matters:** A simple feedback loop that turns your repeated corrections into standing rules, so agents stop needing the same choices from you. The reply about pruning stale or harmful rules keeps the rule set from growing forever. It comes from the author of firstmate, which you use heavily.

**What to try:** Run the prompt weekly over the past 7 days of your agent sessions (for example firstmate decision logs on the VPS), review the proposed rules before adopting any, and add a periodic check for rules that now hurt or no longer matter.

[Open post](https://x.com/kunchenguid/status/2133636717689339941)
