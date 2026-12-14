---
source: x
author: @mattshumer_
date: 2026-12-13
url: https://x.com/mattshumer_/status/2132208873868292126
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Prompt to orchestrate Codex agents that 1000x a game with a blind-judge gauntlet loop

Matt Shumer (@mattshumer_) shares a prompt he says will "1000x your game". The prompt tells the model to orchestrate Codex (GPT-6.3 Astra) agents and sets that as the bar, not hyperbole. It asks the orchestrator to launch those agents as Codex sessions (6.3 in persistent mode) and give them a visual understanding tool so they can play the game and compare it with real, relevant footage pulled from the web. One agent improves the game, another blind-judges the two versions, and the loop repeats until the new version is better. If there are enough tokens, the same process fans out to each subcomponent of the game; he calls this a gauntlet loop and tells the model to look it up and learn from the original "Claude of Duty" prompt. It should ship fast and often, even small changes, so progress is visible live. He says Neon/Opus are great fits to run it, and Astra works too.

**Why it matters:** A concrete pattern for quality loops: an orchestrator, a builder agent, and a separate blind judge, with real reference footage as the standard and the loop split per subcomponent. The blind judge and the outside reference keep the builder from grading its own work.

**What to try:** Adapt the pattern to a visual or product task: one agent improves, a separate agent blind-compares against real reference material, repeat, and ship small changes often.

[Open post](https://x.com/mattshumer_/status/2132208873868292126)
