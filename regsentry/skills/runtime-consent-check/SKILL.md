---
name: runtime-consent-check
description: Use when the user wants to know which trackers fire before consent or after rejecting cookies on a site they own or are authorized to test, for example "does anything fire before consent on the Harbor Bikes shop site?", "test my cookie banner", "what loads after I click reject all?", or "scan my website for tracking requests before consent and after Reject All". Runs RegSentry's three-phase browser observation and reports request attempts phase by phase.
---

# Runtime consent check

This skill observes what a site attempts to load in a real browser, in three separate visits: before any consent choice, after Reject All, and after Accept All. It uses `inspect_runtime_consent`. This is the check that can support a statement about when a tracker fires.

RegSentry gives technical evidence only. A result is never legal advice, a compliance certification or proof of liability.

## When not to use this skill

- The user only wants to know which trackers the page references: `consent-evidence-review` is quicker and loads the page once.
- A fix was deployed and an earlier result exists: use `retest-consent-fix`.
- The user already has observations and wants a ticket: use `consent-fix-ticket`.
- The site is behind a sign-in, on a private network, or is not the user's to test. The tool inspects public homepages only.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools, do not describe what a site does at runtime.

## Inputs to gather

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| The site | `domain` | Public domain only, 3 to 300 characters, no path and no query. |
| Their statement that they own the site or are authorized to test it | `authorizationAcknowledged` | Set it to true only after the user says so for this site in this conversation. |
| Whether they want a link to pass on | `share` | Leave it out unless the user asks for a link. |

## Workflow

1. **Confirm authorization.** Ask the user to say they own the site or are authorized to test it. Do not assume permission to inspect someone else's site.
2. **Say what the check does.** It loads the public homepage in three temporary browser sessions. It blocks requests other than GET and signs in nowhere. The page's own code and its consent controls may still make public GET requests, which can have effects on other services. Wait for a clear yes.
3. **Run the check.** Call `inspect_runtime_consent` with the bare `domain` and `authorizationAcknowledged` set to true.
4. **Report phase by phase.** Give each phase its status and its tracker request attempts, with the time of the observation and the limitations the tool lists.
5. **Keep the result unchanged.** The comparison, retest and report tools need it exactly as returned. Tell the user to keep a copy if they will retest in a later conversation, because nothing is saved for them.
6. **Offer the next step.** `consent-fix-ticket` for a developer ticket, `export-consent-report` for a dated record, `retest-consent-fix` after a fix, or the playbook in `consent-evidence-review` for a tracker seen too early.

## Share links

If the user asks for a link, explain first that anyone with the complete link can read the standardized evidence counts, dates and vendor names, and that it leaves out the domain, tag ids and full request addresses. Set `share` to true only after a clear yes to that link. Give the link exactly as returned.

## Reading the results

- `observed`: the phase ran. Its tracker list, even an empty one, covers known trackers in a short window on one visit.
- `control_not_found`: the exact Reject All or Accept All button was not found. That phase was not tested.
- `incomplete`: the phase did not finish, for example a timeout or a blocked resource. That phase was not tested.
- A request attempt means the browser tried to send a request to a known tracker. It does not prove the vendor received data.
- A tracker absent from an observed phase was not seen in that window. Unknown trackers and blocked traffic remain gaps.
- The inspector limits what the page may load, which can stop some sites or banners from working normally.

Output template:

```
Runtime consent check of <site domain>
Observed: <date and time of the check>

Before consent: <status> - <trackers and attempt counts, or "none observed">
After Reject All: <status> - <trackers and attempt counts, or "not tested: reason">
After Accept All: <status> - <trackers and attempt counts, or "not tested: reason">

Not tested or inconclusive
- <each phase that did not complete, with the reason given>

Limitations: <as the tool lists them>
These are request attempts seen in a short window, not proof of data transfer and not a compliance finding.
```

## Guardrails

- Never call `inspect_runtime_consent` without the user's statement of ownership or authorization for that exact site, in this conversation.
- Never report a phase with a missing control or an incomplete run as clean or passing. It stays inconclusive.
- Never assume a button was clicked or a tracker count before the tool reports it.
- Never edit the returned result.
- Never set `share` without a yes to that link.
- Never describe a result as legal advice, a compliance certification or proof of a violation.

## Worked example

The user writes: "Scan the Harbor Bikes shop site for tracking requests before consent and after Reject All. It is my company's site and I am authorized to test it." Claude explains the three browser sessions and the possible public GET requests, and the user says to go ahead. Claude calls `inspect_runtime_consent` with the domain and `authorizationAcknowledged` set to true. The result shows one analytics tracker with two attempts before consent, the Reject All phase as `control_not_found`, and the Accept All phase observed. Claude reports the before-consent attempts, states that Reject All was not tested because no exact button was found, and does not say the site is clean after rejection. It offers a developer ticket and a dated report.
