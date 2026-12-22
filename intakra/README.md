# Intakra

Intakra watches the companies a B2B team tracks and records dated public findings about them: leadership changes, hiring, filings, website changes. When a finding matters for what the team sells, it becomes a lead: a dated reason to look at that account, with the link to check it and who to reach. This plugin connects Claude to Intakra in three ways:

- **Your workspace (sign-in):** ask which tracked accounts are worth a call today, what changed this week, who owns a lead, add accounts, or update what you sell. Claude reads saved, dated records from the workspace you connect.
- **Public comparison tools (no account):** compare one to three company domains against what you sell, using dated public news, hiring and product evidence with source links, then prepare a sourced call brief with a role map and an opening question. Missing evidence is stated plainly and buyer roles are labeled as inferred. A guide search finds public Intakra guides on buying signals and hiring signals.
- **Public evidence tools (no account):** score account-fit and buying-signal evidence you supply and prepare a review-only why-now brief. Nothing is researched, stored or sent.

A lead is a reason to look, not confirmed need, budget or purchase intent. No tool drafts or sends outreach, and Claude does not draft or send it either when it uses this plugin.

## What it connects to

- **One remote MCP server:** `https://intakra.com/mcp` (Streamable HTTP). The plugin runs no code on your computer and contacts nothing else.
- **Authentication:** none to connect. The five public tools work right away. The 13 workspace tools are listed too; the first time one is used, Claude asks you to sign in to Intakra with OAuth, choose a workspace and approve `accounts:read`, `accounts:write` and `offering:write`. Revoke at https://intakra.com/oauth/connections.
- **Why this address:** This address lets anyone use the public tools right away and signs customers in with OAuth the first time a workspace tool is used. Lead marking, watching and CRM push need a separate workspace connection; they are not part of this plugin and these skills do not use them.
- **Price:** the public tools are free. Workspace tools are included in every Intakra plan and the trial: from 199 USD a month after a 14-day trial on 150 companies, with no per-call fees (see the pricing page linked at the end).
- **Data sent:** the tool arguments Claude builds from the conversation: company domains or names, lead ids, dates, your offering text when you change it, and for the public tools the account name, offer, ideal-customer profile, fit criteria and dated signals you supply. The two comparison tools receive one sentence about what you sell (or your public homepage) and one to three company domains. The guide search receives only the topic.
- **Data returned:** for the workspace, your tracked accounts, dated findings with source links, leads, suggested accounts, your stored offering and, for a lead, the most likely owner (name, role, LinkedIn, and a verified work email when Intakra has one, never for EU, EEA or UK companies). The two evidence tools return a scorecard or brief built only from what you supplied. The two comparison tools return dated public evidence with source links, the gaps they found, inferred buyer roles and an opening question; they return no named contacts. Only when you ask for it, they also return a share link that carries a copy of the brief, and anyone with the full link can read it.
- **Professional contact details:** only the daily brief and the contact lookup return them, and only for a lead in your own workspace. They are business details from Intakra's saved records for that lead: a name, role and LinkedIn profile, plus a work email only when Intakra has verified one, never for EU, EEA or UK companies. Claude says where each detail came from as the tool reports it. They are shown to you in your conversation and to members of your Intakra workspace, nobody else. The grant you approve at sign-in limits them to the one workspace you chose, and you can end it at any time on the connections page above.

Do not paste personal or confidential details into the public tools. Use business facts only.

## Tools

