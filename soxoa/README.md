# Soxoa for Claude

Soxoa helps a business owner find the work that stalls when they are not there, and turn the unwritten rules behind it into something a team can follow. Start with a public company homepage or one sentence about what keeps landing on your desk. Soxoa ranks three likely bottlenecks, tests one decision against four scenarios, compares how your team would answer the same cases, and drafts a procedure.

This plugin connects Claude to Soxoa's server and adds nine skills that guide each step: finding and sorting bottlenecks, putting your own numbers on one, stress-testing a rule, running a team comparison, writing a memo, planning and checking a small trial, and keeping one approved rule in your Soxoa workspace. Four of the five tools work without an account. Claude asks before anything is created or saved.

## What it connects to

| Item | Detail |
| --- | --- |
| Server | `https://soxoa.com/mcp`, the only address this plugin contacts |
| Sign-in | Not needed for four of the five tools. Saving or testing a workspace rule needs you to sign in to Soxoa when Claude asks. You sign in on Soxoa's own page, never in the chat |
| Data sent | Only what Claude builds from what you type: a public homepage address, one sentence about work that stalls, optional people, weekly hours and hourly cost, a decision title, your four choices, one or two redacted excerpts, and one redacted scenario to test |
| Data returned | Three ranked bottlenecks with fixes and limits, four judgment calls, a draft rule with conflicts and edge cases, a draft procedure, a participant link and a private report link for a team check, a comparison of answers by role, and the result of saving or testing a rule |
| Data kept by Soxoa | A team check is kept for 30 days with its four cases, any owner choices, the workload assumptions and the answers people submit. One approved rule is kept in your workspace after you sign in and confirm it. The stress test does not keep your excerpts |
| Public pages read | When you give a homepage, Soxoa may read that public page. It reads nothing behind a sign-in |
| Charges | None. No tool here takes payment or spends credits |

## Tools

| Tool | What it does | Sign-in | Read-only or write |
| --- | --- | --- | --- |
| `xray_company_bottlenecks` | Ranks three likely bottlenecks from a public homepage or one sentence, with adjustable capacity assumptions, practical fixes and limits on what should stay with a person | Not needed | Read-only |
| `stress_test_decision_rules` | Returns four judgment calls for a decision. Given your four answers or one or two redacted excerpts, returns a draft escalation policy, conflicts, edge cases and project instructions | Not needed | Read-only |
| `create_team_drift_check` | Creates a 30-day team check with four scenarios, an optional owner baseline, a participant link and a private report. It invites nobody | Not needed | Write, creates a stored check |
| `get_team_drift_matrix` | Reads an existing check by its private session ID, compares owner and role answers, estimates rework from your assumptions and suggests rule edits | Not needed | Read-only |
| `check_company_rule` | Saves one approved rule in your connected workspace, replaces the saved rule only with a separate confirmation, or tests a redacted scenario against it | Needed | Write when saving or replacing, read-only when testing |

## Skills

| Skill | Use it when you | Tools |
| --- | --- | --- |
| `process-discovery-interview` | want to find what stalls without you and have no list yet | `xray_company_bottlenecks` |
| `workflow-backlog-triage` | have a list of stuck tasks and want to know where to start | `xray_company_bottlenecks` |
| `automation-roi-estimate` | want an illustrative capacity estimate from your own people, hours and hourly cost | `xray_company_bottlenecks` |
| `decision-stress-test` | want one decision or written rule tested against four cases, with a draft procedure | `stress_test_decision_rules` |
| `team-decision-check` | want teammates to answer the same cases, or want to read their answers by role | `create_team_drift_check`, `get_team_drift_matrix` |
| `save-company-rule` | want one approved rule kept in your workspace, replaced, or tested against a case | `check_company_rule` |
| `automation-business-case` | need a one-page memo for a partner or manager, written by Claude from the results | `xray_company_bottlenecks`, `stress_test_decision_rules` |
| `draft-workflow-pilot` | want a step-by-step trial plan for one rule, written by Claude from a stress test | `stress_test_decision_rules` |
| `pilot-scoping-checklist` | want a readiness check before handing a decision to the team | `xray_company_bottlenecks` |

