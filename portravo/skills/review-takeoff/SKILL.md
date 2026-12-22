---
name: review-takeoff
description: Use when the user wants to see or understand an existing Portravo takeoff, for example "summarize my takeoff for the Riverside workshop", "what quantities did Portravo pull by trade", "which lines are low confidence", "what still needs review before I price this", "show the electrical counts", "how many sheets did it read", or "is this project ready to price". Reads the project's takeoff lines, confidence, review status, assembly mapping and plan files, then summarizes what an estimator should check first and links to the project in Portravo.
---

# Review and summarize a Portravo takeoff

This skill reads one project's takeoff with `get_takeoff` and turns it into a short, accurate summary: quantities grouped by trade, the lines an estimator should look at first, and what is still pending before pricing. It is read-only and uses no credits.

Quantities from Portravo are extracted from plans and need estimator review. Present them as "extracted" or "for review", never as final or bid-ready.

## When not to use this skill

- No project exists yet: use the start-plan-takeoff skill.
- The user wants to change a quantity, map an assembly, add a missed line, or confirm or reject a line: use the fix-takeoff-lines skill. Those changes are possible through the connection, one line at a time, with the user's yes each time.
- The user wants the estimate priced: use the price-reviewed-estimate skill.
- The user wants the Excel workbook: use the export-reviewed-estimate skill.
- The user wants an overview of all projects: use the project-status skill.
- The user wants to see a takeoff but has no project: use the sample-takeoff-and-guides skill.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. Reading a takeoff needs the user's Portravo account, because the lines belong to their project.

If the user pastes takeoff lines or an exported sheet, you can summarize that text using the same rules below, and say the summary is based on what they pasted, not on a live read.

## Inputs to gather

| Need | Tool argument | Rules |
| --- | --- | --- |
| Which project | `project_id` for `get_takeoff` | Required. Use the id exactly as a tool returned it. |

If the user names a project instead of giving an id, call `list_projects` (the first page, then each next page while `nextOffset` is not empty) and match on the project's name or address. If more than one matches, list them with status and last update and ask. If none match, say so. Do not guess.

Optional focus the user may give: a trade ("just electrical"), a confidence cutoff ("anything under 70 percent"), or a sheet or page. Apply it to the summary. It is not a tool argument.

## Workflow

1. Resolve the project id (above).
2. Call `get_takeoff` with the project id.
3. Check the project status first:
   - `draft`: no takeoff yet. If the project shows no plan file, no plan is attached. Offer the start-plan-takeoff skill.
   - `extracting`: the takeoff is running. Call `get_takeoff_status` for its progress, report what it shows, and offer to check again later. Do not summarize lines until it is done.
   - `failed`: the last run failed and its credit reservation was refunded. Point to `reviewUrl`. A new run needs a fresh `preflight_takeoff` quote and the user's fresh yes.
   - `review`, `priced`, `final`: summarize the lines.
4. Group the lines by trade, then summarize using `references/reading-takeoff-lines.md` for what each part of a line means and the order to check lines in.
5. If the user asks what still needs a person, also call `get_review_queue` with the project id. It lists those lines in Takeoff-sheet order with the reason for each and a link to each line.
6. Present with the template below and end with `reviewUrl`. Offer to walk the review queue with them next.

## Reading the output

`get_takeoff` returns four things and two markers:

- The project: its name, address, status, pricing market code, when a credit was used (empty if none), and when it last changed.
- The lines: one entry per takeoff line, with its id, page, trade, category, item text, quantity and unit, confidence, review status, mapped assembly (`assemblyId`) and the extractor's notes.
- The plan files: one entry per file, with its id, name, size, type and page count.
- The pricing market, when one is chosen: its name and state, its cost index and whether it has direct prices.
- `reviewRequired`: true when at least one line is still `pending`. False only means no line is pending. It does not prove assemblies are mapped or prices are in place.
- `reviewUrl`: the project page in Portravo.

A line's review status is one of four words: `pending` (not yet reviewed), `confirmed`, `edited` (a person changed it) or `rejected` (excluded by the estimator). Confidence comes back as a fraction of one. Show it as a percent.

## Output template

```
<project name> (<status>, <market name, or no market chosen>)
Plan: <plan name> (<number of pages> pages)   Lines: <total> (<pending> pending, <confirmed or edited> reviewed, <rejected> rejected)

By trade
- <trade>: <number of lines> lines. Biggest items: <item>, <quantity with its unit> (<confidence as a percent>), and so on

Check first
1. <item>: <quantity with its unit>, <confidence as a percent> confidence, page <page>. Why: <low confidence, a note that says assumed, or no assembly mapped>.

Before pricing
- <pending count> lines still pending review
- <count> lines with no assembly mapped
Open in Portravo: <project page link>
These are extracted quantities for estimator review, not a bid.
```

Keep it short. For a large takeoff, show at most 5 items per trade and at most 10 "Check first" items, and say how many more there are.

## Guardrails

- Report numbers exactly as returned. Do not round a quantity differently, convert units, or total across different units.
- Do not add scope the takeoff does not contain. If something looks missing, say "not in the takeoff" and suggest checking the plans or the scope-gap-checklist skill.
- A takeoff reflects the sheets that were read. A finished run does not establish that the whole plan set was covered.
- Never say a project is ready to bid or export just because `reviewRequired` is false. Export readiness is decided by `export_reviewed_estimate`.
- Do not show costs or prices from this tool. `get_takeoff` returns none. Totals come from `price_project` once review is finished.
- This skill changes nothing. Do not edit or confirm a line from a summary request.
- Only the connected account's projects are readable. If a project is not found, there is no such project in this account.

## Worked example

User: "What still needs review on the Riverside workshop takeoff?"

1. `list_projects` with no arguments returns a project named Riverside workshop, with the id prj_7k2m9q and the status `review`.
2. `get_takeoff` with that project id returns 18 lines; 11 `pending`, 6 `confirmed`, 1 `edited`; `reviewRequired` is true. Among the pending lines:
   - `drywall` "Drywall sheets, interior walls" 2032 sq ft, confidence 40 percent, notes "254 linear feet of wall, 8 feet high, ceiling height assumed", no assembly mapped
   - `roofing` "Asphalt shingles" 1450 sq ft, confidence 65 percent, notes "plan area, pitch and overhang not applied"
   - `electrical` "Duplex receptacle, 15A" 24 each, confidence 92 percent
3. Reply:

```
Riverside workshop (review, Sacramento, CA)
Plan: workshop plans (4 pages)   Lines: 18 (11 pending, 7 reviewed, 0 rejected)

Check first
1. Drywall sheets, interior walls: 2032 sq ft, 40 percent confidence. The note says the ceiling height was assumed (254 linear feet of wall, 8 feet high), and no assembly is mapped.
2. Asphalt shingles: 1450 sq ft, 65 percent. Plan area only; pitch and overhang were not applied.
3. Duplex receptacle, 15A: 24 each, 92 percent. Likely from the schedule; a quick count check is enough.

Before pricing
- 11 lines still pending review
- 1 line with no assembly mapped
Open in Portravo: <project page link>
These are extracted quantities for estimator review, not a bid.
```

Then offer: "Want to go through these one at a time? I can save each fix after you confirm it."
