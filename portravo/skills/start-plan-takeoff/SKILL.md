---
name: start-plan-takeoff
description: Use when the user wants to start a new construction takeoff or estimate in Portravo from a plan PDF, for example "do a takeoff from this plan set", "create a Portravo project for the Elm Street remodel", "add these blueprints to Portravo", "run the AI takeoff on this PDF", "count the fixtures and measure the walls on these plans", or "start an estimate in Sacramento". Covers the preflight, choosing a pricing market, creating the project, attaching the first plan PDF, getting explicit approval for the quoted credits, running the takeoff and following its progress until it is verified done.
---

# Start a plan takeoff in Portravo

This skill takes a user from "here is a plan PDF" to a Portravo project with an AI takeoff ready for estimator review. It uses these tools in order: `preflight_takeoff`, `list_pricing_markets`, `create_project`, `attach_plan_pdf`, `preflight_takeoff` again for the project's quote, `run_takeoff`, `get_takeoff_status` until the run is done, and `get_takeoff` to verify the result.

The takeoff produces extracted quantities with confidence scores. It is a starting point for an estimator, never a bid. Line review, line fixes and pricing come afterward, in the fix-takeoff-lines and price-reviewed-estimate skills or on the project page.

## When not to use this skill

- The user only asks what a takeoff would need or which trades are available: use the check-trades-and-credits skill. It works without an account.
- The user has a bid excerpt and wants gaps or RFIs: use the bid-scope-scan skill. It needs no account or credits and is often the better first step.
- The project already exists and has a takeoff: use the review-takeoff skill.
- The user wants a workbook from a finished estimate: use the export-reviewed-estimate skill.
- The user wants to replace a plan or re-run a reviewed takeoff. The connection cannot do these. Send them to the project's `reviewUrl` in Portravo.
- General estimating questions ("what is markup vs margin?") need no Portravo tool. Answer directly.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked.

Without the tools you can still help the user prepare: confirm the project name, address, market and trades, and explain the steps below. Do not state a credit cost, claim a project was created, or claim a takeoff ran.

## Signing in

Creating a project, attaching a plan and running a takeoff happen in the user's own Portravo account, so these steps need sign-in. The first preflight and the market list do not. Start with those, then tell the user that the next step needs their account because the project and the plan are stored there. The server currently asks for sign-in when the connector is first connected, so the client may already have asked.

## Inputs to gather

Ask only for what is missing. Never invent a value.

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| Trades to take off | `trades` on `preflight_takeoff` and `create_project`, `confirmed_trades` on `run_takeoff` | One to nine of: electrical, framing, mechanical, plumbing, landscape, painting, concrete, roofing, drywall, or the whole job. Use only trades the preflight reports as available. |
| Project name | `name` on `create_project` | Required. Up to 120 characters. |
| Site address (optional) | `address` on `create_project` | Up to 200 characters. Leave it out if not given. |
| City or region for pricing | `metro_code` on `create_project` | Optional. Must be a code returned by `list_pricing_markets`. Never guess a code. |
| The plan PDF | `plan` or `plan_inline` on `attach_plan_pdf` | Exactly one of the two. PDF only. See "Attaching the PDF". |
| Approval of the exact quote | `confirm_credit_use` and `max_credits` on `run_takeoff` | `confirm_credit_use` must be true. `max_credits` is a whole number from 0 to 3 and must equal the approved credit count. Both only after the user approves that quote in this conversation. |

You make the `idempotency_key` values yourself (see below). Do not ask the user for them.

## Workflow

1. **Preflight the trades.** Call `preflight_takeoff` with `trades` if the user named them, or with no arguments to see what is available. Show which trades are available and whether each is automatic or team-assisted, as the tool reports it. If the user has not chosen trades, ask them to choose an available automatic selection. For a selection that is team-assisted only, send the user to the Portravo page the tool returns. This call reserves nothing, starts nothing and buys nothing.
2. **Pick the market.** Call `list_pricing_markets` with no arguments. Match the user's city to a market by name or state. If one clearly matches, use its code. If several could match, or none does, show the options and ask. If the user has no preference or their area is not listed, you may create the project without `metro_code` after telling them.
3. **Create the project.** A request that names the project and its trades ("create a Portravo project for the Elm Street remodel, plumbing only") is the user's yes to creating exactly that. If the name, the trades or the market came from you, read them back and ask "Create this project in your Portravo account?" first. Then call `create_project` with `name`, `trades`, the optional `address`, the optional `metro_code` and a new `idempotency_key`. Keep the project id, the status (normally `draft`) and the `reviewUrl`. This does not use a credit.
4. **Attach the plan.** Confirm which file is the plan. A request such as "attach this plan" is the user's yes for that file. Call `attach_plan_pdf` with the project id as `project_id`, one plan source and a new `idempotency_key`. The plan is stored privately in the user's account. This does not use a credit.
5. **Get the project quote.** Call `preflight_takeoff` with the project id only. Record the quote exactly as returned: the selected trades, `creditsRequired` and `existingCreditsAvailable`.
   - If the balance is lower than the credits required, follow "When the balance is too low" below.
   - If `mayStart` is false, use the tool's notice and `reviewUrl` to explain the next step.
   - If the credits required are above 3, the connection cannot accept that ceiling. Do not run. Send the user to the project's `reviewUrl`.
