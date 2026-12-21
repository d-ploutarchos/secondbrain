---
source: x
author: @EMostaque
date: 2026-12-19
url: https://x.com/EMostaque/status/2134353525240991745
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Swarm prompt to audit your Claude logs for where the agent blocked or ignored you

Emad Mostaque (@EMostaque) shares a short prompt he gave his agent ("Neon"), answering someone who asked how he checked his logs:

> "/swarm and check my Claude logs
>
> Find out where it has been instructive, inefficient or blocked my AI building, ignored my instructions or done odd stuff
>
> Suggest how these can be fixed and 10x improved to help me"

He says it works for Codex too, but the Claude results were surprising.

**Why it matters:** It turns your own agent transcripts into a feedback loop: a swarm of subagents finds where the agent wasted time, ignored instructions or got stuck, and proposes fixes. It pairs with kunchenguid's weekly "choices into standing rules" prompt filed on Dec 17.

**What to try:** Point it at your Claude Code and Codex session logs on the Vultr box (with pstack's /swarm, or under firstmate), and turn the top findings into standing rules or skill edits.

[Open post](https://x.com/EMostaque/status/2134353525240991745)
