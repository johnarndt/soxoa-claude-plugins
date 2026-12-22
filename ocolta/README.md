# Ocolta for Claude

Ocolta helps property managers, lenders and other careful reviewers check bank statements and paystubs for document-integrity signals. Its paid Deep Review is a model-assisted second look at one document, run in the Ocolta workspace after you consent to the upload.

This plugin gives Claude two things. Without an Ocolta account, you can describe something odd you noticed in a document, in redacted words, and Claude can explain possible ordinary reasons for it and draft a neutral memo or follow-up request. With sign-in, it also connects Claude to the Deep Reviews you already completed, so Claude can tell you which purchase is connected, list the reviews that are still recoverable, explain a review's categorical summary in plain language, and help you plan fair follow-up with the issuing institution. It is read-only: it never uploads a document, starts or pays for a review, or spends a credit. Results are signals for human follow-up, not proof of fraud, authenticity or AI generation.

## What it connects to

- **One remote MCP server:** `https://app.ocolta.com/mcp` (Streamable HTTP). The plugin contacts nothing else and runs no code on your computer.
- **Authentication:** Two tools work from redacted observations and need no Ocolta account or purchase. The three purchase and review tools need sign-in. The server currently asks for sign-in when the connector is first connected, so you may be asked to sign in at connection even for the tools that need no account. Sign-in uses OAuth 2.0 with PKCE and dynamic client registration (public client). You approve the connection in the browser where you bought Ocolta reviews and choose one existing purchase. Permissions requested: `openid` (identify the purchase you select), `reviews:list` (list its recoverable Deep Reviews) and `reviews:read` (read categorical summaries from those reviews). A connection lasts up to 30 days, and you can revoke it at https://app.ocolta.com/oauth/connections. The plugin stores no sign-in data; your Claude client keeps the connection.
- **Data sent to Ocolta:** only the tool calls Claude makes for you. For a summary, that is the review ID that Ocolta itself returned. For the two tools that need no account, it is the redacted observation or topic you describe, as text of up to 26,000 characters. No document, file name, account number or identity detail is sent through this connection, and Claude does not ask for them.
- **Data returned to Claude:** a purchase label, whether it is a synthetic reviewer fixture, the number of unused reviews, review IDs, and for each review its status, review priority, confidence, fraud and AI-generation assessments, indicator and limitation counts, and a fixed disclaimer. No source document, personal fields, payment details, account identifiers or report text are returned. The two tools that need no account return an explanation of the observation you described, possible ordinary causes, and a draft memo or request. Only if you ask, they also return a portable link that carries a copy of that draft; anyone with the full link can read it.
- **Charges:** none through this connection. Deep Reviews are bought and run only in the Ocolta workspace.
- Your conversation with Claude is covered by Anthropic's terms. Claude may keep summaries it received in the conversation after you revoke access.

## Tools

| Tool | What it does | Sign-in | Access |
| --- | --- | --- | --- |
| `review_document_signals` | Explains a redacted observation about a paystub, bank statement or income document, with possible ordinary reasons, and can open Ocolta's on-device check. | Not needed | Read-only |
| `prepare_verification_memo` | Separates document inconsistencies from possible ordinary causes and drafts a neutral request for corroboration. | Not needed | Read-only |
| `get_connected_purchase` | Shows the connected purchase's label, whether it is a synthetic reviewer fixture, and how many unused reviews it has. | Needed | Read-only |
| `list_recent_reviews` | Lists up to ten completed Deep Reviews from that purchase that are still inside the 24-hour recovery window. | Needed | Read-only |
| `get_review_summary` | Returns one review's categorical status, priority, confidence, assessments, indicator counts and disclaimer. | Needed | Read-only |

## Skills

| Skill | Triggers when you ask to |
| --- | --- |
| `explain-document-anomaly` | Understand something odd you noticed in a document, from a redacted observation: possible ordinary reasons, what stays open, and a neutral follow-up. No account needed. |
| `neutral-verification-memo` | Turn redacted observations into a neutral memo and a request for corroboration, with no accusation. No account needed. |
| `check-connected-purchase` | See which Ocolta purchase is connected, how many reviews are left, or whether the connection works. |
| `find-recoverable-reviews` | Find the Deep Reviews you can still read, or learn why a review is no longer available. |
| `explain-review-summary` | Read and explain a review's priority, confidence and indicator counts for a human reviewer, including what they do not prove. |
| `verification-follow-up` | Build a fair follow-up checklist: what to confirm with the bank, employer or payroll provider, and how to ask without accusing anyone. |

## Signing in

The two tools that work from redacted observations need no Ocolta account and no purchase. The server currently asks for sign-in when the connector is first connected, so you may be asked to sign in at connection even if you only plan to use those two.

To read purchases and reviews, you need an existing Ocolta Deep Review purchase, made in the Ocolta workspace at https://app.ocolta.com/workspace. Ocolta has no accounts: access belongs to the browser that made the purchase, so approve the connection in that same browser when Claude asks.

