# RegSentry for Claude

RegSentry shows which third-party trackers a public website attempts to load, and when: before a visitor makes a consent choice, after Reject All, or after Accept All. You use it on a site you own or are authorized to test.

This plugin connects Claude to RegSentry's eight tools, none of which needs an account, and adds skills that walk Claude through the work: inspect a site, turn the observations into a developer ticket with reproduction steps and a retest plan, check the site again after a fix, compare two checks, and export a dated plain-text report. Every result is a technical observation of what a browser attempted. It is never legal advice, a compliance certification or proof of liability, and a phase that did not complete is reported as inconclusive, never as clean.

## What it connects to

| Item | Detail |
| --- | --- |
| Server | `https://regsentry.com/mcp` (remote, Streamable HTTP). This is the only address the plugin uses. Nothing runs on your computer. |
| Sign-in | None. All eight tools work without an account. |
| What the server does | Three tools visit the site you name. `inspect_site_tracking` makes one bounded GET of the public homepage. `inspect_runtime_consent` and `verify_post_deploy_consent_fix` load that homepage in three temporary browser sessions, block requests other than GET and sign in nowhere. The page's own code and its consent controls may still make public GET requests, which can have effects on other services. The other five tools work only from what you supply and contact no site. |
| Data sent | The public domain, your statement that you own it or are authorized to test it, redacted tracker observations or notes you supply, tracker names, and runtime results returned earlier. |
| Data returned | Tracker references and consent signals in the page, tracker request attempts per phase with dates and limitations, evidence grades, comparisons, ticket and retest text, report text, and playbook steps. |
| Data kept | The tools report that they save nothing, and there is no account to hold a history. Keep a copy of a runtime result if you want to retest against it later. A share link, made only when you ask for one, carries a copy of the standardized findings, and anyone with the full link can read it. |
| Charges | None through this plugin. No tool takes payment. |

## Tools

| Tool | What it does | Sign-in | Type |
| --- | --- | --- | --- |
| `inspect_site_tracking` | Static read of one authorized public homepage: tracker references, consent signals, and what still needs a runtime check. Does not run the page's code. | Not needed | Read-only |
| `inspect_runtime_consent` | Three isolated browser visits (before consent, after Reject All, after Accept All) recording known tracker request attempts. Missing controls and incomplete runs are reported as not tested. | Not needed | Read-only |
| `verify_post_deploy_consent_fix` | Reruns the three-phase browser check on the same site as a baseline you supply and shows what changed and what is still unresolved. Does not deploy anything. | Not needed | Read-only |
| `prepare_consent_ticket` | Turns redacted observations into an engineering ticket and a three-phase retest plan. Contacts no site and files no ticket. | Not needed | Read-only |
| `interpret_consent_evidence` | Grades redacted tracker observations you supply, by consent phase. | Not needed | Read-only |
| `compare_consent_observations` | Compares two runtime results of the same site, phase by phase, without visiting it. | Not needed | Read-only |
| `export_consent_report` | Formats a runtime result as a dated plain-text report with method and limitations. Nothing is published. | Not needed | Read-only |
| `get_remediation_playbook` | Consent-gating steps for a named tracker from RegSentry's maintained playbooks. | Not needed | Read-only |

## Skills

| Skill | When it triggers |
| --- | --- |
| `consent-fix-ticket` | "Draft a developer ticket from these consent observations", "give my developer reproduction steps and a retest plan" |
| `runtime-consent-check` | "Does anything fire before consent?", "test my cookie banner", "what loads after Reject All?" |
| `retest-consent-fix` | "We shipped the fix, retest the site against this morning's check", "did the tracking attempts stop?" |
| `compare-consent-runs` | "Compare these two consent checks", "what changed between last week's result and today's?" |
| `export-consent-report` | "Export that consent check", "give me a dated report of the evidence" |
| `consent-evidence-review` | "What trackers are on my site?", "grade these consent observations", "how do I gate this tracker?" |

## Signing in

No sign-in is needed. Add RegSentry from the Claude plugin directory and the eight tools are ready. Claude will still ask you to say that you own a site or are authorized to test it before it inspects that site.

## Example prompts

- "Compare these before-consent and Reject All observations and draft a developer ticket: an analytics request was attempted before consent on Tuesday, and Reject All was unavailable."
  Uses `prepare_consent_ticket`. Expected: a ticket with what was observed, reproduction steps, a suggested change and a three-phase retest plan. The Reject All phase stays marked as not tested. Claude then offers a retest after the fix and a dated report.
- "I own example.com. Scan it for tracking requests before consent and after Reject All."
  Uses `inspect_runtime_consent` after you confirm the three browser visits. Expected: request attempts for each phase with the time of the check. A phase with no matching button or an unfinished run is listed as not tested.
- "We deployed the banner fix. Retest example.com against this morning's result. I am authorized to test it."
  Uses `verify_post_deploy_consent_fix` with the morning result as the baseline. Expected: what is newly observed, no longer observed or unchanged in each phase, and which phases could not be compared. Claude does not call the fix verified.
- "Export that result as a report."
  Uses `export_consent_report`. Expected: plain report text with the date, method, phase results and limitations, which you can save.
- "What trackers does the homepage of example.com reference? It is my site."
  Uses `inspect_site_tracking`. Expected: tracker references and consent signals found in the page, with a note that timing needs the runtime check.
- "Grade these observations, then give me the playbook for gating Hotjar behind consent."
  Uses `interpret_consent_evidence` and `get_remediation_playbook`. Expected: a grade per phase from your data only, then gating steps for the site owner.
- "Compare last week's result with today's without visiting the site."
  Uses `compare_consent_observations`. Expected: changes by phase and tracker, with unresolved phases listed separately.

## Limits and boundaries

- Inspect only sites you own or are authorized to test. Claude asks you to say so before every live inspection, and does not inspect private or internal addresses.
- Before a browser check, Claude tells you that the page may make public GET requests and waits for your yes.
- A static inspection shows what the page references. It does not show when a tracker fires. Claude runs the runtime check before saying anything about timing.
- A phase that did not complete, because a button was not found, the run timed out or a resource was blocked, stays inconclusive. Claude never reports it as clean.
- Runtime results are request attempts seen in a short window on one visit. They are not proof that data was received, of a violation, or of compliance. A tracker no longer observed after a change is not a verified fix.
- Share links are made only when you ask. Claude tells you first that anyone with the full link can read the copy it carries.
- Claude does not change your website, deploy a fix, file a ticket in your issue tracker, contact a vendor or send anything to anyone.
- No ongoing monitoring: each check runs once, when you ask.
- Nothing here is legal advice or a compliance certification.

## Troubleshooting

- **A phase says the control was not found.** RegSentry looks for an exact Reject All or Accept All button. If your banner words it differently or hides the choice behind a second screen, that phase is not tested. Treat it as open and check it by hand.
- **A run is incomplete or times out.** The inspector limits what a page may load, which can stop some sites or banners from working. Try again later; if it repeats, report the phase as inconclusive.
- **The site is refused.** Give the public domain only, with no path and no query. Sites behind a sign-in or on a private network cannot be inspected.
- **Claude asks for an earlier result.** Nothing is saved between conversations. Paste the earlier runtime result exactly as it was returned, or run a new check to start from.

## Privacy, terms, support

- Website: https://regsentry.com
- Guide: https://regsentry.com/mcp-guide
- Privacy: https://regsentry.com/privacy
- Terms: https://regsentry.com/terms
- Support: https://regsentry.com/support

## License

MIT. Copyright (c) 2026 Soxoa LLC. The full text is in the LICENSE file in this folder.
