# More start-plan-takeoff examples

All names, trades and credit numbers below are illustrative. Use only values returned by the tools.

## 1. Create and attach only, no credit used

The user writes: "Create a Sacramento workshop framing estimate and attach this plan PDF. Do not run extraction yet."

Call `preflight_takeoff` with framing as the trade. It is available. Call `list_pricing_markets` and choose the Sacramento market. Call `create_project` with the name, the market code, framing as the trade and a new key. Call `attach_plan_pdf` with the host file reference, or with `plan_inline` for a very small file, and a new key. Stop there. Do not ask for credit approval unless the user asks to run it.

Reply:

```
Project created and plan attached: Sacramento workshop
- Trades: framing
- Market: Sacramento, CA
- Plan: <plan name> (stored privately in your Portravo account)
- Status: draft, no credit used
When you want the takeoff, tell me. I'll check the exact credit requirement and ask you first. You can also start it on the project page: <project page link>
```

## 2. Plan too large to attach from this conversation

The user writes: "Here is the 6 MB plan set for the Oak Lane duplex, Phoenix. Run the concrete takeoff."

The host gives no file reference and the file is far over 32 KiB, so it cannot go through `plan_inline`.

Call `preflight_takeoff` with concrete as the trade, then `list_pricing_markets`, then `create_project`. Do not call `attach_plan_pdf`. Reply:

```
I created the Oak Lane duplex project (draft, no credit used), but I can't send a 6 MB PDF through this connection. Add it on the project page: <project page link>
From there you can start the takeoff, or come back and ask me to run it. I'll check the plan is attached and confirm the exact credits with you first.
```

When the user returns, call `get_takeoff` and `get_takeoff_status`.

- If a run is queued, in progress or done, the takeoff was started in Portravo. Do not call `run_takeoff`. Follow it with `get_takeoff_status`, then summarize with the review-takeoff skill once it is done.
- If the project shows the plan, its status is `draft` and no run exists, call `preflight_takeoff` with the `project_id`, ask for approval of that quote, then call `run_takeoff` with the approved `confirmed_trades` and `max_credits`.

## 3. The user approves, then the call times out

The user approved "plumbing, 1 existing credit". The first `run_takeoff` call, with plumbing as `confirmed_trades`, `max_credits` set to 1 and a first key, times out.

Do not make a new key and do not call `run_takeoff` yet. Call `get_takeoff_status`.

- Queued or in progress: tell the user the takeoff is running and keep following it.
- Done: call `get_takeoff`, confirm the project is in `review`, then report.
- Failed: say so. The reservation is refunded for failed provider runs. Another run needs a fresh quote, a fresh yes and a new key.
- No run started: call `preflight_takeoff` with the `project_id`. If it is still plumbing and 1 credit, retry `run_takeoff` with exactly the same arguments and the same key. Portravo does not charge twice for the same key. If anything changed, for example 2 credits required, the old approval no longer applies. Show the new quote, ask again, and use a new key with the new `max_credits`.

## 4. The sign-in expired before the run

The user approved a quote, then `run_takeoff` reports that the sign-in has expired.

Ask the user to reconnect Portravo and sign in again. After they reconnect, call `get_takeoff_status`, then `preflight_takeoff` with the `project_id`, as in example 3. If the quote is unchanged and the approval is in this conversation, retry with the same key and arguments. If this is a new conversation, or the quote changed, ask again and use a new key.

## 5. The balance is too low

The project quote shows 2 credits required and 1 available.

Do not ask "Run it now?". Reply that the takeoff needs 2 existing credits and the balance has 1, so nothing can start and nothing is charged, and that credits are bought in Portravo by the account owner. If the user says "go ahead anyway, I'll pay", explain that no takeoff starts and that Portravo may create a pending order and return a private payment link. After a clear yes, call `run_takeoff` with the exact quote. If a link comes back, show it only to the user and say that only the account owner pays, on Portravo, and that paying starts the selected takeoff. Do not open, follow or share the link. When the user says they paid, call `get_takeoff_status`.

## 6. Market not listed

The user writes: "Start an estimate for a garage in Boise, Idaho."

`list_pricing_markets` has no Boise or Idaho market. Reply: "Portravo does not list a Boise market. I can create the project without a pricing market, or you can pick one of these: <market names>. Which do you want?" Do not pick the nearest city on your own.

## 7. Approval wording

Good: "Running the takeoff for plumbing and electrical uses 2 existing credits from your Portravo balance (you have 5). Nothing is purchased, and a failed provider run refunds the reservation. Run it now?" The trades and the number come straight from `preflight_takeoff`.

Not acceptable:

- Running it because the user earlier said "do a takeoff".
- Asking "Shall I proceed?" without naming the trades and credits.
- Quoting a credit number from memory, from an earlier project, or from this document.
