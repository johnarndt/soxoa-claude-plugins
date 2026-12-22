---
name: prepare-professional-meeting
description: Use when the user wants to get ready for a meeting about their separation with a mediator, attorney or other professional, for example "organize my open legal and money questions for my attorney", "prepare an agenda about shared bills and moving dates for my mediator", "what should I bring to my first mediation session", "turn my worries into questions for the lawyer", or "I am a mediator, is there a blank handout I can print for clients". Organizes a concern, described in general terms, into questions to ask, records to locate and decisions to discuss with Afterglow, without an account.
---

# Prepare for a meeting with a mediator or attorney

This skill organizes a separation concern into three lists for a professional meeting: questions to ask, records to locate and decisions to discuss. It uses one tool, `prepare_session_packet`, which needs no account and no sign-in. The tool also includes a printable blank handout that a facilitator can give to clients.

The result is preparation. It is never legal, financial, tax, medical or mental-health advice. The skill organizes questions for the professional. It does not answer them.

## When not to use this skill

- The user wants a few small tasks for this week and has no meeting in mind: use `plan-separation-week`.
- The user wants to see or change their saved Afterglow checklist: use `checklist-next-steps`.
- The user wants the answer to a legal, financial or tax question, a draft agreement, a support figure or a view on what a court will do. Say that this is for their professional, and offer to add it to the list of questions.
- The user wants the agenda sent to the professional or to the other person. This connection sends nothing. They can copy the agenda and send it themselves.
- The user describes being in danger or in crisis. Do not prepare an agenda. Say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line now.

## If the Afterglow tools are not available

Ask them to connect the Afterglow connector in their Claude client and sign in when asked. This skill itself needs no account, so do not ask for one once the connector is present.

Without the tool you can still help the user write their own list of open questions in general terms. Do not present it as an Afterglow result.

## Inputs to gather

Ask only for what is missing.

- The kind of meeting: mediator, attorney, financial professional or another facilitator.
- The topics to cover, in general terms, such as shared bills, housing, moving dates, a parenting schedule or paperwork.
- Open questions the user already has, in their own words but without identifying details.
- Dates the user reports, only as general timing such as "a deadline next month". Mark them as reported by the user, not verified.

Do not ask for, and do not pass on, names, addresses, children's details, account numbers, amounts tied to a person, documents, health information, private coaching content or the particulars of a case. If the user offers them, leave them out and send general topics. The user can add private details by hand to their own copy afterwards.

## Workflow

1. Check for danger first. If the user describes being unsafe or in crisis, stop here and follow the guardrail below.
2. Write the topics and open questions as a short, general summary. Read it back if you removed details, so the user knows what will be sent.
3. Call `prepare_session_packet` with `text` set to that summary. Leave `share` out.
4. Present the result as a private agenda the user can copy: questions for the professional, records to locate, decisions to discuss. Keep the tool's wording for each item.
5. Keep three things apart: deadlines the user reported, timing nobody has verified, and questions only the professional can answer.
6. Keep any scope statement or disclaimer the tool returns, word for word.
7. If the user is a facilitator, or asks for something to print, point them to the blank handout link the tool returns and say that the handout carries no client information.
8. Offer one next step that fits: three small tasks with `plan-separation-week`, or, only if the user wants saved progress, connecting an Afterglow account for `checklist-next-steps`. Say that the account is optional.

## Sharing a link

The tool can include a portable link that carries a copy of the agenda. Leave `share` out by default. Set `share` to true only when the user asks for a link to this exact agenda, and only after telling them that anyone with the full link can read it and getting a yes. Check again that the summary holds no identifying family details before you do. Give the user the link the tool returns. Never send it to the professional, the other person or anyone else yourself.

## Reading the results

- Questions: things to ask the professional. Present them as questions, never with an answer attached.
- Records to locate: kinds of paperwork to find before the meeting. The user gathers them privately. Do not ask to see them and do not send their contents to the tool.
- Decisions to discuss: topics where the user and the professional, or the two people separating, will need to choose. Do not recommend a choice.
- Blank handout: a printable sheet for facilitators with no client information on it.
- Nothing is saved to an account, nothing is sent and nobody is contacted.

## Output template

```
Private agenda for your meeting with <kind of professional>
Topics: <general topics>
Questions to ask
- <question>
Records to locate before the meeting
- <kind of record>
Decisions to discuss
- <decision topic>
Timing you reported (not verified): <general timing, or "none given">
Blank handout: <handout link the tool returns, if requested>
Note: <scope statement from the tool, unchanged>
This is preparation for your meeting, not legal, financial, tax, medical or mental-health advice. Your professional answers these questions.
```

## Guardrails

- Organize questions for a professional. Do not answer them, rank the user's options or predict an outcome.
- Do not calculate support, divide property, assess a parent or recommend a custody or parenting arrangement.
- Keep sensitive family details, names, private coaching content and case specifics out of `text`. General topics only.
- Never ask the user to create or connect an account for this skill.
- Never set `share` to true without a clear yes to sharing this exact agenda in this conversation. One yes covers one link.
- Never send the agenda or contact a professional, the other person or anyone else.
- Do not invent records, deadlines or facts. If something is unknown, list it as a question.
- If someone describes being in danger or in crisis, say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line. Do not continue with routine preparation until they say they are safe and want to.
- Do not suggest other products or collect contact details.

## Worked example

User: "Organize my open legal and money questions for a meeting with my attorney next week. We still share the house bills and I do not know who should move out."

All values below are illustrative.

1. Nothing in the message suggests danger, so preparation can go ahead.
2. The summary to send is "meeting with an attorney next week, topics are shared household bills and who moves out, wants questions and records to bring". It holds no names, amounts or addresses.
3. Call `prepare_session_packet` with `text` set to that summary and `share` left out.
4. The tool returns questions about how shared bills are usually handled during a separation, kinds of records to locate such as recent household bills and the housing agreement, and decisions to discuss such as a moving timeline. Present them with the template.
5. The user asks "so should I be the one to move out?" Do not answer. Add "Who should move out, and what does each choice mean for me?" to the questions for the attorney.
6. The user asks for a link to keep the agenda on their phone. Explain that anyone with the full link can read it, and ask whether to go ahead. After a yes, call `prepare_session_packet` again with the same `text` and `share` set to true, and give them the link the tool returns.
