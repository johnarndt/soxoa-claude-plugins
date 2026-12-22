---
name: team-decision-check
description: Use when the user wants teammates to answer the same decision cases as the owner, or wants to read the answers, for example "build a short leadership exercise to see where my team makes a different call than I do", "create a team check for change order approvals", "give me a link my managers can answer", "show the decision matrix for the check we created", or "which case did Ops answer differently from me". Creates one 30-day team check after the user agrees, keeps the invitation separate from the private report, and compares answers by role.
---

# Compare team answers with the owner's

This skill has two halves. Creating a check uses `create_team_drift_check`. Reading the answers uses `get_team_drift_matrix`. Neither needs an account.

Creating a check is not a read. It stores a session with Soxoa for 30 days and returns two links. So this skill always asks first.

## When not to use this skill

- The user only wants to test a rule themselves: use `decision-stress-test`.
- The user wants the rule kept in their workspace: use `save-company-rule`.
- The user asks you to email, message or invite the team. No Soxoa tool sends anything, and this plugin does not contact people. Give the user the invitation text to send themselves.
- The user asks for a report that is not theirs. Decline. A report can be read only with the private session ID from a check this user created.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tools this skill uses need no account. Without them, do not write out links or results.

## Inputs to gather

For creating a check:

| What the user gives | Tool argument | Rules |
| --- | --- | --- |
| The decision | `bottleneck` | Up to 120 characters. Use the exact title from the stress test or x-ray if there was one. |
| The owner's four picks, if they have made them | `answers` | The owner's real picks, in order, zero for the first choice, one for the second, two for the third. Leave out if the owner has not answered. |
| The four cases from an earlier stress test | `scenarios` | Pass them through unchanged, each with its question and its three choices. Leave out to let the tool write cases for the topic. |
| Redacted excerpts, if the stress test used them | `artifacts` | The same one or two excerpts. Send them without answers. The owner then chooses a baseline on the private report. |
| An earlier x-ray, if there was one | `xray_snapshot` | Its industry and its three items in the same order, each with only its ID, hours, people and hourly cost. |
| Similar cases per week, for the rework estimate | `escalations` | A whole number up to 500. Only if the user states it. |
| Extra minutes each disagreement costs | `minutes` | A whole number from 1 to 480. Only if the user states it. |
| Loaded hourly cost in USD | `rate` | From 10 to 500. Only if the user states it. |
| Public homepage, optional | `website_url` | The plain homepage address only. |

The tool also accepts `pain_point`, `staff` and `hours` with the same meaning as in the x-ray. Send them only when the user stated them.

For reading answers: the private session ID, sent as `sessionId`. It is the ID returned when the check was created. The participant link is never a session ID.

## Workflow: create a check

1. **Say what will be created and ask.** Before any call, tell the user: this creates one team check that Soxoa keeps for 30 days, holding the four cases, the owner's picks if supplied, and the workload assumptions. It returns a participant link, which anyone holding the full link can answer, and a private report link, which anyone holding the full link can read and manage. Nobody is invited by the tool. Ask: "Create this check now?"
2. **Wait for a clear yes.** One yes covers one check. A question back or "maybe" is not a yes.
3. **Create it.** Call `create_team_drift_check` with `bottleneck` and whichever of the other inputs the user supplied. Never put proposed routes in place of the owner's real picks. A check without owner picks is valid.
4. **Hand over two separate blocks.** First, an invitation the user can send themselves, containing the participant link and a one-line explanation, and nothing else. Second, a block marked private with the report link and the session ID. Never put the report link or the session ID in the invitation.
5. **Say what was not done.** No one was invited and nothing was sent.

If the call fails without returning links, tell the user and ask before trying again. A second call can create a second check.

## Workflow: read the answers

1. Call `get_team_drift_matrix` with `sessionId` set to the private session ID from this user's own check.
2. Show, case by case, where each role chose differently from the owner, which roles have not answered, and which cases have no owner pick yet.
3. Report the rework estimate together with the assumptions behind it.
4. List the rule edits the tool suggests, as suggestions for the owner to review.
5. Offer `save-company-rule` once the owner has settled the wording. Do not save anything here.

## Reading the result

- Answers are grouped by role. In a small team a role can point to one person, so treat the report as private.
- An answer submitted in a browser does not prove who submitted it.
- The rework figure is an estimate from the weekly cases, minutes and hourly cost supplied. It is not a measured cost.
- A missing answer is missing. Do not read agreement into it.

## Output template

After creating a check:

**Invitation you can send**

<two or three plain sentences asking teammates to answer four short cases about the decision, by role, with the participant link>

**Private, for you only**

Report link: <report link>
Session ID: <session ID>
Anyone with the report link can read the answers and manage the report. Keep it out of the invitation. The check stays available for 30 days.

After reading answers:

**Team answers: <decision>**

| Case | Owner | <role> | <role> | Same or different |
| --- | --- | --- | --- | --- |
| <case> | <pick> | <pick> | <pick> | <same, different, or not answered> |

Rework estimate: <figure as returned>, assuming <weekly cases>, <minutes each> and <hourly cost in USD>

Rule edits to review: <each suggested edit>

## Guardrails

- Never create a check without a yes to that check in this conversation.
- Never send, email or post the invitation, and never ask for teammates' names, emails or phone numbers.
- Never copy raw messages or excerpts into the invitation.
- Never guess the owner's picks.
- Never accept a participant link as a session ID, and never try IDs the user did not give you.
- Do not ask for an account. This skill needs none.

## Worked example

A contractor asks for a team check on change order approvals. He gives his four picks in order and says there are four similar cases a week, each disagreement costs about fifteen extra minutes, and the loaded cost is 100 USD an hour. Claude explains that this creates one 30-day check with a participant link and a private report link, and asks whether to create it. He says yes. Claude calls `create_team_drift_check` with the decision, his four picks, and those three numbers. It returns the invitation text with only the participant link, then a separate private block with the report link and session ID, and says nothing was sent. A week later he asks which case Ops answered differently. Claude calls `get_team_drift_matrix` with his session ID and shows that only the second case differs, with the rework estimate and the rule edit the tool suggests.
