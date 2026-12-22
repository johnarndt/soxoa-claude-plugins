---
name: plan-separation-week
description: Use when the user is going through a separation or divorce and wants a small, practical plan for the coming days, for example "I just separated and I am overwhelmed, where do I start", "pick three manageable steps for this week", "help me organize the move after my separation", "what should I deal with first, the bills or the housing", or "I cannot face the whole list, give me the smallest next step". Turns one practical worry, described in general terms, into three small tasks for this week with Afterglow, without an account.
---

# Plan this week after a separation

This skill turns one practical worry about separation, money, housing or shared parenting into three small tasks for this week. It uses one tool, `triage_separation_week`, which needs no account and no sign-in.

The result is practical organizing. It is never legal, financial, tax, medical or mental-health advice. Where a question needs a professional, write it down as a question for that professional. Do not answer it.

## When not to use this skill

- The user wants an agenda or a list of questions for a mediator, attorney or other professional: use `prepare-professional-meeting`.
- The user wants to see or change their saved Afterglow checklist: use `checklist-next-steps`.
- The user asks what they should decide, what they are entitled to, what an agreement should say, or how a rule applies to them. That is professional advice. Offer to organize it as questions for a meeting instead.
- The user describes being in danger or in crisis. Do not plan tasks. Say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line now.

## If the Afterglow tools are not available

Ask them to connect the Afterglow connector in their Claude client and sign in when asked. This skill itself needs no account, so do not ask for one once the connector is present.

Without the tool you can still listen, restate the worry in general terms and suggest they write down what feels most urgent. Do not present your own list as an Afterglow result.

## Inputs to gather

Ask only for what is missing. One sentence is enough to start, and "I am overwhelmed" is a valid answer.

- The topic, in general terms: the move, shared bills, paperwork, a parenting schedule, telling people, or simply where to begin.
- Any limit the user mentions on their own, such as how much time or energy they have this week.

Do not ask for, and do not pass on, names, addresses, children's details, account numbers, documents, health information, private coaching content, the other person's behaviour or the particulars of a case. If the user offers such details, thank them, leave the details out, and send a general summary such as "organizing a move after separation with limited time this week".

## Workflow

1. Check for danger first. If the user describes being unsafe or in crisis, stop here and follow the guardrail below.
2. Write a short, general summary of the worry. Read it back if you removed details, so the user knows what will be sent.
3. Call `triage_separation_week` with `text` set to that summary. Leave `share` out.
4. Present the three tasks the tool returns, in the tool's own order, each with a first action small enough to start today. Say which other things can wait if the tool says so.
5. Keep any scope statement or disclaimer the tool returns, word for word.
6. Offer one next step that fits: organizing questions for a professional with `prepare-professional-meeting`, or, only if the user wants saved progress, connecting an Afterglow account for `checklist-next-steps`. Say that the account is optional and that it is only needed to read and save checklist progress.

## Sharing a link

The tool can include a portable link that carries a copy of the plan. Leave `share` out by default. Set `share` to true only when the user asks for a link to this exact plan, and only after telling them that anyone with the full link can read it and getting a yes. Check again that the summary holds no private details before you do. Give the user the link the tool returns. Never send it to anyone yourself.

## Reading the results

- The tool returns three small actions for the week, drawn from the summary you sent. They are suggestions for organizing, not findings about the user's situation.
- If the result is thin or generic, the summary was probably too short. Ask one clarifying question about the topic, still in general terms, and call the tool once more.
- Effort, order and timing you add yourself are your suggestions. Label them as such and do not present them as stored Afterglow facts.
- Nothing is saved to an account, no reminder is created and nobody is contacted.

## Output template

```
Three manageable steps for this week
1. <first task> - first action: <smallest way to start>
2. <second task> - first action: <smallest way to start>
3. <third task> - first action: <smallest way to start>
Can wait for now: <items the tool says can wait, or "nothing listed">
Questions for a professional: <questions that came up, unanswered>
Note: <scope statement from the tool, unchanged>
This is practical organizing, not legal, financial, tax, medical or mental-health advice.
```

## Guardrails

- Never give legal, financial, tax, medical or mental-health advice. Do not calculate support, judge a parent, recommend a custody arrangement or say what a court or agency will do. Turn those into questions for a professional.
- Keep sensitive family details, names, private coaching content and case specifics out of `text`. General topics only.
- Never ask the user to create or connect an account for this skill.
- Never set `share` to true without a clear yes to sharing this exact plan in this conversation. One yes covers one link.
- Do not invent tasks, deadlines or facts. If something is unknown, say it is unknown.
- If someone describes being in danger or in crisis, say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line. Do not continue with routine planning until they say they are safe and want to.
- Do not suggest other products, collect contact details or contact anyone on the user's behalf.

## Worked example

User: "I just separated and I am overwhelmed about organizing the move. Pick three practical steps."

All values below are illustrative.

1. Nothing in the message suggests danger, so planning can go ahead.
2. The summary to send is "newly separated, overwhelmed by organizing a move, wants three practical steps for this week". It holds no names, addresses or case details.
3. Call `triage_separation_week` with `text` set to that summary and `share` left out.
4. The tool returns three small actions, for example listing what must move first, choosing a moving date range to discuss, and gathering the household paperwork in one place. Present them with the template, each with a first action for today.
5. The user asks whether they are allowed to take the shared furniture. Do not answer. Add it under questions for a professional and offer `prepare-professional-meeting` to organize the full list.
