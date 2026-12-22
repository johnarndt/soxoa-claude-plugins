---
name: automation-roi-estimate
description: Use when the user asks what a bottleneck costs in hours or capacity and can give numbers, for example "three coordinators each spend 8 hours a week on scheduling at 38 USD an hour, what is that worth", "how many hours a year go into change order approvals", "put numbers on this bottleneck", "what if it is 5 people instead of 3", or "what is the payback on a 12,000 USD fix". Returns an illustrative capacity estimate from the user's own people, hours and hourly cost, and reruns it when an assumption changes.
---

# Put the user's numbers on a bottleneck

This skill produces an illustrative capacity estimate for work that stalls. It uses `xray_company_bottlenecks`, which needs no account and accepts the user's own people, weekly hours and hourly cost. Every figure it returns is an estimate built on those assumptions, never a measured loss and never a promised saving.

## When not to use this skill

- The user has no numbers and wants to find what stalls: use `process-discovery-interview`.
- The user wants to model rework from team disagreement, with weekly cases and minutes per case: that belongs to `team-decision-check`.
- The user wants a memo for a manager: use `automation-business-case`.
- The user asks for a quote, a price for a project, or financial advice. Soxoa's tools give none of these. Say so.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tool this skill uses needs no account. Without it, do not produce a figure and call it Soxoa's. You may show plain arithmetic on the user's numbers if they ask, labelled as your own.

## Inputs to gather

Ask only for what is missing, one question per turn.

| What the user gives | Tool argument | Rules |
| --- | --- | --- |
| What stalls, in one sentence | `pain_point` | Up to 480 characters, no names or private details. |
| Public homepage, optional | `website_url` | The plain homepage address only. |
| People doing the work | `staff` | A whole number from 1 to 150. |
| Hours each person spends on it per week | `hours` | From half an hour to 60. |
| Loaded hourly labor cost in USD | `rate` | From 10 to 500. |

If the user does not know one of the three numbers, leave it out and tell them the tool will use its own starting assumption for that one. Never suggest a number.

## Workflow

1. **Confirm the three numbers** back to the user in one line, exactly as they gave them.
2. **Run the x-ray.** Call `xray_company_bottlenecks` with `pain_point`, plus `staff`, `hours` and `rate` as stated, and `website_url` if given.
3. **Report the capacity estimate** for the bottleneck the user asked about, exactly as the tool returns it, with the assumptions beside it.
4. **Rerun on request.** When the user changes a number, call the tool again with the new value and show the old and new results side by side.
5. **Payback, only if asked and only with the user's cost.** The tool does not calculate payback. If the user gives a project cost in USD, you may divide that cost by the annual capacity estimate and express it in months. Show the arithmetic in words, label it as your own calculation, and say that capacity freed is not cash returned.

## Reading the result

- The annual capacity estimate moves with the assumptions. Show which values came from the user and which were the tool's starting values.
- The tool returns three ranked bottlenecks. Their estimates can overlap, so never add them together.
- A value outside the allowed range is refused. Ask the user for a corrected value. Do not round it into range yourself.

## Output template

**Illustrative capacity estimate for <bottleneck>**

| Assumption | Value | Source |
| --- | --- | --- |
| People | <number> | <you, or the tool's starting value> |
| Hours per person per week | <number> | <you, or the tool's starting value> |
| Loaded hourly cost | <number> USD | <you, or the tool's starting value> |

Result from Soxoa: <capacity estimate as returned>

My own arithmetic, if you asked for payback: <cost> USD divided by <annual estimate> USD a year is about <number> months. This assumes all of the freed capacity is put to use, which is rarely true.

What this is not: a saving, a forecast, a quote or advice.

## Guardrails

- Use the user's numbers exactly. No rounding, no defaults of your own.
- Never use the words guaranteed, will save or return on investment as a claim. Say capacity estimate.
- Never total the three bottlenecks.
- Do not run best and worst cases unless the user supplies the alternate values.
- This skill needs no account. Do not ask for one.

## Worked example

A practice manager says three coordinators each spend 8 hours a week on scheduling exceptions that wait for her, at a loaded cost of 38 USD an hour. Claude repeats the three numbers, then calls `xray_company_bottlenecks` with her sentence, `staff` set to three, `hours` set to eight and `rate` set to thirty-eight. It reports the annual capacity estimate the tool returns for scheduling, with all three assumptions marked as hers. She asks what happens with five people. Claude calls the tool again with the new number and shows both results side by side, noting that neither is a saving.
