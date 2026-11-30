---
source: x
author: @injaneity
date: 2026-11-29
url: https://x.com/injaneity/status/2126915383877865667
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Astra is a superhuman model in the hands of Neon

Zane Chee (@injaneity) argues that GPT 6.2 Astra is far better used with Gemini 4 Neon than as a standalone model, whenever outcomes are clearly measurable. His X article is "Astra is a superhuman model in the hands of Neon" (https://x.com/i/article/2126906481010421760). Astra was badly received on release but shines in niche, specialised work; its weakness is coherence and readability — it eventually "speaks a language I myself don't understand." The fix is not to talk to Astra at all.

He uses Neon, the model he finds most readable, as the orchestrator, and lets it steer Astra. In a 48-hour buildathon where he only had 7 hours, this setup got him to #20 of 500+ teams without ultrafast or fast mode. The prompt he threw into T3 Code:

"Let's hillclimb on this <url>. Spin up 6.2 Astra threads and act as their orchestrator, using an automated check-in through which you can communicate with me in intervals. Before you begin, ensure that the eval we are hillclimbing against is sound, and make sure to steer Astra when needed."

Neon defines objectives, metrics, and the eval; Astra's job is solely to "make big number go up." If things drift, he tells Neon, who conveys it to the Astra threads. He also found Astra is much better at out-of-the-box thinking if you explicitly ask for it, with one extra sentence: "Add a moonshot thread to be unreasonably ambitious and try more unorthodox hypotheses, and use its learnings to improve the main Astra thread."

**Why it matters:** A concrete way to get Astra's raw capability without drowning in unreadable traces — pair the model you enjoy talking to with the model that climbs the eval. Relevant if you already have (or are considering) both subscriptions and work against measurable goals.

**What to try:** In T3 Code or a similar harness, use Neon as the orchestrator over several 6.2 Astra threads on a clear eval, including a moonshot thread, and only steer through Neon.

[Open post](https://x.com/injaneity/status/2126915383877865667)
