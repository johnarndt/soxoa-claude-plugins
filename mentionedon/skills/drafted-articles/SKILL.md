---
name: drafted-articles
description: Use when the user wants the articles MentionedOn drafted for their monitored business, for example "show me my MentionedOn articles", "what article did MentionedOn write for the pricing question?", "give me the draft about emergency plumbing" or "how many articles have I used this month?". Reads recent drafted buyer-question articles and this month's usage from the user's MentionedOn account.
---

# Read drafted articles

`list_articles` returns up to 20 recent drafts for a monitored business: the buyer questions each one targets, the buyer it was written for, the article text in Markdown (the first 4,000 characters) and this month's usage. It is read-only and needs the user to sign in. `list_monitored_businesses` finds the business first.

## When not to use this skill

- The user wants a new article written by MentionedOn. This connection cannot create one. New drafts are made in MentionedOn and count against the plan's monthly allowance.
- The user wants FAQ or service copy now, with no account: use `schema-faq-pack`.
- The user wants an article posted to their site. No tool does that.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client and sign in when asked. Say why: drafts are saved in their account.

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Which business | `businessId` | From `list_monitored_businesses`. Ask only when there is more than one. |
| Which draft | not sent | A topic or question, so you can pick it from the list. |

## Workflow

1. **Find the business.** Call `list_monitored_businesses`. Several: ask which. None: give the link the tool returns for adding one and stop.
2. **List the drafts.** Call `list_articles` with the `businessId`. Show each draft's topic, the questions it targets, who it was written for, and this month's usage.
3. **Show the one they pick.** Present its text. If it runs past the 4,000 characters returned, say the rest is in MentionedOn.
4. **Help them review it.** Read it against what the user tells you about the real business and point out any statement they should check before publishing. They publish it themselves.

## Reading the results

- The list is recent drafts only, at most 20.
- The text may be cut at 4,000 characters. Do not write the missing part yourself and present it as the draft.
- Usage is for the current month and comes from the tool. Do not work out an allowance yourself.

Output template:

```
Drafted articles for <business> (<usage this month>)

1. <topic>: answers "<buyer question>", written for <buyer>
2. <topic>: answers "<buyer question>", written for <buyer>

<chosen draft text>

<"The draft continues in MentionedOn" when the text was cut>
Check before publishing: <statements to verify>
```

## Guardrails

- Read-only. Never claim a draft was created, changed or published.
- Do not add facts, prices, licenses or claims the business has not confirmed. Mark your own suggested edits as suggestions.
- Do not promise that publishing an article will produce mentions or citations.

## Worked example

A roofing company owner asks for the draft about storm damage. They sign in when asked, and `list_monitored_businesses` returns one business. `list_articles` returns four drafts and shows three used this month. List the four with the questions they target, then show the storm damage draft. Its text stops mid-section, so say the rest is in MentionedOn. Point out two statements to check before publishing: a response time and a warranty length. The owner publishes it on their own site when satisfied.
