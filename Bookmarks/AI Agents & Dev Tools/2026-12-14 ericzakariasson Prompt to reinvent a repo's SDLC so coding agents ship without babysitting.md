---
source: x
author: @ericzakariasson
date: 2026-12-14
url: https://x.com/ericzakariasson/status/2132605256504955043
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Prompt to reinvent a repo's SDLC so coding agents ship without babysitting

Eric Zakariasson (@ericzakariasson) shares a long prompt, tied to a @build guide on redesigning the SDLC for agents. It treats the repo like a commercial kitchen and uses an "inverted pyramid of constraints": push recurring guidance into architecture and APIs first, then types, lints and CI gates, then agent rules like AGENTS.md, and never leave it in human review comments. Phase 1 is a grounded audit: find suppressions and anti-patterns agents copy, trace recent agent mistakes to their source, give agents a way to run the app and capture evidence, pick 1 to 2 targets for property tests or formal verification, ablate stale agent rules, and design one small feedback loop. Phase 2 rules: state the evidence before the fix, remove anti-patterns completely, prefer mechanical checks over prose, cold-start test new tooling, and ship small slices. It has three modes: audit only, audit and plan, or audit and implement quick wins.

**Why it matters:** A ready-made audit for making a repo agent-friendly, and it lines up closely with the pstack ideas (correct, no-prose, verification skills) you are already exploring alongside firstmate.

**What to try:** Run it in audit-only mode on the monorepo (Grundbuch, Energieausweis, GeoData) and compare the shortlist with what pstack's scan suggests.

[Open post](https://x.com/ericzakariasson/status/2132605256504955043)
