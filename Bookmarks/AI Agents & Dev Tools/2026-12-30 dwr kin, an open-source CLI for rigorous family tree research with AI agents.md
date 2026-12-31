---
source: x
author: @dwr
date: 2026-12-30
url: https://x.com/dwr/status/2138070505785864366
pile: tool
topic: AI Agents & Dev Tools
tags: [bookmark, tool]
---

# kin, an open-source CLI for rigorous family tree research with AI agents

Dan Romero (@dwr) had been using AI to fill out his family tree but wanted more rigorous research and repeatable outputs, so he had Claude build a command-line tool called [kin](https://github.com/danromero/kin). It is open source under the MIT license and includes a fictional family for trying it out. This thread has five parts, ending with [the repository announcement](https://x.com/dwr/status/2138073301612376122).

- **One case file:** All agents, including Claude and Codex, work from the same case file. It records documents, citations, claims, open questions and searches, including searches that found nothing. Each agent works on one question in a draft, and all of its work is saved or none of it.
- **Evidence rules:** You provide scans and family stories, keeping the two separate. Fixed rules limit how certain each claim can be. A parent link stays unproven until an agent from another company independently reads the source without seeing the first answer. Unresolved details block saving until they are answered or explicitly waived.
- **Repeatable outputs:** Code generates the same pages from the same research: a family tree colored by country with no names, a detailed tree showing confidence for each link, and a timeline for each branch with open questions. It also produces stories and exports a database and GEDCOM file for other genealogy programs.

The [README](https://github.com/danromero/kin#readme) reports tests on an invented family with 30 typed documents. In three runs, Opus 5.5 got all 99 ancestors and dates right; the smaller Haiku 5.5 got 92 right, missed 6 and got 1 wrong. The authors say old handwriting hasn't been tested and they haven't tested an agent without kin for comparison.

kin stores the family data locally and has no server or account, but an agent may send what it reads to its provider. Pages with names can still name living people, though they omit their dates and places. Exports stop if they name a recent relative. The user has to back up the family folder, including scans, which aren't kept in its Git history.

**Why it matters:** A concrete pattern for research agents beyond genealogy: keep one persistent record of evidence, cap confidence by the available sources, use an independent second reader, and generate reports from structured data. Related notes: [[AI Agents & Dev Tools/2026-12-07 Vtrivedy10 research-depth skill to pursue one idea in depth]], [[AI Agents & Dev Tools/2026-12-29 poteto Collaborative Grok Build Projects with independent reviewers and one merge queue]] and [[Other/2026-12-23 dwr 2027 viral demo will be physical items made with prosumer maker hardware]].

**What to try:** Clone the repository (Python 3.9+ and Git), set `KIN_HOME=~/kin-sample`, run `./kin init --sample`, and generate the sample pages with `./kin page`. Look at an unproven link in the tree and the branch report, then decide whether to start a separate private folder for your own family.

[Open post](https://x.com/dwr/status/2138070505785864366)
