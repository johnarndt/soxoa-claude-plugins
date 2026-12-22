# Portravo for Claude

Portravo helps contractors and estimators get from bid documents to a reviewed, priced estimate. It scans a bid excerpt for scope gaps and drafts RFI questions, prepares a trade brief, and turns construction plan PDFs into AI takeoffs: quantities by trade, each with a confidence score, a source reference and the extractor's notes. An estimator reviews every line before the estimate is priced and exported.

This plugin connects Claude to Portravo and adds skills for each step. Without an account, Claude can scan a bid excerpt, prepare a trade brief, show a recorded sample takeoff, find Portravo guides, and list trades, prices and pricing markets. With your Portravo account, Claude can create a project, attach a plan, start a takeoff after you approve the exact credit quote, walk the review queue with you, fix and confirm lines one at a time, price the estimate, and get the Excel workbook or an accounting CSV. Takeoff quantities are a starting point for estimator review, not a bid.

## What it connects to

- **One remote MCP server:** `https://portravo.com/mcp` (Streamable HTTP). The plugin contacts nothing else and runs no code on your computer.
- **Sign-in:** OAuth on Portravo's own page. You approve permission to read your projects, create and change projects, add plans, start takeoffs and read estimates, and to stay connected. The plugin stores no sign-in data; your Claude client keeps the connection.
- **Data sent to Portravo:** what Claude sends on your behalf: the bid text you ask it to scan, project names, optional site addresses and pricing market codes, trade selections, project and line ids, idempotency keys, your approval to use credits with the approved credit ceiling, the line changes you approve (quantities, units, item text, assemblies, allowances, notes and review status), and plan PDFs you choose to attach (stored privately in your Portravo project).
- **Data returned to Claude:** scope gaps, source lines and draft RFI questions for supplied text; the public sample takeoff; guide links; trade availability, credit requirements and existing balance; upload limits and published prices; pricing markets; your account name and email; project names and statuses; takeoff progress and completion limitations; takeoff lines and the review queue; catalog assemblies; pricing totals; and short-lived file links for the workbook, the marked plans and accounting CSVs.
- **What is kept:** projects, plans, takeoff lines, line changes and estimates are kept in your Portravo account. A bid scan creates no project. If you ask for a share link on a bid scan or trade brief, the link carries a copy of the review draft and anyone with the full link can read it.
- **AI processing:** when a takeoff runs, Portravo sends your plan PDF and the selected trades through OpenRouter (OpenRouter, Inc.) to models run by OpenAI (the main takeoff model, GPT-6 Astra) and Anthropic (Claude models used for some reading, checking and summary steps). Those models write the takeoff lines Claude reads back to you. Portravo does not use your documents to train its own models. See https://portravo.com/privacy.
- **Charges:** scanning a bid excerpt, the sample, guides, preflight, review, line fixes, pricing and exports use no credits. A takeoff uses one credit per trade or three for the whole job. Credits cost 75 USD per trade or 149 USD for the whole job pay as you go, or come with a monthly plan (see https://portravo.com/pricing). A takeoff started from Claude uses existing credits only, after you approve the exact quote. Claude never pays for anything.

## Tools

22 tools. Six work without an account (two of those also work with one and then show more), and 16 need sign-in.

| Tool | What it does | Sign-in | Type |
| --- | --- | --- | --- |
| `scan_bid_scope` | Finds exclusions, conflicting responsibilities, unclear quantities and missing bid instructions in text you supply, with source lines and RFI questions. | Not needed | Read-only (optional share link on request) |
| `prepare_trade_scope` | Builds a trade schedule from the explicit quantities in supplied text, with source lines, illustrative unit cost and waste controls and an RFI email draft. Measures no drawings and sends nothing. | Not needed | Read-only (optional share link on request) |
| `explore_sample_takeoff` | Shows a recorded electrical takeoff from openly licensed sample drawings: quantities, marked sheets, review notes and the public workbook. | Not needed | Read-only |
| `find_portravo_guides` | Finds public Portravo guides on PDF takeoff or electrical estimating. | Not needed | Read-only |
| `list_pricing_markets` | Lists supported regional pricing markets. A signed-in account also sees local markets and cost indexes. | Optional | Read-only |
| `preflight_takeoff` | Shows automatic and team-assisted trades, the credit rule and published prices. Signed in, it also shows your balance and one project's exact credit requirement. Reserves, starts and buys nothing. | Optional (needed for a project) | Read-only |
| `get_profile` | Shows which Portravo account is connected. | Needed | Read-only |
| `list_projects` | Lists your projects, 50 per page. | Needed | Read-only |
| `get_takeoff` | Reads one project's plan files, takeoff lines, confidence and review status. | Needed | Read-only |
| `get_takeoff_status` | Reads the latest takeoff progress, line counts, completion limitations and review link. Never restarts a run or uses credits. | Needed | Read-only |
| `get_review_queue` | Lists the lines that still need a person, with the reason, the plan page and a link to each line. | Needed | Read-only |
| `search_assemblies` | Searches the shared assembly catalog by words, trade and unit. | Needed | Read-only |
| `create_project` | Creates a draft estimate project for the selected trades. No credit used. | Needed | Write |
| `attach_plan_pdf` | Attaches the first plan PDF to a new project. No credit used. | Needed | Write |
| `run_takeoff` | Starts the AI takeoff for the approved trades, capped at the credit count you approved. Uses existing credits only. A failed provider run is refunded. | Needed | Write |
| `update_takeoff_line` | Edits one line: quantity, unit, item text, assembly or note. A priced estimate returns to review. | Needed | Write |
| `add_takeoff_line` | Adds one scope line the takeoff missed. | Needed | Write |
| `set_line_allowance` | Prices one line with an allowance in place of a catalog assembly. | Needed | Write |
| `set_line_status` | Marks one line confirmed, rejected or pending. One line at a time; there is no bulk confirmation. | Needed | Write |
| `price_project` | Prices or re-prices an estimate once every line is reviewed and every kept line has an assembly or an allowance. Does not finalize or send a bid. | Needed | Write |
| `export_reviewed_estimate` | Returns a short-lived link to the Excel workbook for a reviewed, priced or final estimate, and to the marked plans when they can be drawn. | Needed | Read-only |
| `export_for_accounting` | Returns a short-lived link to a CSV of a reviewed, priced estimate for QuickBooks, JobTread or a generic import. | Needed | Read-only |

## Skills

| Skill | Triggers when you ask to |
| --- | --- |
| `bid-scope-scan` | Scan a bid invite, spec excerpt or quantity list for gaps, draft RFIs, or prepare a trade brief. No account needed. |
| `sample-takeoff-and-guides` | See a sample takeoff, learn how review works, or find a Portravo guide. No account needed. |
| `check-trades-and-credits` | See which trades run automatically, what a takeoff costs in credits, your balance, and which pricing markets exist, before anything runs. |
| `start-plan-takeoff` | Create a project from a plan PDF, attach the plan, approve the exact quote, run the takeoff and follow it until it is done. |
| `project-status` | See all your projects grouped by status, find one project, or check which account is connected. |
| `review-takeoff` | Summarize a takeoff by trade and list the low-confidence, assumed and unmapped lines to check first. |
| `scope-gap-checklist` | Build a checklist of assumptions and scope the takeoff left out, with draft RFI questions, from an existing project. |
| `fix-takeoff-lines` | Walk the review queue and, with your yes each time, edit a line, map an assembly, add a missed line, price a line with an allowance, or confirm or reject a line. |
| `price-reviewed-estimate` | Price or re-price an estimate once review is finished, and see what still blocks pricing. |
| `export-reviewed-estimate` | Get the Excel workbook and marked plans, or learn exactly what to finish first. |
| `accounting-export` | Get a CSV of the priced estimate for QuickBooks, JobTread or another system. |

## Signing in

Six tools need no Portravo account: `scan_bid_scope`, `prepare_trade_scope`, `explore_sample_takeoff` and `find_portravo_guides`, plus `list_pricing_markets` and `preflight_takeoff` (without a project), which work either way and show more once you are signed in. The other 16 tools read or change your own projects, so Claude asks you to sign in to Portravo when a task needs one of them.

The server currently asks for sign-in when the connector is first connected, so your Claude client may ask you to sign in at connection even if you only want the tools that need no account. You can create a Portravo account at https://portravo.com.

## Example prompts

- "Scan this bid excerpt for missing scope and draft RFIs before I quote it: Supply 18 light fixtures. Branch wiring by others. No control scope given." Uses `scan_bid_scope`. Expected: the control scope is flagged as an open question, the stated split of work is kept as written, no quantity is invented, and the result stays in the chat.
- "Prepare an electrical trade brief from the same excerpt." Uses `prepare_trade_scope`. Expected: a trade schedule from the stated quantities with source lines, open items and an RFI draft for you to review and send yourself.
- "Which trades can Portravo take off and how many credits would plumbing and electrical need? Do not start anything." Uses `preflight_takeoff`. Expected: automatic and team-assisted trades, the credit requirement and published prices. Nothing is reserved or started.
- "Show me the sample takeoff and explain how to review uncertain quantities." Uses `explore_sample_takeoff`. Expected: the recorded sample, clearly labeled as a sample and not your project.
- "Create a Portravo plumbing project for the Riverside workshop in Sacramento, attach this plan and run it." Uses `preflight_takeoff`, `list_pricing_markets`, `create_project`, `attach_plan_pdf`, `run_takeoff`, `get_takeoff_status` and `get_takeoff`. Expected: Claude shows the exact credit quote and waits for your yes before the run.
- "Walk me through what still needs review on the Riverside workshop." Uses `get_review_queue`, then `update_takeoff_line`, `search_assemblies`, `set_line_allowance`, `add_takeoff_line` or `set_line_status` for each change you approve. Expected: one line at a time, each change read back before it is saved.
- "Price the Riverside workshop and get me the Excel estimate and a QuickBooks CSV." Uses `price_project`, `export_reviewed_estimate` and `export_for_accounting`. Expected: totals after pricing, then two short-lived file links, or the list of what still blocks pricing.

## Limits and boundaries

- A scan of one excerpt or one sheet covers only the text supplied. It cannot establish that a whole plan set is covered, and it is not a takeoff.
- Takeoff quantities are extracted from plans and must be reviewed by an estimator. They are not bid-ready, and the plugin makes no accuracy guarantee.
- Claude asks for your yes in the conversation before each action that creates or changes something: creating a project, attaching a plan, starting a takeoff, changing or adding a line, giving a line an allowance, changing a line's status, pricing, and making a share link. One yes covers one action.
- A takeoff runs only after `preflight_takeoff` shows the exact trades and credit count and you approve that quote. The run is capped at the credit count you approved, and a changed selection or cost is refused before anything starts.
- If your balance is too low, no takeoff starts and nothing is charged. The tool can create a pending order and return a private payment link. Only the account owner pays, on Portravo. Claude never opens or follows that link and never shares it with anyone else.
- Claude marks a line as checked against the drawing only when you say you checked that line yourself. Lines are confirmed one at a time.
- Pricing does not finalize or send a bid. Finalized bids and frozen estimate versions cannot be changed through the connection.
- The connection attaches a project's first plan only. Replacing a plan and re-running reviewed work happen in Portravo.
- Exports work only after every line is reviewed and the estimate is priced or final. File links expire after about five minutes. The accounting CSV carries your own costs and margins.
- Claude sends no RFIs, invitations or bids and contacts no one. Drafts are for you to review and send.
- Claude sees only the signed-in account's projects.

## Troubleshooting

- **Claude asks you to sign in before a bid scan.** The server currently asks for sign-in when the connector is first connected. Sign in, or create an account at https://portravo.com, and the tools that need no account work as described.
- **The plan will not attach from the chat.** Plans attached from chat must be 10 MiB or smaller. Claude gives you the project page, where you can upload up to 50 MiB, and then checks that the plan is there before quoting the run.
- **The export says review is required.** Some lines are still unreviewed, unmapped or unpriced. Ask Claude to walk the review queue, then price the estimate and ask again.
- **A file link stopped working.** Links last about five minutes. Ask Claude for a fresh one.

## Privacy, terms, support

- Privacy: https://portravo.com/privacy
- Terms: https://portravo.com/terms
- Support: https://portravo.com/support or hello@portravo.com
- Connection guide: https://portravo.com/developers/mcp
- Website: https://portravo.com

## License

MIT. See the LICENSE file in this folder. Copyright (c) 2026 Soxoa LLC.
