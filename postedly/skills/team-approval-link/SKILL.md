---
name: team-approval-link
description: Use when the user prepares a Postedly send but someone else on their team reviews and pays, for example "get me a link my manager can approve", "our office manager pays for mail, prepare it for her", "make an approval link for this quote", or "did my teammate approve the batch yet". Returns a private approval link for one quote or one batch that the user passes on themselves, and checks afterwards whether it was paid.
---

# Team approval link

Prepare a private link that a trusted teammate opens in their browser to review the proof and pay. The tool `postedly_team_approval` contacts no one and approves nothing. The user passes the link on themselves.

Do not use this skill when:
- The user will review and pay themselves. Use the review link from the sending skill.
- There is no quote or batch yet. Prepare one first in the matching sending skill.
- The user asks Claude to approve, pay or message the approver. Claude does none of these.

If the Postedly tools are not available: Ask them to connect the Postedly connector in their Claude client and sign in when asked. Never claim a link or approval exists.

This tool needs sign-in, because the quote or batch belongs to the user's Postedly account.

## Gather from the user

| Need | Maps to | Rules |
| --- | --- | --- |
| The one quote to approve | `quoteId` | A current quote the user owns |
| Or the one batch to approve | `batchId` | A draft batch the user owns |
| A clear request for a team link | none | The user must ask for it for this exact quote or batch |

Pass exactly one of the two, never both.

## Workflow

1. **Check what will be shared.** Read back the item or batch: service, every recipient, proof page count and total.
2. **Say who can read it and ask.** Tell the user that anyone with the full link can see the recipient and the proof. Ask "Create a team approval link for this?" Go on only after a yes.
3. **Create the link.** Call `postedly_team_approval` with `quoteId`, or with `batchId`.
4. **Hand it to the user.** Give the link and any expiry the result shows. Say that they send it to their teammate themselves, in a private message.
5. **Check later.** For a quote, call `postedly_checkout_status` with the same `quoteId`. For a batch, call `postedly_batch_status` with the `batchId`. Report only what is recorded.

## Reading the output

- The result is a private approval link, with an expiry when one applies. It is not an order, an approval or a payment.
- A later status that shows no order means nobody has paid yet. It does not mean the teammate refused.

Answer template:

```
Team approval link ready (nothing approved, nothing sent)
For: <service> to <recipient or number of recipients>
Total: <total> USD, link expires <expiry time>
Link: <approval link>
Anyone with this full link can see the recipient and the proof. Send it only to the person who should approve. They review and pay on Postedly's page.
```

## Guardrails

- One link for one quote or one batch, after one yes.
- Never send the link to anyone, post it anywhere, or draft a message that includes it unless the user asks for the draft.
- A link is not approval. Never say a send is approved or paid until the status shows it.
- Do not start a second review link or a second quote for the same item while the first is open.
- Never ask for the approver's payment details or email codes in chat.

## Worked example

The user has a certified letter quoted and says "our office manager pays for mail, make her a link". Read back the recipient, the three proof pages and the total. Explain that anyone holding the full link can see the recipient and the proof, and ask whether to create it. On a yes, call `postedly_team_approval` with that `quoteId`, then give the user the link and its expiry to pass on. The next day the user asks whether it went through: call `postedly_checkout_status` with the same `quoteId` and report the recorded payment and fulfillment states, or that no order exists yet.
