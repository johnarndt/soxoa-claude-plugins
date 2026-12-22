# MentionedOn for Claude

MentionedOn helps a business see how easy it is for AI assistants such as ChatGPT, Claude, Gemini, Perplexity, Grok and Copilot to find, understand and cite it. Give it a public website address and it reads the page the way a crawler would, reports which business facts are easy to find, and names the gaps that could make an assistant miss the business or prefer a competitor.

This plugin connects Claude to the MentionedOn server and adds ten skills. Without an account, Claude can audit a public page, compare it with two competitors, draft schema markup and FAQ copy from facts the owner confirms, and recheck the page after the owner has added the copy. With a MentionedOn account, Claude can also read the saved, dated AI answers for a monitored business, its share of voice, before and after results, drafted articles, visits from assistants and saved website fixes.

A readiness score or audit describes what is visible on a page. It cannot show that an assistant actually named or cited the business. Only saved answer captures show that, and they are dated, not live.

## What it connects to

| Item | Detail |
| --- | --- |
| Server | One remote address: https://mentioned-on.com/mcp |
| Sign-in | None to connect. Eight tools work without an account. Ten tools read or save data for your own monitored businesses and need you to sign in to MentionedOn when Claude asks. You approve reading your businesses and, for saved website fixes, saving to your account. |
| Data sent | Only the tool inputs: public website addresses, an optional category and city, business facts you confirm for public use, the site builder you use, signal statuses with short notes, AI answers you captured yourself, and for account tools the business id, the saved revision number and your confirmations. |
| Data returned | Readiness evidence and missing signals for a page, a three-site comparison, drafted schema markup, FAQs and service copy, match results for a live page, and for account tools the saved checks, answer excerpts, competitors, cited sources, drafted articles, visit counts and saved fixes. |
| Data kept | The audit, pack, recheck, scoring, planning and summary tools keep nothing in an account. A comparison creates a results page behind a signed link that holds the three public domains, the scan time and the check results. The three account tools that save keep versioned facts, drafts and check results in your MentionedOn account. |
| Charges | Connecting and tool calls are free. No tool starts a paid scan, a trial or a charge. The three account tools that save need a paid or 7-day trial monitoring slot (the Local plan is 99 USD a month), which you start on MentionedOn's own site, never through Claude. |

The site tools read public HTTPS pages only, as the server delivers them. No tool publishes to a website, sends a message, contacts anyone or changes billing.

## Tools

| Tool | What it does | Sign-in | Type |
| --- | --- | --- | --- |
| `audit_site_for_ai_citations` | Reads a public page, its service detail and robots rules. Returns readiness evidence and up to three missing signals. | No | Read-only |
| `compare_brand_vs_competitors` | Compares your site with two competitor sites on the same checks. Creates a signed results link that anyone holding it can view. | No | Read-only (creates a shareable link) |
| `generate_verified_schema_faq_pack` | Drafts schema markup, visible FAQs and service copy for your site builder from five facts the owner confirms. | No | Read-only |
| `verify_live_website_fixes` | Checks the public page against the exact confirmed facts used for a pack, one match result per fact. | No | Read-only |
| `analyze_discovery_readiness` | Scores signal observations you supply. Does not fetch the site. | No | Read-only |
| `build_visibility_action_plan` | Orders findings you supply into a short phased fix list with a check for each. | No | Read-only |
| `summarize_scan_evidence` | Works out mention and citation rates from AI answers you captured yourself. | No | Read-only |
| `find_mentionedon_guides` | Finds public MentionedOn guides on AI visibility monitoring and answer engine optimization. | No | Read-only |
| `list_monitored_businesses` | Lists the businesses in your account with their ids and monitoring status. | Yes | Read-only |
| `get_visibility_report` | Latest saved check and up to 30 earlier ones: score, mention and citation rates, answer excerpts, competitors, cited sources and gaps. | Yes | Read-only |
| `get_share_of_voice` | How often saved answers name you versus other businesses, your rank over time and the kinds of sites cited. | Yes | Read-only |
| `get_improvement_results` | Before and after evidence for a page you published. | Yes | Read-only |
| `get_ai_referrals` | The last 30 days of visits that arrived from AI assistants, by assistant and landing page. | Yes | Read-only |
| `list_articles` | Up to 20 recent drafted buyer-question articles and this month's usage. | Yes | Read-only |
| `get_website_fixes` | Saved facts, schema and copy, whether each fix was found on the site, and the current revision. | Yes | Read-only |
| `inspect_business_website` | Reads a few public pages of your saved website and saves candidate facts with where each was found. | Yes, plus a plan or trial | Write (saves a new revision) |
| `draft_website_fixes` | Saves schema, website copy and a profile description built only from facts you confirmed. | Yes, plus a plan or trial | Write (saves a new revision) |
| `verify_website_fixes` | Reads one page on your own site and saves found, not found or unknown for each saved fix. | Yes, plus a plan or trial | Write (saves check results) |

## Skills

