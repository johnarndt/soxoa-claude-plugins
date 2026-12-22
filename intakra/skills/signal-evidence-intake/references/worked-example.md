# Worked example: notes to tool-ready evidence

All names below are fictional.

## User request

"I sell route-planning software for regional trucking fleets, 50 to 500 trucks, mostly carriers still dispatching on spreadsheets. Here are my notes on Example Freight Co: about 180 trucks per their site, runs Ohio, Indiana and Michigan. They put out a press release on Sept 22 naming a new VP of Operations (with a link to the press release). Saw a dispatch analyst job post mentioning route optimization, not sure when it went up. My buddy says they definitely have budget this quarter. Can you organize this?"

## Sorting

- Fit facts: fleet size (about 180, a match), region (match), dispatch tooling (not stated, so `unknown`).
- Signals: VP of Operations press release (dated, sourced), dispatch analyst job post (undated, no link).
- Left out: "definitely have budget" is an opinion about budget, not an observed event.

## Tool-ready evidence

- The account name is Example Freight Co.
- The offer text inside `vendor` is "Route-planning software for regional trucking fleets with 50 to 500 trucks."
- The ideal customer profile text inside `vendor` is "US regional freight carriers, 50 to 500 power units, running dispatch on spreadsheets or a legacy TMS."

Fit criteria, in order:

1. "Fleet size 50 to 500 power units", assessed as `match`, with the evidence "Company site lists about 180 trucks."
2. "US regional freight carrier", assessed as `match`, with the evidence "Operates in Ohio, Indiana and Michigan per its About page."
3. "Dispatch on spreadsheets or legacy TMS", assessed as `unknown`, with the evidence "No information supplied about current dispatch tooling."

Signals, in order:

1. Kind `leadership_change`, evidence "Press release announced a new VP of Operations.", observed on 2026-09-22, source the link to the press release, relevance "A new operations leader may review dispatch and routing tools in the first months.", confidence `high`.
2. Kind `hiring`, evidence "Job post for a dispatch analyst mentions route optimization.", relevance "May indicate interest in improving routing; the posting date is unknown.", confidence `medium`. No date and no source are sent, because the user gave neither.

No `asOfDate` is sent, so the tool uses the current California date.

## What to show the user

| # | Kind | Event (caller-supplied) | Date | Source | Confidence |
|---|---|---|---|---|---|
| 1 | leadership_change | New VP of Operations announced | 2026-09-22 | company press release | high |
| 2 | hiring | Dispatch analyst post mentions route optimization | missing | missing | medium |

Gaps before scoring:
- Signal 2 has no date or link. If you can find the posting date and a link to the job post, the signal will count for more.
- Current dispatch tooling is unknown. It is the trait closest to your offer, so it is worth confirming.

Left out: "they definitely have budget this quarter" is a secondhand opinion about budget, not an observed event. Intakra excludes budget or intent claims stated as fact.

Then ask: "Want me to score this with Intakra?"
