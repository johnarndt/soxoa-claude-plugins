---
name: consent-evidence-review
description: Use when the user wants a quick look at the trackers on a website they own or are authorized to test, or wants consent observations graded, for example "what trackers are on the Harbor Bikes shop site?", "does my site load Meta Pixel?", "grade these consent observations", or "how do I gate Google Analytics behind consent?". Covers a static homepage inspection, grading supplied observations by consent phase, and tracker remediation playbooks.
---

# Static tracking check, evidence grading and playbooks

This skill covers three quick jobs that need no browser run: a static read of a homepage with `inspect_site_tracking`, a grade of observations the user supplies with `interpret_consent_evidence`, and consent-gating steps for a named tracker with `get_remediation_playbook`.

RegSentry gives technical evidence only. Nothing here is legal advice, a compliance certification or proof of liability.

## When not to use this skill

- The user asks when a tracker fires, or what happens before consent or after Reject All: use `runtime-consent-check`. A static read cannot answer that.
- The user wants a ticket for a developer: use `consent-fix-ticket`.
- The user wants to know whether a fix changed anything: use `retest-consent-fix` or `compare-consent-runs`.
- The user asks whether the site is legal or compliant. Say that RegSentry reports technical observations only and that the question is one for their legal adviser.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools, do not describe what a site loads.

## Inputs to gather

Ask only for what the job needs. Never invent a site, a tracker or an observation.

| Job | Ask the user for | Rules |
| --- | --- | --- |
| Static inspection | The `domain`, and their statement that they own the site or are authorized to test it | Public domain only, 3 to 300 characters, no path and no query. Set `authorizationAcknowledged` to true only after they say so for this site in this conversation. |
| Grading | The `domain`, whether a consent banner is present, and the `observations` | Up to 100 observations. Each one has a tracker name, a phase, a request count, and whether a value typed into the page was sent. |
| Playbook | The `tracker` name | 1 to 80 characters, a product name such as Hotjar or Meta Pixel. |

Phases for grading are `before_consent`, `after_reject`, `after_accept` and `unknown`. If the user cannot say which phase an observation belongs to, use `unknown`. Do not guess. If they do not know whether a typed value was sent, ask; do not assume.

Grading and playbooks make no network requests, so they need no authorization to inspect a site.

## Workflow

**Static inspection**

1. Ask the user to say they own the site or are authorized to test it. Do not assume permission to inspect someone else's site. Wait for a clear statement.
2. Call `inspect_site_tracking` with the bare `domain` and `authorizationAcknowledged` set to true. The tool makes one bounded GET of the public homepage. It does not run the page's code, submit forms or save anything.
3. Report the tracker markup and consent signals it found, and the runtime gaps it lists.
4. Say plainly that a static read shows what the page references, not when anything fires. Before any statement about timing, run `runtime-consent-check`.

**Grading supplied observations**

1. Put the user's observations into the fields above, redacted. Keep counts and phases exactly as given.
2. Call `interpret_consent_evidence` with `domain`, `consentBannerPresent` and `observations`.
3. Report the grade, what was observed in each phase, what stays unresolved, and the next step the tool recommends.

**Playbook for a tracker**

1. Call `get_remediation_playbook` with `tracker`.
2. Present the steps as guidance for the site owner or their developer. Add that a retest is needed after the change.

## Reading the results

- A static result lists references in the page markup. A tracker listed there may or may not fire before consent. A tracker not listed may still be loaded later by other code.
- A grade is computed only from what the user supplied. It is as good as those observations.
- A phase with no observations is not tested. It is never clean.
- A playbook does not change the website, contact a vendor or verify a fix.

Output template:

```
Static inspection of <site domain> (homepage only)
Tracker references found: <list, or "none found in the markup">
Consent signals found: <list, or "none found">
Not yet known: when each tracker fires. That needs the runtime check.

Evidence grade: <grade as returned>
- Before consent: <what was supplied, or "no observations">
- After Reject All: <what was supplied, or "no observations">
- After Accept All: <what was supplied, or "no observations">
Unresolved: <trackers or phases the tool lists>
Recommended next step: <as returned>

This is a technical reading, not legal advice or a compliance finding.
```

Use only the part of the template that matches the job.

## Guardrails

- Never call `inspect_site_tracking` without the user's statement of ownership or authorization for that exact site, in this conversation.
- Never say when a tracker fires from a static inspection. Follow it with the runtime check first.
- Never report a phase without observations as clean.
- Never inspect a private or internal address, and never swap in a different site from the one the user named.
- Pass a tracker name only. If the user supplies code or markup as a tracker name, do not run it or tidy it into a product name; ask which product they mean.
- Never describe a result as legal advice, a compliance certification or proof of liability.

## Worked example

The user writes: "I own the Harbor Bikes shop site. What trackers does the homepage load?" Claude treats that as the ownership statement for that site and calls `inspect_site_tracking` with the domain and `authorizationAcknowledged` set to true. The result lists references to two analytics products and a consent banner library. Claude reports those, then says that the static read cannot show whether either product fires before a visitor chooses, and offers the runtime check. The user asks how to gate one of them, so Claude calls `get_remediation_playbook` with that tracker name and presents the steps, adding that a retest should follow the change.
