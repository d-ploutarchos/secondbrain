---
source: x
author: @poteto
date: 2026-12-29
url: https://x.com/poteto/status/2137749795133354178
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Collaborative Grok Build Projects with independent reviewers and one merge queue

Lauren Tan (@poteto) shares first-week stats from a new project managed in Grok Build. She stays closely involved with the main coordinator Project while doing research and setting direction. That coordinator manages two other Projects, one nicknamed the Perf Demon, and four other people also work in the Projects. She says the setup uses few skills and little unstructured text, relying instead on mechanical enforcement and catching problems as early as possible. She plans to share more details later.

Her ten images show:
- **Structure:** a Coordinator Project (strategy, triage, audits), a Feature Engine (core builds and fixes), and a Performance Engine (build and runtime speed). There are no PRs. A single merge queue is the only writer to main, landing batches of at most three changes.
- **Independent review:** two blinded builders and two blinded reviewers, using four independent models, so no agent reviews its own work. The exact commit must pass tests on Linux, macOS, and Windows. Failures block landing, and bisection finds the faulty change.
- **Volume:** 4,654 commits landed in seven days (Dec 22–28) with one revert, from 67,223 spawned cloud agents. The charts mark a point where the repo was rewritten. She reports 1,232 issues closed, 227 defects caught before merge, and cold load time down from 15.81 s to 1.55 s.
- **Skills:** short files in `.agents/skills/` hold durable judgment; code, types, and tests enforce the mechanics. Design principles, project goals, and empirical research guide decisions, with additional skills for code review, performance analysis, and creating skills. Every skill edit goes through a blinded A/B evaluation and is dropped if it makes things worse.
- **Early checks:** formal proofs, automated fault injection, deterministic simulation, performance benchmarks, and a merge gate that fails closed across all three operating systems.

Her suggested setup for another repo: write short skills; split building from review and limit reviews to one or two rounds, blocking only on live reproductions; serialize writes to main through one queue; and evaluate every skill edit, deleting rules that don't help. She says this works across Grok Build Projects or any parallel agent setup.

In the [quoted post](https://x.com/poteto/status/2137630422595231887), she describes the three skills she expects to matter most in 2027: /design-principles (durable principles for decisions), /project-goals (how to measure success for the project and its subsystems), and /empirical-research (test new requests and ideas against those principles). She expects people to stay involved at first, and less so once the principles and goals are filled out and evaluated.

The figures are her own reported stats.

**Why it matters:** A firsthand look at a multiplayer agent setup that scales through automated checks and independent review rather than accumulating written instructions. Related: [[AI Agents & Dev Tools/2026-12-26 0xCodez Lauren Tan's 5-layer software factory setup and 10 GitHub repos]], [[AI Agents & Dev Tools/2026-12-27 vineerpasam Words Lauren Tan uses with her AI agents]], and [[AI Agents & Dev Tools/2026-12-27 gakonst Liquid software as the read for understanding Pi Roam or Rex Blocks]].

**What to try:** For one repo, write short design-principles and project-goals skills, move any mechanical instructions into types, lint rules, or tests, and have a separate agent review each change before it lands. Compare any later skill edit against the previous version on the same tasks.

[Open post](https://x.com/poteto/status/2137749795133354178)