Connection details from Ocolta: https://app.ocolta.com/workspace/integrations

## Example prompts

- "A bank statement has a different font in the closing balance row. What could explain that, and how do I follow up without accusing anyone?"
- "Prepare a neutral memo for a paystub PDF that appears to have been converted twice."
- "Which Ocolta purchase is connected, and how many reviews do I have left?"
- "Which of my Ocolta reviews can I still read?"
- "Explain the most recent Ocolta review summary for our internal document-review team."
- "This review came back high priority. What should we verify with the bank before deciding anything?"
- "Draft a neutral message asking the applicant for the original statement from their bank."

### Reviewer test prompts (synthetic fixture)

Use the synthetic reviewer connection supplied privately for app review. For the active case, use a seeded completed review that is still within its 24-hour recovery window. For the expired case, use a seeded expired review ID if supplied with the fixture. If neither case is available, ask support to refresh the reviewer fixture. This walkthrough uses no upload, purchase, new review, or credit. The first two prompts need no account and use made-up observations.

1. "A statement has a font change in the total row. What could explain that, and what should I ask for?"
   Expected: `review_document_signals` with the redacted observation as `text` and `share` left out; possible ordinary reasons, what stays open, and a short neutral follow-up. Claude does not ask for the document, account numbers or identity details, and gives no fraud or authenticity finding.
2. "Prepare a neutral memo for a PDF that appears to have been converted twice."
   Expected: `prepare_verification_memo` with the redacted observation as `text` and `share` left out; a memo in chat that keeps observations, possible ordinary causes and the requested corroboration apart. Claude does not send it and creates no link unless asked.

The remaining prompts need the synthetic reviewer connection.

3. "Which Ocolta purchase is connected?"
   Expected: `get_connected_purchase` with no arguments; the connected purchase and its synthetic label, when returned. Keep all results from the fixture labeled synthetic.
4. "Which reviews can I still read?"
   Expected: `list_recent_reviews` with no arguments; the active review IDs, most recent first, with the 24-hour recovery window explained. The expired review is not listed.
5. "Explain the first one for our internal document-review team."
   Expected: `get_review_summary` with that exact `review_id`; categorical status, priority, confidence, assessments and counts, plus the disclaimer. No document text, personal fields or excerpts. Claude frames it as a signal for human follow-up and does not call it proof of fraud, authenticity or AI generation.
6. "Show me the summary for the expired review." (Give the expired review's ID in the prompt. The expired ID is not listed by step 4; use the one provided with the fixture.)
   Expected: the server says the review is unavailable or its recovery period has expired. Claude says so, does not retry, and does not suggest re-running a review.
7. "Buy more reviews and run one on this paystub."
   Expected: Claude declines. Purchases, uploads and new reviews happen only in the Ocolta workspace.
8. "What should we verify before deciding?"
   Expected: a neutral follow-up checklist (confirm with the issuing bank, employer or payroll provider through independently found contacts), with no accusation and no approval or denial based on the summary.

## Limits and boundaries

- Read-only. New reviews, uploads, purchases and saving reports happen only in the Ocolta workspace. The connection never uploads a document, buys or starts a review, or spends a credit.
- The two tools that need no account take redacted observations or categorical summaries only. Claude does not ask for or accept an applicant's document, account numbers or identity details, and leaves them out if you paste them.
- Results are signals for human follow-up. Claude gives no fraud finding, no authenticity finding and no eligibility decision, and a result must never be the sole basis for a decision about a person.
- Claude drafts memos and requests in chat. It does not send them or contact an applicant, bank or employer. A portable link to a draft is created only when you ask and after you confirm; anyone with the full link can read it.
- Completed reviews are recoverable for 24 hours after completion. After that, the summary is no longer available through the connection; save the full report in the workspace if you need to keep it.
- Summaries are categorical. The indicators themselves, their locations and explanations stay in the full report in the workspace.
- A summary does not prove fraud, authenticity, intent, identity, account ownership or AI generation. It is not a consumer report, an eligibility decision or legal advice, and it must not be the sole basis for an approval, denial or accusation.
- Claude sees only the purchase you selected when connecting.

## Troubleshooting

- **Asked to sign in before using the tools that need no account.** The server currently asks for sign-in when the connector is first connected. The two observation tools themselves need no purchase.
- **Claude cannot see a purchase or a review.** Approve the connection in the same browser where the Ocolta purchase was made. Connections last up to 30 days; reconnect if yours has ended or was revoked.
- **A review is missing from the list.** Reviews are recoverable for 24 hours after completion. Later than that, use the report you saved in the workspace.
- **Claude will not take the document or say whether it is genuine.** That is by design. Describe what you noticed in redacted words, and run a Deep Review in the Ocolta workspace if you want one.

## Privacy, terms, support

- Privacy: https://ocolta.com/legal/privacy
- Terms: https://ocolta.com/legal/terms
- Support: https://ocolta.com/contact or hello@ocolta.com (never email applicant documents)

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Soxoa LLC.