| Skill | When it triggers |
| --- | --- |
| `ai-discovery-audit` | "Audit my site for AI citation gaps", "is my site ready for AI search?" |
| `competitor-comparison` | "Compare my site with these two competitors for AI citations" |
| `schema-faq-pack` | "Generate JSON-LD and FAQ copy from my business facts", "check whether the fixes we added show on the page" |
| `visibility-action-plan` | "What should I fix first?", "turn this audit into a to-do list" |
| `ai-answer-capture` | "How do I check what ChatGPT says about us?", "help me log AI answers" |
| `ai-mention-report` | "What is our mention rate in these captured answers?" |
| `visibility-report` | "How does my business show up in AI answers?", "who does AI recommend instead of us?" (account) |
| `improvement-results` | "Did my new page work?", "are people arriving from ChatGPT?" (account) |
| `drafted-articles` | "Show me the articles MentionedOn drafted" (account) |
| `website-fixes` | "Inspect my business website and save the fixes in MentionedOn" (account) |

## Signing in

Add MentionedOn in your Claude client. The eight tools marked "No" above work straight away. The first time you ask for something that reads or saves data for your own monitored business, Claude asks you to sign in on MentionedOn's own page, and you approve what the connection may do there. Claude offers this only for a task that needs it and says why. You can end the connection from your MentionedOn account at any time.

Signing in does not start a trial, a plan or a scan.

## Example prompts

1. "Audit https://example.com for gaps that could make competitors easier for AI assistants to cite. We are a roofing company in Fresno."
   Uses `audit_site_for_ai_citations`. Expected: the evidence found on the page, up to three missing signals, a concrete edit for each, and a plain statement that this does not measure real AI answers. No sign-in.
2. "Compare https://example.com with https://example.org and https://example.net for AI citation readiness."
   Uses `compare_brand_vs_competitors`. Expected: Claude first explains that a comparison creates a results link anyone holding it can open, and waits for your yes. Then it shows the three sites on the same checks and gives the link to you only.
3. "Draft schema markup and FAQs for my WordPress site. Business name Rivera Roofing, services roof repair and replacement, area Fresno and Clovis, proof state contractor license, pricing free written estimates, differentiator same-week repairs."
   Uses `generate_verified_schema_faq_pack`. Expected: Claude repeats the facts, asks you to confirm each is true and fine to publish, then returns the markup, FAQs and service copy as separate drafts for you to add yourself.
4. "We added the pack to the home page. Check whether it is visible."
   Uses `verify_live_website_fixes` with the same confirmed facts. Expected: one line per fact saying matched, missing or could not be checked, for both visible text and structured data.
5. "How does my business show up in AI answers, and who gets recommended instead?"
   Uses `list_monitored_businesses`, `get_visibility_report` and `get_share_of_voice` after you sign in. Expected: the latest saved check with its date, answer excerpts, competitors and cited sources, and a score change only when the checks are comparable. No new scan runs.
6. "Inspect my business website and save the fixes."
   Uses `list_monitored_businesses`, `get_website_fixes`, `inspect_business_website` and `draft_website_fixes`. Expected: Claude asks you to confirm you own the site before inspecting, shows every candidate fact for your review, and asks again before saving the drafts against the exact current revision.

## Limits and boundaries

- An audit, comparison or readiness score describes page signals. It cannot establish that an assistant named or cited a business, and it does not explain why an answer ranked the way it did. Only saved answer captures show mentions, and those are dated.
- Claude asks for your explicit yes before each consequential step: creating a comparison link, treating facts as confirmed for a pack, inspecting your site, saving drafted fixes, and saving a check of your page. One yes covers one action.
- Claude never infers that the owner confirmed a fact and never invents awards, reviews, prices, licenses or addresses. Unknown facts are left out or asked for.
- Saved website work always carries the exact revision the account returned. On a mismatch Claude reads the current state again and does not guess a number.
- The plugin never publishes to your website. You add the drafts in your own site editor.
- No tool starts a paid scan, buys anything or changes a plan. Saved checks happen on MentionedOn's own schedule.
- Page checks read the HTML the server sends and do not run page code, so content that appears only after the page loads in a browser may show as missing or unknown.
- Nothing here promises mentions, citations, rankings, traffic or revenue.

## Troubleshooting

- Claude says the MentionedOn tools are not available: connect the MentionedOn connector in your Claude client, then ask again.
- A site audit returns little or nothing: the address must be a public HTTPS page that answers without a sign-in. Pages built only in the browser may read as empty. Paste the page text and ask Claude to score it as supplied evidence.
- A tool says no monitored business was found: the account you signed in with has no business yet. Use the link the tool returns to add one on MentionedOn, or keep using the tools that need no account.
- A website fix was refused: the revision changed or the account has no plan or trial slot. Ask Claude to read the saved fixes again and tell you which of the two it is.

## Privacy, terms, support

- Website: https://mentioned-on.com
- Developer documentation: https://mentioned-on.com/developers/mcp
- Privacy policy: https://mentioned-on.com/privacy
- Terms of service: https://mentioned-on.com/terms
- Support: https://mentioned-on.com/support

## License

MIT. See the LICENSE file in this folder. Copyright (c) 2026 Soxoa LLC.
