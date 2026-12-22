---
name: why-now-review-brief
description: Use when a user wants a short, evidence-labeled why-now brief on one business account for a human reviewer, such as a sales lead, founder, or account owner deciding whether the account deserves more research. Triggers include "why now for this account", "prepare a why-now review", "write up the case for <company> for my manager", "summarize the evidence for review", "what should a reviewer check before we pursue this account", or a request to run Intakra's prepare_why_now_review tool.
---

# Intakra why-now review brief

Prepare a review brief for one account with Intakra's `prepare_why_now_review` tool. The tool turns the user's fit criteria and signals into a headline, a why-now statement, fit guidance, a list of supported facts each labeled `caller_supplied_unverified`, evidence gaps, questions for the reviewer, and actions the reviewer must not take.

The brief is for an internal decision: is this account worth a closer look, and what needs checking first. It is not a pitch, not talking points, and not outreach.

## When to use, when not to

Use it when the user wants something a colleague can read and decide on, or wants to know what a reviewer should challenge.

Do not use it to:
- Write emails, call openers, LinkedIn notes, sequences, or any customer-facing message. This plugin does not draft outreach. If the user asks, say so and offer to tighten the evidence or the reviewer questions instead.
- Research the account or confirm facts. The tool does not open links or look anything up.
- State budget, authority, buying intent, or purchase likelihood as fact.

For just the numbers, use `buying-signal-scoring`. For raw notes, start with `signal-evidence-intake`.

## Inputs (exact tool arguments)

The input is the same as the scoring tool: five required arguments and one optional one.

- `account`, required. It holds the business `name`, 1 to 200 characters, business name only, no personal or confidential data.
- `vendor`, required. It holds two texts: the `offer` (what the user sells) and the `idealCustomerProfile` (who they sell to), each 1 to 1000 characters.
- `fitCriteria`, required, 1 to 8 entries. Each entry has a `criterion` (at most 240 characters), an `assessment` (`match`, `mismatch` or `unknown`) and `evidence` (at most 600 characters), plus an optional `sourceUrl`.
- `signals`, required, 1 to 10 entries. Each entry has a `kind`, `evidence` (at most 600 characters), `relevanceToOffer` (at most 600 characters) and `confidence` (`high`, `medium` or `low`), plus an optional `observedAt` date and an optional `sourceUrl`.
- `asOfDate`, optional. It defaults to the current California date.

Every date is written as `YYYY-MM-DD`.

The `kind` is one of `leadership_change`, `hiring`, `funding`, `product_launch`, `expansion`, `technology_change`, `partnership`, `regulatory_event` or `other`. A `sourceUrl` must be a secure (TLS) web link with no sign-in details. Nothing else is accepted.

## Workflow

1. **Gather or reuse evidence.** If you already structured or scored this account in the conversation, reuse exactly the same input so the brief matches the scorecard. Otherwise collect the inputs above and ask for anything required that is missing.
2. **Ask who the reviewer is** (optional) so you can pitch the summary at the right level. It does not change the tool call.
3. **Pre-flight**: secure web links only, dates written as `YYYY-MM-DD`, allowed values, lengths, hedged `relevanceToOffer`.
4. **Call `prepare_why_now_review`** once. Pass the same `asOfDate` used for any earlier score so the two agree.
5. **On "Invalid params"**, fix the input (see the pre-flight list) and retry once. The tool is deterministic and stores nothing, so a retry is safe. If it fails again or the server is unreachable, stop and say so. Never write a brief that looks like tool output when the tool did not run.
6. **Present the brief** with the template below, keeping every fact labeled.

## Reading the output

- The result is always marked as a draft that requires human review, and it always says no source verification was performed. The brief is for review.
- The headline is a short title. The disposition is `review_now`, `verify`, or `deprioritize`.
- The why-now statement is the tool's hedged statement of the leading signal. Quote it; do not strengthen it.
- The fit guidance is the fit summary plus a reminder that priority is a triage aid.
- The supported facts list has one entry per signal: the signal number, the claim (prefixed "Caller supplied:"), the source link (or empty), the observation date (or empty) and a verification status, which is always `caller_supplied_unverified`.
- The result also lists the evidence gaps, the questions for the reviewer and the prohibited actions.

The supported facts list covers every signal the user supplied, including ones the scorer would exclude. If a fact makes a budget or intent claim, mark it in your brief as "not usable as evidence" and point to the scoring tool's unsupported claims if you ran it.

## Output template

Why-now review: <account name>

Status: unverified, for human review. Disposition: <disposition>. As of <review date>.

Why now (as supplied): <why-now statement>

Fit: <fit guidance>

Facts supplied (none verified by Intakra): a table with the columns Number, Claim, Date and Source. Where the tool returned no date or no source, write "missing".

Close these gaps first
- <evidence gaps>

Questions for the reviewer
- <questions for the reviewer>

Do not
- <prohibited actions>

Keep the brief under one screen. Add at most two sentences of your own, and only to connect the gaps to the user's offer.

## Guardrails

- Keep "caller-supplied, unverified" on every fact. Do not drop the label to make the brief read better.
- Show the prohibited actions every time. They include not treating the score as buyer intent, not claiming budget or authority, not sending outreach or updating a CRM, and not including private data.
- No outreach, messaging, or "suggested angle" lines. The reviewer decides next steps.
- No guaranteed outcomes and no purchase probabilities.

## If the Intakra server is not connected

Tell the user the brief needs the Intakra connector, which they can add in their Claude client with no sign-in. Without it you may give a plain evidence table and list the obvious gaps, clearly titled "Not run through Intakra", with no disposition.

See references/worked-example.md for a complete example.
