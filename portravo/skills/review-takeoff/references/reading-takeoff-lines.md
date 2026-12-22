# Reading Portravo takeoff lines

## What each part of a line means

| Part of the line | How to use it |
| --- | --- |
| Line id | Needed to change a line later. Do not show it unless the user asks. |
| Page | The plan page the line came from. Show as "page 3". Empty means no single page. |
| Trade | Group the summary by this (for example framing, electrical, plumbing, drywall, concrete, roofing). |
| Category | The material category. Use it only when it adds meaning. |
| Item text | The scope item, as extracted. Quote it. Do not rename it. |
| Quantity | As extracted, or as changed by the estimator. |
| Unit | Typically each, linear feet or square feet, written in short form. Never add quantities with different units. |
| Confidence | The extractor's estimate that a competent estimator would agree with the quantity within about ten percent. Comes back as a fraction of one. Show it as a percent. |
| Review status | `pending`, `confirmed`, `edited` or `rejected`. |
| Mapped assembly | The pricing assembly the line maps to (`assemblyId`). Empty means the line needs an assembly or an allowance before pricing. |
| Notes | The extractor's working, for example the arithmetic behind an area, or "ceiling height assumed". Quote it when it explains low confidence. |

## Confidence bands (how to describe them)

These are descriptive bands for the summary, not Portravo rules.

| Confidence | Describe as | Typical source |
| --- | --- | --- |
| 85 percent and up | High | Counts from a schedule or legend. |
| 60 to 84 percent | Medium | Measured or scaled from dimensions. |
| Below 60 percent | Low, check first | Inferred, or depends on a value the plans do not state. |

If the user gives their own cutoff ("anything under 70 percent"), use theirs.

## Order for "Check first"

Rank pending lines in this order, then by size of quantity within each group:

1. Low confidence (below 60 percent).
2. Notes that say a value was assumed, inferred or not applied (for example "ceiling height assumed", "plan area, pitch and overhang not applied").
3. No assembly mapped (cannot be priced until it has an assembly or an allowance).
4. Medium confidence lines with large quantities, because a small error moves the estimate most there.

Lines that are `confirmed` or `edited` were already reviewed by a person. Mention them only in counts unless the user asks. Lines that are `rejected` are excluded by the estimator. Count them separately and leave them out of trade totals.

## Counts to report

- Total lines.
- Pending lines.
- Reviewed lines: confirmed plus edited.
- Rejected lines.
- Unmapped lines: no assembly and not rejected.
- Low confidence pending lines: pending and below 60 percent.

## Trade summaries

Within a trade, list the largest items by quantity with their unit. If a trade has items in several units, list them separately (for example "framing: 254 linear feet of 2x6 wall, 14 each headers"). Do not convert linear feet to square feet or estimate materials from them.

## What the review queue adds

`get_review_queue` lists only the lines that still need a person, in Takeoff-sheet order. Each has one or more reasons: still pending review, flagged evidence, a conflict between sources, no measurement, an assembly that does not fit, or no price. It also gives the plan page and sheet, the evidence status, the direct cost when priced, and a link to that line in Portravo's review screen. Its next step tells you whether to review lines, price, export, run a takeoff or wait for one.

## What the takeoff does not tell you

- Prices, labor or totals. Those come from `price_project` after review.
- Whether scope was left out on purpose. The extractor only lists scope it found evidence for on the sheets. It does not add standard items the plans do not show. Completion limitations reported by `get_takeoff_status` explain what the run could not cover. Quote them as given.
- Whether the whole plan set was covered. Pages with no lines may be title, notes or detail sheets, or may be unread.
- Whether the estimate can be exported. Only `export_reviewed_estimate` answers that.