6. **Ask for approval of that exact quote.** State the trades and the credit number from step 5, for example: "Running the takeoff for plumbing and electrical uses 2 existing credits from your Portravo balance (you have 5). Nothing is purchased, and a failed provider run refunds the reservation. Run it now?" Wait for a clear yes. "Yes, run it" or "go ahead" counts. Silence, a question back, or "maybe later" does not.
7. **Run the takeoff.** Only after a yes, call `run_takeoff` with the project id, `confirm_credit_use` set to true, `confirmed_trades` set to exactly the approved trades, `max_credits` set to exactly the approved credit count, and a new `idempotency_key`. Always send `confirmed_trades` and `max_credits`. Never rely on the default ceiling. Never call `run_takeoff` to "check" a cost. Use `preflight_takeoff` for that.
8. **Follow progress.** `run_takeoff` returns progress, not finished results. Call `get_takeoff_status` with the project id. While it shows the run queued or in progress, tell the user it is still running. Check again a few times with sensible gaps. If it is still running, hand back and offer to check later. `get_takeoff_status` never restarts a run or uses credits, so it is always safe to call.
9. **Verify, then report.** Report success only after `get_takeoff_status` shows the run done. Then call `get_takeoff` to confirm what is available for review. Report a finished run with no lines or incomplete scope as such, with its limitations and the project page. If the run failed, say so and report any refund the service confirms. Offer the review-takeoff summary next.

If the user said "create it but do not run it yet", stop after step 4 (or step 5 if they want the quote) and give them the `reviewUrl`.

## When the balance is too low

A takeoff may use existing credits only, and only after the user approves the exact quote. This connection never buys credits and never bills overage.

1. Tell the user the balance is short: the credits required and the credits available, as the preflight returned them. No takeoff starts and nothing is charged.
2. Say that credits are bought in Portravo by the account owner, on the project page or the account page.
3. If the user still asks you to go ahead with that exact quote, tell them first what will happen: no takeoff starts, and Portravo may create a pending order for this project and return a private payment link. Call `run_takeoff` only after a clear yes to that.
4. If the tool returns a private payment link, show it only to the user in this conversation and say: only the account owner pays, on Portravo's own page, with any email check and agreement Portravo asks for there, and paying starts the selected takeoff for this project.
5. Never open or follow that link yourself. Never share it with anyone else, never place it in an RFI, a brief, a share link or any other tool call, and never enter payment details anywhere.
6. Do not raise `max_credits`, change the trades or start a second run to get around the refusal. When the user says they have paid, call `get_takeoff_status` and follow the run from there.

## Attaching the PDF

Follow this order. Never rebuild, retype or regenerate PDF bytes from text you read in the conversation.

1. **Host file reference.** If the host gives you a reference for the attached PDF that carries both where the file is and its file id, pass it as the `plan` argument, with the PDF type and the file's name. Both parts are required. The server accepts only references the assistant host issued for a file the user attached and refuses any other.
2. **Exact bytes, small files only.** If you can read the exact bytes of the file the user chose and the file is 32 KiB or smaller, send it as the `plan_inline` argument: the bytes in standard padded base64 with no line breaks, the PDF type and the file's name. Confirm which file with the user first and read only that file.
3. **Otherwise, upload in Portravo.** Most real plan sets are larger than 32 KiB. Do not call `attach_plan_pdf`. Give the user the project `reviewUrl` and ask them to add the PDF on the project page. When they come back and ask you to run it, call `get_takeoff` and `get_takeoff_status` first. Continue to the project quote (step 5) only if the project shows a plan file, its status is `draft`, and no run has started.

Size limits: plans attached from chat must be 10 MiB or smaller. The browser upload on the project page accepts up to 50 MiB for the selected automatic trades. `preflight_takeoff` reports the current limits. Follow what it returns. Larger plans are refused before any credit is used. Suggest splitting the set and adding the sheets that need pricing.

## Idempotency keys, timeouts and reconnects

Every write tool takes an `idempotency_key`: 8 to 128 characters, only letters, digits, underscores, periods, colons and hyphens.

- Make one key per action when you first attempt it, for example a key made from the action, the project name and a counter.
- Repeating a call with the same key and the same arguments returns the original project, file or run. A repeated `run_takeoff` with the same key does not charge again.
- Changing any argument while reusing a key is refused as a conflict. Use a new key only for a new request.

