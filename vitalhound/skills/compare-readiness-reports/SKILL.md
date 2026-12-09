---
name: compare-readiness-reports
description: Use when the user wants to know whether changes to their site improved its VitalHound result, for example "did my fixes work?", "compare this report with last month's", "re-audit my site and compare", or "what changed between these two reports?". Compares two VitalHound reports for the same site.
---

# Compare two readiness reports

## Flow

1. Identify the earlier report: an ID or link the user gives, or one already in the conversation.
2. Identify the later one: another report ID, or a new audit with `audit_domain` if the user wants the current state.
3. Fetch any report not already in the conversation with `get_report`.
4. Check both reports are for the same hostname. If not, say so and ask which to compare.
5. Report the score and grade change, then the checks that now pass, the checks that still fail and any new failures, each with the report dates or IDs.

## Rules

- A newly passing check means VitalHound could fetch and validate the file at that moment. It is not proof every agent now uses it.
- A recent audit of the same domain may be served from VitalHound's cache. If the later report has the same ID as the earlier one, say no new audit was made and suggest trying again later.
- Do not attribute a score change to a specific fix unless that fix's check is the one that changed.
