---
name: compare-consent-runs
description: Use when the user already holds two RegSentry runtime results for the same site and wants them compared without visiting the site again, for example "compare today's consent check with last week's", "compare these two snapshots", "what changed between these before and after results?", or "which trackers stopped showing between these runs?". Compares a baseline and a current runtime result phase by phase.
---

# Compare two runtime consent results

This skill compares two runtime results of the same site, a baseline and a current one, with `compare_consent_observations`. The tool works only from the two results it is given. It makes no network requests and saves nothing.

RegSentry gives technical evidence only. A comparison is never legal advice, a compliance certification or a verified fix.

## When not to use this skill

- The user has one earlier result and wants the live site checked again: use `retest-consent-fix`, which reruns the check and compares in one step.
- The user has no runtime result: use `runtime-consent-check`.
- The two results are for different sites. They cannot be compared.
- The user has loose notes, not runtime results: use `consent-evidence-review` to grade them, or `consent-fix-ticket` to write them up.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools, do not produce a comparison by eye and present it as RegSentry's.

## Inputs to gather

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| The earlier result | `baseline` | A runtime result exactly as it was returned, with all three phases. |
| The later result | `current` | The same, for the same site. |
| Whether they want a link to pass on | `share` | Leave it out unless the user asks for a link. |

Nothing is kept between conversations. If a result is not in this conversation, ask the user to paste it. Never rebuild one from a summary, a report or memory.

## Workflow

1. Check that both results are present, complete and for the same site. If one is missing, say which, and offer `runtime-consent-check` for a fresh current result, with the user's authorization.
2. Call `compare_consent_observations` with `baseline` and `current`, each unchanged.
3. Say first whether the two runs are comparable, then give each change by phase and tracker: newly observed, no longer observed, or still present with a higher or lower count.
4. List every phase with a missing control or an incomplete run under "Unresolved", for both runs.
5. Offer `export-consent-report` for a dated record of the current result, or `consent-fix-ticket` for what is still observed.

## Share links

If the user asks for a link, explain first that anyone with the complete link can read the standardized evidence counts, dates and vendor names, and that it leaves out the domain, tag ids and full request addresses. Set `share` to true only after a clear yes to that link. Give the link exactly as returned.

## Reading the results

- A phase can be compared only when it was observed in both runs.
- A phase that is `control_not_found` or `incomplete` in either run is unresolved. A change in coverage is not an improvement.
- "No longer observed" does not verify a fix and does not show what caused the change.
- "Newly observed" may reflect a site change or a difference between two short visits.

Output template:

```
Comparison for <site domain>
Baseline: <date of the earlier check>
Current: <date of the later check>
Comparable: <yes, or no with the reason>

Before consent: <changes by tracker>
After Reject All: <changes by tracker, or "unresolved: reason">
After Accept All: <changes by tracker, or "unresolved: reason">

Unresolved
- <phases that did not complete in either run>

This shows differences between two short observations. It does not verify a fix or show its cause.
```

## Guardrails

- Never report an unresolved phase as clean, fixed or improved.
- Never edit, merge or reconstruct a result, and never compare two different sites.
- Never say a fix is verified, or name a cause for a change.
- Never set `share` without a yes to that link.
- Never present the comparison as legal advice or a compliance certification.

## Worked example

The user pastes two runtime results for the Harbor Bikes shop site, one from October 20 and one from October 27, and asks what changed. Claude calls `compare_consent_observations` with the first as `baseline` and the second as `current`. The tool reports Hotjar before consent as no longer observed, the Accept All phase as `control_not_found` in the current run, and the runs as not fully comparable. Claude reports the before-consent change, says that it does not verify the fix, and lists Accept All as unresolved, not as clean.
