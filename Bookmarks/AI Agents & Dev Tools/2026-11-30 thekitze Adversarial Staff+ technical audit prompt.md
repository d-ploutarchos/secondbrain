---
source: x
author: @thekitze
date: 2026-11-30
url: https://x.com/thekitze/status/2127462939192148337
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Adversarial Staff+ technical audit prompt

Kitze (@thekitze) shares a long prompt to paste into a codebase for an adversarial, deep-dive technical audit as a Staff+ engineer and security researcher. The brief is to find only the highest-impact flaws that actually break correctness, security, performance at scale, or long-term evolvability — no lint, naming, or hypotheticals. Ground rules: trace data and control flow across module and trust boundaries; verify a finding against callers, middleware, schemas, and locks before reporting it; cite exact file:line, symbols, and a concrete failure trace; rank by real-world blast radius. Required output: a short mental model plus the top 3 unenforced implicit invariants; then critical bugs (races, TOCTOU, half-written state, swallowed errors), trust-boundary vulns (IDOR, injection, crypto misuse, secret leakage), and performance cliffs (N+1, unbounded memory, retry storms). Each finding follows a fixed template (severity, location, root cause, trigger, blast radius, minimal safe fix). It ends with a ruthless top-5 fix order, each tagged as a hours-scale patch or a days/weeks refactor.

**Why it matters:** A reusable, high-signal audit prompt that forces evidence-backed, cross-boundary findings instead of a generic review checklist — useful before shipping or after a swarm has been writing code.

**What to try:** Paste the prompt into a repo you own (or one section of it) and keep only the findings that come with a concrete failure trace and a clear fix.

[Open post](https://x.com/thekitze/status/2127462939192148337)