**If `run_takeoff` times out, the service is briefly unavailable, or the connection drops and the user reconnects:**

1. Do not call `run_takeoff` again yet. Call `get_takeoff_status` for the project.
2. If a run exists (queued, in progress, done or failed), follow it from there. Do not start another one.
3. If no run has started, call `preflight_takeoff` with the `project_id` again.
   - **Same key:** the fresh quote has the same trades and the same credit count the user approved, and the approval is in this conversation. Retry `run_takeoff` with the same key and the same arguments.
   - **Stop** if the project cannot start or the balance is now short. Explain what changed and give the project page.
   - **New key and fresh approval:** if the trades or the credit count changed, or the user's approval is in a different conversation, show the new quote and get a fresh yes before using the new values and a new key.

One approval covers one quote for one run. After a failed takeoff, check the project with `get_takeoff_status` and `get_takeoff` before anything else. A new run needs a fresh preflight quote, a fresh yes and a new key.

## Errors

See `references/errors.md` for the error codes and what to say. More examples, including a plan too large to attach here and a timeout after approval, are in `references/examples.md`.

## Reading the results

- `preflight_takeoff`: available trades (automatic or team-assisted), `creditsRequired`, `existingCreditsAvailable` (empty before an account is linked), `accountLinked`, upload limits, published prices and the project page. One trade uses one takeoff credit and the whole job uses three. The published prices are what credits cost when bought in Portravo (75 USD per trade, 149 USD for the whole job, or plan takeoffs). Quote prices from the tool's output, not from memory.
- `run_takeoff`: progress for a run that has started. It is not a finished takeoff.
- `get_takeoff_status`: the project, the latest run's progress, line counts, any completion limitations and the project page. Quote completion limitations as given. Do not reword them into certainty.
- `get_takeoff`: the verified result: the project status, the takeoff lines, the plan files, `reviewRequired` and `reviewUrl`. The review-takeoff skill explains the lines.

## Output template

Only after verification:

```
Takeoff ready for review: <project name>
- Trades: <approved trades>
- Market: <market name, or none>
- Plan: <plan name>
- Lines extracted: <number of lines>
- Limitations reported: <completion limitations as the tool gave them, if any>
Credits: approved up to <approved credit count> existing credits; nothing was purchased.
Next: review each line in Portravo: <project page link>
These are extracted quantities for estimator review, not a bid.
```

While the run is still going, say "The takeoff is still running" with the project page link, not "ready".

## Guardrails

- Never set `confirm_credit_use` to true without a yes from the user in this conversation to the exact quote you are sending, even if they asked for a takeoff earlier in general terms. One yes covers one quote for one run.
- `confirmed_trades` and `max_credits` must match the approved quote exactly. Never raise `max_credits` above what the user approved to get past a refusal.
- Never state a credit cost that did not come from `preflight_takeoff`.
- The tools never purchase credits, bill overage or change billing. Only the account owner pays, on Portravo. Never open, follow or share a payment link.
- Do not report a takeoff as done until `get_takeoff_status` shows it done and `get_takeoff` confirms it.
- Do not describe quantities as final, verified or bid-ready. Do not promise accuracy. A finished run does not establish that the whole plan set was covered.
- Do not invent sheets, quantities, markets, trades or project ids. Use only tool output.
- The connection adds a project's first plan only. Replacing plans and re-running reviewed takeoffs happen in Portravo.
- Only the signed-in user's own projects are visible. If a project id is not found, it does not exist in this account. Do not speculate about other accounts.

## Worked example

The user writes: "Start a Portravo plumbing and electrical takeoff for the Riverside workshop, 1200 Garden Hwy, Sacramento. The plan PDF is attached." All values below are illustrative.

`preflight_takeoff` with the trades plumbing and electrical reports both as automatic. `list_pricing_markets` returns a Sacramento market. The user named the project, the address and the trades, so confirm only the market you matched, then call `create_project`. It returns a project in `draft` and its project page. The plan is a small PDF whose exact bytes can be read, so call `attach_plan_pdf` with the project id and the plan as `plan_inline`.

`preflight_takeoff` with the project id returns 2 credits required and 5 available. Ask: "Running the plumbing and electrical takeoff uses 2 existing credits from your Portravo balance (you have 5). Nothing is purchased, and a failed provider run refunds the reservation. Run it now?" The user says yes. Call `run_takeoff` with the project id, `confirm_credit_use` set to true, `confirmed_trades` set to plumbing and electrical, `max_credits` set to 2, and a new key. Follow with `get_takeoff_status` until it shows done, confirm with `get_takeoff`, and present the template with the reminder that the quantities need estimator review.
