---
source: x
author: @theo
date: 2026-12-24
url: https://x.com/theo/status/2136193752117252340
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Prompts to improve a codebase while Claude limits are reset and doubled

Theo (@theo) posted on Dec 24: "IF YOU HAVE A CLAUDE SUB, YOU HAVE A RESET THAT EXPIRES IN 12 HOURS! USE IT!!!" He says that, combined with a 2x limit boost, it is "genuinely hard to use up your limits right now," and he lists prompts meant to improve most codebases for you and your agents. He quotes his own earlier post offering a roughly 39-minute video on burning the resets, which itself quotes Lydia Hallie (@lydiahallie) of Anthropic: "Don't forget to use your holiday reset if you haven't already! It expires today at 11:59pm PT" (Dec 24), linking to Claude usage settings. That deadline is 08:59 on Dec 25 in Berlin time, so the reset is time-limited. The prompts themselves can be reused later. Theo adds that he has run almost all of them, or something like them, on his real codebases, and that most can be sent from a phone and left to run overnight.

The prompts, in thread order:

1. **Keep agent history.** Go through all agent configs on all machines (Claude Code, Codex, Antigravity, etc.) and make sure they preserve history for at least 6 months. He calls this the light, easy win that helps the others.
2. **Compute wins (do this first).** Audit history for places bottlenecked by CPU, RAM and compute, find how to use less, open PRs, and rank them by size of win and risk. Label them "COMPUTE WINS".
3. **Tool-call wins.** Audit history for slow tool calls, find what can be sped up 10x, open PRs, and rank them. Label them "TOOL CALL WINS".
4. **Hidden 10x performance win** (inspired by a Tobi prompt). Start another Opus thread and tell it a friend found a 10x+ runtime win. Measure first, hunt with subagents, give each confident fix its own agent and worktree, test bad conditions, and file PRs labeled "10WH (10x Win Hunt)". If it stalls, nudge it every 1-2 hours that none of the wins are the one the friend found.
5. **Turn history into evals.** Pull recurring failure cases from history into an eval that includes skills, tools, the system prompt, and CLAUDE.md / AGENTS.md, confirm they still fail, then iterate until the score is high. He wants this run in Claude Code to use subscription tokens.
6. **Slop audit.** Build a catalog of junk LLMs add, read every source and test file against it, have a second agent try to prove each finding is needed, and report without changing code.
7. **Save money and improve app performance.** Find cost and latency problems, have a separate agent try to disprove each idea, make one small PR per win, merge easy wins, and leave billing, auth, migrations and data deletion for a human. Stop after two empty rounds.
8. **Clean up useless PRs and issues.** Review every open item with workflows of about 30 agents, lean toward closing, leave anything a maintainer touched in the last 7 days, show totals and examples before closing, and recheck for new activity right before closing.
9. **Kill useless unit tests.** Baseline test time, CI wall time and flakes (run the suite 10 times), find tests that actually caught mistakes in the last 30 days, then swarm the rest into keep, trim or delete. Return one PR with before and after numbers.
10. **Make CI faster and cheaper.** Aim for at least 2x, ideally 4x, by parallelizing and considering faster CI platforms such as Blacksmith and Depot. Open PRs labeled "CI Win" with the time change, 30-day savings and risk, ranked by win and risk.

**Why it matters:** A ready set of agent prompts for cleaning up, speeding up and evaluating a codebase, several of which audit your own agent history. Useful for the repos firstmate works on, even after the holiday reset ends.

**What to try:** Keep agent history for at least 6 months first, then try the compute-wins or tool-call-wins audit on one repo. Treat auto-merge and closing PRs as suggestions to review, not something to let run unattended. If the reset has already expired, the prompts still work on normal limits.

[Open post](https://x.com/theo/status/2136193752117252340)
