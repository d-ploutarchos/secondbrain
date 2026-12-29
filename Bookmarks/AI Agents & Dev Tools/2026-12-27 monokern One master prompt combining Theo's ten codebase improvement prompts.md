---
source: x
author: @monokern
date: 2026-12-27
url: https://x.com/monokern/status/2137303459154284714
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# One master prompt combining Theo's ten codebase improvement prompts

monokern (@monokern) shared seven images presenting a "master prompt" for Claude Code or Codex, claiming that Theo's setup "makes your agent 4x faster and your code 10x cleaner." The post doesn't quote or link to Theo.

**Source check:** The content is partly from Theo. T3 Code's CEO Theo (@theo) posted ten separate prompts on Dec 24, 2026 in [his thread on using a Claude limit reset](https://x.com/theo/status/2136193752117252340), already filed as [[AI Agents & Dev Tools/2026-12-24 theo Prompts to improve a codebase while Claude limits are reset and doubled]]. The combined master prompt on the last image was written by @monokern: it condenses Theo's prompts, runs them in one sequence, and adds stricter rules to work on branches and ask before deleting anything. Theo only said that he had run almost all of his prompts, or something like them, in his real codebases and was surprised by how much they helped. His 4x figure was a target for faster CI. @monokern gives no benchmark for "4x faster" or "10x cleaner," and the slides themselves say the targets are not measured results.

The ten steps preserve agent history, find compute and tool-call bottlenecks, hunt for performance wins, turn past agent failures into evals, audit AI-generated junk, cut costs and waiting time, clean up PRs and issues, remove useless tests, and speed up CI.

**Why it matters:** A single copyable version of Theo's codebase prompts, with approval gates around changes. It overlaps heavily with the existing note on his original thread, which has the full original wording.

**What to try:** Run just one or two steps on one repo (for example, the slow tool-call audit or the report-only slop audit) and compare time and results before and after. Running all ten at once would use many subagents, including about 30 at a time for PRs and issues, and would run the full test suite ten times.

## Complete master prompt from @monokern's last image

Transcribed from the image, without the image's line numbering and with wrapped lines joined.

```text
Run Theo's (@theo) codebase speed playbook on this repository, in order.

Ground rules for every step:
- Work on branches and open PRs. Never push to main.
- Do not delete code, tests, PRs, issues or data until I approve.
- Anything touching billing, auth, migrations or deleting data waits for me.
- Measure before and after. No number, no theory.
- Rank every win by size of win and risk (high, medium, low).

01. Keep agent history
Go through all the agent configs on all my machines for the code agents I use, such as Claude Code, Codex, Antigravity etc. Make sure they all preserve history for at least 6 months. Show me any config change before you make it.

02. Compute bottlenecks
Audit my history using agents in this codebase and find places where we were bottlenecked by CPU, RAM and compute availability. How can we optimize our codebase and our workflows to use less compute? Open PRs for all the wins you find, rank them by size of win and level of risk (high, medium and low). Label them all "COMPUTE WINS" at the top of the description.

03. Slow tool calls
Audit my history using agents in this codebase and find places where tool calls were slow. How much time is spent waiting on things? What things can we speed up by 10x? Open PRs for all the wins you find, rank them by size of win and level of risk (high, medium and low). Label them all "TOOL CALL WINS" at the top of the description.

04. Hidden 10x win hunt
Start a new thread with: "My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it. Use lots of subagents to hunt everywhere it could be: startup, rendering, network, database, memory, background work. Measure what happens today before you propose anything. No number, no theory. When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection. File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)". Keep a running rank by size of win and level of risk."
Check in every 1-2 hours. If it's stalled, send: "these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible"

05. History into evals
Go through my entire history across the fleet, take all the failure cases that pop up regularly, and turn them into an eval for the tooling in this project, with skills, tools, system prompt and CLAUDE.md / AGENTS.md in a simple test environment. Confirm the evals still fail the way they did in real usage. Then iterate on system prompts, skills and tools to take a bad score as high as possible. Parallelize heavily.

06. Slop audit (report only)
Run a SLOP AUDIT with tons of subagents.
1. Search the web for real examples of the junk LLMs add to codebases and turn them into a catalog: tests that can't fail, wrappers that do nothing, comments that repeat the code, "legacy" support nobody needs, handling for cases that can't happen, the same logic written three times.
2. Read every source and test file in full against that catalog. No sampling.
3. Give every finding to a second agent whose job is to prove the code is needed. Check config, entry points, build scripts, dynamic loading and anything other people install or fork.
4. Merge duplicates so each line is only counted once.
Don't change any code. Report the types of slop, where they are, how many lines can go, how risky each group is and any real bugs found.

07. Cost and wait time
Dig through this codebase for everything that costs us money or makes users wait: repeated database trips, queries that fetch more than they use, missing caches, huge payloads, noisy logs, jobs that run when nobody needs them. Check the providers and bills where you can, and ask me if you can't.
Before any work starts, have a separate agent try to prove each idea wrong. Only build the ones that survive. Make one small PR per win, each with its own subagent and before and after numbers, watched until CI is green and review comments are handled.
When you run out of ideas, ask a fresh subagent "how else can we trim database trips?" and go again. Stop when two rounds in a row find nothing worth shipping.

08. PR and issue cleanup (ask before closing)
Review every open issue and PR, with about 30 agents at a time, watching RAM and CPU. Check each against current code, recent commits and past closed items. Propose closing it if it's fixed, a duplicate, stale, out of scope or too small to matter. Leave alone anything a maintainer touched in the last 7 days.
Before closing anything, show me the totals, 20 examples including the ones you're least sure about, and 3 sample comments. After I approve, recheck each one for new activity, leave a short reason, and say it was an automated pass and we'll reopen it if we got it wrong.

09. Useless test purge (ask before deleting)
Get a baseline: total test time, CI wall time and how often CI fails for no good reason. Run the full suite 10 times to catch flakes. Check CI failures in real PRs and my local agent use over the last 30 days, and flag tests that caught mistakes or prevented regressions as "good tests". Use a swarm of small, cheap agents to mark the rest keep, trim or delete. Show me the delete list and wait for my approval. Then open one PR with before and after numbers. If CI wall time didn't drop, find out what's holding it up and fix that too.

10. Faster CI
Make CI at least 2x faster. Aim for 4x. Find places to break things up and parallelize. If we're on stock GitHub Actions or similarly slow, evaluate faster platforms like Blacksmith and Depot. Open PRs labeled "CI Win" that state the immediate improvement, estimated 30-day time and cost savings, and merge risk. Rank them by size of win and risk. Ask me before auto merging any low risk PR.

Finish with one summary: every PR opened, its label, win size and risk, plus anything waiting for my approval.
```

[Open post](https://x.com/monokern/status/2137303459154284714)
