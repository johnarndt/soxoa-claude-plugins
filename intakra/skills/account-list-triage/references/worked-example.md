# Worked example: triaging three accounts

All company names are fictional. Scores shown are what the live tool returned for these inputs.

## User request

"We sell patient intake automation for US outpatient clinic groups with 5+ locations. Rank these for me:
1. Example Clinic Group: 6 locations. State intake-records rule took effect 2026-08-01 (with a link to the rule). Series A in March 2024 (with a link to the announcement).
2. Sample Health Partners: 3 locations. Opening a fourth on 2026-10-01 (with a link to the announcement).
3. Demo Care Network: 12 locations. No news I know of."

## Shared frame

- The offer text inside `vendor`: "Patient intake automation for multi-site clinics."
- The ideal customer profile text inside `vendor`: "US outpatient clinic groups with 5 or more locations."
- Criterion: "5 or more locations".
- `asOfDate`: 2026-10-18.

Demo Care Network has no signal, so it goes to "Not scored". Ask whether the user has any dated event for it.

## Calls (one per account)

Account 1, `score_buying_signal_evidence` with:

- The account name: Example Clinic Group.
- The shared `vendor` texts above.
- One fit criterion: "5 or more locations", assessed as `match`, with the evidence "Site lists 6 locations."
- First signal: kind `funding`, evidence "Raised a Series A.", observed on 2024-03-01, source the link to the funding announcement, relevance "New funding may support operational tooling upgrades.", confidence `high`.
- Second signal: kind `regulatory_event`, evidence "State rule on intake records takes effect.", observed on 2026-08-01, source the link to the rule, relevance "The rule could prompt a review of intake forms.", confidence `medium`.
- `asOfDate` 2026-10-18.

Account 2, `score_buying_signal_evidence` with:

- The account name: Sample Health Partners.
- The shared `vendor` texts above.
- One fit criterion: "5 or more locations", assessed as `mismatch`, with the evidence "Site lists 3 locations."
- One signal: kind `expansion`, evidence "Announced a fourth location opening.", observed on 2026-10-01, source the link to the announcement, relevance "A new site may add intake volume and could prompt a process review.", confidence `medium`.
- `asOfDate` 2026-10-18.

## Results used for ranking (abridged)

| Account | Disposition | Priority | Fit | Timing | Evidence quality |
|---|---|---|---|---|---|
| Example Clinic Group | verify | 62 | 75 | 25 | 95 |
| Sample Health Partners | deprioritize | 36 | 0 | 45 | 100 |

A `mismatch` on the only criterion sets fit to 0 and the disposition to `deprioritize`, even with a fresh, fully sourced expansion signal (timing 45, evidence quality 100). Use the numbers exactly as returned.

## Answer to the user

Triage of 3 accounts, as of 2026-10-18, offer: patient intake automation.
All scores are Intakra results on evidence you supplied. Unverified; for human review. The ranking is my sort: disposition first, then priority, then evidence quality.

| Rank | Account | Disposition | Priority | Fit | Timing | Evidence | Admissible | Top gap |
|---|---|---|---|---|---|---|---|---|
| 1 | Example Clinic Group | verify | 62 | 75 | 25 | 95 | 2 | Confirm location count from a current source |
| 2 | Sample Health Partners | deprioritize | 36 | 0 | 45 | 100 | 1 | Below the 5-location threshold |

Verify first: Example Clinic Group. Fit holds; timing rests on the August state rule. The 2024 Series A adds little because of its age.
Deprioritized: Sample Health Partners. Three locations (four after the opening) is under your 5-location profile.
Not scored: Demo Care Network. No signal supplied. If you have a dated event, I can add it.

Want a why-now review brief on Example Clinic Group for your reviewer?
