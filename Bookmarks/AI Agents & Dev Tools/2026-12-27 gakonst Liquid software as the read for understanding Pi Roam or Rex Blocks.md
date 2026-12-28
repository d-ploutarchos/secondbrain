---
source: x
author: @gakonst
date: 2026-12-27
url: https://x.com/gakonst/status/2137002639959162924
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Liquid software as the read for understanding Pi Roam or Rex Blocks

Georgios Konstantopoulos (@gakonst) of Paradigm writes: "Read this if you're trying to grok Pi Roam or Rex Blocks." He quotes his own Dec 17 thread, "The Dawn of Liquid Software", which links the full essay at [paradigm.xyz/writing/liquid-software](https://www.paradigm.xyz/writing/liquid-software).

The idea: when writing and rewriting code approaches zero cost, static codebases stop making sense. Software becomes liquid software, continuously rewritten by agents inside a solid world of specs and invariants co-designed with humans. He sees it already in UI, and thinks the deeper implications are for mission-critical backend code.

- **Liquid UI:** keep a design system solid at the core and let agents reshape the interface at runtime.
- **What stays liquid:** agents reward hack (his example: agents raising fuzzing coverage without finding real bugs), so most work goes into the solid world around them: specs, invariants, evaluators the agent can't touch, sandboxes and proxies. "Correctness is the prerequisite to hillclimbing!"
- **From code libraries to solid properties:** in the short term, teams may rewrite or bring in-house their dependencies. Long term, as formal verification gets cheap, what we share shifts from code libraries to verified property libraries (conservation of supply, constant-time execution, wire-protocol conformance, memory bounds, lock-free concurrency).
- **JIT services and the solid perimeter:** a proxy at the edge compares an agent's candidate build against the pinned incumbent, checks invariants, and shifts traffic from shadow to canary to full cutover only if the candidate is better. Keep current code, shadow its traffic, and migrate gradually. Database state still has to stay stable or be migrated. "The LLM is the last compiler."
- **Conclusion:** open source moves from sharing code to sharing specs, proofs and conformance suites, and pushed all the way down this becomes a "Liquid Operating System".

**Why it matters:** A clear frame for why agent platforms like Pi Roam and Rex Blocks matter: the durable part becomes the specs, checks and boundaries, not the code. Useful background for how you run firstmate, cmux and Herdr.

**What to try:** Read the essay, then look at one repo your agents maintain and list which invariants or checks would need to be solid before agents could safely rewrite the rest.

[Open post](https://x.com/gakonst/status/2137002639959162924)
