---
name: accounting-export
description: Use when the user wants a priced Portravo estimate as a CSV for an accounting or project-management system, for example "export this estimate to QuickBooks", "give me a JobTread CSV for Oak Lane", "I need the line items as a CSV for my bookkeeper", or "export the priced items with cost and sell price". Returns a short-lived link to a QuickBooks-ready, JobTread-ready or generic CSV for a reviewed, priced estimate, and otherwise explains what to finish first.
---

# Export a priced estimate for accounting

This skill gets a CSV of a reviewed and priced estimate with `export_for_accounting`. The tool is read-only and uses no credits. It follows the same rule as the Excel export: every line reviewed and the estimate priced or final.

The file carries the contractor's own costs and margins. Say so before the user forwards it.

## When not to use this skill

- The user wants the Excel workbook or the marked plans: use the export-reviewed-estimate skill.
- The estimate is not priced yet: use the price-reviewed-estimate skill.
- The user wants Claude to post entries into their accounting system. This skill only gets the file. The user imports it themselves.
- The user wants an unreviewed takeoff exported. Portravo does not export those.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. The export needs the user's Portravo account, because the estimate is theirs.

Do not build a CSV yourself and call it a Portravo export.

## Inputs to gather

| Need | Tool argument | Rules |
| --- | --- | --- |
| Which project | `project_id` | Required. Resolve a project name with `list_projects`. |
| Which file | `format` | Required. One of the three values below. Ask if the user has not said which system it is for. |

| The user's system | Value for `format` | What the file holds |
| --- | --- | --- |
| QuickBooks Online | `quickbooks_csv` | A products and services import with one service item per kept line, its sell rate and its purchase cost. |
| JobTread | `jobtread_csv` | Cost items with name, item text, quantity, unit, unit cost, unit price, cost code and cost type. |
| Anything else | `generic_csv` | Every priced item with cost, sell price and price source. |

## Workflow

1. Resolve the project id and the format.
2. Call `export_for_accounting` with the project id and the `format`.
3. On success, give the user the file link right away with the template below.
4. If the tool says review is required, or refuses because a material has no known price, give the review link from the error, call `get_review_queue` to show what is open, and offer to walk it and then price.
5. If the user comes back later, call the tool again for a fresh link. Do not reuse an old one.

## Reading the results

- Success returns a short-lived link to the CSV. It expires after five minutes.
- You have not opened the file. Do not describe the numbers inside it.
- A refusal names what is still open. The estimate has to be reviewed and priced first.

## Output template

```
Your <system name> CSV for <project name> is ready: <file link from the tool>
The link expires in about five minutes. If it expires, ask me for a fresh one.
This file contains your own costs and margins. Check who you send it to.
```

When it cannot be exported:

```
<project name> can't be exported yet. Portravo exports only after every line is reviewed and the estimate is priced.
Still open: <what the tool or the review queue reported>
Finish these in Portravo: <review link>, or ask me to walk the review queue.
```

## Guardrails

- Never work around the review rule by building a file from takeoff lines.
- Give the link only to the user in your reply. Do not send it anywhere else.
- Do not import, post or send the file to any system or person.
- Do not give accounting or tax advice about how to book the items.

## Worked example

The user writes: "Export the Oak Lane duplex to QuickBooks."

Find the project with `list_projects`. It is priced. Call `export_for_accounting` with the project id and `quickbooks_csv` as the `format`. It returns a file link. Reply with the template: the link, the five-minute limit, and the note that the file holds the user's own costs and margins. If the tool had said review is required, show the open lines from `get_review_queue` and the review link, and offer to finish them together.
