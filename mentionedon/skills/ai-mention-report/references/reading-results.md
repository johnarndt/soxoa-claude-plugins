# Reading and comparing results

## Sample size

Rates from a handful of answers swing a lot. Show counts next to every rate. A rough guide for describing one session:

- Under 10 completed captures: describe what happened in those answers only. Do not call it a trend.
- 10 to 30: a rough picture for this prompt list and these assistants.
- Over 30 across several sessions with the same routine: comparisons mean more, still with the cautions below.

## Comparing two periods

Run one `summarize_scan_evidence` call per period, then compare the two results yourself. Before comparing, check the two periods used:

1. The same prompt list, with the same wording.
2. The same assistant labels and surfaces.
3. A similar account state and location.

If any differ, say so first and compare only the prompts and assistants that overlap. Filter the rows before calling, and say you did.

Comparison table:

```
| Measure | <first period> | <second period> | Change |
| Completed captures | <count> | <count> | |
| Named | <count and rate> | <count and rate> | <points up or down> |
| Own link cited | <count and rate> | <count and rate> | <points up or down> |
| Not captured | <count> | <count> | |
```

Then the same per assistant. Report changes in percentage points with the counts. Use neutral wording: "higher in these captures", "lower in these captures".

## What a change does and does not mean

- Assistants change answers between runs, between days and with model updates. A change between periods can come from any of these.
- A site change shipped between periods may or may not be related. Do not claim cause.
- Fewer unavailable rows is a change in the capture routine, not in visibility.

## Useful observations to add, labelled as your reading

From the pasted answer text, not from the tool, you may note, clearly apart from the tool's numbers:

- Which competitors were named most often.
- Facts an assistant got wrong about the business, such as hours or area. These are good inputs for an audit and a plan.
- Which sites the assistants cited for the category, such as directories, review sites or local news. The user may want to check their presence there.

## Cited sites

The list of cited sites shows which of the business's own pages or profiles were cited. If only third-party profiles appear and never the business's own domain, that is a reason to look at first-party evidence, buyer FAQs and structured data in the plan, framed as something to try and not as a fix that guarantees citations.

## Data handling

Rows sent to the tool contain the business name, prompts, times, mention flags, cited links, positions and tone labels. Keep customer names, phone numbers and other personal details out of prompts and labels.
