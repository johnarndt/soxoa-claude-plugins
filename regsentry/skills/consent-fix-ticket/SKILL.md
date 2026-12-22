---
name: consent-fix-ticket
description: Use when the user wants consent or tracker observations turned into something a developer can act on, for example "draft a developer ticket from these consent observations", "write up the Hotjar before-consent finding for my engineer", "give my developer reproduction steps for the tracker that fires after Reject All", or "turn that consent check into a ticket with a retest plan". Prepares an engineering ticket with reproduction steps and a three-phase retest plan from redacted observations, then offers the retest and a dated report.
---

# Turn consent observations into a developer ticket

This skill takes observations about tracker request attempts (before consent, after Reject All, after Accept All) and produces a ticket an engineer can pick up: what was observed, how to reproduce it, what to change, and how to retest. It uses `prepare_consent_ticket`, and then offers `verify_post_deploy_consent_fix` for the retest and `export_consent_report` for a dated record.

RegSentry gives technical evidence only. A ticket is never legal advice, a compliance certification or proof of liability.

## When not to use this skill

- The user has no observations yet and wants the site checked: use `runtime-consent-check` first, then come back here.
- The user only wants a grade of observations, or the gating steps for one tracker: use `consent-evidence-review`.
- The user already deployed a fix and wants to know what changed: use `retest-consent-fix`, or `compare-consent-runs` if they hold two earlier results.
- The user wants the ticket filed in their issue tracker or sent to someone. No RegSentry tool does that. Give them the text to paste.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools you can still help the user organize their notes by phase, but do not present that as a RegSentry ticket.

## Inputs to gather

Ask only for what is missing. Never invent an observation, a date or a tracker.

| Ask the user for | Where it goes | Rules |
| --- | --- | --- |
| The observations | `text` on `prepare_consent_ticket` | Required. Plain words or the redacted result of an earlier runtime check, at most 26,000 characters. |
| The phase of each observation | inside the text | Before consent, after Reject All, or after Accept All. If the user does not know, say so in the text. |
| When it was observed | inside the text | The date the user gives. Do not guess one. |
| Phases that were not tested | inside the text | For example "Reject All was unavailable". Keep these in. |
| Whether they want a link to pass on | `share` on `prepare_consent_ticket` | Leave it out unless the user asks for a link. See "Share links". |

Before sending, remove personal identifiers, sign-in details, visitor ids, consent strings, query strings, private page addresses and private records from the text. Tracker names, phases, dates and counts are enough.

This tool makes no network requests, so it needs no authorization to inspect a site. Any live check before or after it does.

## Workflow

1. **Collect the observations.** Use what the user pasted or the result of a runtime check from this conversation. If they came from a static inspection only, say that a static read cannot show when a tracker fires, and offer `runtime-consent-check` before writing a ticket that claims timing.
2. **Write the redacted summary.** One short passage that names each tracker, its phase, the date, and every phase that was missing, blocked or incomplete.
3. **Prepare the ticket.** Call `prepare_consent_ticket` with `text` set to that summary. Do not set `share`.
4. **Present the ticket.** Show the ticket and the three-phase retest plan as returned, using the template below. Keep every incomplete phase marked as open.
5. **Offer the retest.** After the developer deploys a fix, `retest-consent-fix` reruns the check with `verify_post_deploy_consent_fix`. It needs a runtime result from before the fix as its baseline, and the user's statement that they own the site or are authorized to test it.
6. **Offer the export.** If a runtime result exists in this conversation, `export-consent-report` formats it with `export_consent_report` as a dated plain-text report to attach to the ticket. If the user only has plain-text notes, say that the report needs a runtime result, and that the ticket text itself is what they can pass on.

## Share links

`prepare_consent_ticket` can return a portable link when `share` is true. The link carries a copy of the ticket draft. Anyone who has the full link can read it, copy it or change their copy, and nothing is sent back to the user. Before setting `share`:

1. Tell the user who can read it: anyone with the full link.
2. Check the text once more for private details.
3. Wait for a clear yes to sharing this ticket. One yes covers one link.

Then give the link exactly as the tool returns it, with its expiry if one is returned. Never send the link to anyone yourself.

## Reading the results

- The ticket describes observed request attempts. An attempt is not proof that data was received by a vendor.
- The retest plan has one step per phase. A phase the user could not test stays in the plan as untested.
- The ticket is a draft that lives in this conversation unless the user asks for a link.
- Nothing is submitted to an issue tracker and no site is contacted.

Output template:

```
Developer ticket: <short title>
Site: <site domain>
Observed on: <date the user gave>

What was observed
- Before consent: <trackers and counts, or "not tested">
- After Reject All: <trackers and counts, or "not tested: reason">
- After Accept All: <trackers and counts, or "not tested: reason">

Steps to reproduce
1. <step>
2. <step>

Suggested change
- <what the developer should gate or move>

Retest plan
- Before consent: <what to check>
- After Reject All: <what to check>
- After Accept All: <what to check>

Still open
- <phases or trackers that stay inconclusive>

This is a technical observation of request attempts, not legal advice or a compliance finding.
```

## Guardrails

- Never report a phase that did not complete as clean. Missing, blocked or incomplete stays inconclusive in the ticket and in the retest plan.
- Never state when a tracker fires on the strength of a static inspection alone.
- Never add trackers, counts, dates or causes the user did not supply.
- Never set `share` without the user's yes to that exact link in this conversation.
- Never file, post or send the ticket. The user decides where it goes.
- Never call the ticket legal advice, a compliance certification or proof of liability, and do not say which law applies.

## Worked example

The user writes: "Prepare a developer ticket from these observations. An analytics request was attempted before consent yesterday on our homepage. Reject All was unavailable."

Claude confirms the date the user means by yesterday, then writes a summary that names the analytics tracker, the before-consent phase, that date, and that the Reject All phase could not be tested. It calls `prepare_consent_ticket` with that summary as `text` and without `share`. It presents the ticket: the before-consent attempt, reproduction steps, the suggested gating change, and a retest plan with three phases. The Reject All and Accept All lines read "not tested", not "clean". Claude then offers two next steps: a runtime check now, with the user's statement that they are authorized to test the site, so that a fix can later be retested against it and exported as a dated report; or the ticket text as it stands.
