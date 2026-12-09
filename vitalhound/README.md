# VitalHound for Claude

VitalHound checks how ready a public website is for AI agents: whether AI crawlers are allowed in, whether the site publishes the files agents look for (sitemap, llms.txt, MCP, A2A and OpenAPI manifests), whether its pages carry structured data and usable actions, and whether a bot wall blocks agents. This plugin connects Claude to VitalHound's two public tools and adds skills to run an audit, read a saved report, turn the failing checks into a prioritized fix plan, and compare a report before and after a fix.

## What it connects to

- **One remote MCP server:** `https://vitalhound.com/mcp` (Streamable HTTP). The plugin contains no scripts, hooks or local servers and contacts nothing else.
- **Authentication:** none. Both tools work without an account or key. VitalHound limits audits to 20 per hour per network address.
- **What an audit does to the site:** `audit_domain` makes ordinary public GET requests to the homepage and to well-known files such as `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/.well-known/mcp.json`, `/.well-known/agent.json` and `/openapi.json`. It submits no forms, signs in nowhere and changes nothing on the site. Private network and loopback addresses are refused.
- **Reports are public by link:** a new audit saves a report at `https://vitalhound.com/report/<id>`. Anyone with the link can open it. A recent audit of the same domain may be returned instead of a new one.
- **Data sent:** the domain you name, or a report ID.
- **Data returned:** the score out of 100 and grade, the failing checks with a summary and recommended fix for each, the report link, and for some saved reports the results of VitalHound's live buyer agent.

## AI models

VitalHound's scores, checks and fixes come from its own deterministic probes and scoring rules, not from an AI model. Some saved reports also include results from VitalHound's live buyer agent, which tries four buyer tasks on the site. That agent is a Claude model run by **Anthropic** (currently Claude Sonnet 5.5). New audits started from this plugin do not run the agent; `get_report` and a recent cached audit can return its earlier results.

## Tools

| Tool | What it does | Access |
|---|---|---|
| `audit_domain` | Audits one public website and returns its score, grade, failing checks with fixes, and the public report link. May save a new public report. | Public, writes a report |
| `get_report` | Returns a saved report by ID, including the live agent's task results when the report has them. | Public, read-only |

## Skills

| Skill | When it triggers |
|---|---|
| `audit-ai-readiness` | "How ready is example.com for AI agents?", "audit my site for ChatGPT and Claude", "is my llms.txt working?" |
| `read-readiness-report` | "Get VitalHound report 8rikbpnxk", "what did the agent find on that report?" |
| `readiness-fix-plan` | "What should I fix first?", "turn this audit into tasks for my developer" |
| `compare-readiness-reports` | "Did my fixes work?", "compare this report with last month's" |

## Setup

- **Claude Code marketplace:** `/plugin marketplace add johnarndt/soxoa-claude-plugins`, then `/plugin install vitalhound@soxoa-plugins`.
- **Connector only (Claude Code):** `claude mcp add --transport http vitalhound https://vitalhound.com/mcp`
- **Connector only (Claude apps):** Customize > Connectors, add a custom connector with `https://vitalhound.com/mcp`.

## Example prompts

- "How ready is example.com for AI agents?"
- "Audit my store and tell me what's stopping AI shopping agents."
- "Get VitalHound report 8rikbpnxk and summarize what the buyer agent managed to do."
- "Turn the failing checks into a fix list my developer can work through."
- "I shipped the fixes. Audit again and compare with the old report."

## Limits and boundaries

- Public websites only. VitalHound refuses private and loopback addresses.
- An audit is a snapshot of what VitalHound could fetch at that moment. A site can block or rate-limit the scanner, and a failed fetch is reported as a failing check, not proof the file is missing for everyone.
- The score measures technical readiness signals. It does not predict search rankings, AI citations or sales.
- Claude cannot change a website, edit `robots.txt` or publish files for you. It can explain each fix and draft the file contents for you to review.
- VitalHound's paid fix files and monitoring are sold on vitalhound.com. Nothing can be bought through this plugin.

## Privacy, terms, support

- MCP docs: https://vitalhound.com/docs/mcp
- Privacy: https://vitalhound.com/privacy
- Terms: https://vitalhound.com/terms
- Support: https://vitalhound.com/support

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Soxoa LLC.