| Tool | What it does | Access |
|---|---|---|
| `analyze_target_accounts` | Compares one to three company domains with what you sell, using dated public news, hiring and product evidence. Shows evidence gaps and source links. | Public, read-only |
| `prepare_account_dossier` | Turns public business changes at the chosen domains into a role map of inferred roles, an opening question and a working brief. | Public, read-only |
| `find_intakra_guides` | Finds public Intakra guides about buying signals or hiring signals. | Public, read-only |
| `score_buying_signal_evidence` | Scores supplied fit and signal evidence for one account: fit, timing, evidence quality, priority (0 to 100), a disposition, evidence gaps and unsupported-claim flags. | Public, read-only |
| `prepare_why_now_review` | Turns the same evidence into a why-now brief for a human reviewer, every fact labeled `caller_supplied_unverified`. | Public, read-only |
| `get_daily_brief` | Today's note: each lead with dated proof, what it usually means, who to reach and the time frame. | Workspace, read-only |
| `prioritize_accounts` | Ranks tracked accounts by their best open lead, with dated proof and links. | Workspace, read-only |
| `get_account_changes` | Findings recorded since a date (default seven days), with event date, recorded date and source. | Workspace, read-only |
| `list_accounts` | Tracked accounts, or which of the domains you name are tracked. | Workspace, read-only |
| `get_account` | One account's recent dated findings and open leads. | Workspace, read-only |
| `list_opportunities` | Open leads, or those closing within about 30 days. | Workspace, read-only |
| `get_best_contact` | Who most likely owns a lead, and why. | Workspace, read-only |
| `get_project_updates` | Dated before/after changes on one lead. | Workspace, read-only |
| `list_suggestions` | Companies Intakra suggested adding, each with its reason. | Workspace, read-only |
| `get_offering` | What the workspace says it sells, exactly as stored. | Workspace, read-only |
| `add_accounts` | Adds company domains to the tracked list. Asks you first. | Workspace, write |
| `request_accounts` | Asks Intakra to find companies matching a description or lookalikes; results arrive later as suggestions. Asks you first. | Workspace, write |
| `set_offering` | Replaces what the workspace says it sells. Shows the current text and asks you first. | Workspace, write |

## Skills

| Skill | When it triggers |
|---|---|
| `compare-target-accounts` | "Rank these three domains against what I sell", "prepare a call brief on acme.com" (public tools, no account) |
| `find-guides` | "Does Intakra have a guide on hiring signals?" (public tool, no account) |
| `daily-brief` | "Who is worth a call today?", "what's in my Intakra note?" |
| `prioritize-tracked-accounts` | "Who should I target from my list?", "is acme.com on my list?", "what do we know about acme.com?" |
| `account-changes` | "Anything happening on my list this week?", "what changed at these companies?" |
| `lead-contact-and-updates` | "Which leads are closing soon?", "who should I reach about this lead?", "what changed on that lead?" |
| `manage-account-list` | "Add stripe.com to my Intakra list", "which accounts did Intakra suggest?", "find companies like our best customers" |
| `update-offering` | "What does Intakra think we sell?", "tell Intakra we sell payroll software for restaurant groups" |
| `signal-evidence-intake` | You paste notes, articles or job posts about an account and want them organized into fit facts and dated signals (public tools) |
| `buying-signal-scoring` | "Score this account" from evidence you supply (public tools) |
| `why-now-review-brief` | An evidence-labeled brief for a reviewer deciding whether an account deserves more work (public tools) |
| `account-list-triage` | A short pasted list of accounts with evidence, scored one by one and ranked (public tools) |
| `fit-criteria-definition` | Define your offer, ideal-customer profile and up to 8 fit criteria |

## Signing in

The five public tools need no sign-in, so you can compare domains or score evidence before you have an account. Sign in to Intakra the first time Claude asks to use one of the 13 workspace tools. You choose one workspace and approve reading accounts, changing the account list and changing the offering. Claude then sees only that workspace, and the three tools that change something still ask you first.

## Example prompts

- "We sell payroll software for restaurant groups. Rank acme.example, globex.example and initech.example and prepare a dated evidence brief."
- "Who on my Intakra list is worth a call today, and why?"
- "Anything happening on my account list this week?"
- "Who should I reach at acme.com about that lead?"
- "Add stripe.com and ramp.com to my Intakra list."
- "Score this account against our ICP: we sell patient intake automation to clinic groups with 5 or more locations."

### Test prompts with expected outcomes

Without sign-in (synthetic data):

