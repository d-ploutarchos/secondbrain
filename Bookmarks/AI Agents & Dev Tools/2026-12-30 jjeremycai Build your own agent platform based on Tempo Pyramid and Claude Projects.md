---
source: x
author: @jjeremycai
date: 2026-12-30
url: https://x.com/jjeremycai/status/2138394563555307947
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Build your own agent platform based on Tempo Pyramid and Claude Projects

Jeremy Cai (@jjeremycai) recommends that most teams build their own version of Tempo's Pyramid, using Nanocode adapters to connect different agent harnesses, combined with Claude Projects, instead of adapting themselves to a rigid third-party architecture. He shares two interface clones on Shaw:

- [Pyramid clone](https://shaw.ai/templates/xlk109vcdsb5): 13 pages, including an inbox and threads, active agent runs, a Slack-mirrored thread, projects, approvals, skills and automations, tools and memory, tasks, and docs.
- [Claude Projects clone](https://shaw.ai/templates/q7kaqvgx7v1d): 18 pages, including project threads, project context, scheduled tasks, coding sessions, environments, and usage.

Shaw presents these as HTML and CSS templates, so they are interface designs rather than a working agent platform. Jeremy adds that messaging and boards are another story, without explaining further.

He quotes [his earlier comparison](https://x.com/jjeremycai/status/2138383388239138847) of agent systems at different companies, based on public official sources. Its animated graphic divides 21 systems across 19 companies into bounded workflows, internal agent platforms, and self-driving swarms. His conclusions, with data in [State of the Swarm: Q4 2026](https://jeremycai.com/writing/swarms-december-26), are:

1. Swarms are fast, but not smarter than restarting an agent.
2. Plain code is better than AI at assigning work.
3. Pass answers between agents, not their history or context.
4. Approval is the bottleneck, not tokens.
5. Nobody publishes error rates, only agent counts and pull requests.

The linked write-up describes Pyramid as shared threads where teammates can see how an agent reached an earlier decision, backed by a Postgres event log. Nanocode is an open-source runtime that puts Codex, Claude, Antigravity and Pi behind one interface and keeps credentials off the machines where agents execute work.

**Why it matters:** It gives you a starting design if you want a shared interface for several coding agents without committing to one vendor's system. The count of agents or pull requests is a weak measure; what matters more is how often the work is wrong and how much human review it needs. Related notes: [[AI Agents & Dev Tools/2026-12-29 TinoWening Software factory on Pi-Roam that organizes agents like a company]], [[AI Agents & Dev Tools/2026-12-29 poteto Collaborative Grok Build Projects with independent reviewers and one merge queue]] and [[AI Agents & Dev Tools/2026-12-21 mitsuhiko Pi Roam walkthrough, Earendil's open-source multiplayer agent platform]].

**What to try:** Open both clones and pick the few screens you would actually use, such as threads, project context and approvals. Connect just those screens to one agent and run a small task through it before adding other harnesses.

[Open post](https://x.com/jjeremycai/status/2138394563555307947)
