---
source: x
author: @0xCodez
date: 2026-12-26
url: https://x.com/0xCodez/status/2136936459206623630
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Lauren Tan's 5-layer software factory setup and 10 GitHub repos

0xCodez (@0xCodez) says: "if you are building a Software Factory, don't skip this." The post lays out Lauren Tan's (@poteto) personal setup and 10 GitHub repos as a 5-layer system. The "saves $10K/month" line is the poster's claim, not something Lauren states here.

- **Layer 1, Intent:** the agent restates your goal before it writes any code. [pstack](http://github.com/cursor/plugins/tree/main/pstack), her skill pack of about 60 skills (start with /poteto-mode), and [how](http://github.com/poteto/how), which explains how a codebase works before anyone touches it.
- **Layer 2, Agents:** one lead bot splits the work and never writes code. [noodle](http://github.com/poteto/noodle), the project pstack grew out of, and [brainmaxxing](http://github.com/poteto/brainmaxxing), memory in plain markdown so a lesson survives the session.
- **Layer 3, Codebase:** make the wrong way impossible. [React Compiler](http://github.com/facebook/react/tree/main/compiler), which she helped build and which checks the Rules of React.
- **Layer 4, Proof:** no video or screenshot, no merge. A [verification skill example](http://github.com/poteto/verification-skill-example) (a map of everything a user can do in the app), [Playwright](http://github.com/microsoft/playwright), and [Bombadil](http://github.com/antithesishq/bombadil), which explores the UI on its own.
- **Layer 5, Math:** for the few things that can never break. [TLA+](http://github.com/tlaplus/tlaplus) and [Lean](http://github.com/leanprover/lean4).

Build order given: 1) turn every mistake into a lint rule, 2) delete the old code agents copy from, 3) let one agent prove its own work, 4) only then add more agents. "Start with step 4 and you just get slop faster."

The five attached images are slides titled "Lauren Tan's software factory", credited to Grok Bot and sourced partly from her talk at the AI Engineer Code Summit 2026. They show:
- **The whole factory:** an outer loop where a bot (Crumb) reads bug reports and tickets and Lauren picks what to fix next, and an inner loop of write, run, look, fix until there is proof. Matcha is her lead bot and splits work into slices for engineer bots (Katsu, Daifuku, Gyoza). The footer says every mistake becomes a check.
- **How work gets done:** the outer loop, the inner loop ("more agents will only make more slop"), and cloud agents that each get their own computer and keep going with the laptop closed.
- **Keeping slop out:** correct it once (change the code, then a lint rule or test, then a skill, and only then a note in AGENTS.md), block the wrong way with shared types, and pull the weeds by deleting old code and comments on a schedule.
- **Trust at night:** a feature map of the app for verification, and a swarm of fresh agents that tries to break each PR before merge. An upside-down pyramid puts effort first into the codebase, then automatic checks, then written rules, then human review.
- **How to build your own:** the four-step order, and her prompt: look through past Slack/chat messages and code review comments for feedback on PRs, code and architecture; use /recall on past transcripts to learn how she steers agents; use /poteto-mode /correct and /architect to find the most common pitfalls agents fall into and propose a plan to rearchitect so it's more agent friendly; and before you begin, use /sharpen + /in-your-own-words and confirm the prompt. Results shown for the Grok Bot team: PRs merged per month went from 804 in June to 10,926 in October, with 167 lint rules, 0.5% of PRs reverted, and 3,000 PRs merged by Lauren alone in one month.

The post quotes @0xMovez's article "How to Build a Software Factory with GPT-6.3 Astra and agent37 overnight", a separate 8-step night-shift setup (ticket queue, foreman, sandboxes, gates). That article is promotional for Agent37 and is not Lauren's setup.

**Why it matters:** A compact map of how Lauren (poteto) runs agents, with the repos behind each layer. You're already exploring pstack under firstmate, and the build order (rules and cleanup before more agents) fits that plan.

**What to try:** Run her four-step prompt from the last slide against one repo you work on with firstmate, and check whether the verification-skill example could become the proof step before agents merge.

[Open post](https://x.com/0xCodez/status/2136936459206623630)
