---
name: check-trades-and-credits
description: Use when the user wants to know what Portravo can take off, what it costs or where it prices, before anything is created or run, for example "which trades does Portravo cover", "how many credits would a plumbing and electrical takeoff need", "check which trades are covered and what a takeoff needs before I run it", "how many credits do I have", "which pricing markets does Portravo support", or "is Phoenix a supported market". Reads trade availability, the credit rule, published prices, the balance and the pricing markets without reserving, starting or buying anything.
---

# Check trades, credits and pricing markets

This skill answers "what would this take?" with `preflight_takeoff` and `list_pricing_markets`. Both are read-only. Neither reserves credits, starts work, buys anything or creates a project.

Both tools work without a Portravo account and show more with one. Without an account they show the trades, the credit rule, the published prices and the standard markets. Signed in, `preflight_takeoff` also shows the existing balance and, for a project, that project's exact credit requirement, and `list_pricing_markets` adds local markets and cost indexes.

## When not to use this skill

- The user wants to create the project or run the takeoff now: use the start-plan-takeoff skill, which runs its own preflight.
- The user wants gaps in a bid excerpt, which needs no credits at all: use the bid-scope-scan skill.
- The user asks about a takeoff that already ran: use the review-takeoff skill.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. The general check needs no account, but the server currently asks for sign-in when the connector is first connected, so the client may ask at connection anyway.

Without the tools, do not state a credit cost, a price or a list of trades from memory.

## Inputs to gather

| Need | Tool argument | Rules |
| --- | --- | --- |
| Trades the user is thinking of (optional) | `trades` | One to nine of: electrical, framing, mechanical, plumbing, landscape, painting, concrete, roofing, drywall, or the whole job. Leave it out to see everything available. |
| A project (optional) | `project_id` | Only for an existing project in the signed-in account. Needs sign-in. |

Send the trades or the project id, never both. Send neither to see what is available.

`list_pricing_markets` takes no arguments.

## Workflow

1. For trades and cost, call `preflight_takeoff` with the `trades` the user named, or with no arguments.
2. Report each trade as the tool reports it: automatic or team-assisted. Do not assume every named trade runs automatically.
3. Report the credit requirement and the published prices exactly as returned. If the tool shows no account is linked, say the balance is not shown without one.
4. If the user asks about their own balance or one project's quote and is not signed in, say that this part needs their Portravo account because it reads their account, and offer to continue once they sign in. For a project, find its id with `list_projects` and call `preflight_takeoff` with the `project_id`.
5. For markets, call `list_pricing_markets`. Match the user's city or state against the list. If nothing matches, say so and show the closest options without choosing one for them.
6. Stop. Do not create a project and do not start a takeoff from this skill.

## Reading the results

- Trades: each is automatic or team-assisted. A team-assisted trade is handled with Portravo's team and does not simply run from the conversation.
- Credit rule: one credit per trade on a project, three for the whole job. `creditsRequired` is the exact number for the selection or project asked about.
- Balance: `existingCreditsAvailable` is the existing balance, and is empty before an account is linked. `accountLinked` says which case applies.
- Published prices: 75 USD per trade on one project and 149 USD for the whole job pay as you go, or plan takeoffs. Quote the figures the tool returns, not these.
- Upload limits and the review link are also returned. Follow the limits the tool gives.
- Markets: each has a code, a name and a state. The code is what a new project takes as its `metro_code`.

## Output template

```
Portravo preflight for <trades asked about>
- <trade>: <automatic or team-assisted, as reported>
- Credits required: <number of credits>
- Your balance: <existing credits, or "not shown until you sign in">
- Published prices: <prices as returned>
Nothing was reserved, started or purchased.
```

For markets:

```
Pricing markets matching <place>
- <market name>, <state> (code <market code>)
```

## Guardrails

- Never state a credit number or a price that did not come from `preflight_takeoff` in this conversation.
- A preflight is not an approval. It never authorizes a run. Starting a takeoff needs the project's own quote and the user's yes to it, in the start-plan-takeoff skill.
- Do not guess a market code and do not pick the nearest city on your own.
- Do not suggest buying credits. If the user asks how, say credits are bought in Portravo by the account owner.

## Worked example

The user writes: "List the trade options and current takeoff credit requirements before I run anything."

Call `preflight_takeoff` with no arguments. Reply with the trades split into automatic and team-assisted as returned, the credit rule, and the published prices. Since no account is linked, say the balance is not shown. End with "Nothing was reserved, started or purchased" and offer to check a specific selection, such as plumbing and electrical together.
