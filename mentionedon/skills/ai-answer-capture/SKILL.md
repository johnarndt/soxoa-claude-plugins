---
name: ai-answer-capture
description: Use when the user wants to check, record or track by hand what AI assistants say about their business, for example "does ChatGPT mention my business?", "how do I check if AI recommends us?", "what prompts should I test?", "help me log these AI answers" or "make me a capture sheet for monthly checks". Builds a fixed prompt list, a capture log and a recheck routine, recording only answers the user actually captured.
---

# AI answer capture routine

A page audit cannot show whether an assistant names a business. Only real answers show that. For a business monitored in a MentionedOn account, saved checks already exist. For everyone else, someone has to ask the assistants and write down what they said. This skill makes those records consistent, dated and ready for `summarize_scan_evidence`, which the `ai-mention-report` skill calls. No account is needed.

MentionedOn's tools do not question assistants for the user, and no tool here starts a scan.

## When not to use this skill

- The business is monitored in the user's MentionedOn account: use `visibility-report` to read its saved checks.
- The user already has a log and wants rates: use `ai-mention-report`.
- The user wants you to produce the AI answers. Do not. Your reply in this conversation is not a clean capture of any assistant, and a simulated answer would be made-up evidence. If they want Claude captured, they open a fresh chat with no earlier messages and record that answer.
- The user wants automatic recurring scanning. Nothing in this skill does that. Say so plainly.

## If the MentionedOn tools are not available

This skill needs no tool until the report step. You can build the prompt list, the log and the routine without one. For the report, ask them to connect the MentionedOn connector in their Claude client. It needs no sign-in. Without it you may count rows by hand, labelled as your own tally.

## Inputs to gather

1. The business name as customers know it, and common variants.
2. Their own domain and the profile pages they control, so business citations can be recognized.
3. Main services and the towns or region served. For a brand, the product category.
4. Which assistants matter to their customers.
5. How they will capture: in a consumer app or website, through a model API, or from an AI answer shown on a search results page.

Do not ask for anything else. Competitor names are optional and for context only.

## Workflow

1. **Build the prompt list.** Draft 5 to 12 prompts with the user from `references/prompt-library.md`: mostly unbranded buyer questions, a few comparisons, one or two that name the business. Each prompt is 3 to 1000 characters. Freeze the wording.
2. **Agree the capture rules** below and the list of assistants. Write both at the top of the log so the next session repeats them.
3. **Give the user the log** from `references/capture-log-template.md`, filled in with the prompts and assistants. One row for each prompt on each assistant in each session.
4. **The user runs the prompts** and pastes each answer, its source links or a screenshot. Fill in each row and show your reading so they can correct it. If they only describe an answer, record what they tell you and note that.
5. **Record failures honestly.** An assistant that refused, failed, required a sign-in or was skipped gets a row with a `status` of error or skipped and a `reason`. Those rows count as unavailable, not as "not mentioned".
6. **Hand over.** When a session is done, offer `ai-mention-report`. One call takes at most 50 rows.
7. **Agree the recheck routine** below and write the next date in the log. This writes down a plan. It does not arrange any automatic check.

## Capture rules, identical every session

- Use a fresh chat with no earlier messages, in the same account state each time, with personal memory off where the user can turn it off. Note the state in the label if it varies.
- Paste the prompt exactly as written. Do not add the business name to unbranded prompts.
- Note the location the assistant is using, since local answers change by city.
- Capture the whole answer and any sources it lists.
- Record the date and time with a time zone, in full ISO 8601 form, for example 2026-10-18T09:30:00-07:00. A date alone is refused by the tool.
- Do not run a prompt again until a better answer appears. If the user runs one twice on purpose to see variation, log both rows.

## Reading the results

How each row maps to an entry in `observations`:

| Row detail | Goes to | Rule |
| --- | --- | --- |
| Assistant and surface | `sourceLabel` | 1 to 80 characters, for example "ChatGPT app". Keep labels identical across sessions. |
| How it was captured | `surfaceType` | `consumer_app_capture`, `model_api_capture`, `search_ai_capture` or other. |
| The exact prompt | `prompt` | As pasted. |
| When | `observedAt` | Full date and time with zone. |
| Whether it completed | `status` | Completed, error or skipped. |
| Was the business named | `businessMentioned` | True only if the answer names the business or an unmistakable variant. A source link alone is not a mention. |
| Links to the business | `businessCitationUrls` | Up to 10 full addresses from the answer's sources that point to the business's own site or a page specifically about it. |
| Place in a list | `position` | 1 to 100, only when the answer is a real list and the business is in it. |
| Tone | `sentiment` | Positive, neutral, negative or mixed, or the tool's not-scored value. Judge it only when the business is named. |
| Why it failed | `reason` | 3 to 500 characters, only on error or skipped rows. Those rows carry no mention, citation, position or tone. |

Output template for one logged session:

```
Capture session for <business> on <date>
Prompts: <number>, assistants: <list>, account state: <state>, location: <place>

| Assistant | Prompt | Named | Own links cited | Place | Tone | Status |
| <assistant> | <prompt> | <yes or no> | <links or none> | <place or blank> | <tone or blank> | <completed, error or skipped and why> |

Not captured: <rows and reasons>
Next session: <date>
```

## Guardrails

- Never fabricate, simulate or estimate an answer, a citation link or a position.
- Do not run prompts in other AI products for the user unless they ask and this session has a way to do it. Even then, record how it was captured.
- A capture shows what one assistant said once, in one context. It does not show what other people see, or that a site edit caused a change.
- Keep personal details about the user or their customers out of prompts and labels.
- Do not promise that mentions will increase.

## Recheck routine

- Baseline: one full session before any site changes.
- Then monthly, at about the same time of day, with the same prompts, assistants and account state.
- After a significant site change, wait until it is live and has had weeks, not days, to be crawled before reading anything into new captures.
- Keep each session's rows together with the date so periods can be compared.

## Worked example

The owner of a dental practice in Boise asks how to see whether AI recommends the practice. Agree four fixed prompts: best family dentist in Boise, a dentist in Boise taking new patients with Saturday appointments, the practice compared with other Boise dentists, and what the assistant knows about the practice. Agree four assistants and give the owner the log. They paste the ChatGPT answer to the first prompt: five dentists, the practice third, described warmly, with the practice's own site among the sources. Log it as completed, named, place three, positive, with that one link, at the time and zone they give. The Gemini app asked them to sign in and they skipped it, so log a skipped row with that reason. When all rows are in, offer `ai-mention-report` and write next month's date in the log.