The memo, the trial plan and the readiness check are written by Claude. Soxoa has no tool that returns them, and each skill says so in its output.

## Signing in

You can use the x-ray, the stress test and the team check without an account. Claude does not ask you to sign in for them.

Sign-in is needed only when you ask to save a rule to your Soxoa workspace, replace the saved rule, or test a case against it. At that point Claude shows a Soxoa sign-in step, and you approve the connection on Soxoa's page. The plugin holds no private details of yours, and Claude never asks you to type sign-in details into the chat.

## Example prompts

1. "Review my website for work that might stall if I took two weeks off."
   Uses `xray_company_bottlenecks` with your homepage. You get three ranked bottlenecks, a first fix and a human limit for each, and capacity assumptions you can change. No account is asked for.
2. "Every change order lands on my desk. Stress-test the unwritten rules my team uses for approvals."
   Uses `stress_test_decision_rules` twice: once to get four cases, then again with your four choices, asked one at a time. You get a draft rule, open conflicts, edge cases and a draft procedure to copy. Nothing is saved.
3. "Build a short leadership exercise to see where my team makes a different call than I do."
   Claude explains what a team check stores and who can open its links, and asks first. After your yes it uses `create_team_drift_check` and gives you an invitation with the participant link, and separately your private report link and session ID. Nothing is sent to anyone.
4. "Show the decision matrix for the check we created. Which case did Ops answer differently?"
   Uses `get_team_drift_matrix` with your private session ID. You get a case-by-case comparison by role, an illustrative rework estimate with its assumptions, and suggested rule edits.
5. "Save this rule to my workspace, then test a 12 percent discount with verified margin."
   Claude shows the exact rule text and waits for your yes, then asks you to sign in. It uses `check_company_rule` to save, and again to test the case. You see the saved rule and where the case would be routed. No discount is issued and nothing is sent.

## Limits and boundaries

- Results are hypotheses and illustrative estimates. They are not measured losses, savings, forecasts, quotes or professional advice.
- The x-ray reads at most a public homepage and the sentence you give. It has no access to your records, staff or systems.
- Claude never infers your choices in the four cases. It asks.
- Creating a team check needs your yes each time, because it stores a session and returns links other people can open.
- The invitation and the private report are always kept apart. Anyone with the full participant link can answer. Anyone with the full report link can read the answers and manage the report. Answers are grouped by role and may be recognizable in a small team.
- The plugin never invites, emails or messages anyone. You send the invitation yourself.
- Saving a rule needs your yes to the exact rule text. Replacing a saved rule needs a second, separate yes. The workspace holds one rule.
- Testing a case against a saved rule decides nothing and changes nothing outside Soxoa.
- A report can be read only with the private session ID from your own check. Claude will not look for other people's reports.
- Leave names, customer details and private details out of sentences, excerpts and scenarios. Claude removes them before sending and tells you.

## Troubleshooting

- **Claude says the Soxoa tools are not available.** Connect the Soxoa connector in your Claude client, then ask again.
- **Saving a rule asks you to sign in.** That is expected. It is the only step that needs an account. The other tools keep working without one.
- **The team comparison cannot find your check.** Give Claude the private session ID from when the check was created, not the participant link. Checks last 30 days.
- **A number is refused.** People must be from 1 to 150, weekly hours per person from half an hour to 60, and hourly cost from 10 to 500 USD. Give a corrected value and Claude will run it again.

## Privacy, terms, support

- Privacy: https://soxoa.com/privacy
- Terms: https://soxoa.com/terms
- Support: https://soxoa.com/support
- Guide: https://soxoa.com/mcp-guide

## License

MIT. See the LICENSE file in this folder.
