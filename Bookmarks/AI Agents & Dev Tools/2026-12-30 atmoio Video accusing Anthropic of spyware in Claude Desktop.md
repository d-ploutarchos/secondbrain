---
source: x
author: @atmoio
date: 2026-12-30
url: https://x.com/atmoio/status/2138267028167467154
pile: day
topic: AI Agents & Dev Tools
tags: [bookmark, day]
---

# Video accusing Anthropic of spyware in Claude Desktop

Mo (@atmoio) posted an almost nine-minute video under the caption "Anthropic is f***ing done." The video alleges that a programmer in China, whose paid accounts had been banned, found a hidden component in Claude Desktop. According to Mo, this component collected device details, checked security software, counted keyboard and mouse activity, and sent encrypted reports to Anthropic. He calls it spyware and argues that it contradicts Anthropic's public stance on AI safety. He also speculates, without evidence, that Anthropic used an unrestricted internal model to build it, and lists what he describes as earlier incidents.

Anthropic's own [help page](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) says it removed a fraud-prevention test that ran in Claude Desktop from December 15 to 27, 2026, on fewer than 10% of Free, Pro, Max and Ultra accounts. It says the test collected device, system, network and region details, and did not read chats, documents or anything typed. Anthropic acknowledges that the code was broader than the test required, says it is deleting the collected data, and says Team and Enterprise accounts, the API, and Claude Code in the terminal were not included.

In replies, Mo praises Gemini Neon and says he can switch to it within the same conversation using a product he calls "enjoy". The video summary above is based on an automatic transcript; a few passages were missing or garbled, and the video's other allegations were not independently checked.

**Why it matters:** This is a timely controversy about what desktop AI apps collect from a user's computer. The underlying test was real, but calling it spyware and declaring Anthropic finished is Mo's opinion. Related note on handing work between providers: [[AI Agents & Dev Tools/2026-09-07 Herdr hands off between Claude and Codex]].

**What to try:** If you use Claude Desktop, check that it is updated to at least version 20.3155.2 on the stable channel, which Anthropic says removes the inactive code. Linux users who installed it with apt need to update manually.

[Open post](https://x.com/atmoio/status/2138267028167467154)
