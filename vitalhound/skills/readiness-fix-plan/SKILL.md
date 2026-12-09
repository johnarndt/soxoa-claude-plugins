---
name: readiness-fix-plan
description: Use when the user wants the failing checks from a VitalHound audit or report turned into a prioritized fix plan, for example "what should I fix first?", "turn this audit into tasks for my developer", "make a fix list for my site's AI readiness", or "write the files I need". Orders the fixes, explains each one and drafts file contents for the user to review.
---

# Turn an audit into a fix plan

## Flow

1. Start from a VitalHound result already in the conversation. If there is none, ask for a domain (then use `audit-ai-readiness`) or a report ID (then use `read-readiness-report`).
2. Group the failing checks into three tiers:
   - **Access first:** anything that stops agents reaching the site at all, such as `robots.txt` rules that block AI crawlers or a bot wall.
   - **Discovery next:** missing or broken sitemap, `llms.txt` and agent manifests (MCP, A2A, OpenAPI).
   - **Page quality last:** structured data, clear page actions and similar on-page signals.
3. For each fix, write one task: what to change, where (file path or page), why it matters to agents, and how to check it afterwards. Use VitalHound's own recommendation as the basis; do not add checks it did not report.
4. When the user wants it, draft the actual file contents (for example a `robots.txt` block, an `llms.txt` or a JSON-LD snippet) using only facts the user gives you about their site. Mark anything you need them to confirm.
5. Suggest re-auditing after the changes ship, then `compare-readiness-reports`.

## Rules

- Only the site owner or their developer can make these changes. Never claim a fix is live until a new audit shows it.
- Do not invent business facts (prices, addresses, policies, product names) for drafted files. Ask, or leave a clearly marked placeholder for the user to fill in.
- Opening `robots.txt` to AI crawlers is the owner's choice. Explain the trade-off; do not push them to allow every crawler.
- No promises about rankings, citations or revenue.
