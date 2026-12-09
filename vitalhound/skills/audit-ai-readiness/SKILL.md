---
name: audit-ai-readiness
description: Use when the user wants to know how ready a public website is for AI agents, crawlers or AI shopping assistants, for example "how ready is example.com for AI agents?", "audit my site for ChatGPT and Claude", "can AI crawlers read my site?", "is my llms.txt working?", or "why can't AI agents buy from my store?". Runs a VitalHound audit and explains the score, the failing checks and their fixes.
---

# Audit a website's AI-agent readiness

## Flow

1. Get the domain or URL from the user. If they give a company name only, ask for the domain; never guess it.
2. Before the first audit in a conversation, tell the user once: the audit makes ordinary public requests to the homepage and well-known files, changes nothing on the site, and saves a report that anyone with its link can open. Then go ahead.
3. Call `audit_domain` with `domain` (a bare domain such as `example.com`, or a full URL).
4. Report:
   - the hostname, the score out of 100 and the grade, with the report link;
   - the failing checks, most serious first, each with VitalHound's one-line summary and recommended fix, in plain language;
   - live agent results only if the response includes them, saying they come from an earlier saved run.
5. Offer the next step: `readiness-fix-plan` to turn the failing checks into tasks, or a re-audit and `compare-readiness-reports` once fixes ship.

## Rules

- Public websites only. If VitalHound refuses a private or loopback address, say so and stop; do not try another form of the address.
- Keep the report ID and link exactly as returned, so the report can be read or compared later.
- Report what the tool returned. Do not invent checks, scores or fixes, and do not say a file is missing for every visitor when VitalHound only failed to fetch it.
- The score measures technical readiness. Never present it as a prediction of search rankings, AI citations or sales.
- Claude cannot change the site. Offer to draft file contents (for example a `robots.txt` rule or an `llms.txt`) for the user to review and publish themselves.
- If the rate limit is reached, say so and suggest trying again later. Do not retry in a loop.
- Paid fix files and monitoring are sold on vitalhound.com. Mention them only if the user asks; nothing is bought here.
