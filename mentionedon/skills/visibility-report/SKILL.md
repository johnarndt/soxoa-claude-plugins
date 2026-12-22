---
name: visibility-report
description: Use when the user asks what AI assistants actually said about their monitored business or who gets recommended instead, for example "how does my business show up in ChatGPT?", "what is my MentionedOn score?", "did my AI visibility change?", "who does AI recommend instead of us?" or "which sites does AI cite for my category?". Reads saved, dated checks and share of voice from the user's MentionedOn account without running a new scan.
---

# Saved visibility report and share of voice

This is the skill for real answers. `get_visibility_report` returns the latest saved check for a monitored business and up to 30 earlier ones. `get_share_of_voice` shows how often saved answers name the business versus every other business they name. Both read what MentionedOn already saved. Neither runs a new scan or costs anything per call. `list_monitored_businesses` finds the business first.

## When not to use this skill

- The user has no MentionedOn account. Give them something useful first with `ai-discovery-audit`, or `ai-answer-capture` and `ai-mention-report` for answers they record themselves.
- The user wants a page audited or compared: use `ai-discovery-audit` or `competitor-comparison`. Those describe pages, not answers.
- The user wants to know whether one published page worked: use `improvement-results`.
- The user asks for another account's report. Only the signed-in user's own businesses are available.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client and sign in when asked. Say why: saved checks belong to their account. Signing in starts no trial, plan or scan.

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Which business | `businessId` | From `list_monitored_businesses`. Ask only when there is more than one. |
| How far back | `limit` | Optional, 1 to 30 saved checks, newest first. Leave it out unless the user wants fewer. |

## Workflow

1. **Find the business.** Call `list_monitored_businesses`. Several businesses: ask which. None: give the link the tool returns for adding one, say that no saved checks exist yet, and offer the no-account skills.
2. **Read the report.** Call `get_visibility_report` with the `businessId`. Report the latest check's date first, then the score, mention and citation rates, answer excerpts per assistant, competitors named and sources cited.
3. **Name the gaps.** If an assistant failed or was not captured in a check, say so. A missing capture is unknown, not "not mentioned".
4. **Report change carefully.** Give a score change only when the tool marks the checks as comparable. Otherwise say they are not comparable and why. Do not treat the oldest returned check as the first one ever.
5. **For "who instead of us?"** call `get_share_of_voice` with the same `businessId`. Report the business's share and rank over saved checks, the kinds of sites cited (own site, directories, community, press, competitors), and the sources cited in answers that named a competitor but not this business.
6. **Offer one next step that fits the evidence:** `website-fixes` for wrong or missing business facts, `drafted-articles` for buyer questions with no good answer, `improvement-results` for a page already published.

## Reading the results

- Every figure belongs to a dated check. Always give the date.
- Results are saved, not live. Other people may see different answers today.
- A change between checks does not show that a website edit caused it.
- Share of voice is built from saved answers only.

Output template:

```
AI visibility for <business>, saved check of <date>

Score: <score> (<change, only if comparable, or "not comparable with the earlier check">)
Named in <mention rate> of answers, own site cited in <citation rate>
Not captured in this check: <assistants and reason>

What assistants said
- <assistant>: <short excerpt>

Named instead or alongside: <competitors>
Sources cited: <sources>

Share of voice: <share and rank>, <kinds of sites cited>

These are saved answers from that date, not a live result.
Next: <one suggested step>
```

## Guardrails

- Never imply a new scan ran or offer to run one. Checks happen on MentionedOn's own schedule.
- Never invent a change, a competitor or an excerpt.
- Do not promise rankings, mentions, citations, traffic or revenue.
- Do not push a plan. Mention the plan only when a tool refuses for lack of one, and then pass on what the tool says.

## Worked example

A dental practice owner asks how the practice shows up in AI answers and who is recommended instead. They sign in when asked. `list_monitored_businesses` returns one business. `get_visibility_report` returns a latest check from the first of the month in which three of four assistants were captured, the practice was named in two answers, and its own site was cited once. The earlier check used different questions, so the tool does not mark them comparable. Report the date, the figures, the one assistant that was not captured, and say plainly that no score change can be given. Then call `get_share_of_voice` and report that two other practices are named more often, and that the answers naming them cite a local directory the practice is not listed in. Suggest checking that listing as the next step.
