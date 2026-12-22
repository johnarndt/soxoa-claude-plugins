---
name: pilot-scoping-checklist
description: Use when the user is about to hand a decision to their team and wants to check they are ready first, for example "what do we need in place before we try this rule", "checklist before I stop approving every change order", "how do we test this without breaking things", "what should we measure", "are we ready to hand this off", or "how do we go back if it goes wrong". Produces a readiness checklist covering baseline, scope, human checkpoints, success measures and fallback, using the limits from the Soxoa x-ray.
---

# Check readiness before a pilot

This skill produces a checklist, not a plan. It answers "are we ready to try this, and what is missing". Claude writes the checklist from the user's facts and from the human review limits that `xray_company_bottlenecks` returns. That tool needs no account.

## When not to use this skill

- The user wants the trial plan itself, step by step: use `draft-workflow-pilot`.
- The user has not chosen what to fix: use `process-discovery-interview` or `workflow-backlog-triage`.
- The user wants the rule tested against hard cases: use `decision-stress-test`.
- The user wants a memo for a manager: use `automation-business-case`.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tool this skill uses needs no account. The checklist can still be filled from the user's own facts. Say that no Soxoa analysis is behind it.

## Inputs to gather

- The decision or task being handed off.
- An x-ray result for it. If none is in this conversation, ask for the one sentence about what stalls, or the public homepage, and run the x-ray.
- Who does the work today, and who would decide in the owner's place.
- What the user already measures, if anything.

Ask one question per turn. Unknown answers become open items. They are not guessed.

## Workflow

1. **Reuse or run the x-ray.** If there is no result in the conversation, call `xray_company_bottlenecks` with `pain_point` or `website_url`, plus `staff`, `hours` and `rate` only if the user stated them.
2. **Read off the limits.** Take the human review limits for the chosen bottleneck from the result. These decide which checkpoints are required.
3. **Go through** `references/checklist.md` section by section. Mark each item ready, not ready, or unknown, using only what the user told you.
4. **Name an owner for each open item** if the user gives one. Otherwise leave the owner blank.
5. **Give a plain verdict:** ready to try, ready with conditions, or not yet, with the two or three items that drive it.
6. **Offer the next step.** If ready, offer `draft-workflow-pilot`. If the rule itself is unclear, offer `decision-stress-test`.

## Reading the result

- A limit from the x-ray is a floor. The user can add checkpoints, and should not remove one without owning that choice.
- The capacity estimate is not a success target. Targets come from the user.
- "Unknown" is a valid answer and often the most useful line on the page.

## Output template

**Readiness check: <decision>**

Verdict: <ready to try, ready with conditions, or not yet>

| Area | Item | Status | Owner |
| --- | --- | --- | --- |
| Baseline | <item> | <ready, not ready, or unknown> | <owner or blank> |
| Scope | <item> | <status> | <owner or blank> |
| Human checkpoints | <item> | <status> | <owner or blank> |
| Success measures | <item> | <status> | <owner or blank> |
| Fallback | <item> | <status> | <owner or blank> |

Must stay with a person: <limits from the x-ray>

Before starting: <the open items that block a start>

## Guardrails

- Never mark an item ready on your own assumption.
- Never invent a baseline figure, a target or a duration.
- Never drop a human checkpoint that the x-ray limit calls for.
- Do not name vendors or recommend products.
- This skill needs no account and saves nothing.

## Worked example

A practice administrator wants to stop approving every schedule change herself. An x-ray earlier in the conversation ranked scheduling first and said that changes affecting clinical cover should stay with a person. Claude calls no tool. It walks the checklist with her, one question at a time. She knows who would decide in her place and how to go back to the old way, but has no count of how many changes come in each week. Claude marks the baseline unknown, keeps the clinical cover checkpoint, gives a verdict of ready with conditions, and names the two weeks of counting as the item to finish before starting.
