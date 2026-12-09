---
name: read-readiness-report
description: Use when the user has a VitalHound report ID or link and wants it read or summarized, for example "get VitalHound report 8rikbpnxk", "open vitalhound.com/report/abc123", "what did the buyer agent manage to do on that report?", or "summarize the checks on my saved report". Fetches a saved report with get_report.
---

# Read a saved VitalHound report

## Flow

1. Take the report ID from the user. From a link such as `https://vitalhound.com/report/8rikbpnxk`, the ID is the last path segment (`8rikbpnxk`).
2. Call `get_report` with `id`.
3. If it returns "Report not found", say the ID was not found and ask for the correct ID or link. Do not guess IDs.
4. Summarize: hostname, score and grade, the failing checks with their fixes, and the report link.
5. If the report includes live agent results, list each buyer task with its outcome and the agent's answer. Say these came from VitalHound's buyer agent, a Claude model run by Anthropic, at the time the report was made.

## Rules

- A saved report is a snapshot from when it was made. If the user wants the current state, offer a new audit with `audit-ai-readiness`.
- Do not change, re-score or add to the report's findings.
- Saved reports are public by link. Do not suggest that a report is private.
