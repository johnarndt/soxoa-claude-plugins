---
name: workflow-backlog-triage
description: Use when the user already has a list of stuck tasks, recurring decisions or manual processes and wants to know which to fix first, for example "which of these should we fix first", "rank these five things that keep landing on my desk", "prioritize this backlog of stuck work", "which of these can be a written rule and which need me", or a pasted list of tasks. Ranks the top three with the Soxoa x-ray and sorts every item on the list into rule-ready, needs a person, or needs more discovery.
---

# Sort a backlog of stuck work

This skill takes a list the user already has and answers one question: where to start. It uses `xray_company_bottlenecks`, which needs no account, to rank the three most likely bottlenecks, then places every item from the user's list against that ranking.

## When not to use this skill

- The user has no list and wants help finding what stalls: use `process-discovery-interview`.
- The user has one decision in mind and wants it tested: use `decision-stress-test`.
- The user wants hours or capacity figures for one bottleneck: use `automation-roi-estimate`.
- The user wants a written case for a manager: use `automation-business-case`.

## If the Soxoa tools are not available

Ask them to connect the Soxoa connector in their Claude client and sign in when asked. The tool this skill uses needs no account. Without it you can still restate the list and ask which item costs the owner the most time, but do not present a ranking as Soxoa's.

## Inputs to gather

- The list itself, in the user's words. Two to about twelve items works well.
- Optionally the public company homepage.
- Optionally people, hours per person per week and loaded hourly cost in USD, only if the user states them.

Do not ask the user to rate each item. The tool does not take ratings.

## Workflow

1. **Restate the list** as short numbered lines, with people replaced by roles and customer names removed.
2. **Write one sentence** of up to 480 characters that covers what stalls across the list. Show it to the user and ask whether it is fair. This sentence is what the tool reads, so the user should recognise it.
3. **Run the x-ray.** Call `xray_company_bottlenecks` with `pain_point` set to that sentence. Add `website_url` if the user gave a homepage, and `staff`, `hours` and `rate` only if they stated them.
4. **Match the list to the result.** For each of the three ranked bottlenecks, name the items on the user's list that belong to it. Items that match none of the three are listed as "not ranked by the tool". Do not give them a rank of your own.
5. **Sort every item into one of three groups.** Rule-ready means the tool's fix is a written rule or procedure someone else can follow. Needs a person means the tool's human review limit covers it. Needs more discovery means there is too little information to say. Tell the user that this sorting is your reading of the tool's fixes and limits, not a score from Soxoa.
6. **Recommend one starting point,** normally the top-ranked bottleneck that has a rule-ready item, and say why in one sentence.
7. **Offer the next step.** Offer `decision-stress-test` for the chosen item. Do not start it without a yes.

If the list covers clearly unrelated areas, such as billing and site scheduling, you may run the x-ray once for each area with its own sentence. Say that ranks from separate runs cannot be compared with each other.

## Reading the result

- The tool ranks three bottlenecks. It does not score a list item by item, so a long list will always have unranked items.
- Capacity figures rest on assumptions and can overlap. Never total them.
- A rank is a hypothesis from a sentence and, at most, a public homepage. It is not a measurement.

## Output template

**Where to start**

Start with: <item>, because <one reason from the tool result>

| Item from your list | Ranked bottleneck it belongs to | Group | Why |
| --- | --- | --- | --- |
| <item> | <first, second, third, or not ranked by the tool> | <rule-ready, needs a person, or needs more discovery> | <fix or limit from the tool> |

Assumptions used: <people, hours and hourly cost, each marked as yours or the tool's starting value>

Still unknown: <what would change the order>

## Guardrails

- Never invent ratings, hours or costs to make the list rankable.
- Never present your sorting as a tool result.
- Never promise savings.
- Money approvals, contracts, staffing decisions and anything regulated stay in the needs a person group unless the user says otherwise, and then the user owns that call.
- This skill needs no account. Do not ask for one.

## Worked example

An agency owner pastes six items: discount approvals, scope changes, overdue invoices, client complaints, holiday scheduling and a weekly report. Claude restates them, writes one sentence about approvals and exceptions waiting for the owner, and the owner agrees it is fair. Claude calls `xray_company_bottlenecks` with that sentence. The tool ranks discounts first, scope changes second and overdue invoices third. Claude matches those three items, marks the other three as not ranked by the tool, sorts discounts and overdue invoices as rule-ready and scope changes as needs a person, and recommends starting with discounts. It offers to test the discount rule against four scenarios.
