---
name: visibility-action-plan
description: Use when the user already has findings about their site and wants an ordered, phased list of fixes, for example "what should I fix first for AI search?", "turn this audit into a to-do list", "prioritize these gaps", "make me a plan, I only have two hours a week" or "what is the order of work?". Orders supplied findings with MentionedOn without an account and turns each into concrete tasks the user can review.
---

# AI visibility action plan

`build_visibility_action_plan` takes findings the user already has, one goal and an effort budget, and returns a short ordered list of fixes with the reason and a check for each. It needs no account. It does not edit a website, contact anyone, keep data or promise rankings or mentions.

Findings can come from `ai-discovery-audit` in this conversation, from the user's own review or from someone else's report.

## When not to use this skill

- There are no findings yet: run `ai-discovery-audit` first.
- The user wants the copy itself: use `schema-faq-pack` for schema and FAQs from confirmed facts.
- The user wants to know what assistants say today: use `visibility-report` for a monitored business, or `ai-answer-capture`.
- The user wants the changes made on the live site. This skill plans. Publishing is theirs.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client. This tool needs no sign-in. Without it you can still organize the findings with `references/action-playbook.md`, but say the order is your own suggestion and show no rank or phase as if a tool produced it.

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Business name | `businessName` | Required. 2 to 120 characters. A label only. |
| What matters most | `goal` | Required. One of `improve_discovery_clarity`, `strengthen_citation_evidence` or `prepare_for_monitoring`. |
| How much time or help they have | `effortBudget` | Required. Lean, balanced or comprehensive, in lower case. |
| The findings | `findings` | Required. 1 to 10 entries, each with a `signal`, a `status` and, unless the status is unknown, a short `evidence` note of 3 to 500 characters. Each signal at most once. |

The ten signal values are the same as in the audit: business identity, service and location, page description, contact details, structured data, corroborating profiles, crawlability, buyer FAQ, first-party evidence and machine summary. Use the exact values the tool lists.

Choosing the goal:

- `improve_discovery_clarity`: the default. The user wants assistants to understand who they are, what they do and where.
- `strengthen_citation_evidence`: the business is understood but wants more checkable proof an answer could cite.
- `prepare_for_monitoring`: the user plans to track AI answers over time and wants the basics stable first.

Choosing the budget: lean for one person with little time, balanced for steady work over a few weeks, comprehensive for the full list.

## Workflow

1. **Get the findings.** Reuse an audit's results from this conversation with the same statuses and notes. Otherwise ask, and map each finding to a signal. A finding that fits none of the ten (for example "our reviews are bad") stays as a separate note. Do not force it into a signal.
2. **Ask for goal and budget** if unclear. If the user says "you pick", use the default goal and the balanced budget, and say so.
3. **Show the findings and confirm** before calling, especially any note you summarized.
4. **Call the tool once.** On an input error, fix the entry it names and call again. Never add evidence you do not have to get past an error. Change that status to unknown and tell the user.
5. **Present the plan** with the template below, then add two to four concrete tasks under each action from `references/action-playbook.md`.
6. **Offer help with one item:** a schema and FAQ pack from confirmed facts, or a recheck after changes ship. For background reading, call `find_mentionedon_guides` with the matching `topic` and read the guide before quoting it.

## Reading the results

- Each action has a rank, a phase (now, next or later), the signal, an effort level, the action text and a check.
- Findings marked present are acknowledged and create no action. Mention them as strengths.
- Actions for unknown findings are checks to do first, not changes to make.
- If the tool says some findings did not fit the budget, say how many and offer a larger budget.
- The order is the tool's fixed rubric. It is not a measured impact.
- Pass on every limitation the tool returns.

Output template:

```
AI visibility plan for <business>
Goal: <goal in plain words>. Budget: <budget>. Ordered by MentionedOn from the findings you supplied. It does not predict what any assistant will do.

Now
1. <action title> (effort <effort>): <action>
   Why: <your evidence, or "not yet checked">
   Done when: <check>
   Tasks: <two to four concrete steps>

Next
<same shape>

Later
<same shape>

Already in place: <present signals>
Left out at this budget: <number> more
Limits: <limitations from the tool>
```

## Guardrails

- Never promise that finishing the plan will bring mentions, citations, rankings, traffic or revenue.
- Use only facts the user confirms in any draft copy.
- Do not recommend fake reviews, doorway pages, keyword stuffing, hidden text or markup that does not match the visible page.
- Do not contact third parties, submit listings or change any site.
- Do not ask the user to sign in for this skill.

## Worked example

After an audit, the owner of a plumbing company says: "What do I do first? It is just me, maybe two hours a week." The audit found the business name consistent, the service area only in the footer, no structured data, no FAQ section, the phone number only inside an image, and profiles not yet checked. Confirm those six findings, then call `build_visibility_action_plan` with the default goal, the lean budget, and the six findings with their notes (the profiles one as unknown with no note). Suppose it returns structured data first in the now phase, service and location next, then the FAQ and contact details later, and says more items would appear at a larger budget. Present them in that order with tasks from the playbook, note that the name is already consistent, and offer to draft the schema and FAQ pack from facts the owner confirms.
