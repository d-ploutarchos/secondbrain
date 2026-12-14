---
source: x
author: @poteto
date: 2026-12-12
url: https://x.com/poteto/status/2131783153215766591
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Rageprompt swarm instructions and game design vocabulary

Lauren (@poteto) posts a "rageprompt" for an agent swarm building a game, followed by a list of game design terms to give the swarm.

The swarm instructions:
- Spawn many agents to build 5 versions of the game in parallel, keep the best, and delete the rest.
- Swarm thousands of headless bots to grief the map until they clip through walls, dupe loot, or crash the server; save every crash as a replay seed and keep going until all bots pass.
- Have bots play 1,000 matches as aggressively as possible to find every degenerate strategy, and patch out the boring ones.
- Find every implicit invariant in the loot and extraction loop (no dupes, no softlocks, no clipping out of bounds), prove them or produce a counterexample.
- Turn every bug found into a permanent property test so a later swarm can't reintroduce it.
- Stress performance (spawn 200 exploding cars, profile until it holds 120fps), then delete half the codebase without breaking anything.
- Don't accept "it works": boot the game and verify empirically.

Words to give the swarm: favor the shooter, bullet magnetism, hit confirmation, sound occlusion, audio prioritization, silhouette readability, air strafing, momentum preservation, coyote time, input buffering, the 40 second rule (open world games), visual weenies, sightlines, weight transfer, drift forgiveness, active ragdolls, systemic interactions, diegetic UI, audio ducking, loot gradient, variable ratio rewards, pity timer, economy sink, encumbrance, rubber banding, oneshot protection, AI director, invisible tutorial.

**Why it matters:** Shows how naming expert concepts lets you brief a swarm precisely, and pairs that with verification habits: parallel candidates, adversarial bots, invariants with counterexamples, and bugs turned into property tests. Same idea as her earlier 12-word glossary.

**What to try:** Borrow the verification parts for your own agent work: parallel versions with the best kept, adversarial runs that save failures as reproducible seeds, and each fixed bug turned into a regression or property test.

[Open post](https://x.com/poteto/status/2131783153215766591)
