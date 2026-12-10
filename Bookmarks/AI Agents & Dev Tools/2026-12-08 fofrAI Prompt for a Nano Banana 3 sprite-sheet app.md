---
source: x
author: @fofrAI
date: 2026-12-08
url: https://x.com/fofrAI/status/2130387363301879969
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# Prompt for a Nano Banana 3 sprite-sheet app (Neon plus Nano Banana 3)

fofr (@fofrAI) says you can use Neon plus Nano Banana 3 to make sprites for games from a reference image, and shares a prompt for building an app that does it:

> Build a fast, simple, finessed web app showcasing Nano Banana 3 (gemini-nano-banana-3) native 4-channel RGBA transparency (response_format.background: 'transparent', mime_type: 'image/png') and multi-frame character consistency. Let people upload any photo as the basis of the sprite. Tuck a few fresh, non-cliche examples behind an Examples drawer, not the main nav. Allow users to pick a view (platformer, isometric, top-down) and an action ("jump"), generate a crisp transparent multi-frame sprite sheet in parallel, test it on a clean interactive canvas (no game graphics or scenery), and export the transparent PNG sheet plus JSON atlas.

The attached video shows the resulting app.

**Why it matters:** A concrete, detailed build prompt that pairs a database/backend (Neon) with an image model that can output native transparent PNGs and keep a character consistent across frames. It's a good example of how to specify a small generative-image app precisely: input, options, parallel generation, an interactive test canvas, and export formats.

**What to try:** If you want to experiment with image-generation apps, hand this prompt to a coding agent and see what it builds. The same pattern (reference upload, view/action choices, transparent multi-frame output, PNG plus JSON atlas export) could be adapted to other asset generators.

[Open post](https://x.com/fofrAI/status/2130387363301879969)
