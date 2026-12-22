---
name: project-status
description: Use when the user wants an overview of their Portravo account or projects, for example "show my Portravo projects", "which estimates are still in review", "what did I work on this week", "which projects are priced and ready to export", "find the Oak Lane project", "which takeoffs failed", or "which Portravo account am I connected as". Lists every project in the connected account across pages and groups them by status with next steps and links.
---

# Portravo project status across the account

This skill answers "where do my estimates stand?" using `get_profile` and `list_projects`. It is read-only and uses no credits.

## When not to use this skill

- The user wants detail on one project's quantities: use the review-takeoff skill.
- The user wants to start a new project: use the start-plan-takeoff skill.
- The user wants a workbook or a CSV: use the export-reviewed-estimate or accounting-export skill.
- The user has no account and wants to see what Portravo does: use the bid-scope-scan or sample-takeoff-and-guides skill.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. Listing projects needs the user's Portravo account, because the projects are theirs.

Without the connection you cannot see their projects. Do not list or guess project names. They can also see every project in Portravo after signing in.

## Inputs

No required inputs. Optional filters the user may give, applied after fetching:

- Status ("only the ones in review")
- A project name or address ("Oak Lane")
- Time ("updated this week"), compared against each project's last update

`list_projects` takes one optional argument, `offset`. It returns 50 projects per page and a `nextOffset` for the next page, which is empty on the last page.

## Workflow

1. If the user asked which account is connected, or the answer depends on it, call `get_profile` with no arguments. Show the account's name and email only.
2. Call `list_projects` with no arguments for the first page.
3. While `nextOffset` is not empty, call `list_projects` with `offset` set to that value. If the user only wants a recent snapshot and the account has many pages, you may stop after the first page and say how you limited it.
4. Apply the user's filters. Group by status.
5. Present with the template below. Offer the next useful step for the group they care about.

Paging details, finding one project, and how to apply filters are in `references/paging-and-filters.md`.

If the sign-in has expired, ask the user to reconnect Portravo and sign in again, then retry. An empty list is a valid answer. Do not create a project to fill it.

## Reading the output

Each project comes back with its id, its name, an address when one was given, a status, a pricing market code when one was chosen, and the time it last changed. Each project has a project page in Portravo, the same page other tools return as `reviewUrl`.

What each status means and the next step to offer:

| Status | Meaning | Next step to offer |
| --- | --- | --- |
| `draft` | Created. No takeoff has run yet. May or may not have a plan attached. | Attach a plan and run the takeoff with the start-plan-takeoff skill. |
| `extracting` | The AI takeoff is running. | Check progress with `get_takeoff_status` for that project if the user asks. |
| `failed` | The last takeoff run failed. Its credit reservation was refunded. | Open the project in Portravo. A new run needs a fresh preflight quote and the user's yes. |
| `review` | Takeoff done. Lines need estimator review and pricing. | Summarize it with the review-takeoff skill, or walk the queue with the fix-takeoff-lines skill. |
| `priced` | Estimate priced. | Try the Excel export or the accounting CSV. |
| `final` | Estimate marked final. | Try the Excel export or the accounting CSV. |

A priced or final project usually exports, but the export tool makes the final check.

## Output template

```
Portravo account: <account name> (<account email>)
<total> projects

In review (<number of projects>)
- <project name>, <address or market>: updated <date>. <project page link>

Priced or final (<number of projects>)
- <project name>, <address or market>: updated <date>. <project page link>

Draft (<number of projects>)
- <project name>: updated <date>. <project page link>

Running or failed (<number of projects>)
- <project name>: <status>, updated <date>. <project page link>

Next: <one suggestion tied to what they asked>
```

Show the account line only if `get_profile` was called. Show dates in plain form (for example "Oct 17"). Order each group by last update, newest first. If a group has more than 10 projects, show the 10 newest and the count of the rest. Leave out empty groups.

## Guardrails

- Show only what the tools returned. Do not infer budgets, bid dates or clients.
- Do not call `get_takeoff` on every project to enrich the list unless the user asks for detail on specific ones.
- The connection sees only the signed-in account's projects. If a project the user expects is missing, say it is not in this account and suggest checking that they signed in with the right Portravo account.
- This skill changes nothing and creates nothing.

## Worked example

The user writes: "Which of my Portravo estimates are still in review?"

`list_projects` with no arguments returns three projects and no next page: Riverside workshop in `review`, updated Oct 17, in the Sacramento market; Oak Lane duplex, `priced`, updated Oct 15; and Garage addition, a `draft`, updated Oct 12.

Reply:

```
1 project is in review:
- Riverside workshop (Sacramento): updated Oct 17. <project page link>

Also: Oak Lane duplex is priced, and Garage addition is still a draft.
Want me to summarize what needs review on Riverside workshop?
```
