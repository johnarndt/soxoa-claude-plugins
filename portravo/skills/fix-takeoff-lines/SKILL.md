---
name: fix-takeoff-lines
description: Use when the user wants to work through the lines of a Portravo takeoff that still need a person, or change a line, for example "walk me through the review queue for Riverside", "change the receptacle count to 26", "map the drywall line to an assembly", "find an assembly for a 2x4 stud wall", "add the panel the takeoff missed", "use my supplier quote as an allowance for the fixtures", "confirm that line, I checked it on sheet E2", or "reject the duplicate line". Reads the review queue and, with the user's yes to each exact change, edits a line, adds a missed line, prices a line with an allowance, or marks one line confirmed, rejected or pending.
---

# Walk the review queue and fix takeoff lines

This skill goes through the lines that still need a person and saves the fixes the user decides on. `get_review_queue` and `search_assemblies` only read. `update_takeoff_line`, `add_takeoff_line`, `set_line_allowance` and `set_line_status` change the user's estimate, one line per call. None of them uses credits.

The estimator decides. You show the line, the reason it is in the queue and the link to it, read back the exact change, and save it only after a yes. One yes covers one change to one line.

## When not to use this skill

- The user only wants a summary of the takeoff: use the review-takeoff skill.
- The user wants questions for the architect or GC: use the scope-gap-checklist skill.
- Every line is reviewed and the user wants totals: use the price-reviewed-estimate skill.
- The user wants to replace the plan or re-run the takeoff. That happens in Portravo, on the project page.
- The bid is finalized or the estimate version is frozen. The tools refuse changes there. Give the user the project page.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. These tools need the user's Portravo account, because they read and change the user's own estimate.

Without the tools, do not say a line was changed. The user can make the same changes on the project page.

## Inputs to gather

Every call needs the project id as `project_id`. Every change also needs a new `idempotency_key` that you make yourself: 8 to 128 characters, only letters, digits, underscores, periods, colons and hyphens. Reuse the same key only when retrying the same change.

| The user wants to | Tool | What to send |
| --- | --- | --- |
| See what needs a person | `get_review_queue` | The project id. |
| Find a catalog assembly | `search_assemblies` | The words to look for as `query`. Narrow with `trade` and with `unit`, the line's own unit. |
| Change a line | `update_takeoff_line` | The line as `line_id`, then only what changes: the `quantity`, the `unit`, the item text (the tool calls it `description`), the assembly as `assembly_id`, or a reviewer `note`. |
| Add a missed line | `add_takeoff_line` | The `trade`, the item text, the `quantity` and the `unit`. Optionally the plan page as `sheet` and an `assembly_id` in the same unit. |
| Price a line by allowance | `set_line_allowance` | The line as `line_id`, the material cost per unit in US dollars as `amount_usd`, and a `note` saying where the number came from. Optionally `labor_hours_per_unit` with a `labor_role` from the rate card. |
| Confirm, reject or reopen a line | `set_line_status` | The line as `line_id` and the new `status`: confirmed, rejected or pending. |

Line ids come from `get_review_queue` or `get_takeoff`. Assembly ids come from `search_assemblies`. Quantities, units, costs and notes come from the user. Never invent any of them.

## Workflow

1. Resolve the project. If the user gave a project name, find the id with `list_projects`.
2. Call `get_review_queue`. Read its next step first:
   - A takeoff still has to run or is running: there is nothing to fix yet. Say so.
   - Lines to review: continue below.
   - Ready to price or export: say the queue is empty and offer the price-reviewed-estimate skill.
3. Tell the user how many lines are in the queue and take them in the order returned. For each line show the item, the quantity with its unit, the plan page and sheet, the reasons it is in the queue, and the link to that line in Portravo's review screen.
4. Ask what the user wants to do with that line: keep it as it is and confirm it, change it, give it an assembly, price it with an allowance, reject it, or leave it for later.
5. For an assembly, call `search_assemblies` with words from the item, the trade and the line's unit. Show the matches by name and unit. Offer only assemblies that are priceable and in the line's own unit. Let the user choose. Do not choose for them.
6. Read back the exact change, for example "Change Duplex receptacle, 15A from 24 each to 26 each. Save it?" Wait for a clear yes.
7. Save it with the matching tool and a new key. Then say what the tool returned: the line's new status, or the refusal and its reason.
8. After each saved change, call `get_review_queue` again and go to the next line. Stop when the user stops or the queue is empty.
9. When the queue is empty, say so and offer to price the estimate.

