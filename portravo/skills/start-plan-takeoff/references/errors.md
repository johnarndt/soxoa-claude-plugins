# Portravo tool errors and what to do

A failed Portravo tool call returns an error with a short code and a message, and sometimes a link to the project page or to one line. Read the code, act on the tables below, and tell the user the server's message in plain words. Do not guess at causes the message does not state.

If you see a code that is not listed, report the message as given and point the user to Portravo support.

## Connection and account

| What the tool reports | Meaning | What to do |
| --- | --- | --- |
| The sign-in is missing, expired or was revoked | Not connected yet, or the connection ended. | Ask the user to connect or reconnect Portravo and sign in again. Then retry read-only calls. For `run_takeoff`, follow "After a timeout or reconnect" below before any retry. |
| `insufficient_scope` | The connection was approved without the permission this tool needs. | Ask the user to reconnect and approve the requested permissions. |
| `onboarding_required` | The Portravo account is not finished. | Ask the user to sign in to Portravo and finish creating their account, then retry. |
| `api_unavailable` | Portravo has outside access turned off right now. | Say the connection is temporarily unavailable. Suggest trying later or contacting support. |
| `service_unavailable` | Temporary server problem. | Retry once with the same `idempotency_key` and the same arguments. For `run_takeoff`, check `get_takeoff_status` and refresh the quote first (see below). If it fails again, stop and tell the user. |

## Input problems

| Code | Meaning | What to do |
| --- | --- | --- |
| `invalid_arguments` | An argument broke a rule: a wrong type, a value too long, bad characters in a key, a credit ceiling outside 0 to 3, a trade that is not offered, or both or neither plan source. | Fix the argument. Never change `confirm_credit_use`, `confirmed_trades` or `max_credits` to values the user has not approved. |
| `invalid_metro` | The market code is not a supported market. | Call `list_pricing_markets`, show the options and ask. Or create the project without a market if the user agrees. |
| `invalid_offset` | The page position sent to `list_projects` is out of range. | Start again from the first page, or use the `nextOffset` value the previous page returned. |
| `idempotency_conflict` | The same `idempotency_key` was sent before with different arguments. | If this is a retry, resend the original arguments. If it is a new request, make a new key. |
| `plan_required` | `run_takeoff` was called before the project has a plan PDF. Nothing was charged and the key was not used up. | Give the user the project page link from the error and wait for them to add the plan. Confirm it with `get_takeoff` and check `get_takeoff_status` for a run started in Portravo. Then call `preflight_takeoff` with the `project_id`. If the quote is unchanged, call `run_takeoff` again with the same key and arguments. If it changed, get a fresh yes and use a new key. |
| `not_found` | No project with that id in this account. | Call `list_projects` and let the user pick. Do not suggest the project belongs to someone else. |

## Plan file problems with `attach_plan_pdf`

When a plan cannot be attached from chat, the error also carries the project page link. Give the user that link and ask them to add the PDF there. Then call `get_takeoff` to confirm the file and `preflight_takeoff` for the quote before `run_takeoff`.

| Code | Meaning | What to do |
| --- | --- | --- |
| `invalid_file_url` | The file link is not one issued by the assistant host. | Do not try other links. Use `plan_inline` if the exact file is 32 KiB or smaller, otherwise have the user add the PDF on the project page. |
| `file_unavailable` | The attachment link expired or the file could not be fetched. | Ask the user to attach the PDF again, then retry with a new file reference and a new key. |
| `file_too_large` | Over the 10 MiB limit for plans attached from chat. | Have the user add it on the project page. The browser upload accepts up to 50 MiB for the selected automatic trades. If it is larger still, ask them to split the PDF and add the sheets that need pricing. |
| `invalid_inline_file` | The inline bytes are not standard base64 or are over 32 KiB. | Encode the exact file bytes again without line breaks. If the file is larger than 32 KiB, use the upload on the project page. |
| `invalid_pdf` | The bytes are not a PDF, or the file name or type is wrong. | Confirm the user selected a real PDF. Never construct a PDF yourself. |
| `plan_protected` | The project already has a plan, or it changed. | The connection only adds a project's first plan. Replacing plans happens in Portravo on the project page. |

## Takeoff problems with `run_takeoff`

| Code | Meaning | What to do |
| --- | --- | --- |
| `no_balance` | Not enough existing credits for this run. No takeoff started and nothing was charged. The response may carry a private payment link for a pending order. | Tell the user the balance is short. Only the account owner pays, on Portravo. Show the link only to the user, say that paying there starts the selected takeoff, and never open, follow or share it. |
| `plan_too_large` | The attached plan is over the size limit for this project. Refused before charging. | Ask the user to split the set and add the needed sheets in Portravo. `preflight_takeoff` reports the current limits. |
| `review_protected` | The project already has a takeoff or review work. | Do not retry. Send the user to the project page to review or re-run in Portravo. |
| `revision_protected` | The project is a revision of an estimate. | Revisions are handled in Portravo. Extraction is not available here. |
| `extraction_failed` | The run failed. The credit reservation is refunded. | Call `get_takeoff_status` and `get_takeoff` to check the project. Start another run only after a fresh `preflight_takeoff` quote, the user's fresh yes and a new `idempotency_key`. |

### Changed quote

`run_takeoff` refuses before starting if the trade selection or credit cost no longer matches `confirmed_trades` and `max_credits`. Nothing is charged. Read the server's message.

1. Call `preflight_takeoff` with the `project_id` and show the user the new quote: the trades, the credits required and the credits available.
2. If the balance is short, stop and follow the `no_balance` row above.
3. Otherwise ask for a fresh yes to the new quote, then call `run_takeoff` with the new `confirmed_trades` and `max_credits` and a new `idempotency_key`.

Never raise `max_credits` above the approved number to get past a refusal.

### After a timeout or reconnect

When a `run_takeoff` call times out, the service is briefly unavailable, or the sign-in expired and the user reconnects:

1. Call `get_takeoff_status`. It is read-only and never restarts a run or uses credits.
2. If a run exists (queued, in progress, done or failed), follow it. Do not call `run_takeoff` again.
3. If no run started, call `preflight_takeoff` with the `project_id`. Reuse the same key and identical arguments only if the trades and the credits required match what the user approved in this conversation. Otherwise get a fresh yes and use a new key.

## Progress problems with `get_takeoff_status`

`get_takeoff_status` only reads. If it shows the run failed, report it as failed with any limitation it gives, and follow `extraction_failed` above. If it shows the run still queued or in progress after several checks, say so with the project page link. Do not call it failed, and do not start another run.

## Line change problems

`update_takeoff_line`, `add_takeoff_line`, `set_line_allowance`, `set_line_status` and `price_project` refuse a finalized bid or a frozen estimate version. A refusal carries the reason and, for a line, `reviewUrl`, the link to that line in Portravo's review screen. Tell the user the reason and give that link. Do not retry with different values to get past a refusal.

## Export problems

| Code | Meaning | What to do |
| --- | --- | --- |
| `review_required` | Some lines are unreviewed, assemblies are unmapped, a material has no known price, or the estimate is not priced or final. Returned by `export_reviewed_estimate` and `export_for_accounting`. | Give the user the review link from the error, call `get_review_queue` to show what is open, and offer to walk it with them. |
