---
name: automation-business-case
description: Use when the user needs a written case for fixing a bottleneck to show an owner, manager, partner or board, for example "write a business case for fixing our change order approvals", "make a one-page memo for my partner", "put the case for writing this rule down in writing", "help me justify the time to fix this", or "summarize the x-ray and stress test for my boss". Writes a one-page memo from Soxoa x-ray and stress-test results already gathered, with every assumption and open question shown.
---

# Write a one-page case for fixing a bottleneck

This skill writes a memo. Claude writes it. No Soxoa tool returns a business case, so the memo is built from results the tools did return: the ranked bottlenecks and capacity estimate from `xray_company_bottlenecks`, and the draft rule, conflicts and edge cases from `stress_test_decision_rules`. Both tools need no account.

## When not to use this skill

- The user wants only the numbers: use `automation-roi-estimate`.
- The user wants a plan for trying the fix: use `draft-workflow-pilot`.
- The user wants a readiness checklist: use `pilot-scoping-checklist`.
- The user wants a quote, a forecast or financial advice. Say that this memo is none of those.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tools this skill uses need no account. Without results from the tools you may still write a memo from the user's own facts, but say on the page that no Soxoa analysis is behind it.

## Inputs to gather

- Who will read the memo and what they need to decide.
- Which bottleneck the memo is about.
- An x-ray result. If none is in this conversation, gather what `process-discovery-interview` gathers and run the x-ray.
- A stress-test result, if the memo proposes a rule. If none is in this conversation, offer to run `decision-stress-test`. The memo can go ahead without it, with the gap stated.
- Any cost or time figure for the fix, only if the user supplies it.

## Workflow

1. **Check what is already in the conversation.** Reuse results from earlier in this conversation. Do not rerun a tool just to refresh an unchanged result.
2. **Fill the gaps with the tools.** Call `xray_company_bottlenecks` with the user's sentence or homepage and any stated numbers. If the memo proposes a rule and the user agrees, call `stress_test_decision_rules` for the four cases and collect the owner's real answers, one case at a time.
3. **Write the memo** using `references/memo-template.md`. Keep it to one page.
4. **Mark every line by source:** from the user, from Soxoa's x-ray, from Soxoa's stress test, or your own wording.
5. **End with a recommendation and its conditions,** including what would change your mind.
6. **Offer a next step:** a pilot plan with `draft-workflow-pilot`.

## Reading the results into the memo

- A capacity estimate is capacity, not cash. Write it that way.
- Estimates for the three bottlenecks overlap. Quote only the one the memo is about.
- An open conflict from the stress test is a reason to decide the rule first. Put it under open questions, not under benefits.
- Best and worst cases appear only if the user gave the alternate numbers and you reran the x-ray with them.

## Output template

Follow `references/memo-template.md`. In short:

**Case for fixing <bottleneck>**

For: <reader>. Decision needed: <decision>

Recommendation: <go ahead, try it small first, or not yet>, because <one reason>

What stalls today: <two sentences>

What we would change: <the first fix, and the draft rule if there is one>

Illustrative capacity: <estimate as returned>, assuming <people>, <hours>, <hourly cost in USD>

What stays with a person: <limits from the tool>

Open questions: <conflicts, edge cases, missing facts>

Next step: <one step, an owner, a date the user gives>

## Guardrails

- No number appears in the memo that the user or a tool did not supply.
- Never write guaranteed, will save, or return on investment as a claim.
- Never hide an open conflict to make the case stronger. A memo may recommend not going ahead.
- Do not name vendors or other products.
- Nothing is saved or shared by this skill.

## Worked example

A construction owner wants a page for her business partner about change order approvals. An x-ray earlier in the conversation ranked change orders first with a capacity estimate built on her numbers, and a stress test produced a draft rule with one edge case about repeat changes on the same job. Claude calls no tool. It writes the memo from those results, quotes the single capacity estimate with her three assumptions, lists the repeat-change edge case as an open question, recommends trying the rule on one crew for four weeks, and marks each line by where it came from.