## Confirming a line against the drawing

`human_confirmed_source` records on the line that the user personally checked it against its plan sheet.

- Send it as true only when the user has said, in this conversation, that they checked that specific line on the drawing. "I checked the receptacles on sheet E2, 26 is right" counts for that line.
- Never send it from confidence, from the takeoff's evidence, from a marked sheet you looked at, or on your own judgment. "Looks fine", "confirm them all" and "you check it" do not count.
- A line flagged for a recount, a conflict between sources or a missing measurement can be confirmed only this way. If the user has not checked it, give them the link to that line and leave it pending.
- `source_reviewed` counts only together with `human_confirmed_source` set to true. Do not send it on its own.
- A line whose sources disagree on a specification is resolved in Portravo. Give the user the link to that line.
- There is no bulk confirmation. Each line is its own call and its own yes. If the user names several lines in one message and says they checked each, read back each one and save only those they named.

## How each change behaves

- `update_takeoff_line`: a clear line becomes `edited`, which counts as reviewed. A flagged line stays `pending` after the change unless the user's own check is recorded. Sending an empty assembly removes the mapping. Sending an empty note clears it.
- `add_takeoff_line`: the new line counts as reviewed, like a line added on the project page. Add a line only on the user's own figure. A gap in a checklist is not a quantity.
- `set_line_allowance`: removes the line's assembly and does not confirm the line. A cost of zero means labor only.
- `set_line_status`: rejecting a line takes it out of the estimate. Marking it pending again reopens it.
- Any change to a priced estimate returns it to review. It needs `price_project` again. Tell the user this before saving a change on a priced estimate.
- A refusal carries the reason and the link to the line. Report both. Do not retry with other values to get past it.
- Repeating a call with the same key returns the original result and changes nothing twice.

## Output template

For each line:

```
Line <position in the queue> of <number of lines in the queue>: <item>
<quantity with its unit>, page <page>, sheet <sheet>
In the queue because: <reasons in plain words>
See it in Portravo: <link to the line>
What would you like to do: confirm, change, map an assembly, use an allowance, reject, or skip?
```

After a change:

```
Saved: <item> is now <what changed>. Status: <new status>.
<number of lines left> lines left in the queue.
```

## Guardrails

- Never change, add, price, confirm or reject a line without the user's yes to that exact change in this conversation.
- Never record the user's check of a drawing unless they said they checked that line.
- Never invent a quantity, a unit cost, labor hours or an assembly. Never pick an assembly because it is the closest match.
- Do not describe a confirmed or edited line as verified or bid-ready. It is reviewed.
- Fixing lines in the queue does not establish that the whole plan set was covered. The queue holds only lines the takeoff produced.
- Do not start or re-run a takeoff from this skill.

## Worked example

The user writes: "Walk me through what still needs review on the Riverside workshop."

Find the project with `list_projects`, then call `get_review_queue`. It returns three lines and says lines need review. Show the first: "Duplex receptacle, 15A", 24 each, page 2, in the queue because it is pending review, with its link. The user says "I counted 26 on sheet E2, change it." Read back "Change it from 24 each to 26 each and record that you checked it on the drawing. Save it?" After the yes, call `update_takeoff_line` with the line id, `quantity` set to 26, `human_confirmed_source` set to true and a new key. Report the new status.

The second line, "Drywall sheets, interior walls", has no assembly. Call `search_assemblies` with the words drywall sheets, the trade drywall and the line's unit. Show the priceable matches. The user picks one. Read it back, get a yes, and call `update_takeoff_line` with that assembly id.

The third line is flagged for a recount and the user has not looked at it. Give them its link and leave it pending. Say two lines are saved and one is waiting for their check.
