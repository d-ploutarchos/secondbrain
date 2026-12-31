---
source: x
author: @steveruizok
date: 2026-12-30
url: https://x.com/steveruizok/status/2138361153331871771
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# Get AI-generated code working, then modularize and rewrite behind tested interfaces

Steve Ruiz (@steveruizok) describes a three-step way to build software with AI agents. First, keep generating and iterating on rough code until it works, without worrying about its structure. Next, ask a separate agent to split the working code into modules and write tests at the interface, meaning tests of how the code is used from the outside. Finally, ask a third agent to rewrite everything behind that interface.

The post is a short suggestion with no example or results. In the replies, @pozojorge pointed out that the interface tests carry most of the weight, which leaves open the question of who decides where the module boundaries go and whether those tests are good enough.

**Why it matters:** It separates finding something that works from making it maintainable. If the interface tests capture the intended behavior, agents can replace the implementation freely, which is a small, practical version of [[AI Agents & Dev Tools/2026-12-27 gakonst Liquid software as the read for understanding Pi Roam or Rex Blocks]]. Tests copied from a buggy prototype would also preserve its bugs, so keep control of the interface and its tests outside the rewriting agent's hands. See also [[AI Agents & Dev Tools/2026-12-29 poteto Collaborative Grok Build Projects with independent reviewers and one merge queue]] and [[AI Agents & Dev Tools/2026-12-26 markomarinovic Six read-only prompts for finding hidden failure modes in a codebase]].

**What to try:** On a separate branch, take a small working prototype and have a fresh agent divide it into modules and add interface tests, including edge cases. Review those tests yourself, then ask another agent to rewrite the internals without changing the tests, and compare the result before merging.

[Open post](https://x.com/steveruizok/status/2138361153331871771)
