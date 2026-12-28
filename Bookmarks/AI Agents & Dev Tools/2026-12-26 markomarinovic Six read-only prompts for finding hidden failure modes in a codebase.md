---
source: x
author: @markomarinovic
date: 2026-12-26
url: https://x.com/markomarinovic/status/2136861596882231364
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Six read-only prompts for finding hidden failure modes in a codebase

Marko Marinovic (@markomarinovic) quotes Theo's post for Codex users ("Your limits were just reset, and there's another coming tomorrow", with prompts to improve codebases) and adds "6 prompts I'd add". All six are meant to run read-only before any code changes.

1. **Implicit states and unwritten rules.** Find every implicit state machine (status spread across booleans, nullable fields, timestamps and strings) and the rules assumed always true, like "an order has one successful payment". For each, show what was intended, what the data actually allows, and where it's enforced. Show reachable impossible states with the exact path, and propose the smallest change that makes each bad state impossible.
2. **Retries and races.** Assume every request, webhook and job runs twice, and two copies run at once. Find every write that would duplicate, overwrite or lose data, outline the failing test first, prefer database constraints over app checks, and rank by damage.
3. **Half-finished work.** Find operations that change more than one system (database, queue, payment provider, email, cache). Assume the process dies between steps: what state is left, who notices, how does it recover? Flag "nobody" or "manually".
4. **Deploy safety.** For the last 20 migrations and API changes, assume old and new code run side by side for an hour, then a rollback. Check locks on big tables, dropped or renamed columns, queued jobs with old payloads, and old clients. List patterns to turn into a CI check.
5. **Silent failures.** For the 10 most important user flows, list ways they can fail without an error, alert or log. Show how to reproduce each and what currently fires; if nothing does, propose the one alert that would catch it.
6. **Multiple sources of truth.** Find every fact stored or calculated in more than one place, name the owner, copies, sync method and what happens on disagreement. Real disagreements first.

He ends: "Run all 6 read-only before changing any code. Then give every finding to a second agent whose only job is to prove it can't happen."

**Why it matters:** Six audit prompts aimed at bugs that tests usually miss: duplicate writes, partial failures, unsafe deploys and silent errors. They pair well with Theo's codebase prompts filed on Dec 25.

**What to try:** Run prompts 2 (retries and races) and 5 (silent failures) read-only on one production repo, then have a second agent try to disprove each finding before fixing anything.

[Open post](https://x.com/markomarinovic/status/2136861596882231364)
