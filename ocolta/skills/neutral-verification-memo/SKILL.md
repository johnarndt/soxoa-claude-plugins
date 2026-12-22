---
name: neutral-verification-memo
description: Use when the user wants a written, neutral memo or request about a document inconsistency they describe, with no Ocolta Deep Review involved, for example "prepare a neutral memo for a PDF that appears to have been converted twice", "write up this paystub inconsistency for the file", "draft a neutral verification request that avoids accusing anyone of tampering", "put these observations into a memo for my supervisor", or "word a request for corroboration". Separates the inconsistencies from possible ordinary causes with Ocolta and drafts a neutral request for corroboration. Needs no Ocolta account and no purchase.
---

# Prepare a neutral verification memo

This skill calls `prepare_verification_memo` with redacted observations and returns a memo a human reviewer can keep on file: what was observed, which ordinary causes could explain each point, and a neutral request for corroboration. The memo stays in the chat. Claude never sends it.

The memo records observations and requests. It contains no conclusion about the applicant and no decision.

## When not to use this skill

- The user only wants to understand one odd thing in a document: use `explain-document-anomaly`.
- The user has a completed Ocolta Deep Review and wants follow-up steps from its result: use `verification-follow-up`.
- The user wants a Deep Review read or explained: use `explain-review-summary`.
- The user wants the memo to state that a document is fake or authentic, or to recommend approving or rejecting someone. Decline that part and offer the neutral memo.
- The user wants Claude to send the request to the applicant, a bank or an employer. Claude drafts; the user sends.

## If the Ocolta tools are not available

Ask them to connect the Ocolta connector in their Claude client and sign in when asked. This tool needs no Ocolta account, but the server currently asks for sign-in when the connector is first connected, so the user may see a sign-in step even for this skill.

Without the tool you can still draft a neutral request from what the user tells you. Say it was written without Ocolta.

## Inputs to gather

Ask only for what is missing:

| Need | Rules |
| --- | --- |
| The observations | Short, factual and redacted, for example "the file appears to have been converted twice" or "year-to-date pay does not match the pay date". These become `text`. Required, up to 26,000 characters. |
| Document type | Paystub, bank statement or other income document. |
| Who will read the memo | For example a supervisor, an underwriter or the file record. Shapes the tone. |
| What corroboration the policy allows | For example an original from the issuer's portal, an adjacent period, or source confirmation under written authorization. Use the user's answer; do not invent a policy. |

Before calling the tool, remove anything that identifies a person or an account. Never ask for, accept or pass on the document itself, account numbers, names, addresses, dates of birth, government ID numbers or other identity details. If the user pastes any of these, leave them out, say so, and confirm the redacted wording first. Refer to the person as "the applicant".

Do not put a review ID or a Deep Review summary into `text`. Those belong to the signed-in tools.

## Workflow

1. List the observations as separate, factual lines with no identifying details. Confirm the list with the user if you changed their wording.
2. Call `prepare_verification_memo` with `text` set to those redacted observations. Leave `share` out.
3. Present the memo in chat with the template. Keep three things apart: what was observed, what could ordinarily explain it, and what is being requested.
4. Mark anything the tool or the user did not supply as missing. Do not fill gaps with guesses.
5. Ask whether the user wants changes. Do not send the memo or the request anywhere.

## Sharing a link

`prepare_verification_memo` can return a portable link that carries a copy of the memo draft. Anyone with the full link can read it.

- Never set `share` on your own.
- Only when the user asks to share this exact redacted memo: say that anyone with the full link can read it, confirm the memo holds no identifying details, and wait for a clear yes. Then call the tool again with the same `text` and `share` set to true.
- Give the user the link the tool returns. Do not send it to anyone yourself. One yes covers one link.

## Reading the result

The tool works only from the words supplied. It has not seen the document and has checked nothing at the source. Its memo is a draft for a human reviewer to edit and own.

A good request for corroboration:

- names the document and the specific item wanted,
- asks for a source document, not an explanation,
- does not say what was noticed or suspected,
- gives a reasonable date,
- is the same request made of every applicant at that step.

## Output template

```
Verification memo (draft)
Document type: <paystub, bank statement or other income document>
Prepared for: <reader>

Observations:
1. <observation in factual words>
2. <observation in factual words>

Possible ordinary explanations:
1. <explanation for the first observation>
2. <explanation for the second observation>

Not established: <what the observations alone cannot show>

Requested corroboration:
- <specific source document or confirmation, under the authorization your policy requires>

Request to the applicant (draft):
"<neutral request, with no mention of what was observed>"

This memo records signals for human follow-up. It is not a finding of fraud or of authenticity, and it is not a decision about anyone's eligibility. It should not be the sole basis for a decision about a person.
```

## Guardrails

- No fraud finding, no authenticity finding and no eligibility decision, in the memo or around it. Never write "fake", "forged", "fraudulent" or "tampered" about the applicant or the document.
- Redacted observations only. Never ask for the document, account numbers or identity details.
- This connection never uploads a document, buys or starts a review, or spends a credit.
- Keep the memo in chat. Do not send it, and do not contact the applicant, a bank or an employer.
- Never suggest asking for banking or payroll sign-in details or one-time codes.
- Do not give legal advice on fair housing, credit or consumer-reporting rules. Say those rules apply and that the user's policy owner or counsel decides.
- Apply the same request to every applicant at the same step. Say so if the user wants to single someone out.

## Worked example

User: "Prepare a neutral memo for a paystub PDF that appears to have been converted twice."

1. Observation, redacted: "A paystub PDF shows signs of having been converted from one format to another twice." Confirm there are no names or numbers.
2. Call `prepare_verification_memo` with `text` set to that sentence and `share` left out.
3. Reply with the template. Possible ordinary explanation: the stub was saved from a payroll portal, printed or scanned, then combined with other pages before sending. Not established: whether the figures match the payroll provider's record. Requested corroboration: the stub as it came from the payroll provider's employee portal, untouched, plus the pay period before or after it.
4. Request to the applicant: "Thanks for sending your paystub. To finish our review, could you send the same stub saved directly from your payroll provider's portal, without printing or editing it? We ask this of every applicant at this step."
5. Close with the limit lines and ask whether they want any wording changed.
