---
name: explain-document-anomaly
description: Use when the user has noticed something odd in a paystub, bank statement or income document and wants to understand it without sharing the document, for example "a statement has a font change in the total row, how should I look into it", "why would a PDF show two creation dates", "the numbers on this paystub do not line up, what could explain that", "how can I check a paystub for edits without sharing it", or "is a mismatched font always a sign of tampering". Takes a redacted observation, explains possible ordinary reasons alongside the open questions with Ocolta, and drafts a neutral follow-up. Needs no Ocolta account and no purchase.
---

# Explain a document anomaly from a redacted observation

This skill calls `review_document_signals` with a short, redacted account of what the user noticed, then explains it for the person who has to decide what to check next: what was observed, which ordinary causes could produce it, and what a human could verify at the source. It is the place to start when the user has no Ocolta purchase, and it needs no account.

Every answer must keep one idea intact: an observation about a file is a question to check, not a finding about a person.

## When not to use this skill

- The user has a completed Ocolta Deep Review and wants it read or explained: use `explain-review-summary`.
- The user wants a written memo or a request they can send after the anomaly is understood: use `neutral-verification-memo`.
- The user wants follow-up steps after a Deep Review: use `verification-follow-up`.
- The user asks Claude to decide whether a document is fake, to certify it as authentic, or to approve or reject an applicant. Explain that neither the tool nor Claude can do that, and offer the possible explanations and the follow-up instead.
- The user wants to hand over the document itself. Do not accept it. See "Inputs to gather".

## If the Ocolta tools are not available

Ask them to connect the Ocolta connector in their Claude client and sign in when asked. This tool needs no Ocolta account, but the server currently asks for sign-in when the connector is first connected, so the user may see a sign-in step even for this skill.

Without the tool you can still explain common ordinary causes from the list below. Say the explanation is general and did not come from Ocolta.

## Inputs to gather

Ask only for what is missing, and never for more than this:

| Need | Rules |
| --- | --- |
| What was observed | One or two plain sentences, for example "the total row uses a different font from the rows above it". This becomes `text`. Required, up to 26,000 characters. |
| Document type | Paystub, bank statement or other income document. A type only, never the issuer's name if it would identify the applicant. |
| How the file arrived | Optional. For example by email, through a portal, as a scan or as a photo. It often explains the anomaly. |

Before calling the tool, remove anything that identifies a person or an account. Never ask for, accept or pass on:

- the document itself, a photo of it or a link to it,
- account numbers, routing numbers, card numbers or balances tied to a named person,
- names, addresses, dates of birth, government ID numbers or employer ID numbers,
- file properties that carry a person's name.

If the user pastes any of these, do not send them to the tool. Say you left them out, restate the observation in general terms, and confirm the wording with the user first.

A general how-to question needs no redaction. Use the question itself as `text`.

## Workflow

1. Restate the observation in neutral, general words and check that it holds no identifying details.
2. Call `review_document_signals` with `text` set to that redacted observation. Leave `share` out.
3. Read the result. Present it in three parts: what was observed, possible ordinary reasons, and what remains open. Use only what the tool returned and what the user told you. Do not add findings.
4. If the result offers Ocolta's on-device check, tell the user it is there and that it is their choice to use it. Do not ask them to put the file into the chat.
5. Draft a short, neutral follow-up the user could send, asking for a source document, not an explanation. For a fuller memo, offer `neutral-verification-memo`.
6. Offer the next step that fits: the memo, or, if they already have a Deep Review, `explain-review-summary`.

## Sharing a link

`review_document_signals` can return a portable link that carries a copy of the draft. Anyone with the full link can read it.

- Never set `share` on your own.
- Only when the user asks to share this exact redacted draft: say that anyone with the full link can read it, confirm the draft holds no identifying details, and wait for a clear yes. Then call the tool again with the same `text` and `share` set to true.
- Give the user the link the tool returns. Do not send it to anyone yourself. One yes covers one link.

## Reading the result

The tool explains the supplied observation. It has not seen the document, so its answer is only as good as the words it was given. Treat it as general guidance on what such an observation can mean.

Ordinary causes worth naming when they fit:

- a scanner or phone camera that turned pages into images,
- a portal, e-signature service or PDF combiner that rewrote the file's properties,
- text recognition that replaced the original characters with a different font,
- a form field or annotation filled in after the document was made,
- saving or converting the file more than once,
- a mid-year raise, bonus or correction that changes running totals.

An ordinary cause being possible does not show it is the real cause. Say that both readings stay open until the source confirms the facts.

## Output template

```
What you noticed: <observation in neutral words>
Document type: <paystub, bank statement or other income document>

Possible ordinary reasons:
- <reason, and what would make it more or less likely>
- <reason, and what would make it more or less likely>

Still open: <what the observation alone cannot settle>
What a person can check: <one or two source checks, under the authorization your policy requires>

Neutral follow-up you could send:
"<short request for a source document, with no mention of what was noticed>"

This is a signal for human follow-up. It is not a finding of fraud or of authenticity, and it is not a decision about anyone's eligibility.
```

## Guardrails

- No fraud finding and no authenticity finding. Never say or imply a document is fake, forged, altered, genuine, verified or safe.
- No eligibility decision. Never recommend approving, denying or reporting anyone, and never let this result be the sole basis for a decision about a person.
- Redacted observations only. Never ask for the document, account numbers or identity details, and do not pass them on if offered.
- This connection never uploads a document, buys or starts a review, or spends a credit.
- Do not invent what the document says. You have only the user's words.
- Do not tell the user to confront the applicant with a suspicion. The follow-up asks for a source document.
- Do not contact anyone. Claude drafts; the user sends through their own channels.
- If the user wants a Deep Review, say it is bought and run only in the Ocolta workspace, by them. Do not press them to buy one.

## Worked example

User: "A bank statement someone sent us has a different font in the closing balance row. How should I look into it without sharing it?"

1. Restate: "On a bank statement, the closing balance row uses a different font from the other rows." No names or numbers are included.
2. Call `review_document_signals` with `text` set to that sentence and `share` left out.
3. Reply with the template. Possible ordinary reasons: the statement was scanned and text recognition redrew some characters, or the file passed through a combiner that replaced fonts it could not find. Still open: whether the balance matches the bank's own record, which the file alone cannot show. What a person can check: recompute opening balance plus deposits minus withdrawals, then ask for the statement as it came from the bank's website or app.
4. Neutral follow-up: "Thanks for sending your statement. To finish our review, could you send the same statement saved directly from your bank's website or app, without printing or editing it? We ask this of every applicant at this step."
5. Close with the limit line, and offer a fuller memo through `neutral-verification-memo`.
