# Worked example: why-now brief for a reviewer

All names are fictional. The result is what the live tool returned for this input.

## User request

"My sales lead wants a quick case on Example Freight Co before I spend time on it. We sell route-planning software for regional fleets of 50 to 500 trucks that still dispatch on spreadsheets or an old TMS. They have about 180 trucks across Ohio, Indiana and Michigan. New VP of Operations announced Sept 22 (with a link to the press release). There is also a dispatch analyst job post mentioning route optimization, date unknown."

## Tool call

Call `prepare_why_now_review` with:

- The account name: Example Freight Co.
- The offer text inside `vendor`: "Route-planning software for regional trucking fleets with 50 to 500 trucks."
- The ideal customer profile text inside `vendor`: "US regional freight carriers, 50 to 500 power units, running dispatch on spreadsheets or a legacy TMS."
- `asOfDate` 2026-10-18.

Fit criteria, in order:

1. "Fleet size 50 to 500 power units", assessed as `match`, with the evidence "Company site lists about 180 trucks."
2. "US regional freight carrier", assessed as `match`, with the evidence "Operates in Ohio, Indiana and Michigan per its About page."
3. "Dispatch on spreadsheets or legacy TMS", assessed as `unknown`, with the evidence "No information supplied about current dispatch tooling."

Signals, in order:

1. Kind `leadership_change`, evidence "Press release announced a new VP of Operations.", observed on 2026-09-22, source the link to the press release, relevance "A new operations leader may review dispatch and routing tools in the first months.", confidence `high`.
2. Kind `hiring`, evidence "Job post for a dispatch analyst mentions route optimization.", relevance "May indicate interest in improving routing; the posting date is unknown.", confidence `medium`. No date and no source are sent, because the user gave neither.

## Result (abridged)

- Marked as a draft that requires human review, with no source verification performed.
- Headline: "Caller-supplied why-now evidence review".
- Disposition: `verify`.
- Why-now statement: the caller reports this unverified leadership change signal, "Press release announced a new VP of Operations." It may justify a closer fit review for the supplied offer, but Intakra has not opened the source or established budget, authority, or buying intent.
- Fit guidance: ends with "Priority 48/100 is a triage aid, not a purchase-probability prediction."

Supported facts, each with the verification status `caller_supplied_unverified`:

1. "Caller supplied: Press release announced a new VP of Operations.", with the link to the press release and the date 2026-09-22.
2. "Caller supplied: Job post for a dispatch analyst mentions route optimization.", with no source and no date.

Evidence gaps:

- "Verify the source for signal 2."
- "Verify the date for signal 2."
- "Verify fit assessments against current source material."

Questions for the reviewer:

- "Does each source actually support the stated business event and date?"
- "Is the link to the vendor offer account-specific rather than a generic growth claim?"
- "What fit criterion is still unknown or contradicted?"
- "Can the review proceed without asserting budget, authority, or intent that the evidence does not establish?"

Prohibited actions:

- "Do not treat the score as verified buyer intent or purchase probability."
- "Do not claim budget or decision authority without direct evidence."
- "Do not send outreach or update a CRM from this public tool."
- A fourth line about not including personal, confidential, sign-in-protected, or private workspace data. Show it as the tool returns it.

## Brief to show the user

**Why-now review: Example Freight Co**
Status: unverified, for human review. Disposition: verify. As of 2026-10-18.

Why now (as supplied): a new VP of Operations was announced on 2026-09-22. That may justify a closer fit review. Intakra has not opened the source or established budget, authority, or buying intent.

Fit: 2 criteria match, 1 is unknown (current dispatch tooling). Priority 48/100 is a triage aid, not a purchase prediction.

| # | Claim (caller-supplied) | Date | Source |
|---|---|---|---|
| 1 | New VP of Operations announced | 2026-09-22 | link to the company press release |
| 2 | Dispatch analyst post mentions route optimization | missing | missing |

Close these gaps first: date and link for the job post; confirm current dispatch tooling, since it is the trait closest to the offer.

Questions for the reviewer: (list all four from the tool).

Do not: (list all four from the tool).

Stop there. Do not add an email, opener, or talking points.
