---
source: x
author: @szw666888
date: 2026-12-29
url: https://x.com/szw666888/status/2137842085164363829
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Seven steps to an overnight software factory based on Lauren Tan's setup

szw666888 (@szw666888) describes, in Chinese, a seven-step way to set up an overnight AI software factory based on Lauren Tan's (@poteto) approach. The post closely follows [a Dec 28 post by @0xCodez](https://x.com/0xCodez/status/2137619388945604997), whose 28-second demo video it reuses, and overlaps heavily with the earlier saved note [[AI Agents & Dev Tools/2026-12-26 0xCodez Lauren Tan's 5-layer software factory setup and 10 GitHub repos]].

1. **Identify the bottleneck:** repeated explanations, review queues, unverified "done" claims, and work stopping when the laptop closes.
2. **Map the roles:** ask an agent to restate the goal and propose one manager bot that writes no code, plus specialist bots for user feedback, development, verification, and cleanup. Define what each can do alone and what needs approval, and create nothing before the map is approved. Lauren's manager bot is Matcha; [noodle](https://github.com/poteto/noodle) is the terminal alternative.
3. **Install the workflow:** the [pstack](https://github.com/cursor/plugins/tree/main/pstack) skills, starting with /setup-pstack, /poteto-mode, and /make-bot-ui, plus [how](https://github.com/poteto/how) for understanding old code.
4. **Require proof before merging:** work moves through planning, building, proving, human decision, and merging. List user actions with the [verification skill example](https://github.com/poteto/verification-skill-example), record one agent using [Playwright](https://github.com/microsoft/playwright), and have another try to break the app with [Bombadil](https://github.com/antithesishq/bombadil).
5. **Prevent repeated mistakes:** fix the bug, delete old examples of it, and add a lint rule. Store lessons that can't be enforced statically in [brainmaxxing](https://github.com/poteto/brainmaxxing).
6. **Start overnight work only after steps 4 and 5:** require human approval for login and payment changes, use one PR per bug, and don't merge without a video.
7. **Review the reported results:** from June to October, the Grok Bot team's monthly merged PRs rose from 809 to 10,926.

The post suggests delaying overnight merges until verification and rules are in place. Its figures are secondhand: the earlier saved 0xCodez slides give 804 rather than 809 merged PRs for June. In a [reply](https://x.com/szw666888/status/2137842981214519372), the author adds a Chinese diagram summarizing the same workflow. The attached demo video shows a Grok Bot board with agents moving tasks through verification.

**Why it matters:** A practical starting prompt and a set of guardrails for unattended agent work. Most of the substance is already captured in the earlier 0xCodez note; the new parts are the planning prompt and the explicit limits for overnight merges. Compare with [[AI Agents & Dev Tools/2026-12-29 poteto Collaborative Grok Build Projects with independent reviewers and one merge queue]], Lauren's own newer setup.

**What to try:** Ask your agent to propose a role and approval map for one repo, without creating anything. If you later run agents overnight, keep login, payment, and other sensitive changes behind your approval.

[Open post](https://x.com/szw666888/status/2137842085164363829)
