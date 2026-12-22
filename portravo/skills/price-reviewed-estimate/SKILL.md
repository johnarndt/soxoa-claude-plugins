---
name: price-reviewed-estimate
description: Use when the user wants a reviewed Portravo estimate priced or re-priced, for example "price the Riverside workshop estimate", "what is the bid total now", "re-price it after my changes", "why won't this estimate price", or "what is blocking pricing". Prices the estimate once every line is reviewed and every kept line has an assembly or an allowance, returns materials, labor, direct cost and the bid total, or lists exactly what still blocks pricing.
---

# Price a reviewed Portravo estimate

This skill prices one estimate with `price_project`, the same step as the Price button on the project page. It works only when every line is reviewed and every kept line has a fitting assembly or an allowance. It uses no credits. It does not finalize the bid and sends nothing to anyone.

## When not to use this skill

- Lines still need review: use the fix-takeoff-lines skill first.
- The user wants to price a single line from a supplier quote: that is an allowance, in the fix-takeoff-lines skill.
- The user wants the workbook or a CSV: use the export-reviewed-estimate or accounting-export skill after pricing.
- The user asks what a takeoff costs in credits: use the check-trades-and-credits skill.
- The bid is finalized or the estimate version is frozen. The tool refuses. Give the user the project page.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. Pricing needs the user's Portravo account, because it changes their own estimate.

Without the tools, do not state totals. The user can price on the project page.

## Inputs to gather

| Need | Tool argument | Rules |
| --- | --- | --- |
| Which project | `project_id` | Required. Resolve a project name with `list_projects`. |
| A key for this attempt | `idempotency_key` | Required. You make it. 8 to 128 characters, only letters, digits, underscores, periods, colons and hyphens. |

## Workflow

1. Resolve the project id.
2. Call `get_review_queue`. If lines still need a person, list the count and the reasons, and offer to walk them. Do not call `price_project` yet.
3. Ask for the user's yes: "Price <project name> now? This replaces any earlier pricing with current prices. It does not finalize or send the bid." A direct request such as "price the Riverside workshop" is that yes for a first pricing. For a re-price, say that earlier totals will be replaced and wait for a yes.
4. Call `price_project` with the project id and a new key.
5. If it priced, report the totals as returned.
6. If it did not price, nothing changed. Report each blocker in plain words with the review link, and offer the fix-takeoff-lines skill. After the blockers are resolved, call `price_project` again with a new key.
7. Offer the next step: the Excel workbook or an accounting CSV.

## Reading the results

- Priced: materials, labor, direct cost, and the bid total with the account's own overhead and margin. These are the estimator's numbers from the account's rates and the reviewed lines.
- Not priced: the result says so and lists blockers. Typical blockers are lines still to review, lines with no assembly or allowance, an assembly in a different unit from its line, and materials with no known price. It also carries the review link.
- Repeating the call with the same key returns the original result. A new attempt after fixes needs a new key.

## Output template

```
Priced: <project name>
- Materials: <materials total>
- Labor: <labor total>
- Direct cost: <direct cost>
- Bid total: <bid total> (includes your account's overhead and margin)
This is a priced estimate for your review. The bid is not finalized and nothing was sent.
Next: I can get the Excel workbook or a CSV for your accounting system.
```

When pricing is blocked:

```
<project name> was not priced. Nothing changed.
Still blocking:
- <blocker in plain words>
Fix these in Portravo: <review link>, or ask me to walk the review queue.
```

## Guardrails

- Show only totals the tool returned. Do not compute, adjust or round them, and do not add tax, contingency or markup of your own.
- Do not call the result a final bid, and do not say the numbers are guaranteed. The estimator owns them.
- Do not change a line to clear a blocker without the user's yes to that exact change.
- Do not offer pricing advice such as what margin to use.
- Pricing covers only the lines in the estimate. It does not establish that the whole plan set was taken off.

## Worked example

The user writes: "Price the Riverside workshop."

Find the project, then call `get_review_queue`. It is empty and its next step is to price. Call `price_project` with the project id and a new key. Suppose it reports that pricing is blocked by one line whose assembly is in square feet while the line is in linear feet. Reply that nothing changed, name that line and the unit mismatch, give the review link, and offer to find an assembly in the line's unit. After the user picks one and approves the change, save it, then call `price_project` again with a new key and report materials, labor, direct cost and the bid total as returned.