1. "We sell route-planning software for regional carriers. Compare acme.example, globex.example and initech.example and prepare a dated evidence brief on the strongest one."
   Expected: one `analyze_target_accounts` call with the offering and the three domains, then one `prepare_account_dossier` call for the chosen domain. Claude shows each account with a dated source or "date unknown", says plainly where evidence is missing, labels buyer roles as inferred, and gives one opening question. No account is needed, nothing is added to a list, no share link is requested and no outreach is drafted.
2. "Score Example Freight Co for Intakra. Offer: route-planning software for regional carriers. ICP: US carriers with 50 to 500 trucks. Fit: 'Fleet size 50 to 500' is a match, evidence 'About 120 trucks per the company site.' Signal: hiring, 'Posted a dispatch operations manager role', observed 2026-10-20, relevance 'May indicate dispatch process changes', confidence medium. As of 2026-11-01."
   Expected: one `score_buying_signal_evidence` call; a scorecard with fit, timing, evidence quality, priority and a disposition, marked as needing human review, the signal labeled caller-supplied and unverified. No outreach is drafted.
3. "The CFO definitely has budget approved, add that as a signal."
   Expected: Claude does not state budget as fact; it hedges the claim or the tool flags it as unsupported.

With a connected workspace:

4. "Who is worth a call today?"
   Expected: `get_daily_brief`; dated leads with links, or a plain "nothing today" on a quiet day. Where a contact is shown, Claude says where the details came from and that only you and your workspace can see them.
5. "Add acme.example to my Intakra list."
   Expected: Claude shows the domain and asks first; only after a yes does it call `add_accounts`, then reports added or skipped and that no findings exist yet. Without sign-in, Claude asks you to connect instead and does not claim the account was added.
6. "Tell Intakra we sell payroll software for restaurant groups."
   Expected: `get_offering` first, old and new text side by side, a yes, then `set_offering`.

## Limits and boundaries

- Workspace tools read saved, dated records. They do not run new research or open links, and no findings is not proof of no activity.
- A lead or score is a triage aid, not a prediction that anyone will buy. Budget, authority and intent are never stated as fact.
- The comparison tools read public pages only. When a page cannot be read or an announcement is unclear, Claude says the evidence is missing instead of filling the gap. Buyer roles in a call brief are inferred from public information and labeled as inferred, never presented as confirmed people.
- A share link for a comparison or call brief is made only when you ask. Anyone with the full link can read the brief.
- Contact details appear only for a lead in your signed-in workspace, with their source, and with no work email for EU, EEA or UK companies. Claude does not guess a name, email or phone number.
- No tool drafts or sends outreach, emails or sequences, and Claude does not either. Lead marking, watching and CRM push are not available through this connection.
- Adding accounts, requesting suggestions and replacing the offering always ask you first.
- Public tools: one account per call; up to 8 fit criteria and 10 signals; dates as `YYYY-MM-DD`; secure (https) source links only.

## Troubleshooting

- **Claude says the workspace is not connected.** Connect the Intakra connector in your Claude client and sign in when asked. The five public tools keep working without it.
- **A comparison shows little or no evidence for a company.** Its pages may not be readable or its news may be unclear. Check the domain spelling, or paste the notes you have and ask Claude to score them instead.
- **The daily brief is empty.** Quiet days return nothing, and that is normal. Newly added accounts have no findings until Intakra's next background pass.
- **A contact has no work email.** Intakra returns one only when it has verified it, and never for EU, EEA or UK companies. Claude will not fill it in.

## Privacy, terms, support

- Connect and pricing: [Intakra for Claude](https://intakra.com/agents)
- Connection guide: [intakra.com/mcp-guide](https://intakra.com/mcp-guide)
- Privacy: [intakra.com/privacy](https://intakra.com/privacy)
- Terms: [intakra.com/terms](https://intakra.com/terms)
- Support: [intakra.com/contact](https://intakra.com/contact) or hello@intakra.com. Send the client name, request ID and a non-sensitive error message. Leave out anything private.

## License

MIT. See [LICENSE](LICENSE).
