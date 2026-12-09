---
source: x
author: @kunchenguid
date: 2026-12-08
url: https://x.com/kunchenguid/status/2130221564482535474
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Software factory crash course on agent, human, and repo harnesses

Kun Chen (@kunchenguid) splits a "software factory" into three harnesses:

1. Agent harness: the LLM calls, prompts, and tools that let the agent do stuff. "claude -p" is a good pure agent harness, and the pi runtime is another. At this point most people should just grab an existing one. Cloud sandboxes are becoming part of agent harnesses too, since they mainly serve the agents.
2. Human harness: the UI that makes it easy for humans to interact with agents. Unlike agent harnesses, which are built to empower agents, human harnesses mainly serve the human. Most ADEs (agentic development environments) are tackling this problem, and he thinks there's a lot more to innovate here.
3. Repo harness: the rules that keep your codebase good even when the humans and agents are bad. Good lint rules, good test suites, and good CI workflow architecture have tremendous value, and LLMs aren't inherently good at these because post-training doesn't reward long-term maintenance right now. He says most people aren't investing enough in their repo harnesses yet.

A software factory is some combination of the three that works well for a specific team at a point in time. As LLMs, humans, and repos all evolve, that combination inevitably falls apart and needs constant maintenance. So what you need isn't the factory but people who can keep figuring out what the right factory should be for your team. That's why, he says, almost every "software factory" business became an FDE (forward-deployed engineering) business.

**Why it matters:** A clear vocabulary for the three layers of an agentic dev setup. The repo harness (lints, tests, CI) is the layer most people underinvest in, and it's what keeps quality up when agents write most of the code. It also explains why there's no fixed "right" factory: the mix needs ongoing tuning.

**What to try:** Sort your own setup (firstmate as coordinator, Herdr, cmux, pstack) into agent harness, human harness, and repo harness, and check which layer is weakest. If it's the repo harness, pick one gap (a lint rule, a missing test suite, CI structure) and have an agent close it.

[Open post](https://x.com/kunchenguid/status/2130221564482535474)
