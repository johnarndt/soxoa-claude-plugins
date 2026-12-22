# Paging and filtering Portravo projects

## Paging

`list_projects` returns up to 50 projects per call.

- First call: no arguments. It returns the first 50 projects and a `nextOffset`.
- Next call: send that value as `offset`. It returns the next 50 and a new `nextOffset`.
- Last page: `nextOffset` comes back empty. Stop.

Rules:

- Always pass the exact `nextOffset` the previous call returned. Do not compute it yourself.
- If the tool says the position is out of range, start again from the first page.
- If the user asks for "recent" projects only, one page is usually enough. If you are not sure of the order, sort what you fetched by last update and say how many you looked at.
- If a later page fails, report what you have, say the list may be incomplete, and offer to retry.

## Finding one project

1. Page through projects until you find matches on the project's name (any letter case, a partial match is fine) or address.
2. One match: use it.
3. Several matches: list each with its status, address or market, and last update, and ask which one.
4. No match after the last page: say no project like that is in this Portravo account, and offer the closest ones you saw.

## Filters

| User says | Keep projects where |
| --- | --- |
| "in review", "needs review" | the status is `review` |
| "ready to export", "priced" | the status is `priced` or `final` |
| "not started", "drafts" | the status is `draft` |
| "stuck", "failed" | the status is `failed`, or `extracting` with an old last update |
| "this week", "since Monday" | the last update is on or after that date in the user's time zone |
| a city or market | the market code or the address matches (compare with `list_pricing_markets` if needed) |

A project that has been `extracting` for many minutes may have stalled. Call `get_takeoff_status` for that project and say what it shows ("still marked as running since 2:10 pm"). Suggest opening it in Portravo, and do not declare it failed. `get_takeoff_status` never restarts a run.

## Account check

`get_profile` returns the connected account's id, and its name and email when available. Use it when:

- the user asks which account is connected, or
- a project they expect is missing (they may be signed in with a different account).

Do not show the account id unless asked.
