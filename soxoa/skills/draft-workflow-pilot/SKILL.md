---
name: draft-workflow-pilot
description: Use when the user wants a concrete plan for trying one decision rule with their team, for example "draft a pilot plan for change order approvals", "turn this stress test into a step-by-step trial", "what would the first four weeks of using this rule look like", "write the day-one procedure and how we test it", or "plan a trial of the discount rule". Writes a short trial plan from a Soxoa stress-test result, with the procedure, who decides what, test cases, review points and stop conditions.
---

# Draft a pilot plan for one decision rule

This skill writes a trial plan for one rule. Claude writes the plan. No Soxoa tool returns a pilot plan, so it is built from what `stress_test_decision_rules` returned: the draft rule, the four cases, the conflicts, the edge cases and the draft procedure. That tool needs no account.

## When not to use this skill

- No decision has been picked yet: use `process-discovery-interview` or `workflow-backlog-triage`.
- The user wants a readiness check before committing to a trial, with baseline, scope and fallback questions: use `pilot-scoping-checklist`.
- The user wants a memo arguing for the trial: use `automation-business-case`.
- The user wants software built or connected. This plugin plans only. It builds, connects and runs nothing.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tool this skill uses needs no account. Without a stress-test result you can still outline a trial from the user's own rule, but say the cases are not Soxoa's.

## Inputs to gather

- The decision, and the stress-test result for it. If there is none in this conversation, run the stress test first, as described in `decision-stress-test`.
- Which team or role will try the rule first.
- Who reviews exceptions during the trial.
- How long the trial runs. The user chooses.
- What the user wants to see by the end. The user sets the targets.

Ask one question per turn and skip anything already answered.

## Workflow

1. **Get the stress-test result.** If it is missing, call `stress_test_decision_rules` with `bottleneck` to get the four cases, ask the owner each case in turn, then call it again with `answers` holding the four picks in order, or with `artifacts` holding one or two redacted excerpts.
2. **Stop if a conflict is open.** If the result lists an unresolved conflict, the trial cannot start on that point. Say so and ask the owner to decide it, or scope the trial to leave it out.
3. **Write the plan** with the sections in the template below. Use the draft rule and draft procedure in the tool's words. Everything else is your wording from the user's facts.
4. **Turn the cases into tests.** The four cases and each edge case become test cases with the expected route beside them.
5. **Add review points and stop conditions** from what the user said. If they gave none, list them as open questions, not as invented targets.
6. **Offer measurement, and wait.** A team check can show whether the team chooses as the owner does before and after the trial. Offer `team-decision-check`. It creates something teammates will see, so it needs its own yes.

## Reading the result into the plan

- The draft rule is a draft. The plan should say who approves the final wording.
- An edge case with no route is a decision for the owner before day one, not a detail to settle later.
- The stress test checks the rule against its own cases only. The trial is where real cases test it.

## Output template

**Pilot plan: <decision>**

Written by Claude from your Soxoa stress test. Not a tool result.

1. Scope: <one decision, one team, what is left out>
2. Rule on trial: <draft rule exactly as returned>
3. Day-one procedure: <procedure as returned, as numbered steps>
4. Who decides what: <role for routine cases, role for exceptions, the owner for the rest>
5. Test cases: <each case with its expected route>
6. Review points: <when, and who attends>
7. What we will look at: <measures the user chose>
8. Stop conditions: <what ends the trial early, and who can call it>
9. Fallback: <how work returns to the old way the same day>
10. Open questions: <conflicts, undecided edge cases, missing facts>

## Guardrails

- Never invent targets, durations, owners or measures.
- Never present the plan as returned by Soxoa.
- Decisions about money above the rule's limit, contracts, staffing and anything regulated stay with a named person.
- Do not name vendors or recommend products.
- Do not create a team check or save a rule as part of this skill.

## Worked example

A contractor has a stress-test result for change order approvals with one edge case: a second change on a job that has already had one. Claude asks who tries the rule first, and he names one project manager's crew for four weeks, with himself reviewing exceptions on Fridays. Claude calls no tool. It writes a ten-part plan with the draft rule and procedure in the tool's words, the four cases and the edge case as tests, the Friday review, and the repeat-change question listed as something he must decide before day one. It then offers a team check as a way to compare answers, and waits.
