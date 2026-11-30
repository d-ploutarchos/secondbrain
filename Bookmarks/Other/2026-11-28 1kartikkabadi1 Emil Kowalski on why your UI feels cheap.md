---
source: x
author: @1kartikkabadi1
date: 2026-11-28
url: https://x.com/1kartikkabadi1/status/2126699052217843994
pile: reread
topic: Other
tags: [bookmark, reread]
---

# Emil Kowalski on why your UI feels cheap

Kartik (@1kartikkabadi1) shared a two-page "Icons on Craft" note of Emil Kowalski (previously at Linear) on why interfaces feel cheap: the timing, easing, and polish rules that make web UIs feel native.

The rules, in short: stop animating what repeats (never animate keyboard shortcuts or actions users trigger 100+ times a day; every animation needs a job). Fix easing — never ease-in for UI (it feels laggy); use ease-out for enter/exit; swap weak CSS defaults for a strong curve like cubic-bezier(0.23, 1, 0.32, 1). Keep standard UI under 300ms and match speed to size (buttons 100-160ms, tooltips 125-200ms, dropdowns 150-250ms). Respect real-world physics: don't spawn from scale(0), start around scale(0.95); add a slight scale(0.97) on :active; scale popovers from their trigger. Make gestures interruptible with CSS transitions or springs, not keyframes. Animate only transform and opacity, and run CSS animations off the main thread so you never drop frames. Handle edge cases invisibly (wrap hover in @media (hover: hover) and (pointer: fine); honor prefers-reduced-motion). Ship great defaults first, because most developers never tweak config. And train taste like a muscle: when working software is abundant, taste is the sharpest product moat; unseen details compound, and users feel a cheap 160ms curve even if they cannot name it.

**Why it matters:** A compact, rereadable checklist of motion and polish rules from a Linear-era craftsperson, plus the reminder that taste is a moat once the software itself is easy to produce.

**What to try:** Keep the note handy when shipping UI. Audit animations against these rules — especially no ease-in, sub-300ms, no scale(0), interruptible gestures, and GPU-only properties — and review motion at 2-5x in DevTools, then again the next day.

[Open post](https://x.com/1kartikkabadi1/status/2126699052217843994)
