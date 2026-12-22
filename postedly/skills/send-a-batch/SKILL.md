---
name: send-a-batch
description: Use when the user wants the same kind of Postedly mail sent to a list of US addresses and reviewed together, for example "mail this postcard to these twelve customers", "send handwritten thank-you cards to my five clients", "send this letter to every board member", "add two more people to that batch", or "is the batch paid yet". Builds one batch of letters, certified mail, postcards or handwritten cards, returns one private review link, and reads the batch status.
---

# Send a batch with Postedly

A batch is the same service sent to many US addresses, reviewed together and paid once by the user on Postedly's page. The document or card can be the same for everyone or personal for each recipient. Each recipient becomes its own order after payment. A batch is one approval for the listed recipients only.

Do not use this skill when:
- There is one recipient. Use the letter, postcard or handwritten card skill.
- The user wants to fax a list. Fax is not available in a batch; each fax is its own quote and approval.
- An address is outside the 50 states and DC.
- The user wants a paper check mailed. Paper checks are not offered through this plugin.

If the Postedly tools are not available: Ask them to connect the Postedly connector in their Claude client and sign in when asked. You can still help finish the document or message and tidy the list. Never claim a batch or price exists.

Every tool in this skill needs sign-in, because a batch, its proofs and its review link belong to the user's Postedly account.

## Gather from the user

| Need | Maps to | Rules |
| --- | --- | --- |
| Service | `service` | `letter`, `certified`, `postcard` or `handwritten`. Needed when starting a batch |
| The document, for letters, certified mail and postcards | `documentId` | One shared document for the call, or one per recipient. Get it from the letter or postcard skill first |
| The card, style and message, for handwritten cards | the `productId`, `fontLabel` and `message` options | Same rules as the handwritten card skill. Shared for the call, or personal for a recipient |
| Each recipient | `recipient` inside `items` | Name and full US address. Only people the user listed |
| Sender | `sender` | Name and full return address. Leave the email out; the account's verified email is used |
| A name for the batch | `label` | Optional. The person paying sees it |

Never add, guess or correct a recipient yourself. Do not reuse a saved contact unless the user asks for it by name.

## Workflow

1. **Check availability.** Call `postedly_services` with no arguments. Use the service only if `available` is true.
2. **Finish the content first.** Prepare and check the PDF, the composed postcard or the card message in its own skill. A batch does not change the rules for what is printed.
3. **Read the list back.** Show the service, the content and every recipient with their address. Ask "Quote these recipients as one batch?" Go on only after a yes to that list.
4. **Start the batch.** Call `postedly_batch_quote` with `service`, `sender`, the shared `documentId` or shared `options`, and `items` holding one to five recipients. Leave `batchId` out. Keep the batch ID it returns.
5. **Add the rest, five at a time.** Call `postedly_batch_quote` again with the same `batchId` and the next recipients. Each one is quoted in full, with an address check, a final proof and tax.
6. **Report every row.** The result has one entry per recipient, in the order sent: an added row with its price, or the reason that recipient was refused. A refused row never blocks the others. Show refusals exactly and ask the user how to fix them.
7. **Remove a row only on a yes.** If the user asks to drop someone, name the row, confirm, then call `postedly_batch_quote` with `batchId` and `removeItemIds`. This works only before checkout.
8. **Review link.** When the user says the list is complete, call `postedly_batch_checkout` with `batchId`. Give the user the link it returns. Stop and wait.
9. **Check the batch.** Later, call `postedly_batch_status` with `batchId`. For one recipient's full timeline, call `postedly_order_status` with that recipient's order ID.

If someone else on the user's team will review and pay, use the team-approval-link skill with this batch.

## Reading the output

- Batch quote: the batch ID, and per recipient either a row with its item ID and price or an error for that recipient alone. A row is refused when the address cannot be verified, the text does not fit, or the recipient is already in the batch.
- Batch review link: one private page where the person paying sees every recipient with its proof and price, can remove rows, accepts the terms and pays the total once. Older prices are refreshed on that page first.
- Batch status: draft, at checkout, paid, cancelled or expired, the total, and every recipient with its price. Once paid, each recipient also has an order ID, a payment state and a fulfillment state.

Answer template after quoting:

```
Batch ready for your review (nothing mailed yet)
Service: <service>, <number of recipients> recipients
Added: <recipient names with each price>
Not added: <recipient names with the exact reason, or "none">
Total so far: <total> USD before the review page refreshes prices
Review and approve here: <batch review link>
Check every recipient and proof on that page. You can remove rows there. Payment happens on that page, not in this chat.
```

## Guardrails

- One batch is one approval for the recipients listed in it. Adding a recipient later needs the user to ask for that person.
- Quotes and the review link never approve, charge or send. Only the user approves and pays, on Postedly's page.
- Never split, reorder or quietly retry a refused recipient with a changed address.
- Keep the review link private. Anyone with the full link can see the recipients and proofs.
- Never say "mailed" or "delivered" for a recipient until that recipient's order says so.
- After a timeout, call `postedly_batch_status` before anything else. Never build a second batch for the same list.

## Worked example

The user says: "Mail the holiday postcard we just designed to these six customers" and pastes six names and addresses. The postcard was composed in the postcard skill, so there is a document ID. Call `postedly_services` and confirm postcards are open. Read the six recipients back and get a yes. Call `postedly_batch_quote` with `service` `postcard`, the `sender`, the shared `documentId` and the first five recipients in `items`, then again with the returned `batchId` and the sixth. Five rows are added and one is refused because the address needs a unit number. Report that, ask for the unit, and add that recipient again once the user supplies it. Then call `postedly_batch_checkout` and give the user the one review link, saying that nothing is mailed until they approve and pay there.
