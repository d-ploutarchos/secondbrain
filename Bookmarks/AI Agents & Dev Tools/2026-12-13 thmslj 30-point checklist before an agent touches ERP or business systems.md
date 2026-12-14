---
source: x
author: @thmslj
date: 2026-12-13
url: https://x.com/thmslj/status/2131907047390409112
pile: reread
topic: AI Agents & Dev Tools
tags: [bookmark, reread]
---

# 30-point checklist before an agent touches ERP or business systems

Thomas LJ (@thmslj) lists 30 things his team checks before letting an agent act in ERP, ticketing, or contract systems. He separates agents that only read and summarize from agents that change systems, and says the checklist stays the same as models improve. The points, condensed:

1. Give the agent its own user account in the ERP and in Entra/Okta.
2. List the specific write tools it may use; no generic access.
3. When a specific person must approve, that person makes the change in the system themselves, because SOX accountability can't be met by an agent noting that it got approval.
4. Do calculations (currency, dates, three-way match tolerances) in unit-testable code, not in the LLM.
5. Schema-check every write (Pydantic or JSON Schema); failures go to an exception queue, not an automatic retry.
6. Use an idempotency key so a write can't happen twice.
7. Support a dry-run mode, which is how you build shadow mode.
8. Run it in shadow mode on live volume and compare it with what the humans did.
9. Build a "golden" test set from your own real records, labeled by the people who do the job.
10. Include weighted edge cases in that set, such as a start date that differs between the ATS and Workday or a vendor with two remit-to addresses.
11. Make sure the grading tests contain cases that can fail.
12. If an LLM grades, use a different model and prompt from the agent, or grade deterministically.
13. Make eval thresholds configurable per action type: coding a $400 invoice can pass at a lower bar than a $4 million payment.
14. Enforce daily limits on dollar amount and number of writes in code, not in the prompt.
15. Make every write reversible down to the specific object.
16. Respect the target system's rate and concurrency limits (NetSuite, Salesforce) so the agent doesn't lock out humans.
17. Read first to check whether a period is closed or a change freeze is on before writing.
18. When acting for a user, show only the data that user would see (row-level security).
19. Keep credentials in a vault (Azure Key Vault, AWS Secrets Manager), accessed only by the tool layer, never passed in the prompt or logged.
20. Mask sensitive data in the agent's logs.
21. Keep traces as long as the data type requires; contracts and financial data may need longer than system defaults.
22. Let an auditor replay a trace: inputs, retrieved data, tool calls, model version, and the write (OpenTelemetry, Langfuse).
23. Pin the model and prompt version for writes, and re-test against the golden set and in shadow mode when upgrading.
24. Make the exception queue one your team already uses, with one person responsible for it.
25. Put the reason, the source documents, and the proposed change in each exception.
26. When a human overrides the agent, log it and add the before and after to the eval set.
27. Keep business rules in a versioned table in Git that the process owner can edit, not in a prompt.
28. Measure outcomes (share handled without exceptions, human disagreement rate, cost) and alert when they change.
29. Have a kill switch that puts the agent into read-only mode.
30. Keep a runbook and an engineer on call.

He ends by asking what score your agent got.

**Why it matters:** A practical production-readiness list for agents that write to real systems: identity, least privilege, human accountability, deterministic checks, idempotency, shadow mode, evals, limits, rollback, audit trails, and a kill switch. Useful as a review checklist for any agent that acts on your behalf.

**What to try:** Score one of your agents against the 30 points and note the gaps, starting with idempotency, write limits enforced in code, rollback, and a read-only kill switch.

[Open post](https://x.com/thmslj/status/2131907047390409112)
