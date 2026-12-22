# Worked example: scoring one account

All names are fictional. The result shown is what the live tool returned for this input.

## User request

"Score Example Clinic Group for me. We sell patient intake automation to US outpatient clinic groups with 5 or more locations. They have 6 locations. They raised a Series A in March 2024 (with a link to the announcement). A state rule on intake records took effect Aug 1, 2026 (with a link to the rule)."

## Tool call

Call `score_buying_signal_evidence` with:

- The account name: Example Clinic Group.
- The offer text inside `vendor`: "Patient intake automation for multi-site clinics."
- The ideal customer profile text inside `vendor`: "US outpatient clinic groups with 5 or more locations."
- One fit criterion: "5 or more locations", assessed as `match`, with the evidence "Site lists 6 locations."
- First signal: kind `funding`, evidence "Raised a Series A.", observed on 2024-03-01, source the link to the funding announcement, relevance "New funding may support operational tooling upgrades.", confidence `high`.
- Second signal: kind `regulatory_event`, evidence "State rule on intake records takes effect.", observed on 2026-08-01, source the link to the rule, relevance "The rule could prompt a review of intake forms.", confidence `medium`.
- `asOfDate` 2026-10-18.

Note: the user said "March 2024" with no day. Ask before choosing a day. Here the user confirmed March 1.

## Result (abridged)

- Marked as a draft that requires human review.
- Disposition: `verify`.
- Scores: fit 75, timing 25, evidence quality 95, priority 62.
- Fit counts: 1 match, 0 mismatches, 0 unknowns.
- Signal 1: status `admissible`, contribution 0.045, no flags.
- Signal 2: status `admissible`, contribution 0.448, no flags.
- Admissible signals: 2.
- Evidence gaps: "Verify fit assessments against current source material."
- Unsupported claims: none.

## Answer to the user

**Example Clinic Group: verify before deciding** (unverified, for human review). As of 2026-10-18.

Scores: priority 62 out of 100, fit 75, timing 25, evidence quality 95

| # | What you supplied | Status | Weight | Flags |
|---|---|---|---|---|
| 1 | Series A, March 2024 | admissible | 0.05 | none, but it is over two years old so it adds little timing |
| 2 | State intake-records rule, Aug 2026 | admissible | 0.45 | none |

Unsupported claims: none flagged.
Gaps to close: confirm the location count against a current source.

Timing is the weak point. The only recent event is the state rule. A dated, account-specific event (for example a new operations hire or a system change) would make the case stronger.

Intakra scored only what you supplied. It did not open either link or estimate budget or intent.
