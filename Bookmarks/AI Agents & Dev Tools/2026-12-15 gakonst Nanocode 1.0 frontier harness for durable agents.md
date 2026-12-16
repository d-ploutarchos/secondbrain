---
source: x
author: @gakonst
date: 2026-12-15
url: https://x.com/gakonst/status/2132895414244237579
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Nanocode 1.0 frontier harness for durable agents

Georgios Konstantopoulos (@gakonst) introduces Nanocode 1.0, an open agent harness he says is competitive with Codex and Claude Code on Terminal-Bench 4.1 at comparable or lower cost per pass. The idea is that companies will want to own their agent harness without giving up frontier performance. Design points from the thread: the model and its harness are one system, so tools, error formatting and compaction timing are co-designed with the model; durability is treated as a database problem (he says on Cloudflare Durable Objects it averaged 1 row written per turn vs 148 for Pi-Durable); "Code Mode" lets agents compose tools in code rather than in context, including spawning subagents; sandboxes are lazy, with zero containers by default; the "Hands" protocol moves the harness out of the sandbox so one agent can run tools on a laptop, a build box and the cloud; and it bundles machine payments so agents can pay for inference, sandboxes or GPUs. Tempo uses it internally through Pyramid, and it powers Centaur at Paradigm. Next up: nanorust (shared build cache) and nanoversion (scaled VCS).

**Why it matters:** A credible open alternative to closed coding-agent harnesses, and its durability and multi-machine "Hands" ideas are relevant to how you run firstmate and Herdr on your VPS with agents spread across machines.

**What to try:** Look at the Nanocode repo and compare its durability and subagent orchestration with your current firstmate + Herdr setup on the Vultr VPS.

[Open post](https://x.com/gakonst/status/2132895414244237579)
