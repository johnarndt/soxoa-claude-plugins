---
name: export-reviewed-estimate
description: Use when the user wants the Excel file for a Portravo estimate, for example "get my estimate as Excel", "export the Oak Lane estimate to XLSX", "get me the spreadsheet for the priced bid", "send me the workbook", "can I get the marked-up plans", or "can I export this yet". Checks the project, returns a short-lived link to the XLSX workbook only for a reviewed, priced or final estimate, and otherwise explains what to finish first with the project link.
---

# Export a reviewed Portravo estimate to Excel

This skill gets a file link for a Portravo estimate workbook (XLSX) with `export_reviewed_estimate`. Portravo only exports estimates where every takeoff line has been reviewed and the estimate is priced or final. If that is not true yet, the job is to tell the user exactly what to finish and offer to help finish it.

The tool is read-only and uses no credits.

## When not to use this skill

- The user wants a summary in the chat, not a file: use the review-takeoff skill.
- The user wants a CSV for QuickBooks, JobTread or another system: use the accounting-export skill.
- The user wants a takeoff exported before review "just to see it". Portravo does not export unreviewed estimates. Offer a review-takeoff summary instead.
- The user wants Claude to build their own spreadsheet from the takeoff. That is a different task. Do not label it a Portravo estimate.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. The export needs the user's Portravo account, because the estimate is theirs.

They can also get the workbook from the project page in Portravo after signing in. Do not produce a link or file yourself.

## Inputs

| Need | Tool argument | Rules |
| --- | --- | --- |
| Which project | `project_id` for `export_reviewed_estimate` | Required. Use the id exactly as a tool returned it. |

If the user names the project, find its id with `list_projects` (page by page while `nextOffset` is not empty) and match on the project's name or address. Ask if more than one matches.

## Workflow

1. Resolve the project id.
2. Optional pre-check: if you do not already know the project's state, call `get_review_queue` with the project id. If lines still need a person, or its next step is not to export, skip the export call and go to "When review is incomplete".
3. Call `export_reviewed_estimate` with the project id.
4. On success, present the link with the template below.
5. If the tool says review is required, go to "When review is incomplete".
6. If the project is not found, say it is not in this account and offer `list_projects`. If the sign-in has expired, ask the user to reconnect.

Common export problems (expired links, priced but still refused, several projects with one name) are covered in `references/troubleshooting.md`.

## Reading the output

On success the tool returns:

- A short-lived link to the XLSX workbook, with the file's name and the time the link stops working. Portravo states five minutes. Disconnecting Portravo also ends the link.
- The Takeoff sheet in the workbook carries a line number, the sheet and area, and the region on the sheet for every line, or says no location was recorded.
- `markedPlans`: when the plan set can be marked up, a second short-lived link to a PDF of the user's plans with each located line drawn and numbered like the Takeoff sheet. When it cannot, this is empty and `markedPlansNote` says why.
- `reviewUrl`: the project page in Portravo.

The workbook contains the estimate and the reviewed takeoff as Portravo produced them. Do not describe numbers inside the file. You have not opened it.

## Output template

```
Your estimate workbook is ready: <workbook name>
Get the file: <workbook link from the tool>
Marked plans: <marked plans link, or the reason the tool gave for having none>
The links expire at <expiry as local time> (about 5 minutes). If they expire, ask me again for fresh ones.
Project in Portravo: <project page link>
```

Present the link right away. If the user comes back later, call `export_reviewed_estimate` again for a new link instead of reusing the old one.

## When review is incomplete

A refusal for review means at least one of these is still open: lines not reviewed, lines with no assembly or allowance, or the estimate not priced or final.

1. If you have not already, call `get_review_queue` to see what is open and why.
2. Reply:

```
<project name> can't be exported yet. Portravo exports only after every line is reviewed and the estimate is priced.
Still open:
- <number of lines> lines still need review
- <number of lines> lines with no assembly or allowance
- Estimate status: <status> (needs to be priced or final)
Finish these in Portravo: <project page link>
Or ask me to walk the review queue with you, then price it, and I'll get the file link.
```

Prefer the project's own page link over a general projects page.

## Guardrails

- Never work around the review requirement, for example by building a spreadsheet from takeoff lines and calling it the estimate.
- Never say the workbook is a final bid or guarantee its numbers. The estimator who reviewed and priced it owns them.
- Give the file links only to the user in your reply. Do not send or save them anywhere else.
- Do not confirm lines or price the estimate just to make the export pass. Each of those needs the user's own decision.
- Only the signed-in account's projects can be exported.

## Worked example

The user writes: "Get me the Excel estimate for Oak Lane duplex."

`list_projects` finds a project named Oak Lane duplex with the status `priced`. Call `export_reviewed_estimate` with its id. It returns a workbook link, the workbook's name, an expiry time five minutes away, a marked plans link and the project page. Reply with the template, showing both links and when they expire.

Second case: the user asks for "Riverside workshop", which is in `review`. `get_review_queue` shows 11 lines still to review. Skip the export call and use the "can't be exported yet" reply with the project link and the offer to walk the queue.
