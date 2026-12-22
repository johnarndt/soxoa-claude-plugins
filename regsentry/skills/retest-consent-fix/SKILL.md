---
name: retest-consent-fix
description: Use when the user has deployed a consent or tracker fix and wants the live site checked again against an earlier result, for example "retest my site against this morning's check", "we shipped the banner fix, run it again and show what changed", "did the tracking attempts stop on staging?", or "verify the fix after deploy". Reruns the three-phase browser check on the same public site and shows changes against the supplied baseline.
---

# Retest a site after a consent fix

This skill reruns RegSentry's three-phase browser check on a site and compares it with a baseline the user already has. It uses `verify_post_deploy_consent_fix`. The tool visits the live site, so it needs the user's authorization every time.

RegSentry gives technical evidence only. A quiet retest is never a compliance certification, legal advice or proof that a fix is complete.

## When not to use this skill

- The user holds two earlier results and does not want the site visited again: use `compare-consent-runs`.
- There is no earlier runtime result at all: use `runtime-consent-check` to take the first one. A retest needs a baseline.
- The user wants the finding written up for a developer: use `consent-fix-ticket`.
- The user wants the fix deployed or the site changed. No RegSentry tool changes a website.

## If the RegSentry tools are not available

Ask them to connect the RegSentry connector in their Claude client. No sign-in is needed. Without the tools, do not describe what the site does now.

## Inputs to gather

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| The site to retest | `domain` | Public domain only, 3 to 300 characters, with no path and no query. It must be the same site as the baseline. |
| The earlier runtime result | `baseline` | The result of an earlier runtime check, passed exactly as it was returned. If it is not in this conversation, ask the user to paste it. |
| Their statement that they own the site or are authorized to test it | `authorizationAcknowledged` | Set it to true only after the user says so for this site in this conversation. |
| Whether they want a link to pass on | `share` | Leave it out unless the user asks for a link. |

Never rebuild a baseline from memory, from a summary or from a report. If the user has no baseline, say so and offer a fresh runtime check as the new starting point.

## Workflow

1. **Confirm authorization.** Ask the user to say they own the site or are authorized to test it. A site they named earlier for another purpose does not count. Do not assume permission to inspect someone else's site.
2. **Say what the retest does.** It loads the public homepage in three temporary browser sessions: before consent, after Reject All and after Accept All. It blocks requests other than GET and signs in nowhere. The page's own code and its consent controls may still make public GET requests, which can have effects on other services. Wait for a clear yes.
3. **Run the retest.** Call `verify_post_deploy_consent_fix` with `domain`, the `baseline` unchanged, and `authorizationAcknowledged` set to true.
4. **Report phase by phase.** For each phase, say whether it could be compared, and which tracker attempts are newly observed, no longer observed, or still present. List every phase with a missing control or an incomplete run under "Still open".
5. **Keep the new result unchanged.** It can serve as the next baseline, and `export-consent-report` can format it as a dated record.
6. **Offer the next step.** For trackers still observed too early, offer `consent-fix-ticket` or the playbook in `consent-evidence-review`.

## Share links

If the user asks for a link, explain first that anyone with the complete link can read the standardized evidence counts, dates and vendor names, and that it leaves out the domain, tag ids and full request addresses. Set `share` to true only after a clear yes to that link. Give the link exactly as returned.

## Reading the results

- A phase is `observed`, `control_not_found` or `incomplete`. Only an observed phase can be compared.
- `control_not_found` means the exact Reject All or Accept All button was not found, so that phase was not tested.
- A timeout, a blocked resource or an error leaves the result open. A failed retest is never a pass.
- "No longer observed" means no attempt was seen in a short window on one visit. It does not show what caused the change and does not verify the fix.
- The inspector limits what the page may load, which can stop some sites or banners from working normally. Say so when a phase is incomplete.

Output template:

```
Retest of <site domain>
Baseline taken: <date of the baseline>
Retest taken: <date of the retest>

Before consent: <compared or not compared> - <changes>
After Reject All: <compared or not compared> - <changes>
After Accept All: <compared or not compared> - <changes>

Still open
- <phases that did not complete, with the reason given>

What this shows: request attempts seen in a short window on one visit.
What it does not show: that data was received, that the fix is complete, or that the site meets any law.
```

## Guardrails

- Never call `verify_post_deploy_consent_fix` without the user's statement of ownership or authorization for that exact site, in this conversation.
- Never report a phase that did not complete as clean, fixed or passing.
- Never say a fix is verified, certified or compliant. Say what was and was not observed.
- Never edit, merge or reconstruct a baseline, and never retest a different site against it.
- Never set `share` without a yes to that link.
- The tool does not deploy anything and does not change the site.

## Worked example

The user writes: "We moved Hotjar behind the banner on the Harbor Bikes shop site. I own the site. Retest it against this morning's check." The morning result is in the conversation.

Claude explains that the retest loads the homepage in three temporary browser sessions and that the page may make public GET requests, and the user says to go ahead. Claude calls `verify_post_deploy_consent_fix` with the domain, the morning result as `baseline`, and `authorizationAcknowledged` set to true. The result shows Hotjar no longer observed before consent, and the Accept All phase as `control_not_found`. Claude reports the before-consent change, says that one quiet visit does not verify the fix, and lists Accept All under "Still open" as not tested. It offers to export the new result as a dated report.
