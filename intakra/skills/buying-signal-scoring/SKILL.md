---
name: buying-signal-scoring
description: Use when a user wants to score one business account's fit and buying-signal evidence with Intakra. Triggers include "score this account", "how strong are these buying signals", "is this company worth a look", "rate this account's fit and timing", "check my signals on <company>", "should I prioritize this account", or a request to run Intakra's score_buying_signal_evidence tool on evidence they supply.
---

# Intakra buying-signal scoring

Score one account with Intakra's `score_buying_signal_evidence` tool. The tool deterministically scores the fit and buying-signal evidence the user supplies and returns a review-only scorecard: fit, timing, evidence quality, a triage priority, a disposition, per-signal flags, evidence gaps, and unsupported-claim flags.

## When to use, when not to

Use it when the user has one account with at least one fit criterion and one signal and wants to know how strong the case is.

Do not use it to:
- Find signals or research the company. The tool has no network access and does not open links.
- Predict whether the company will buy. Priority is a triage aid, not a purchase probability.
- Write outreach, emails, sequences, or messaging of any kind. The plugin stops at the scorecard. If asked, say this plugin does not write outreach and offer to review the evidence further.
- Score more than one account in a single call. For a list, use `account-list-triage`.

If the evidence is still raw notes, run the `signal-evidence-intake` workflow first. If the user wants a written brief for a reviewer, use `why-now-review-brief`.

## Inputs (exact tool arguments)

The tool takes five required arguments and one optional one.

- `account`, required. It holds the business `name`, 1 to 200 characters, business name only.
- `vendor`, required. It holds two texts: the `offer` (what the user sells) and the `idealCustomerProfile` (who they sell to), each 1 to 1000 characters.
- `fitCriteria`, required, 1 to 8 entries. Each entry has a `criterion` (at most 240 characters), an `assessment` (`match`, `mismatch` or `unknown`) and `evidence` (at most 600 characters), plus an optional `sourceUrl`.
- `signals`, required, 1 to 10 entries. Each entry has a `kind`, `evidence` (at most 600 characters), `relevanceToOffer` (at most 600 characters) and `confidence` (`high`, `medium` or `low`), plus an optional `observedAt` date and an optional `sourceUrl`.
- `asOfDate`, optional. It defaults to the current California date.

Every date is written as `YYYY-MM-DD`.

The `kind` must be one of `leadership_change`, `hiring`, `funding`, `product_launch`, `expansion`, `technology_change`, `partnership`, `regulatory_event` or `other`.

Send nothing else. The tool rejects extra fields.

## Workflow

1. **Check required inputs.** If the offer, the ideal customer profile, at least one fit criterion, or at least one signal is missing, ask. Do not invent any of them.
2. **Pre-flight the evidence.** Confirm every `sourceUrl` is a secure (TLS) web link with no sign-in details in it; drop it otherwise and tell the user. Confirm dates are written as `YYYY-MM-DD`. Trim any field over its limit (keep the facts, cut the filler). Rewrite `relevanceToOffer` in hedged terms if it states budget or intent as fact, and tell the user you did.
3. **Confirm with the user** if you restructured their material. A short "Here is what I will send" table is enough.
4. **Call `score_buying_signal_evidence`** once with those arguments. Pass `asOfDate` only if the user named a review date or wants a reproducible result.
5. **On error.** "Invalid params" means the input broke the tool's rules. Check, in order: a `sourceUrl` that is not a secure web link, a date not written as `YYYY-MM-DD`, a `kind`, `assessment` or `confidence` value outside the allowed list, an empty or over-length text, more than 8 fit criteria or 10 signals, or an extra field. Fix and retry once. The tool is deterministic and stores nothing, so retrying the same input is safe and returns the same result for the same `asOfDate`. If it still fails or the server is unreachable, stop and tell the user. Never fill in a score yourself.
6. **Read and present the result** with the template below.

## Reading the output

- The result is always marked as a draft that requires human review. Say the result needs a human review.
- The disposition is one of three values: `review_now` (evidence supports a closer look now), `verify` (resolve gaps first), `deprioritize` (fit or timing does not hold up on current evidence).
- There are four scores, each a whole number from 0 to 100: fit, timing, evidence quality and priority.
- The fit section gives the counts of matches, mismatches and unknowns, and a short summary.
- The evidence section has one entry per signal: its number (starting at 1, in the order sent), its status (`admissible`, `needs_verification` or `excluded`), its contribution (0 to 1) and its flags (reasons, such as "No source URL supplied.").
- The result also gives the count of admissible signals, the evidence gaps, the unsupported claims and a next action.
- The boundaries section confirms that only caller-supplied evidence was used, no source was verified, there was no network access, nothing was stored, no outreach was drafted and no message was sent.

More detail on interpreting statuses and contributions is in references/reading-the-scorecard.md.

## Output template

<account name>: <disposition in plain words> (unverified, for human review)

As of <review date>

Scores: priority <score> out of 100, fit <score>, timing <score>, evidence quality <score>

Fit: <fit summary>

Signals: a table with the columns Number, What you supplied, Status, Weight and Flags. Weight is the contribution; match each signal number back to the signal the user gave.

- Unsupported claims: <list, or "none flagged">
- Gaps to close: <evidence gaps>
- Intakra's next step: <next action>

Intakra scored only what you supplied. It did not open any source, check any fact, or estimate budget or intent.

## Guardrails

- Every input fact is caller-supplied and unverified. Keep that label in the answer.
- Never describe the priority score as a likelihood to buy, and never state budget, authority, or intent as fact.
- Do not add signals the user did not give. Do not upgrade `confidence` to raise a score.
- If a signal comes back `excluded`, explain why from its flags and do not reintroduce its claim elsewhere in your answer.
- No outreach, messaging, CRM updates, or follow-up actions.

## If the Intakra server is not connected

Say the scorecard needs the Intakra connector, which they can add in their Claude client with no sign-in. You can still structure and pre-flight the evidence and list obvious gaps (missing dates, missing sources, unknown fit traits). Do not produce scores, a disposition, or anything that looks like tool output.

See references/worked-example.md for a full request, call, and answer.
