---
name: export-consent-report
description: Use when the user wants a written record of a RegSentry runtime consent check, for example "export that consent check", "give me a dated report of the tracking evidence", "save the consent results as a text file", or "write up the runtime results with their limitations". Formats one runtime result as a private plain-text report with its date, method, phase results and limitations.
---

# Export a technical consent report

This skill turns one runtime result into a dated plain-text report with `export_consent_report`. The tool formats what it is given. It visits no site, publishes nothing and saves nothing.

RegSentry gives technical evidence only. The report is a technical record, never a compliance certificate or a legal opinion.

## When not to use this skill

- There is no runtime result yet: use `runtime-consent-check` first, with the user's authorization.
- The user wants reproduction steps and a fix for a developer: use `consent-fix-ticket`. The report records evidence; the ticket says what to do.
- The user wants a comparison of two results: use `compare-consent-runs`.
- The user wants a statement that the site is compliant. No RegSentry tool produces one.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools, do not write a report and present it as RegSentry's.

## Inputs to gather

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| The runtime result to export | `snapshot` | One runtime result exactly as it was returned, with all three phases. If several are in the conversation, ask which one. |

Never rebuild a result from a summary or from notes. If it is not in this conversation, ask the user to paste it or run a new check.

## Workflow

1. Identify the runtime result. If none exists, offer `runtime-consent-check` and stop here until there is one.
2. Call `export_consent_report` with `snapshot` set to that result, unchanged.
3. Show the report text as returned.
4. If the user wants it as a file, ask where to save it and save it only there, under the name the tool suggests if it gives one. Saving is the user's choice each time.
5. Offer `consent-fix-ticket` if the report shows something a developer should act on.

## Reading the results

- The report carries the date of the observation, the method, each phase result and the limitations.
- A phase marked `control_not_found` or `incomplete` appears as such. It was not tested and the report does not show it as clean.
- The report records where the result came from: a result supplied to the tool, not a stored scan.
- It is private. Nothing is published or shared by exporting. The user decides who receives it.

Output template:

```
Report for <site domain>, observed <date of the check>

<report text as returned>

Phases not tested: <list, or "none">
This is a technical record of request attempts. It is not a compliance certificate or a legal opinion.
```

## Guardrails

- Never remove the limitations, change a phase result or add conclusions to the report.
- Never present a phase that did not complete as clean.
- Never save a file without the user's agreement to that location.
- Never send the report to anyone. If the user plans to show it to a regulator, a lawyer or a customer, remind them that it is a technical record only.
- Never edit the runtime result before exporting it.

## Worked example

After a runtime check of the Harbor Bikes shop site earlier in the conversation, the user writes: "Export that as a report for my developer." Claude calls `export_consent_report` with that result as `snapshot` and shows the text. The Reject All phase was `control_not_found`, so Claude points out that the report lists it as not tested. The user asks for a file, Claude asks where to save it, and saves it there. Claude adds that the report is a technical record and offers a developer ticket with reproduction steps.
