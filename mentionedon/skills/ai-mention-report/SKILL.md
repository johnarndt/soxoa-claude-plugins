---
name: ai-mention-report
description: Use when the user has AI assistant answers they captured themselves and wants them turned into numbers, for example "summarize my AI answer log", "what is our mention rate?", "how often does ChatGPT cite us in these answers?", "compare this month's captures with last month's" or "turn this capture sheet into a report". Works out mention and citation rates per assistant with MentionedOn without an account and reports them with dates and limits.
---

# AI mention and citation report

`summarize_scan_evidence` does arithmetic on answer captures the user supplies: how often the business is named and how often its own site is cited, overall and per assistant, with the statements that support each number. It needs no account. It does not question any assistant, fetch any address or keep anything, and it says nothing beyond the answers supplied.

These captured answers are the evidence that a business was or was not named. A readiness score is not.

## When not to use this skill

- No captures exist yet: use `ai-answer-capture`.
- The business is monitored in the user's MentionedOn account: use `visibility-report` for its saved checks.
- The user wants a page audited or a fix list: use `ai-discovery-audit` or `visibility-action-plan`.
- The user wants competitor share of voice from their own captures. The tool counts only the one named business. You may note competitor names that appear in pasted answers, labelled as your own reading.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client. This tool needs no sign-in. Without it you may tally the rows by hand with the same definitions, labelled "manual tally by Claude, not a MentionedOn calculation".

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Business name | `businessName` | Required. 2 to 120 characters. |
| The captures | `observations` | Required. 1 to 50 rows, each a completed capture or an unavailable one. |

Every row needs the assistant label, the capture method, the exact prompt, the date and time with a zone, and a status. A completed row also says whether the business was named, and may carry up to 10 links to the business, a place in a list and a tone. An unavailable row carries a reason and nothing else. The row-by-row mapping is in the `ai-answer-capture` skill.

## Workflow

1. **Get the captures.** Accept a pasted table, a spreadsheet or a list of answers. Every row must come from a real capture. If a row lacks a date and time, ask. If the user only knows the day, ask for an approximate time and zone, and say in the report that times are approximate. Never fill a gap with a guess.
2. **Tidy and check.** Keep assistant labels consistent, merging two only if the user confirms they are the same surface. Check each cited link is a full address that really points to the business's own site or a page specifically about it.
3. **Confirm doubtful judgments** with the user, especially whether a variant name counts as a mention, and tone.
4. **Split when needed.** More than 50 rows, or more than one period: one call per period. Do not mix periods in one call when the aim is a comparison.
5. **Call `summarize_scan_evidence`.** On an input error, fix the row it names using the user's information and call again.
6. **Present** with the template. For comparisons, follow `references/reading-results.md`.
7. **Suggest a next step the data supports:** for a low citation rate, `visibility-action-plan` with the goal `strengthen_citation_evidence`. For many unavailable rows, fix the capture routine first.

## Reading the results

- The mention rate is completed rows that named the business over all completed rows. Unavailable rows are not in the total.
- The citation rate is completed rows with at least one link to the business over all completed rows. A row can count as cited even when the business is not named in the text. Point that out when it happens.
- Per-assistant figures use the same definitions. An assistant with only unavailable rows has no rate.
- The tool returns plain supporting statements and limitations. Quote them as they are.
- Always show the count next to a rate: "3 of 8", not just a percentage.

Output template:

```
AI answer summary for <business>
Captures from <first date> to <last date>, supplied by you. MentionedOn worked these numbers out from those captures only. It did not question any assistant, and this is not what assistants say today.

- Named in <count> of <completed count> completed captures (<mention rate>)
- Own link cited in <count> of <completed count> (<citation rate>)
- Not captured: <count> (<short reasons>)

| Assistant | Completed | Named | Mention rate | Cited | Citation rate |
| <assistant> | <count> | <count> | <rate> | <count> | <rate> |

Cited sites: <hosts>
Tone when judged: <counts>

What the tool says
- <supporting statement>

Limits
- <limitation>
- Sample size: <completed count> answers. Small samples move a lot between sessions.
```

## Guardrails

- Never add, change or "correct" captures to improve the numbers.
- Never say the business is or is not recommended by an assistant in general. Say "in these captures".
- Never claim a site change caused a change in rates. Say the rates differed between two sets of captures and list what else changed.
- Do not promise future mentions, citations, rankings, traffic or revenue.
- Keep the numbers and your own interpretation in separate sections.

## Worked example

A user pastes three rows from one morning: the ChatGPT app named their plumbing company second in a list, warmly, and cited the company's home page. Perplexity on the web answered without naming it. The Gemini app was skipped because it required a sign-in. Confirm the three rows, then call `summarize_scan_evidence` with the business name and those rows, two completed and one skipped with its reason. Suppose it returns one mention in two completed captures, one citation in two, one row unavailable, and per-assistant figures of one of one for ChatGPT and none of one for Perplexity. Present: "Named in 1 of 2 completed captures on that date. Gemini was not captured because it required a sign-in. Two answers are far too few to call a trend. The monthly session with the full prompt list will say more."
