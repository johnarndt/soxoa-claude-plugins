---
name: improvement-results
description: Use when the user asks whether a change to their monitored business's site made a difference or whether AI assistants send them visitors, for example "did my new page work?", "did publishing that FAQ change what ChatGPT says?", "are we in Google AI Overviews now?", "are people arriving from ChatGPT?" or "how much traffic do we get from AI assistants?". Reads saved before and after evidence and AI-referred visits from the user's MentionedOn account.
---

# Did it work, and are assistants sending visitors?

`get_improvement_results` returns the question being improved, the page published for it, and before and after evidence: saved assistant answers in equal windows either side of publication, any Google AI Overview follow-up, and AI-referred visits to that page. `get_ai_referrals` returns the last 30 days of website visits that came from AI assistants, by assistant and landing page. Both are read-only, need the user to sign in, and run no scan. `list_monitored_businesses` finds the business first.

## When not to use this skill

- The user wants to know whether copy they added is visible on the page: use `schema-faq-pack` for a no-account recheck, or `website-fixes` for a saved check.
- The user wants the overall picture of AI answers: use `visibility-report`.
- The user has no MentionedOn account. Offer `ai-answer-capture` and `ai-mention-report` to compare answers they record themselves before and after a change.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client and sign in when asked. Say why: results and visit counts are saved in their account.

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Which business | `businessId` | From `list_monitored_businesses`. Ask only when there is more than one. |
| Which question they mean | not sent | "Did the page work?" or "are visitors arriving?". Ask only if unclear. |

## Workflow

1. **Find the business.** Call `list_monitored_businesses`. Several: ask which. None: give the link the tool returns for adding one and stop.
2. **For "did my page work?"** call `get_improvement_results` with the `businessId`. Report the question, the page and its publication date, then the before window and the after window side by side.
3. **For "are people arriving from AI?"** call `get_ai_referrals` with the `businessId`. Report the visits by assistant and by landing page for the last 30 days.
4. **If visit tracking is not in place,** say so. If the tool returns a tracking snippet that MentionedOn issued for the site, show it and explain that the user adds it to their own site. Do not write one yourself.
5. **State the limits every time** (see below), then offer one next step.

## Reading the results

- The before and after windows are equal in length and are compared only where the capture conditions were the same. Do not compare anything the tool did not pair.
- A change after publication does not show the page caused it. Assistants change answers on their own.
- Visit counts are a floor. Some assistants pass no referrer, so real visits can be higher.
- No evidence yet is a valid result. Say when the after window is still short.

Output template:

```
Improvement check for <business>

Question: <question being improved>
Page: <page>, published <date>

Before (<window>): <what saved answers showed>
After (<window>): <what saved answers showed>
Google AI Overview follow-up: <result or "none recorded">
AI-referred visits to this page: <count>

Visits from assistants, last 30 days
- <assistant>: <visits>, top landing page <page>

A change after publication does not show the page caused it. Visit counts are a minimum.
```

## Guardrails

- Never claim cause. Say "after the page was published" and never "because of the page".
- Never estimate visits the tool did not report.
- Never imply a new scan ran.
- Do not promise future mentions, citations or traffic.

## Worked example

A plumber asks whether the emergency call-out page they published last month worked. They sign in when asked, and `list_monitored_businesses` returns one business. `get_improvement_results` shows the question "who offers emergency plumbing in Sacramento", the page and its date, two of six saved answers naming the business in the window before, four of six in the window after, no AI Overview follow-up recorded, and nine AI-referred visits to the page. Report those figures with both windows, then say that the business was named more often after publication and that this does not show the page caused the change. If they also ask about visitors, call `get_ai_referrals` and give the 30-day counts by assistant, noting the counts are a minimum.
